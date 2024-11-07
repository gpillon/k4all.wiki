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