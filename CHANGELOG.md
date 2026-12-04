# Changelog

## 0.1.3

Capture pause. The stream path gains a stop entry point and the ops table gains a matching callback, so an application can halt video while another user needs the shared bus and resume afterwards without giving up the configured receiver or frame buffers.

- New `tcam_stream_stop()` in `tcam.h`. It checks the object and calls the port's new `stream.stop` callback; it makes no other port call and keeps no state, so the port owns everything that must survive the pause.
- New required callback `stream.stop` in `tcam_ops_t`. A port stops capture but leaves the receiver armed and the frame buffers in place, discards partially captured data, and treats a stop of an already stopped path as success. A later `tcam_stream_start()` resumes; the port rebuilds whatever the capture reset, so no new `configure` is implied.
- `tcam_init()` now validates eight callbacks instead of seven. `tcam_stream_start()` is unchanged and still arms then starts, so existing callers that never stop keep working.
- Breaking change for ports: `tcam_ops_t` gains `stream.stop`. A port written for 0.1.2 fails to compile until the callback is added; the library rejects a table with it set to `NULL` as a missing callback.
- No protocol, frame layout, decode arithmetic or unit changed. The 0.1.2 contract and its known gaps carry over.

## 0.1.2

Stream path unified behind the bound model. The per-model stream entry points and per-model frame-info types are gone; `tcam.h` now declares one set of entry points that dispatch on `tcam->model`, and one shared `tcam_stream_frame_info_t`.

- New shared entry points in `tcam.h`: `tcam_device_probe()`, `tcam_stream_start()`, `tcam_stream_frame_acquire()`, `tcam_stream_frame_release()` and `tcam_stream_frame_decode()`. Each checks the object and switches on the model, so the application no longer repeats the model in the call name.
- Removed `tcam_tm30_stream_start`, `tcam_tm30_stream_frame_acquire`, `tcam_tm30_stream_frame_release` and the `tcam_mini212_` equivalents. `tcam_stream_start()` now reads the frame size from the model through `tcam_tm30_stream_frame_get_size()` / `tcam_mini212_stream_frame_get_size()`, then arms the port.
- `tcam_tm30_stream_frame_info_t` and `tcam_mini212_stream_frame_info_t` are replaced by one `tcam_stream_frame_info_t`, with `tcam_stream_frame_point_t` and `tcam_stream_frame_matrix_t` moved to `tcam.h`. Both decoders fill it.
- MINI212 decode no longer surfaces `distance_dm`, `emissivity_percent`, `humidity_percent` or `reflected_temp_mult10`; the parameter block still carries them, and the per-model getters still return them. The shutter-off flag is now the shared `freezed` field.
- The per-model `tcam_tm30_probe()` and `tcam_mini212_probe()` remain; `tcam_device_probe()` is the model-agnostic wrapper. The per-model `*_stream_frame_decode()` also remain for direct use.
- Breaking change for callers: switch `tcam_<model>_stream_*` calls to `tcam_stream_*`, and `tcam_<model>_stream_frame_info_t` to `tcam_stream_frame_info_t`. No protocol, frame layout or decode arithmetic changed.

## 0.1.1

Range-check cast only. `tcam_init()` now compares the model argument as `(uint32_t)model >= (uint32_t)TCAM_MODEL_COUNT`, so a negative enumerator value cannot pass the check on a toolchain whose enum underlying type is signed. The explicit `TCAM_MODEL_UNKNOWN` rejection, the callback checks and everything after binding are unchanged.

- On the target toolchain the fix is inert: armclang with `-fshort-enums` already gives these enums an unsigned underlying type. The library and the example still pass the `build.sh` warning set with armclang 6.24.
- No protocol or decode behaviour changed; the 0.1.0 contract and its known gaps carry over.

## 0.1.0

Initial public release. Extracted from the in-tree thermal camera middleware of the handheld thermal imager firmware.

- `tcam_init()` binds a caller-owned object to one explicit model and a caller-owned ops table, and rejects a NULL object, an unknown model and every missing callback. There is no runtime model detection: each driver function checks the bound model and fails without touching the port when the object belongs to the other driver.
- MINI212 driver: `0x55AA` command framing with length byte, XOR checksum and `0xF0` tail; writes check a `0x00` acknowledgement, reads receive the acknowledgement and a response frame. Covers the status, digital-video, settings, focus and custom-data pages; image freeze, colour, tone, preset, spatial/temporal denoising, detail enhancement, brightness, contrast, mirror, zoom centre/ratio and frame frequency; digital type, CMOS interface/content and external sync; shutter state, automatic shutter state and interval; bad-point position add and save; measurement range, distance, emissivity, humidity, reflected and atmospheric temperature; single-point and two-point calibration, save and factory restore.
- TM30 driver: `0xF0 | size | 0x36 | class | sub | flag | data | checksum | 0xFF` framing with an additive checksum; responses must echo class/sub with the `0x03` flag and writes answer `0x01`. Covers CID, serial number, model number, FPGA and firmware versions and build dates, camera calibration date, time, reset, save, factory restore, shutter/background/vignetting correction, auto-shutter mode and timed interval, cursor display/position/bad-point control, brightness, contrast, detail enhancement, both denoisers, palettes, mirror, rotate, stream format, YUV resolution, measurement enable/unit/range, emissivity, distance, reflected and atmospheric temperature, humidity, calibration parameters and calibration state. Version and date replies are packed BCD and are decoded to binary; time and measurement values are binary.
- Stream path: `stream_start()` arms the port for the exact frame size (MINI212 197,632 bytes, TM30 174,720 bytes) and starts capture; acquire/release hand whole frames back and forth without the library allocating; decode validates the embedded parameter block and returns read-only MT and YUV matrix views plus minimum/maximum/average temperature and coordinates. MINI212 coordinates are returned as reported; TM30 normalised coordinates (0-1000) are scaled to the 96x96 MT grid.
- Units are part of the API and are range-checked before any exchange: distances in dm, emissivities and relative humidity in percent (TM30 humidity per mille), temperatures with explicit `mult10`, `mult100`, `add100_mult10` and `add300_mult10` fields.
- New for the standalone release: `README.md`, `LICENSE`, `doc/api.md`, `doc/porting.md`, `examples/tcam_port_template.c` and `build.sh`. The six files under `src/` are unchanged.
- Known gaps, by design: no transport, power, reset, model detection or recovery policy; MT words are returned raw instead of converted to temperatures; little-endian IEEE-754 targets only; no locking and no interrupt-context safety; no host-side test suite and no mock device, so the example is a compile-only skeleton and hardware behaviour is verified on the target only. The stream layout assumes the MINI212 MT+YUV422 content mode and the TM30 MT+YUV format at 240x240 YUV resolution; other content or resolution settings change the device's frame size and are outside the decoded contract.
