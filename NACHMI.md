# Local changes for nachmi

- `imxvpuapi/imxvpuapi_vpulib.c`: `VPU_MAX_SLICE_BUFFER_SIZE` raised to 400 bytes per macroblock of 1920x1088
  (3.1 MB instead of 1.5 MB); 1080p H.264 with one slice per frame overran the slice buffer (car, 2026-10-31).
- `imxvpuapi/imxvpuapi_vpulib.c`: `IMXVPUAPI_NO_ENCODER` leaves the encoder out. nachmi-aa only decodes, and builds
  against nachmi's own declarations of the unit's `libvpu.so.4` (nachmi, `tools-src/nachmi-aa/vpu-abi`: the decoder
  part only, from the unit's library, not NXP's headers). Those declare `DecInitialInfo` and `DecOutputInfo` with the
  sizes the unit's library writes (208 and 364 bytes), so the room this fork once added after them is gone.
