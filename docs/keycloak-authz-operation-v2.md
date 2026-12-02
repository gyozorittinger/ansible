# Kubernetes – Keycloak Authorization Webhook integráció

## 0. Passbolt hivatkozások és TLS tanúsítvány generálása

### Passbolt resource-ok

| Resource | UUID | Property |
|---|---|---|
| `keycloak-authz-client-secret` | `4a38ee15-9d19-47d0-a29b-9c56ce2eb9de` | `password` |
| `keycloak-authz-bearer-token` | `dcd16a9b-8399-4610-9053-6cd8dfdd46d8` | `password` |

A client secret és a bearer token értéke kizárólag a Passboltból olvasandó ki. Másik cluster esetén ellenőrizendő, hogy a fenti resource-ok az adott környezethez tartoznak-e.

### Self-signed TLS tanúsítvány (clusterenként egyszer)

Az IP-címeket az adott cluster control-plane node-jainak saját IP-címeire kell cserélni.

```bash
mkdir -p /root/keycloak-authz-tls
chmod 700 /root/keycloak-authz-tls
cd /root/keycloak-authz-tls
umask 077

CP1_IP="<CONTROL-PLANE-1-IP>"
CP2_IP="<CONTROL-PLANE-2-IP>"
CP3_IP="<CONTROL-PLANE-3-IP>"

openssl req -x509 -newkey rsa:3072 -sha256 -days 3650 -nodes \
  -keyout tls.key -out tls.crt \
  -subj "/CN=keycloak-authz-webhook" \
  -addext "subjectAltName=DNS:keycloak-authz-webhook,DNS:keycloak-authz-webhook.kube-system.svc,IP:${CP1_IP},IP:${CP2_IP},IP:${CP3_IP}" \
  -addext "basicConstraints=critical,CA:FALSE" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
  -addext "extendedKeyUsage=serverAuth"

openssl x509 -in tls.crt -noout -subject -dates -ext subjectAltName
```

Passboltban két külön resource létrehozása, a teljes PEM tartalommal a `description` mezőben:

| Resource | Tartalom |
|---|---|
| `keycloak-authz-tls-crt` | `tls.crt` |
| `keycloak-authz-tls-key` | `tls.key` |

Az új UUID-k beállítása a `keycloak-authz-webhook-tls` ExternalSecretben (`property: description`). A PEM sortöréseit meg kell tartani.

```bash
kubectl -n kube-system get externalsecret keycloak-authz-webhook-tls
```

Minden control-plane node-on, a webhook TLS Secret létrejötte után:

```bash
mkdir -p /etc/kubernetes/keycloak-authz
chmod 700 /etc/kubernetes/keycloak-authz

kubectl -n kube-system get secret keycloak-authz-webhook-tls \
  -o jsonpath='{.data.tls\.crt}' \
  | base64 -d > /etc/kubernetes/keycloak-authz/webhook.crt

openssl x509 -in /etc/kubernetes/keycloak-authz/webhook.crt \
  -noout -subject -dates -ext subjectAltName
```

A privát kulcs nem kerül a control-plane node-okra. A 3650 napos érvényesség a tesztelt konfigurációt követi; rotációkor a webhook TLS Secretet és minden control-plane node trust fájlját összehangoltan kell frissíteni.

## 1. Konfigurációs fájlok előkészítése

Minden control-plane node-on:

```bash
mkdir -p /etc/kubernetes/keycloak-authz
chmod 700 /etc/kubernetes/keycloak-authz
```

Az alábbi fájlok elhelyezése:

```text
/etc/kubernetes/keycloak-authz/
├── authorization-config.yaml
├── keycloak-webhook.kubeconfig
└── webhook.crt
```

```bash
chown -R root:root /etc/kubernetes/keycloak-authz
chmod 600 /etc/kubernetes/keycloak-authz/keycloak-webhook.kubeconfig
chmod 644 /etc/kubernetes/keycloak-authz/authorization-config.yaml
chmod 644 /etc/kubernetes/keycloak-authz/webhook.crt
```

