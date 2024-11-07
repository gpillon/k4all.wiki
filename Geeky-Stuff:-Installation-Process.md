# K4all Installation Phases

The installation process is divided into phases and varies by node type (bootstrap, control, worker). Each phase is managed by systemd services.

## Common Installation Phases (All Node Types)

### Phase 1: Base Setup
Handled by `fck8s-k8s-setup-ph1.service`:
Key operations:
- Installs required packages (kubeadm, kubectl, kubelet, crio, etc.)
- Configures system for Kubernetes
- Triggers reboot after completion

### Phase 2: Network Configuration
Handled by `fck8s-k8s-setup-ph2.service`:
Key operations:
- Configures OpenvSwitch networking
- Sets up static/dynamic IP based on configuration
- Configures firewall rules for chosen CNI
- Enables required services

### Phase 3: Pre-Kubernetes Setup
Varies by node type, base script in `setup-k8s-ph3.sh`:
## Node-Specific Installation Flow

### Bootstrap Node
```mermaid
flowchart TD
A[fck8s-k8s-setup-ph1] --> B[fck8s-k8s-setup-ph2]
B --> C[fck8s-k8s-setup-ph3]
C --> D[fck8s-k8s-setup-init]
D --> E[fck8s-node-ready-and-schedulable]
E --> F[fck8s-helm-setup]
E --> G[fck8s-taint-master-schedulable]
F --> H[fck8s-dashboard-setup]
F --> I[fck8s-certmanager-setup]
I --> J[fck8s-topolvm-setup]
E --> K[fck8s-cni-setup]
E --> L[fck8s-metric-server-setup]
H --> M[fck8s-ingress-setup]
M --> N[fck8s-update-routes]
E --> O[fck8s-setup-features]
```

### Control Plane Node
```mermaid
flowchart TD
A[fck8s-k8s-setup-ph1] --> B[fck8s-k8s-setup-ph2]
B --> C[fck8s-k8s-setup-ph3]
C --> D[fck8s-k8s-setup-init]
D --> E["join_cluster.sh (Must be runt manually, after getting the join command from a control node with command `generate_join.sh`)"]
