# Xinyi

Xinyi is a new operating system with its own x86-64 kernel. The first target is UEFI in QEMU.

The system will have its own shell, application model, and desktop. A C compatibility layer will expose familiar file, process, and pipe interfaces so existing tools can be ported with minimal changes.

The first milestone is a bootable image that can run separate user programs in a pipeline, redirect their output to persistent storage, and read the result after reboot.

The original 32-bit operating system continues as [Xinyi Legacy](https://github.com/jajaengland/xinyi), with its existing releases and hardware support.
