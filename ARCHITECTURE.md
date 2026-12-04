# Architecture

## Target

Use a custom x86-64 kernel and UEFI, with x86-64 QEMU as the first supported machine. Start with serial output and a repeatable build-and-run command. Add physical machine support once the core workflows work in the VM.

## Native system and compatibility

Xinyi owns its kernel, native system calls, process model, shell, and desktop. Separately compiled programs should run in isolated address spaces. Processes need a way to start other programs, wait for their exit status, and pass handles for input, output, and errors.

Expose familiar C interfaces for ordinary files, standard streams, and pipes through a user-space compatibility layer. Start with direct process spawning and add interfaces such as `fork` when a chosen upstream port needs them. Portability is a feature of the public interfaces. The native shell and desktop can use their own conventions.

## Design decisions to make as we build

- Pick a boot handoff format, executable format contract, and the smallest native syscall surface that supports the first user program.
- Choose a persistent filesystem and host image tooling against the persistence test in the roadmap. Record its on-disk format and failure behavior.
- Choose a small upstream utility to drive the C runtime work. Test the relevant compatibility calls against the real program.

See [legacy/ARCHITECTURE.md](legacy/ARCHITECTURE.md) for the previous OS. Its 32-bit ABI and BIOS support belong to Legacy.
