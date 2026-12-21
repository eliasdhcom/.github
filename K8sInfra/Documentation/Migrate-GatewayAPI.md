![logo](https://eliasdh.com/assets/media/images/logo-github.png)
# 💙🤍Migrate To Gateway API🤍💙

## 📘Table of Contents

1. [📘Table of Contents](#📘table-of-contents)
2. [🖖Introduction](#🖖introduction)
3. [✨Phase 1: Replace the controller, keep the Ingresses](#✨phase-1-replace-the-controller-keep-the-ingresses)
4. [✨Phase 2: Move the sites to Gateway API](#✨phase-2-move-the-sites-to-gateway-api)
5. [✨Phase 3: Clean up](#✨phase-3-clean-up)
6. [🔗Links](#🔗links)

---

## 🖖Introduction

The `kubernetes/ingress-nginx` repository is archived: it gets no releases and no security fixes anymore. The clusters still run it, installed from the `main` branch without a pinned version. This document moves the clusters to Traefik and the Gateway API in three phases, so that no site goes down and no repository has to change before the new controller is proven.

Versions at the time of writing: Traefik `v3.8.3`, Gateway API `v1.7.1`, cert-manager `v1.22.0`.

What the Ingresses use today, and what has to keep working:

| Annotation | Used by |
| --- | --- |
| `cert-manager.io/cluster-issuer` | every site |
| `nginx.ingress.kubernetes.io/ssl-redirect` | every site |
| `nginx.ingress.kubernetes.io/proxy-body-size` (1m to 50m) | sites with upload forms, app.eliasdh.com |
| `nginx.ingress.kubernetes.io/proxy-read-timeout`, `proxy-send-timeout` | app.levelup.be (camera streams), app.eliasdh.com |
| `nginx.ingress.kubernetes.io/permanent-redirect` | bar-bos.be (redirect host) |

## ✨Phase 1: Replace the controller, keep the Ingresses

Traefik has a provider that reads Ingresses of class `nginx` with their `nginx.ingress.kubernetes.io/*` annotations. Traefik can therefore take over the traffic while every repository stays as it is.

1. Install the Gateway API CRDs (standard channel):
    ```bash
    kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.1/standard-install.yaml
    ```
2. Install Traefik with Helm, with the Ingress NGINX provider and the Gateway API provider on, and a `LoadBalancer` service on a free MetalLB address (not the address of ingress-nginx yet):
    ```bash
    helm repo add traefik https://traefik.github.io/charts
    helm upgrade --install traefik traefik/traefik --version <chart for v3.8.3> -n traefik --create-namespace \
      --set providers.kubernetesIngressNginx.enabled=true \
      --set providers.kubernetesGateway.enabled=true \
      --set service.type=LoadBalancer
    ```
3. Test every host against the new address before DNS or MetalLB moves, for each host from the table above:
    ```bash
    curl -sI --resolve bosraket.be:443:<traefik-ip> https://bosraket.be
    ```
    Check the redirect of bar-bos.be, a large upload on a form with `proxy-body-size`, and a camera stream of app.levelup.be that stays open longer than a minute. Annotations that the provider does not support show up as warnings in the Traefik log.
4. Move the traffic: give the Traefik service the MetalLB address of ingress-nginx (or point the proxy nodes at Traefik), then watch the error rate in the EliasDH App and on status.eliasdh.com.
5. Remove ingress-nginx once a week has passed without problems:
    ```bash
    kubectl delete namespace ingress-nginx
    ```

## ✨Phase 2: Move the sites to Gateway API

1. One shared `Gateway` in the `traefik` namespace with an HTTP listener (port 80, only redirects and ACME) and HTTPS listeners. A Gateway holds at most 64 listeners, so group the hosts per cluster or use one Gateway per group of sites.
2. Turn on the Gateway API support of cert-manager (`config.enableGatewayAPI: true`) and add an `http01.gatewayHTTPRoute` solver to `K8sInfra/CertManager/ClusterIssuer.yaml`.
3. Teach the EliasDH App the new kinds before a single site moves: add `HTTPRoute` (and `ReferenceGrant` if needed) to `APPLY_KIND_PRIORITY` and `KIND_API_VERSION` in `App/Backend/src/api/services/cluster/clusterService.js`, and `gateway.networking.k8s.io` to `Kubernetes/ClusterRole.yaml`. The demo flow rewrites the hosts of an `Ingress`; it has to do the same for the `hostnames` of an `HTTPRoute`.
4. Per site: replace `Kubernetes/Ingress.yaml` with `Kubernetes/HTTPRoute.yaml` (hostnames, a `parentRef` to the shared Gateway, the backend service). The body size and timeouts become Traefik middlewares or `HTTPRoute` timeouts. Start with one small static site, then the sites with a backend, then app.levelup.be and app.eliasdh.com last.

## ✨Phase 3: Clean up

- Remove `Ingress` from `APPLY_KIND_PRIORITY` once no repository has an `Ingress.yaml` anymore; the prune of the EliasDH App then removes the old objects.
- Turn the Ingress NGINX provider of Traefik off.
- Replace `K8sInfra/Documentation/Setup-NginxIngress.md` by a Traefik setup document.

## 🔗Links
- 👯 Web hosting company [EliasDH.com](https://eliasdh.com).
- 📫 How to reach us info@eliasdh.com