### authorization-config.yaml

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthorizationConfiguration
authorizers:
  - type: Node
    name: node
  - type: Webhook
    name: keycloak-user-status
    webhook:
      authorizedTTL: 0s
      unauthorizedTTL: 0s
      cacheAuthorizedRequests: false
      cacheUnauthorizedRequests: false
      timeout: 3s
      subjectAccessReviewVersion: v1
      matchConditionSubjectAccessReviewVersion: v1
      failurePolicy: Deny
      connectionInfo:
        type: KubeConfigFile
        kubeConfigFile: /etc/kubernetes/keycloak-authz/keycloak-webhook.kubeconfig
      matchConditions:
        - expression: 'has(request.user) && request.user.startsWith("keycloak:")'
  - type: RBAC
    name: rbac
```

### keycloak-webhook.kubeconfig

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: keycloak-webhook
    cluster:
      server: https://<CONTROL-PLANE-IP>:31443/authorize
      certificate-authority: /etc/kubernetes/keycloak-authz/webhook.crt
users:
  - name: kube-apiserver
    user:
      token: "<WEBHOOK-BEARER-TOKEN>"
contexts:
  - name: keycloak-webhook
    context:
      cluster: keycloak-webhook
      user: kube-apiserver
current-context: keycloak-webhook
```

- `CONTROL-PLANE-IP`: az adott control-plane node saját IP-címe.
- `WEBHOOK-BEARER-TOKEN`: a Passbolt `keycloak-authz-bearer-token` resource `password` mezője (UUID: `dcd16a9b-8399-4610-9053-6cd8dfdd46d8`).
- `webhook.crt`: a webhook publikus TLS tanúsítványa, amelynek SAN mezője tartalmazza a control-plane node-ok IP-címeit.

## 2. Webhook elérhetőségének ellenőrzése

```bash
kubectl -n kube-system get deploy,pod,svc \
  -l app.kubernetes.io/name=keycloak-authz-webhook
```

Minden control-plane node-on:

```bash
curl -fsS \
  --cacert /etc/kubernetes/keycloak-authz/webhook.crt \
  https://<CONTROL-PLANE-IP>:31443/healthz

curl -fsS \
  --cacert /etc/kubernetes/keycloak-authz/webhook.crt \
  https://<CONTROL-PLANE-IP>:31443/readyz
```

## 3. Kubeadm konfiguráció módosítása

Clusterenként egyszer:

```bash
kubectl -n kube-system edit cm kubeadm-config
```

A `data.ClusterConfiguration.apiServer.extraArgs` alól eltávolítandó:

```yaml
- name: authorization-mode
  value: Node,RBAC
```

Hozzáadandó:

```yaml
- name: authorization-config
  value: /etc/kubernetes/keycloak-authz/authorization-config.yaml
```

Az `apiServer.extraVolumes` szekcióhoz hozzáadandó:

```yaml
extraVolumes:
  - name: keycloak-authz
    hostPath: /etc/kubernetes/keycloak-authz
    mountPath: /etc/kubernetes/keycloak-authz
    readOnly: true
    pathType: Directory
```

**A meglévő OIDC paramétereket és egyéb konfigurációs elemeket meg kell tartani.**

```bash
kubectl -n kube-system get cm kubeadm-config \
  -o jsonpath='{.data.ClusterConfiguration}' \
  | yq '.apiServer'
```

## 4. Kube-apiserver manifest módosítása

Minden control-plane node-on külön-külön, egymás után végrehajtandó.

### Backup

```bash
mkdir -p /root/keycloak-authz-backup
chmod 700 /root/keycloak-authz-backup

cp -a /etc/kubernetes/manifests/kube-apiserver.yaml \
  /root/keycloak-authz-backup/kube-apiserver.yaml
```

### Kubeadm konfiguráció exportálása

```bash
kubectl -n kube-system get cm kubeadm-config \
  -o jsonpath='{.data.ClusterConfiguration}' \
  > /root/keycloak-authz-backup/kubeadm-config.yaml
```

### Manifest generálása

```bash
export KUBEADM_INIT_DRYRUN_DIR=$(mktemp -d /etc/kubernetes/tmp/keycloak-authz.XXXXXX)

kubeadm init phase control-plane apiserver \
  --config /root/keycloak-authz-backup/kubeadm-config.yaml \
  --dry-run
```

### Ellenőrzés

