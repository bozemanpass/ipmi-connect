## 1.0.0 (2026-11-30)

### Features

* **atenvm:** implement ATEN USBAnywhere framing, RC4, and setup handshake ([c34cf40](https://github.com/bozemanpass/ipmi-connect/commit/c34cf40c3a82f0c35bc99fc329a4077ded3f24ab))
* **atenvm:** implement Bulk-Only Transport state machine and Session ([1e9983b](https://github.com/bozemanpass/ipmi-connect/commit/1e9983b52a8972c64c6cec56676094d221ef1910))
* **atenvm:** implement floppy and writable removable disk support with Bulk-OUT writes ([9d07ea7](https://github.com/bozemanpass/ipmi-connect/commit/9d07ea77ab3707142642daed378cc6f62c6610a3))
* **atenvm:** implement SCSI/MMC read-only CD-ROM engine with golden vectors ([6597b92](https://github.com/bozemanpass/ipmi-connect/commit/6597b92f48b58cb3067799488e65375d5f26b4ec))
* **cli:** add -v/--version flag ([6fe429a](https://github.com/bozemanpass/ipmi-connect/commit/6fe429a3d660911aa4c631cd6ae7a6222f37a2a1))
* **cli:** explain why --port is ignored ([edb44e1](https://github.com/bozemanpass/ipmi-connect/commit/edb44e1aff4b54b971c0ca1e2568d6f376b1c6ec))
* decode ASPEED video in Go with a server-side framebuffer ([fb2a92c](https://github.com/bozemanpass/ipmi-connect/commit/fb2a92c4e228a8ffa180f8d1af036e22b878272b))
* Dell virtual media (mount a local ISO as a USB CD-ROM) ([7b4cb9c](https://github.com/bozemanpass/ipmi-connect/commit/7b4cb9c7e7fd6ea20fe9ab1e9f7aee3cac3b72f6))
* full Dell virtual media (multiple drives, writes, Create Image) ([bf05d2f](https://github.com/bozemanpass/ipmi-connect/commit/bf05d2fb7970a3bc6b19cccedfc715a3ed9bcfa8))
* host power state in the header and a graceful Shut Down button ([3b20b7f](https://github.com/bozemanpass/ipmi-connect/commit/3b20b7fa6dc8fc2a877abe1964cfdf1ed1055119))
* image file picker and virtual media bandwidth in the stats bar ([cd24cdd](https://github.com/bozemanpass/ipmi-connect/commit/cd24cddcad5f16b045754958915dcf18693bb532))
* initial import of ipmi-connect ([bf39a22](https://github.com/bozemanpass/ipmi-connect/commit/bf39a2207c0311b0eb6f949012603b543c0c59bd))
* paste as keystrokes, and toast notifications ([2bf1131](https://github.com/bozemanpass/ipmi-connect/commit/2bf1131f5d94fdb7b628aaac4d0dd84217f84351))
* report Supermicro frame rate ([399db26](https://github.com/bozemanpass/ipmi-connect/commit/399db26305e8b208bb79cb8e7000101bdd674cec))
* rewrite Supermicro client for the ATEN iKVM protocol ([6e52ee1](https://github.com/bozemanpass/ipmi-connect/commit/6e52ee1b55f21d95712de91f3b528c5d2154a6e5))
* screen scaling modes, keyboard lock in fullscreen, tidier toolbar ([055ec47](https://github.com/bozemanpass/ipmi-connect/commit/055ec47442b518dbee3951304c840b80b39a7bfd))
* **supermicro:** support ASPEED-based boards (AST2100 video, KVM SSL, TLS 1.2 GCM) ([#9](https://github.com/bozemanpass/ipmi-connect/issues/9)) ([97d3e06](https://github.com/bozemanpass/ipmi-connect/commit/97d3e06f8513565166d3738cafa9838190693c2b))
* **supermicro:** wire ATEN virtual media into Client and lifecycle ([8e87ed7](https://github.com/bozemanpass/ipmi-connect/commit/8e87ed7257b299eb3f2baf95f155e30ba9bdcc68))
* **web:** coder/websocket with per-browser queues and resync ([8ed1559](https://github.com/bozemanpass/ipmi-connect/commit/8ed15596e6220fd3eb2994b9f83547a17ca6f026))
* **web:** lock down the local console and release held input ([d373ea4](https://github.com/bozemanpass/ipmi-connect/commit/d373ea48b6b51868c3671e4e67fcabdb9f47b808))

### Bug Fixes

* address review of the Go decoder and framebuffer ([4654bc9](https://github.com/bozemanpass/ipmi-connect/commit/4654bc93fb052a137ffba74af54dba71e65d1b24))
* address review of the Phase 6 UI ([29dbc28](https://github.com/bozemanpass/ipmi-connect/commit/29dbc28f069321ebd9a4b765c12070adbbb55c75))
* **atenvm:** bound reads that Execute returns as one buffer ([466cd80](https://github.com/bozemanpass/ipmi-connect/commit/466cd80c96b0b8d352cbfbddc2328ce000952821))
* **atenvm:** bound untrusted OUT transfers and tidy review findings ([224c0f9](https://github.com/bozemanpass/ipmi-connect/commit/224c0f91d527370b81506ab4d3169b85b2943770))
* **atenvm:** handle truncated READ TOC and MODE SENSE(10) CDBs ([6dd3a9a](https://github.com/bozemanpass/ipmi-connect/commit/6dd3a9ad6021941e9d451afa910205431cd14d70))
* **atenvm:** honour cancellation and close races while plugging in a drive ([bd7d2e9](https://github.com/bozemanpass/ipmi-connect/commit/bd7d2e965e6e864b32ba085147d2677eb70121f4))
* **atenvm:** make Supermicro virtual media safe and firmware-correct ([e0ce05b](https://github.com/bozemanpass/ipmi-connect/commit/e0ce05b44b0a83f28f621ff5c6931a101e32189d))
* **atenvm:** plug every drive in on port index 0 ([49e2b38](https://github.com/bozemanpass/ipmi-connect/commit/49e2b385f194063822d409bc24e5369db2cefe16))
* **atenvm:** read large frame payloads as their bytes arrive ([45e0a0c](https://github.com/bozemanpass/ipmi-connect/commit/45e0a0c4248869de84c738d2d4d86425ae4bdad1))
* **atenvm:** serve Supermicro drives through vmedia.Drive ([ca9e634](https://github.com/bozemanpass/ipmi-connect/commit/ca9e634fbb45b2ee36f0e0d74bc1c310ca534030))
* **atenvm:** stream reads and writes instead of buffering whole transfers ([88491b4](https://github.com/bozemanpass/ipmi-connect/commit/88491b47a127f8f5dcd54f5871ad0124a1fa7e04))
* **bmc:** read the password with x/term and restore echo on Ctrl+C ([a3e4855](https://github.com/bozemanpass/ipmi-connect/commit/a3e48552bc9261764a55772f4cbae5ed463b1233))
* bracket IPv6 BMC addresses in URLs ([2f1af0f](https://github.com/bozemanpass/ipmi-connect/commit/2f1af0f7a53bb1e304fe1dff221c76c4dc8be72d))
* **ci:** gate release on CI, harden renovate automerge, and add buildinfo fallback ([08d7034](https://github.com/bozemanpass/ipmi-connect/commit/08d7034862a59088de4355c575d2efe479e62df3))
* **ci:** use golangci-lint v2 and fix flaky atenvm detach test ([fdbe112](https://github.com/bozemanpass/ipmi-connect/commit/fdbe1120b13a36ca14797858a27bf64c12cc3169))
* **dell:** accept any magic on received packets ([d1d2283](https://github.com/bozemanpass/ipmi-connect/commit/d1d228307159764ad8fc0038d9abb111fbf64ed2))
* **dell:** address review of the decode and robustness changes ([3e48698](https://github.com/bozemanpass/ipmi-connect/commit/3e48698ca3b196d058107dc1a3baa19aa90b8f00))
* **dell:** bound connects, re-login on expired sessions, redact tokens ([738f376](https://github.com/bozemanpass/ipmi-connect/commit/738f3764e18fcf30698a40ff77c3256618618952))
* **dell:** decode video and mouse per the C6220's own viewer ([ef2c3b5](https://github.com/bozemanpass/ipmi-connect/commit/ef2c3b578da8c1057ab8ad7a5f9d6d7f99cbee5d))
* **dell:** drop video frames of implausible geometry ([6d362d1](https://github.com/bozemanpass/ipmi-connect/commit/6d362d10d0d7553c53a0aacfaaccb80eeb6c5bce))
* **dell:** log the KVM address without the web port ([#10](https://github.com/bozemanpass/ipmi-connect/issues/10)) ([8fb6286](https://github.com/bozemanpass/ipmi-connect/commit/8fb628634bb17803bc338a921d591ba1e0eff804)), closes [#8](https://github.com/bozemanpass/ipmi-connect/issues/8)
* **dell:** soft-off sends ACPI shutdown, log out on fatal startup errors ([12d9ab7](https://github.com/bozemanpass/ipmi-connect/commit/12d9ab77af7289b71101942fa019d57851d550ad))
* describe USB reset as the hardware behaves ([f0e2bbd](https://github.com/bozemanpass/ipmi-connect/commit/f0e2bbdd4e0193ac65f919ca3f5b3eb2c9cb2213))
* dial KVM and virtual media on the bare host when a web port is given ([#8](https://github.com/bozemanpass/ipmi-connect/issues/8)) ([409ef0e](https://github.com/bozemanpass/ipmi-connect/commit/409ef0eac267e28596f07d202f39832999ab1c44))
* quote the remaining request strings in log lines ([b2031b6](https://github.com/bozemanpass/ipmi-connect/commit/b2031b618e71780f75527f5055abb1255acc6004))
* require Go 1.27.2 and document the security model ([061d7d1](https://github.com/bozemanpass/ipmi-connect/commit/061d7d12d6f8878fa5a391f1783076d31746a563))
* **supermicro:** allocate at most one picture per framebuffer update ([e3c48b9](https://github.com/bozemanpass/ipmi-connect/commit/e3c48b9b4f8406fdd252e61cbaa24cff8d93ed38))
* **supermicro:** cap total framebuffer update size ([37439d4](https://github.com/bozemanpass/ipmi-connect/commit/37439d4e207c8a480996480a7b18d46e4eb2ef34))
* **supermicro:** reject implausibly long JNLP KVM tokens ([8f6df52](https://github.com/bozemanpass/ipmi-connect/commit/8f6df52e3bb0365ac0d1a40716a7459ed1885e25))
* **supermicro:** ride out host-reboot outages and reclaim keyboard/mouse control ([e2aae33](https://github.com/bozemanpass/ipmi-connect/commit/e2aae3347099b4a8e0d06867718c387827e362a3))
* **supermicro:** time out a stalled TLS handshake on the KVM SSL port ([#11](https://github.com/bozemanpass/ipmi-connect/issues/11)) ([19a08f6](https://github.com/bozemanpass/ipmi-connect/commit/19a08f678937e935955f4de825e979db5fa04f90)), closes [#9](https://github.com/bozemanpass/ipmi-connect/issues/9)
* **vmedia:** refuse an image file replaced since it was added ([0475a45](https://github.com/bozemanpass/ipmi-connect/commit/0475a45fb30d4d0e682f9ca5335a753838ff02bc))
* **web:** address review of the Phase 2 changes ([2dac118](https://github.com/bozemanpass/ipmi-connect/commit/2dac118c1f77021b1afc4d0d50c361cb275130c3))
* **web:** quote the macro name in its log line ([b3890e2](https://github.com/bozemanpass/ipmi-connect/commit/b3890e2e4bf29aa264bbaa5c66731a424af512d0)), closes [#11](https://github.com/bozemanpass/ipmi-connect/issues/11)

## [0.3.0](https://github.com/mhamzahkhan/ipmi-connect/compare/v0.2.2...v0.3.0) (2026-11-30)

### Features

* **supermicro:** support ASPEED-based boards (AST2100 video, KVM SSL, TLS 1.2 GCM) ([#9](https://github.com/mhamzahkhan/ipmi-connect/issues/9)) ([97d3e06](https://github.com/mhamzahkhan/ipmi-connect/commit/97d3e06f8513565166d3738cafa9838190693c2b))

## [0.2.2](https://github.com/mhamzahkhan/ipmi-connect/compare/v0.2.1...v0.2.2) (2026-11-30)

### Bug Fixes

* **dell:** log the KVM address without the web port ([#10](https://github.com/mhamzahkhan/ipmi-connect/issues/10)) ([8fb6286](https://github.com/mhamzahkhan/ipmi-connect/commit/8fb628634bb17803bc338a921d591ba1e0eff804)), closes [#8](https://github.com/mhamzahkhan/ipmi-connect/issues/8)
* dial KVM and virtual media on the bare host when a web port is given ([#8](https://github.com/mhamzahkhan/ipmi-connect/issues/8)) ([409ef0e](https://github.com/mhamzahkhan/ipmi-connect/commit/409ef0eac267e28596f07d202f39832999ab1c44))

## [0.2.1](https://github.com/mhamzahkhan/ipmi-connect/compare/v0.2.0...v0.2.1) (2026-11-27)

### Bug Fixes

* **atenvm:** bound reads that Execute returns as one buffer ([466cd80](https://github.com/mhamzahkhan/ipmi-connect/commit/466cd80c96b0b8d352cbfbddc2328ce000952821))
* **atenvm:** handle truncated READ TOC and MODE SENSE(10) CDBs ([6dd3a9a](https://github.com/mhamzahkhan/ipmi-connect/commit/6dd3a9ad6021941e9d451afa910205431cd14d70))
* **atenvm:** read large frame payloads as their bytes arrive ([45e0a0c](https://github.com/mhamzahkhan/ipmi-connect/commit/45e0a0c4248869de84c738d2d4d86425ae4bdad1))
* **dell:** drop video frames of implausible geometry ([6d362d1](https://github.com/mhamzahkhan/ipmi-connect/commit/6d362d10d0d7553c53a0aacfaaccb80eeb6c5bce))
* quote the remaining request strings in log lines ([b2031b6](https://github.com/mhamzahkhan/ipmi-connect/commit/b2031b618e71780f75527f5055abb1255acc6004))
* **supermicro:** allocate at most one picture per framebuffer update ([e3c48b9](https://github.com/mhamzahkhan/ipmi-connect/commit/e3c48b9b4f8406fdd252e61cbaa24cff8d93ed38))
* **supermicro:** cap total framebuffer update size ([37439d4](https://github.com/mhamzahkhan/ipmi-connect/commit/37439d4e207c8a480996480a7b18d46e4eb2ef34))
* **supermicro:** reject implausibly long JNLP KVM tokens ([8f6df52](https://github.com/mhamzahkhan/ipmi-connect/commit/8f6df52e3bb0365ac0d1a40716a7459ed1885e25))
* **supermicro:** ride out host-reboot outages and reclaim keyboard/mouse control ([e2aae33](https://github.com/mhamzahkhan/ipmi-connect/commit/e2aae3347099b4a8e0d06867718c387827e362a3))
* **vmedia:** refuse an image file replaced since it was added ([0475a45](https://github.com/mhamzahkhan/ipmi-connect/commit/0475a45fb30d4d0e682f9ca5335a753838ff02bc))
* **web:** quote the macro name in its log line ([b3890e2](https://github.com/mhamzahkhan/ipmi-connect/commit/b3890e2e4bf29aa264bbaa5c66731a424af512d0)), closes [#11](https://github.com/mhamzahkhan/ipmi-connect/issues/11)

## [0.2.0](https://github.com/mhamzahkhan/ipmi-connect/compare/v0.1.0...v0.2.0) (2026-10-18)

### Features

* **cli:** add -v/--version flag ([6fe429a](https://github.com/mhamzahkhan/ipmi-connect/commit/6fe429a3d660911aa4c631cd6ae7a6222f37a2a1))

### Bug Fixes

* **ci:** gate release on CI, harden renovate automerge, and add buildinfo fallback ([08d7034](https://github.com/mhamzahkhan/ipmi-connect/commit/08d7034862a59088de4355c575d2efe479e62df3))
* **ci:** use golangci-lint v2 and fix flaky atenvm detach test ([fdbe112](https://github.com/mhamzahkhan/ipmi-connect/commit/fdbe1120b13a36ca14797858a27bf64c12cc3169))
