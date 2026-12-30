# vigia releases

Downloads of the vigia agent, which measures the traffic of a Linux server and sends it to the vigia platform.

This repository holds releases only.

## Install

Use the command shown on the platform under **Adicionar servidor**. It downloads the agent, checks its SHA-256 and installs it.

The server needs Linux 5.15 or newer, x86_64 or ARM64, systemd and root. A VPS must be KVM: OpenVZ and LXC usually do not allow eBPF.

## Files in each release

| File | What it is |
|---|---|
| `vigia-x86_64`, `vigia-aarch64` | The agent for each processor |
| `SHA256SUMS` | SHA-256 of the other files |
| `vigia.bpf.c` | Source of the eBPF part |

To check a download by hand, in the folder that has it:

```sh
sha256sum -c --ignore-missing SHA256SUMS
```

The command on the platform carries its own copy of the SHA-256, so a file changed here would be refused.
