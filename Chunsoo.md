# What is Immutable OS?

## Features

- Immutable OS means that certain application or user cannot directly modify running system. It's representative features are as below.
1. **Read only**: Primary(not initial; several features can be modified by rollback/update) characteristics of currently running immutable OS cannot be directly modified by users or applications.
2. **Atomic updates**: Updates are applied atomically; they’re successfully applied all at once or not at all. Just as containerized applications do.
3. **Predictable**: Since immutable OS cannot be modified by certain users or applications, you can predict what will happen next with least concerns.

## Pros 

1. **Security**: Because OS cannot be modified by users or applications, there's less chance of OS getting ruined by malicious actions.
2. **Stability**: System files are nor get updated or deleted by update and rollback process. This ensures necessary files to be preserved even after uncaucious modification and make unstable system stable by using update or rollback.
3. **Reproducibility**: As OS is product itself, it is much easier to diagnose and troubleshoot issues. You can avoid problems occured by different systems after deployment.
4. **Manageablity**: As OS cannot be modified by users or applications, there's less chance of problems happening after software update. Even if there's issue, all you need to tell your client is to either update or rollback. 

## Cons

1. **Reduced Flexibility**: The phrase "OS cannot be modified by users or applications" means that user can't make changes in system as they always have done. Use cases must be considered before making your product as immutable OS.
2. **Limited Compatibility**: Not all applications and services are compatible with immutable OS. Every aspects must be considered.
3. **Storage Requirements**: To update or switch immutable OS, certain storage is necessary as containerized applications do.
4. **Developeer Experience**: While containerised development environments provide benefits they may also introduce additional complexity and limit the use of familiar tools and workflows.

## Noticeable Examples

- [Fedora Atomic](https://docs.fedoraproject.org/en-US/emerging/)

- [Ubuntu core](https://ubuntu.com/blog/ubuntu-core-an-immutable-linux-desktop)

- [universal blue project](https://universal-blue.org/)
    - [Aurora](https://getaurora.dev/en)
    - [bazzite](https://bazzite.gg/): Immutable OS for gaming environment,
    - [bluefin](https://projectbluefin.io/)
    - [uCore](https://github.com/ublue-os/ucore)

## References

- [Immutable OS features](https://canonical.com/blog/ubuntu-core-an-immutable-linux-desktop)
- [Immutable Linux Distros](https://linuxbsdos.com/2025/05/04/9-atomic-or-immutable-linux-distributions/#)

---
</br></br>

# What is [bootc](https://bootc-dev.github.io/)?

>The bootc provides transactional, in-place operating system images and updates using OCI/Docker container images. This project applies the Docker container layering model to bootable host systems, using standard OCI/Docker containers as a transport and delivery format for base operating system updates.

## Main Features

- **Transactional, in-place OS updates using <u>OCI/Docker container images</u>**: bootc allows the entire operating system—including the Linux kernel, bootloader, and user space—to be delivered and updated as standard OCI container images, enabling seamless, reliable upgrades.
    - However, some of OCI configurations will be **ignored** during runtime. [check here](https://bootc-dev.github.io/bootc/building/bootc-runtime.html#example-ignored-runtime-metadata-and-recommendations)
- **Immutable system design**: Once deployed, most (except `/var`) of the filesystem is mounted read-only, enhancing stability and security. This immutability supports predictable infrastructure and straightforward system rollbacks.
- **Security and compliance**: Since the OS is represented as a container image, advanced container security, validation, and signing tools can be used to scan and protect the complete system stack, including the kernel and bootloader.
- **Flexible installation and deployment**: bootc can install systems by converting bootable container images into disk images or onto existing infrastructure, making provisioning and customization fast and reproducible. 

## How does it works?

### Container runtime step


### OS boot step
Notice that bootc system should be booted independent from container runtime step. It is different by bootc image builder's options, but running bootc container doesn't always install OS you have built right away into your host system.

## References
- [bootc project-CNCF](https://www.cncf.io/projects/bootc/)
- [bootc docs](https://bootc-dev.github.io/bootc/intro.html)
- [fedora's bootc docs](https://docs.fedoraproject.org/en-US/bootc/getting-started/)

---
</br></br>

# How can I build and use my own bootc image?

## How to build image

## How to deploy os

---
</br></br>

# What should I consider while using bootc?

## Necessary initial setting

## Immutable(Read-only) Features