# Detection / Defender View

Defenders monitoring for Kubernetes cluster attacks should watch for:

- **Audit logging**: Enable and monitor Kubernetes audit logs for unusual API calls. Watch for `create` or `patch` on `clusterrolebindings`, `roles`, `pods/exec`, and `secrets`. Track service account token usage outside normal application patterns.
- **RBAC alerts**: Alert on creation of ClusterRoleBindings to `cluster-admin`. Monitor for wildcard permissions in new roles. Track `escalate`, `bind`, and `impersonate` verb usage.
- **Kubelet access**: Monitor for direct kubelet API connections (10250) that do not originate from the API server. Disable the read-only port (10255) entirely.
- **Pod security**: Enforce Pod Security Standards (restricted profile). Alert on pod creation with `hostPID`, `hostNetwork`, `hostPath`, or `privileged: true`. Watch for pods running in `kube-system` that are not part of the standard control plane.
- **Secrets access patterns**: Monitor for bulk secret reads across namespaces. Alert on service accounts accessing secrets they do not normally access. Enable encryption at rest for etcd.
- **Network monitoring**: Watch for pod-to-metadata-service traffic (169.254.169.254). Monitor DNS query patterns for tunneling indicators. Alert on pod-to-pod traffic that bypasses service abstractions.
- **Cloud IAM**: Restrict IMDS access to pods that need it (use network policies or cloud-native controls). Use workload identity instead of node-level IAM roles. Audit cloud API calls originating from Kubernetes nodes.
- **Falco and runtime**: Deploy runtime security monitoring. Detect unexpected process execution, network connections, and file access in containers. Watch for `nsenter`, `kubectl`, and `curl` to API endpoints from application pods.

---
