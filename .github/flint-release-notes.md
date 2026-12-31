[Nikki](https://github.com/nikkinikki-org/OpenWrt-nikki) with two more cores in place of mihomo:

- `concord` (aarch64 and x86_64): [Concord](https://github.com/flint-proxy/concord), a core in Rust that reads the same profile and takes about half of the memory.
- `mihomo-flint` (also ARM and MIPS): [mihomo](https://github.com/flint-proxy/mihomo) with the TLS fingerprints of current browsers.

Pick the archive of your architecture and OpenWrt release and follow the [README](https://github.com/flint-proxy/OpenWrt-nikki/tree/flint#this-fork). Checked in a virtual machine with OpenWrt 24.10 on arm64 in all four proxy modes; on 25.12 only the installation and the change of the core were checked, in a container.
