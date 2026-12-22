# systemctl status

```
%> systemctl status k3s.service --no-pager
● k3s.service - Lightweight Kubernetes
     Loaded: loaded (/etc/systemd/system/k3s.service; enabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/service.d
             └─10-timeout-abort.conf, 50-keep-warm.conf
     Active: active (running) since Wed 2025-05-14 20:15:07 CEST; 3 weeks 5 days ago
 Invocation: b4659edb17f64c84b8393188141fba39
       Docs: https://k3s.io
   Main PID: 2765 (k3s-server)
      Tasks: 163
     Memory: 935.1M (peak: 965.2M)
        CPU: 9h 18min 22.757s
     CGroup: /system.slice/k3s.service
             ├─2765 "/usr/local/bin/k3s server"
             ├─4140 "containerd "
             ├─4805 /var/lib/rancher/k3s/data/e50868881d9744d0d0027dda983507e867b3787482eb00005d97239d9aa501a5/bin/containerd-shim-runc-v2 -namespace k8s.io -id d8fb64434efd7eeabfb1bd2e6bce2f3d37401bdab4fd15809820f182b26f22d4 -address /run/k3s/containerd/containerd.sock
             ├─5104 /var/lib/rancher/k3s/data/e50868881d9744d0d0027dda983507e867b3787482eb00005d97239d9aa501a5/bin/containerd-shim-runc-v2 -namespace k8s.io -id 22b7b9a280334c3e79da4c77695bc4a28608ca37d0365a1d9ffb21295dfce234 -address /run/k3s/containerd/containerd.sock
             ├─5162 /var/lib/rancher/k3s/data/e50868881d9744d0d0027dda983507e867b3787482eb00005d97239d9aa501a5/bin/containerd-shim-runc-v2 -namespace k8s.io -id af92831c9d35c9a2ff3028213351d979a8ec1b7564267b8548a65a37bb3a0cea -address /run/k3s/containerd/containerd.sock
             ├─5319 /var/lib/rancher/k3s/data/e50868881d9744d0d0027dda983507e867b3787482eb00005d97239d9aa501a5/bin/containerd-shim-runc-v2 -namespace k8s.io -id ab7cb5af5a6b33f12cf691df4b3aa369eae4643adf6d5baeb202b07431128066 -address /run/k3s/containerd/containerd.sock
             └─5381 /var/lib/rancher/k3s/data/e50868881d9744d0d0027dda983507e867b3787482eb00005d97239d9aa501a5/bin/containerd-shim-runc-v2 -namespace k8s.io -id 27b66cc46f07cd667228db8461c25a993270fe96e19d93ee6a94b371e86e15df -address /run/k3s/containerd/containerd.sock

Jun 10 13:17:04 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: I0610 11:17:04.623123    2765 garbagecollector.go:826] "failed to discover some groups" groups="<internal error: json: unsupported type: map[schema.GroupVersion]error>"
Jun 10 13:17:05 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: E0610 11:17:05.987565    2765 kubelet_node_status.go:711] "Failed to set some node status fields" err="failed to validate nodeIP: node IP: \"192.168.88.55\" not found in the host's network interfac…x1nanogen2.remote.csb"
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: W0610 11:17:14.511559    2765 handler_proxy.go:93] no RequestInfo found in the context
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: E0610 11:17:14.511592    2765 controller.go:113] loading OpenAPI spec for "v1beta1.metrics.k8s.io" failed with: Error, could not get list of group versions for APIService
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: I0610 11:17:14.511599    2765 controller.go:126] OpenAPI AggregationController: action for item v1beta1.metrics.k8s.io: Rate Limited Requeue.
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: W0610 11:17:14.512820    2765 handler_proxy.go:93] no RequestInfo found in the context
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: E0610 11:17:14.512865    2765 controller.go:102] loading OpenAPI spec for "v1beta1.metrics.k8s.io" failed with: failed to download v1beta1.metrics.k8s.io: failed to retrieve openAPI spec, http erro…y: service unavailable
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: , Header: map[Content-Type:[text/plain; charset=utf-8] X-Content-Type-Options:[nosniff]]
Jun 10 13:17:14 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: I0610 11:17:14.512874    2765 controller.go:109] OpenAPI AggregationController: action for item v1beta1.metrics.k8s.io: Rate Limited Requeue.
Jun 10 13:17:16 ggomezsa-thinkpadx1nanogen2.remote.csb k3s[2765]: E0610 11:17:16.086188    2765 kubelet_node_status.go:711] "Failed to set some node status fields" err="failed to validate nodeIP: node IP: \"192.168.88.55\" not found in the host's network interfac…x1nanogen2.remote.csb"
Hint: Some lines were ellipsized, use -l to show in full.
```