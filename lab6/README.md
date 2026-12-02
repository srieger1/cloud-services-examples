# Lab 6 - Monitoring & Observability

In this lab you deploy a monitoring and logging stack to your RKE2 cluster using the automatic Helm chart installation of RKE2 (see https://docs.k3s.io/add-ons/helm): `HelmChart` resources in `kube-system` are picked up by the built-in helm-controller and installed into the target namespace.

> [!WARNING]
> A single worker with the minimalistic disk size of 8GB for the pods is not enough to hold argocd/fluxcd, the calendar app and also monitoring and logging! Disk Pressure is leading pods to be evicted (killed).
> Easiest fix is to increase `nodes_count` for the workers in terraform and/or the size of the RKE2 data volume (`rke2_volume_size`, 8 GB by default). A short demo with three workers and killing one of them is shown in the lab session.
>
> We also speed up the installation of new workers: some of the global Ubuntu mirrors are overloaded (HTTP 503) or stall.
> New nodes now use the German Ubuntu mirror (`apt_mirror` in terraform, injected via cloud-init). This only applies to newly created nodes and requires the current version of the terraform module.

| Part | Chart | Namespace | Purpose |
|---|---|---|---|
| `monitoring.yaml` | `kube-prometheus-stack` | `monitoring` | Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics |
| `logging.yaml` | `loki` + `alloy` | `logging` | Loki stores logs, Grafana Alloy collects them from all pods (Alloy replaces the deprecated Promtail) |

There is only **one Grafana** (in `monitoring`). Loki is already configured there as a second data source, next to Prometheus.

> [!NOTE]
> `kube-prometheus-stack` is a large chart (thousands of lines of default values). The manifests in this lab only override what is needed for a small cluster. Take a look at what is deployed (`kubectl get all,prometheusrules,servicemonitors -A`) to get an impression of how complex monitoring a Kubernetes cluster can get.

## Task 1: Deploy the stack

* take a look at the manifests in [hsfulda-example-monitoring/manifests](hsfulda-example-monitoring/manifests), especially `monitoring.yaml` and `logging.yaml`. What was changed compared to the chart defaults, and why?
* deploy them:
  ```
  kubectl apply -f monitoring.yaml -f logging.yaml
  kubectl get pods -n monitoring -n logging -w
  ```
  The first start takes a few minutes (image pulls). Grafana gets a `LoadBalancer` service, so OpenStack creates a load balancer and a floating IP for it: `kubectl get svc -n monitoring kube-prometheus-stack-grafana`.

> [!TIP]
> How can the automatic helm chart installation in rke2 be used to deploy also the CI/CD part or other applications?

## Task 2: Log in to Grafana and explore the metrics

* get the admin password:
  ```
  kubectl get secret -n monitoring kube-prometheus-stack-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
  ```
  user: `admin`, URL: `http://<EXTERNAL-IP of the grafana service>`
* open one of the provided dashboards (e.g. *Kubernetes / Compute Resources / Namespace (Pods)*) and take a look at the CPU and memory footprint of your workloads
* in *Explore* with the data source *Prometheus* try some PromQL, e.g.
  ```
  sum(rate(container_cpu_usage_seconds_total{namespace="default"}[2m])) by (pod)
  ```

## Task 3: Explore the logs

* in *Explore* choose the data source *Loki* and query the logs of a namespace, e.g. `{namespace="kube-system"}`. Labels available: `namespace`, `pod`, `container`.
* start a small log producer and find its output in Loki:
  ```
  kubectl create deployment logger --image=busybox -- sh -c 'while true; do echo "hello from logger $(date)"; sleep 2; done'
  ```
  Query: `{namespace="default", container="busybox"} |= "hello"`
* build a dashboard with at least one metrics panel (Prometheus) and one logs panel (Loki).

> [!NOTE]
> To keep the lab cluster small, neither Prometheus nor Loki use persistent volumes. Metrics (2 days) and logs are lost when the pods are restarted. For real setups, you would add persistent storage, e.g., `prometheus.prometheusSpec.storageSpec` (volumeClaimTemplate) in `monitoring.yaml` and `singleBinary.persistence` in `logging.yaml`.

## Task 4: Alerting

* take a look at [example-alert.yaml](hsfulda-example-monitoring/manifests/example-alert.yaml). It defines a `PrometheusRule` that fires if the deployment `web` has no available pod.
* test it:
  ```
  kubectl create deployment web --image=nginx
  kubectl apply -f example-alert.yaml
  kubectl scale deployment web --replicas=0
  ```
  After roughly two minutes the alert `WebDown` goes from *pending* to *firing*. You can see it in Grafana under *Alerting* (data source *Alertmanager*) or in Prometheus.
* write an own alert rule for one of your workloads and name the action that should follow when it fires.

## Cleanup

```
kubectl delete -f monitoring.yaml -f logging.yaml
kubectl delete deployment web logger ; kubectl delete -f example-alert.yaml
```
The Helm charts do not remove CRDs. If you want to remove them completely: `kubectl get crd -o name | grep monitoring.coreos.com | xargs kubectl delete`.

> [!TIP]
> Deleting the Helm charts also removes the load balancer and floating IP in OpenStack. Check with `kubectl get svc -A` that no `LoadBalancer` service is left.

## Troubleshooting

* **Pods stay `Pending` or get `Evicted`**: check `kubectl describe node` for `DiskPressure`. The node root disks are small, the images of the stack need roughly 1 GB per node.
* **Grafana takes very long to start**: Grafana 12 installs plugins from the internet on startup; this is disabled in `monitoring.yaml` (`GF_PLUGINS_PREINSTALL_DISABLED`).
* **Targets `down` in Prometheus** (*Status → Targets*): control plane components of RKE2 (etcd, scheduler, controller-manager, kube-proxy) are disabled in the manifest, as they are not reachable for scraping in this setup.
