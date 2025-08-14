# Alpine Linux Support for Hyper-V Cloud Image VM

This script now supports Alpine Linux cloud images for Hyper-V virtual machines.

## Supported Alpine Versions

- **3.22** (Latest stable) - Full cloud-init support
- **3.22-tiny** - Minimal Alpine with tiny cloud bootstrap
- **3.21** - Previous stable version
- **3.20** - LTS version

## Usage Examples

### Create a standard Alpine VM
```powershell
.\New-HyperVCloudImageVM.ps1 -VMProcessorCount 2 -VMMemoryStartupBytes 1GB -VHDSizeBytes 20GB -VMName "alpine-vm" -ImageVersion "3.22" -VMGeneration 2
```

### Create a minimal Alpine VM (tiny version)
```powershell
.\New-HyperVCloudImageVM.ps1 -VMProcessorCount 1 -VMMemoryStartupBytes 512MB -VHDSizeBytes 10GB -VMName "alpine-tiny" -ImageVersion "3.22-tiny" -VMGeneration 2
```

### Create Alpine VM with static network configuration
```powershell
.\New-HyperVCloudImageVM.ps1 -VMProcessorCount 2 -VMMemoryStartupBytes 1GB -VHDSizeBytes 20GB -VMName "alpine-static" -ImageVersion "3.22" -VMGeneration 2 -VirtualSwitchName "Default Switch" -NetAddress 192.168.1.100/24 -NetGateway 192.168.1.1 -NameServers "8.8.8.8,8.8.4.4"
```

## Alpine Linux Specific Features

### Default User
- **Username**: `alpine` (Alpine's default cloud user)
- **Password**: `Passw0rd` (configurable with `-GuestAdminPassword`)
- **Shell**: `/bin/bash` (bash is installed by default)

### Package Manager
Alpine uses `apk` package manager. The script automatically installs common packages:
- bash, sudo, openssh
- Development tools: git, curl, wget
- System utilities: tmux, htop, screen, zsh
- Text editor: vim

### Image Format
- Uses **NoCloud** format optimized for Hyper-V
- **UEFI** firmware support for Generation 2 VMs
- **qcow2** format automatically converted to VHD

### Network Configuration
Alpine supports both DHCP and static network configuration through cloud-init.

## Technical Details

### Image Sources
- **Latest stable**: `https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/cloud/`
- **Versioned releases**: `https://dl-cdn.alpinelinux.org/alpine/v{version}/releases/cloud/`

### Image Naming Convention
- Standard: `nocloud_alpine-{version}-x86_64-uefi-cloudinit-r0.qcow2`
- Tiny: `nocloud_alpine-{version}-x86_64-uefi-tiny-r0.qcow2`

### Hash Verification
Alpine images use SHA512 checksums for integrity verification.

## Benefits of Alpine Linux

1. **Small footprint** - Minimal base system (< 130MB)
2. **Security** - musl libc and security-focused design
3. **Fast boot** - Quick startup times
4. **Package management** - Simple and efficient apk package manager
5. **Container-ready** - Excellent for containerized workloads

## Troubleshooting

### First Boot
- Alpine may take 5-10 minutes for first boot to complete cloud-init configuration
- SSH access will be available once cloud-init finishes

### Package Installation
- Use `apk add <package>` to install additional packages
- Update package index: `apk update`
- Upgrade system: `apk upgrade`

### Network Configuration
If using static network configuration, ensure the network settings are correct for your Hyper-V virtual switch configuration.
