Rancher has a Cluster Tool for Monitoring that uses Grafana and Prometheus. You can utilize this tool and integrate it with Kubewarden to view certain metrics pertaining to a given policy.

> _Note_: You will need a cluster with at least 4 cores to install the Monitoring tool.

## **Metrics Prerequisites**

The OpenTelemetry Operator is necessary to manage the automatic injection of the OpenTelemetry Collector sidecar inside of the PolicyServer pod. This requires [`cert-manager`](https://cert-manager.io/docs/installation/) to be installed inside of the cluster, follow the [documentation](https://docs.kubewarden.io/quick-start#installation) for installation steps.

## **Install Metrics**

### 1. From the cluster explorer click on `Cluster Tools` in the side navigation
  - `Install` the Monitoring tool
  - Edit the YAML to include a Service Monitor for Kubewarden
  - You need to specify the correct namespace where you installed Kubewarden

> Adapted from [here](https://docs.kubewarden.io/operator-manual/telemetry/metrics/01-quickstart.html#install-prometheus)

```yml
prometheus:
  additionalPodMonitors: []
  additionalRulesForClusterRole: []
  additionalServiceMonitors:
    - name: kubewarden
      selector:
        matchLabels:
          app: kubewarden-policy-server-default
      namespaceSelector:
        matchNames:
          - kubewarden
      endpoints:
        - port: metrics
          interval: 10s
  annotations: {}
```

### 2. Add the [ConfigMap](https://grafana.com/grafana/dashboards/15314)
  - Navigate to Storage -> ConfigMaps
  - Click `Create`
  - **Be sure to select the `cattle-dashboards` namespace**
  - Download the [JSON](https://grafana.com/api/dashboards/15314/revisions/1/download) for the Kubewarden Grafana dashboard
  - Choose `Read from File` and select the JSON file you downloaded
  - Add the necessary Annotations and Labels for Rancher monitoring, then `Create`

```yml
annotations:
  meta.helm.sh/release-name: rancher-monitoring
  meta.helm.sh/release-namespace: cattle-monitoring-system
labels:
  app: rancher-monitoring-grafana
  app.kubernetes.io/instance: rancher-monitoring
  app.kubernetes.io/managed-by: Helm
  app.kubernetes.io/part-of: rancher-monitoring
  app.kubernetes.io/version: 100.1.0_up19.0.3
  chart: rancher-monitoring-100.1.0_up19.0.3
  grafana_dashboard: "1"
  heritage: Helm
  release: rancher-monitoring
```

### 3. Enable telemetry for your `kubewarden-controller` resource
  - Navigate to Apps & Marketplace -> Installed Apps
  - Select the `Edit/Upgrade` action for your `kubewarden-controller` resource
  - Edit the YAML for `telemetry` to be `enabled: "true"` and ensure the metrics port is correct

```yml
telemetry:
  enabled: True
policyServer:
    metrics:
      port: 8080
```

> _Note_: You may need to redeploy your Monitoring resources for the new ConfigMap to be loaded. You can easily do this from Workloads -> Deployments. Select all the resources in the `cattle-monitoring-system` namespace and click on the `Redeploy` action.

You should be able to view the metrics for any given ClusterAdmissionPolicy on the detail page for a given policy. You can also view the Kubewarden dashboard itself in the Grafana UI or the events from the Prometheus UI.
