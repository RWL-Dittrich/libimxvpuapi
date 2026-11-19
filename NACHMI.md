# Local changes for nachmi

- `imxvpuapi/imxvpuapi_vpulib.c`: `VPU_MAX_SLICE_BUFFER_SIZE` raised to libvpu's worst slice size for
  1920x1088 (3.2 MB instead of 1.5 MB); 1080p H.264 with one slice per frame overran the slice buffer
  (notes/openauto.md, 2026-10-31).
- `imxvpuapi/imxvpuapi_vpulib.c`: room after `initial_info` and `dec_output_info` in the decoder struct: the unit's
  `libvpu.so.4` writes 208 / 364 bytes there, the 5.4.27 headers declare 152 / 308 (found with Ghidra on
  `/usr/lib/libvpu.so.4`; DecOpenParam, DecParam, DecBufInfo, FrameBuffer, vpu_mem_desc and vpu_versioninfo match).
  Without it every decoded frame corrupted the heap (2026-10-31; vpudec's abort at exit was the same bug).
