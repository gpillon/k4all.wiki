# K4all Build Process

The k4all ISO can be built in two ways: locally using the build script or through GitHub workflows. Both methods produce the same result - a customized Fedora CoreOS ISO with pre-configured Kubernetes components.

## Build Methods

### 1. Local Build
The local build process uses the `build.sh`:
```mermaid
sequenceDiagram
participant User
participant BuildScript
participant Docker/Podman
participant Butane
participant CoreOSInstaller
User->>BuildScript: Execute build.sh
BuildScript->>BuildScript: Check for Docker/Podman
BuildScript->>BuildScript: Fetch latest Fedora CoreOS ISO
BuildScript->>Docker/Podman: Run Butane container
Docker/Podman->>Butane: Generate base ignition config
BuildScript->>Docker/Podman: Generate role-specific configs
Docker/Podman->>CoreOSInstaller: Embed ignition into ISO
CoreOSInstaller->>BuildScript: Return customized ISO
BuildScript->>User: Final ISO files
```

### 2. GitHub Workflows
The GitHub workflow build process is triggered by:
- Pushes to the release branch
- Version tags (v*)
- Manual workflow dispatch
```mermaid
sequenceDiagram
participant GitHub
participant Runner
participant Container
participant Release
GitHub->>Runner: Trigger workflow
Runner->>Runner: Setup environment
Runner->>Runner: Download Fedora CoreOS
Runner->>Container: Generate configs
Container->>Container: Build ISOs for roles
Container->>Container: Create QCOW2/VDI images
Runner->>Release: Create GitHub release
Release->>Release: Upload artifacts
```

## Build Outputs

Both build methods produce:
1. Bootstrap node ISO/image (single-node cluster)
2. Control plane node ISO/image (for HA clusters)
3. Worker node ISO/image (for adding worker nodes)

Each role gets three formats:
- ISO file (for bare metal installation)
- QCOW2 image (for KVM/QEMU)
- VDI image (for VirtualBox)

## Key Components

The build process includes several key components:
- Base configuration (k8s-base.bu)
- Role-specific configurations (k8s-bootstrap.bu, k8s-control.bu, k8s-worker.bu)
- Installation scripts and utilities
- Custom manifests and configurations

## Version Handling

The build process includes version management:
- Release tags (v*) trigger production builds
- Alpha/Beta releases are marked as pre-releases
- The 'latest' tag is used for development builds

## Post-Build Verification

Both build methods include verification steps:
- File integrity checks
- Image format conversions
- Proper tagging and labeling
- Release artifact organization

The resulting images are (should be 😀 ) ready for deployment in various environments, from single-node development clusters to multi-node production setups.