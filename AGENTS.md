# Working on Xinyi

Read [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md) before changing the new system. The top-level project is the new Xinyi. The [legacy/](legacy/) tree is a reference snapshot of the original OS. Use it to study working code and tests, and keep new development outside that tree.

- Build a custom x86-64 kernel. Start with one UEFI QEMU configuration.
- Use familiar file, process, pipe, and C interfaces where they make existing programs easier to port. Design the native syscall ABI, shell, and desktop for Xinyi.
- Add platform support, compatibility calls, and dependencies when they serve a concrete feature or port. Keep the first image focused on a complete workflow.
- Verify boot and observable behavior in QEMU. Record the exact command used to reproduce each milestone.

The first task is to build a minimal UEFI boot image that hands off to a separate x86-64 kernel. Have the kernel print a startup marker to serial and add a repeatable QEMU smoke test for it.
