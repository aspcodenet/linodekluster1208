# Deploy to Linode Kubernetes (LKE)

This is plain Kubernetes. It is not K3s. So use the Traefik Helm chart, not `HelmChartConfig`.

## 1. Install the Gateway API CRDs

Traefik v3.8 needs Gateway API CRDs v1.7.0 or later. Older CRDs (for example v1.2.1) make the Traefik Gateway provider fail, and then the Gateway and routes stay `Unknown` / `404`.

```bash
kubectl --kubeconfig ./kubeconfig.yaml apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
```

Check that the CRDs exist:

```bash
kubectl --kubeconfig ./kubeconfig.yaml get crd | grep gateway.networking.k8s.io
```

You must see `tcproutes`, `tlsroutes`, `referencegrants`, `backendtlspolicies` and `listenersets` in the list.

## 2. Install Traefik with the Gateway API enabled

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik -n kube-system -f traefik-values.yaml --kubeconfig ./kubeconfig.yaml
```

On Windows, use `./helm.exe` instead of `helm`.

Check the Gateway and the external IP:

```bash
kubectl --kubeconfig ./kubeconfig.yaml get gateway -n kube-system
kubectl --kubeconfig ./kubeconfig.yaml get svc traefik -n kube-system
```

On LKE, the service is type `LoadBalancer` and gets an external IP from a Linode NodeBalancer.




## 3. Apply the app files

```bash
kubectl --kubeconfig ./kubeconfig.yaml apply -f 01-namespace.yaml \
  -f 10-pvc.yaml \
  -f 20-mysql.yaml \
  -f 50-site.yaml \
  -f 60-site2.yaml \
  -f 70-routes.yaml
```

Do not apply `kubeconfig.yaml`. It is a client config, not a Kubernetes object.
Use it with `--kubeconfig ./kubeconfig.yaml` on every `helm` and `kubectl` command.

## 4. Point DNS to the external IP

- `its2.systementor.se` and `bla.todo.se` must point to the external IP of the Traefik service.
- Open ports 80 and 443 in the Linode firewall (Cloud Firewall), if you use one.

## 5. Check the routes

```bash
kubectl --kubeconfig ./kubeconfig.yaml get httproute -n yatest
kubectl --kubeconfig ./kubeconfig.yaml describe httproute sites -n yatest
```

The route status must show `Accepted: True`.

## HTTPS (optional)

The Gateway only has an HTTP listener on port 80. For HTTPS, add a `websecure` listener on port 443 with a TLS certificate (for example with cert-manager), and add a `tls` block to the Gateway.
