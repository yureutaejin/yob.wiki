# What is "Immutable OS"?

Immutable OS means that certain application or user cannot directly modify running system. It's representative features are as below.

1. Read only
   - Primary(not initial; several features can be modified by rollback/update) characteristics of currently running immutable OS cannot be directly modified by users or applications.
2. Atomic updates
   - Updates are applied atomically; they’re successfully applied all at once or not at all. Just as containerized applications do.
3. Predictable
   - Since immutable OS cannot be modified by certain users or applications, you can predict what will happen next with least concerns.

## Pros

1. Security:
   - Since OS cannot be modified by users or applications, there's less chance of OS getting ruined by malicious actions.
2. Stability
   - System files are not get updated or deleted by update and rollback process. This ensures necessary files to be preserved even after unconscious modification and make unstable system stable by using update or rollback.
3. Reproducibility
   - As OS is product itself, it is much easier to diagnose and troubleshoot issues. You can avoid problems occured by different systems after deployment.
4. Manageability
   - As OS cannot be modified by users or applications, there's less chance of problems happening after software update. Even if there's issue, all you need to tell your client is to either update or rollback.

## Cons

1. Reduced Flexibility
   - The phrase "OS cannot be modified by users or applications" means that user can't make changes in system as they always have done. Use cases must be considered before making your product as immutable OS.
2. Limited Compatibility
   - Not all applications and services are compatible with immutable OS. Every aspects must be considered.
3. Storage Requirements: To update or switch immutable OS, certain storage is necessary as containerized applications do.
   - To update or switch immutable OS, certain storage is necessary as containerized applications do.
4. Developer Experience
   - While containerised development environments provide benefits they may also introduce additional complexity and limit the use of familiar tools and workflows.

## Adopted Technologies

- [ostree(libostree)](https://ostreedev.github.io/ostree/)
  - [rpm-ostree](https://coreos.github.io/rpm-ostree/)
- [Nix](https://nixos.org/guides/how-nix-works/)
- [bootc](https://bootc-dev.github.io/bootc/)

...

## Adopted Distributions

### RHEL Family

- RHEL
  - [RHEL CoreOS](https://docs.redhat.com/en/documentation/openshift_container_platform/4.19/html/architecture/architecture-rhcos)
  - [RHEL image mode](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_image_mode_for_rhel_to_build_deploy_and_manage_operating_systems/index)
  - [RHEL for Edge](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/composing_installing_and_managing_rhel_for_edge_images/index)

- Fedora
  - [Fedora Atomic Desktops](https://docs.fedoraproject.org/en-US/emerging/)
  - [Fedora CoreOS](https://docs.fedoraproject.org/en-US/fedora-coreos/)
  - [Fedora IoT](https://docs.fedoraproject.org/en-US/iot/)
  - [Fedora bootc](https://docs.fedoraproject.org/en-US/bootc/)

- CentOS
  - [CentOS bootc](https://docs.fedoraproject.org/en-US/bootc/)

- AlmaLinux
  - [AlmaLinux Atomic Desktops](https://github.com/AlmaLinux/atomic-desktop)
  - [AlmaLinux bootc](https://github.com/AlmaLinux/bootc-images)

- [universal blue project](https://universal-blue.org/)
  - [Aurora](https://getaurora.dev/en)
  - [bazzite](https://bazzite.gg/)
  - [bluefin](https://projectbluefin.io/)
  - [uCore](https://github.com/ublue-os/ucore)

### Debian Family

- Ubuntu
  - [Ubuntu core](https://ubuntu.com/blog/ubuntu-core-an-immutable-linux-desktop)

### Non-Distro Specific

- [NixOS](https://nixos.org/)

...

## References

- [Immutable OS features](https://canonical.com/blog/ubuntu-core-an-immutable-linux-desktop)
- [Immutable Linux with Silverblue: My favorite superpower](https://www.redhat.com/en/blog/immutability-silverblue)
