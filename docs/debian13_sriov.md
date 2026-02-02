# Debian 13 SR-IOV Enablement

This document provides comprehensive instructions for building and installing packages required for SR-IOV setup on Debian 13 host systems.

## Kernel Building

### Reference Documents

1. **788267_Meteor Lake-PS-GSG_MR4-Rev4.0**
   - Follow the steps mentioned in this document to enable Ubuntu host with SR-IOV

2. **780205-1.3 - Meteor Lake U/H/PS Multi-OS with Graphics SR-IOV Virtualization on Ubuntu**
   - Reference guide for Multi-OS Graphics SR-IOV virtualization

## Package Building

### Installation Script

Run the SR-IOV projects installation script:

```bash
bash scripts/setup_host/sriov_install_projects.sh
```

**Script Location:** [scripts/setup_host/sriov_install_projects.sh](../scripts/setup_host/sriov_install_projects.sh)

### Reference Implementation

For additional reference on package installation, see:
- [ThunderSoft SRIOV v1.0.1 Installation Script](https://github.com/ThunderSoft-SRIOV/sriov/blob/v1.0.1/scripts/setup_host/sriov_install_projects.sh)
- [Tiber Package Installation Script](https://github.com/basilchew/virtualization.multios.kvm.scripts/blob/tiber_mos_update/tiber_pkg_install.sh)

## QEMU 9.1.0 Build

For QEMU 9.1.0 build instructions, refer to:

**Repository:** [edge-desktop-virtualization](https://github.com/open-edge-platform/edge-desktop-virtualization/blob/main/kubevirt-patch/README.md)

Follow the kubevirt-patch README for detailed build steps.

## Additional DEB Packages

### Intel Compute Runtime Dependencies

Install the required compute runtime libraries to resolve version mismatches:

```bash
# Download libigdgmm12 version 22.8.2
wget https://github.com/intel/compute-runtime/releases/download/25.44.36015.8/libigdgmm12_22.8.2_amd64.deb

# Download libigdgmm12 version 22.7.2
wget https://github.com/intel/compute-runtime/releases/download/25.27.34303.5/libigdgmm12_22.7.2_amd64.deb
```

### System Dependencies

Install additional system libraries required for the build:

```bash
# Install USB development library
sudo apt install libusb-1.0-0-dev

# Install GBM (Graphics Buffer Manager) development library
sudo apt-get install -y libgbm-dev

# Install SDL2 development library
sudo apt-get install libsdl2-dev

# Install SLIRP development library
sudo apt-get install -y libslirp-dev
```

## Installation Order

1. **Prepare the host system**
   - Follow kernel building documentation
   - Ensure all prerequisites are met

2. **Install system dependencies**
   ```bash
   sudo apt install libusb-1.0-0-dev
   sudo apt-get install -y libgbm-dev
   sudo apt-get install libsdl2-dev
   sudo apt-get install -y libslirp-dev
   ```

3. **Install compute runtime libraries**
   - Download and install the appropriate libigdgmm12 version for your system

4. **Build and install SR-IOV projects**
   ```bash
   bash scripts/setup_host/sriov_install_projects.sh
   ```

5. **Build QEMU 9.1.0** (if required)
   - Follow the edge-desktop-virtualization repository instructions

## Troubleshooting

### Version Mismatch Issues

If you encounter version mismatch errors with Intel compute runtime:
- Install the appropriate libigdgmm12 version listed above
- Check compatibility with your kernel version
- Verify all dependencies are correctly installed

### Build Failures

If package builds fail:
1. Ensure all system dependencies are installed
2. Check kernel version compatibility
3. Review build logs for specific errors
4. Verify network connectivity for downloading source packages

## Additional Resources

- [Setup Host Documentation](setup_host.md)
- [Setup Host from PPA](setup_host_from_ppa.md)
- [Build Package Guide](build_package.md)