```bash
diff -u \
  /etc/kubernetes/manifests/kube-apiserver.yaml \
  "${KUBEADM_INIT_DRYRUN_DIR}/kube-apiserver.yaml"

grep -nE 'authorization|oidc|keycloak-authz' \
  "${KUBEADM_INIT_DRYRUN_DIR}/kube-apiserver.yaml"
```

Ellenőrizendő:

- `--authorization-config` szerepel.
- `--authorization-mode` nem szerepel.
- Az OIDC paraméterek szerepelnek.
- A `keycloak-authz` volume és volumeMount szerepel.
- A node-specifikus, etcd és egyéb meglévő paraméterek nem változtak.

### Manifest aktiválása

Kizárólag megfelelő diff esetén:

```bash
cp "${KUBEADM_INIT_DRYRUN_DIR}/kube-apiserver.yaml" \
  /etc/kubernetes/kube-apiserver.yaml.new

mv /etc/kubernetes/kube-apiserver.yaml.new \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

### Kube-apiserver ellenőrzése

```bash
crictl ps --name kube-apiserver

kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  --server=https://<CONTROL-PLANE-IP>:6443 \
  get --raw='/readyz?verbose'
```

A következő control-plane node átállítása csak sikeres readiness ellenőrzés után kezdhető meg.

## 5. Funkcionális ellenőrzés

Meglévő OIDC kubeconfig használatával:

```bash
kubectl --kubeconfig=<OIDC-KUBECONFIG> get pods -n tools
```

| Keycloak felhasználó állapota | Elvárt eredmény |
|---|---|
| Enabled | Sikeres, RBAC szerint |
| Disabled | 403 Forbidden |
| Enabled | Ismét sikeres, RBAC szerint |

A teszt során ugyanazt az érvényes JWT tokent kell használni.

Webhook log:

```bash
kubectl -n kube-system logs \
  -l app.kubernetes.io/name=keycloak-authz-webhook \
  --prefix --since=5m
```

## 6. Rollback

Az érintett control-plane node-on:

```bash
cp /root/keycloak-authz-backup/kube-apiserver.yaml \
  /etc/kubernetes/kube-apiserver.yaml.rollback

mv /etc/kubernetes/kube-apiserver.yaml.rollback \
  /etc/kubernetes/manifests/kube-apiserver.yaml

kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  --server=https://<CONTROL-PLANE-IP>:6443 \
  get --raw='/readyz'
```

Végleges rollback esetén a `kubeadm-config` ConfigMap módosításait is vissza kell állítani.

## 7. Kubernetes upgrade előtti ellenőrzés

```bash
kubectl -n kube-system get cm kubeadm-config \
  -o jsonpath='{.data.ClusterConfiguration}' \
  | yq '.apiServer'
```

Minden control-plane node-on:

```bash
ls -l /etc/kubernetes/keycloak-authz/

grep -nE 'authorization|oidc|keycloak-authz' \
  /etc/kubernetes/manifests/kube-apiserver.yaml

curl -fsS \
  --cacert /etc/kubernetes/keycloak-authz/webhook.crt \
  https://<CONTROL-PLANE-IP>:31443/readyz
```

## 8. Kubernetes upgrade utáni ellenőrzés

Minden control-plane node-on:

```bash
grep -nE 'authorization|oidc|keycloak-authz' \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

Ellenőrzőlista:

- [ ] `--authorization-config` paraméter megmaradt.
- [ ] `--authorization-mode` paraméter nem került vissza.
- [ ] Valamennyi OIDC paraméter megmaradt.
- [ ] `keycloak-authz` volume és volumeMount megmaradt.
- [ ] Konfigurációs fájlok és tanúsítvány elérhetők.
- [ ] Kube-apiserver readiness sikeres.
- [ ] Webhook Deployment működik.
- [ ] OIDC felhasználó letiltási és visszaengedélyezési teszt sikeres.

Eltérés esetén a 3–4. pont végrehajtandó.

---

**Megjegyzés:** A jelenleg tesztelt Kubernetes/kubeadm v1.37.2 verziónál külön kubeadm patch nem szükséges. A későbbi verzióknál a manifest generálását és az authorization paramétereket ismét ellenőrizni kell. Az éles bevezetés előtt a Keycloak Admin API kiesése esetén történő fail-closed működést is tesztelni kell.
