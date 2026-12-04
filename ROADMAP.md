# Roadmap

## First bootable milestone

In QEMU, boot an x86-64 UEFI image, run separate user programs in a pipeline, redirect their output to a file, and read that file after reboot.

1. Boot into the kernel and verify a startup marker on serial with a QEMU smoke test.
2. Establish memory protection and launch a separately compiled program with arguments, standard streams, and an observable exit code.
3. Add persistent files and verify them across a cold reboot.
4. Add a native shell command pipeline and file redirection. Test the complete workflow in one repeatable guest test.

## Next milestones

- Port a real upstream command-line utility through the C compatibility layer. Use what it needs to guide the interface.
- Build the desktop on the same process, file, and IPC interfaces.
- Expand hardware support and measure the desktop on the Pavilion once the VM baseline is stable.
- Broaden networking after process isolation and recovery work have been exercised.
