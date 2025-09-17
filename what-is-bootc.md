# What is [bootc](https://bootc-dev.github.io/)?

>The bootc provides transactional, in-place operating system images and updates using OCI/Docker container images. This project applies the Docker container layering model to bootable host systems, using standard OCI/Docker containers as a transport and delivery format for base operating system updates.

## Main Features

- Transactional, in-place OS updates using OCI/Docker container images
  - bootc allows the entire operating system—including the Linux kernel, bootloader, and user space—to be delivered and updated as standard OCI container images, enabling seamless, reliable upgrades.
  - However, some of OCI configurations will be ignored during runtime. [check here](https://bootc-dev.github.io/bootc/building/bootc-runtime.html#example-ignored-runtime-metadata-and-recommendations)
- Immutable system design: Once deployed, most (except `/var`) of the filesystem is mounted read-only, enhancing stability and security. This immutability supports predictable infrastructure and straightforward system rollbacks.
- Security and compliance: Since the OS is represented as a container image, advanced container security, validation, and signing tools can be used to scan and protect the complete system stack, including the kernel and bootloader.
- Flexible installation and deployment: bootc can install systems by converting bootable container images into disk images or onto existing infrastructure, making provisioning and customization fast and reproducible. 

## How to use?

![rhel-bootc-pipeline](https://developers.redhat.com/sites/default/files/styles/keep_original/public/image-mode-rhel.png.webp?itok=5rt7duz8)

### 1. Build Container image

### 2. Push Container image to Container Registry (OCI compliant)

### 3. Convert Container to bootable OS image

Notice that bootc system should be booted independent from container runtime step. It is different by bootc image builder's options, but running bootc container doesn't always install OS you have built right away into your host system.

### 4. Deploy bootc OS image to host system

### 5. Update/Switch OS by pulling new Container image in the host system

### 6. Rollback OS in the host system

## References

- [bootc project-CNCF](https://www.cncf.io/projects/bootc/)
- [bootc docs](https://bootc-dev.github.io/bootc/intro.html)
- [fedora's bootc docs](https://docs.fedoraproject.org/en-US/bootc/getting-started/)
