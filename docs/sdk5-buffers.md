# SPA buffers on PipeWireAO SDK 5

Build the daemon, clients and plugins against the same SDK 5 headers.
The layout breaks the SDK 4 ABI. A large SPA buffer still needs enough
address space, backing storage and a consumer that accepts its format.

Use a Long for negotiated buffer size and stride. Chunk offsets, lengths and
capacities are unsigned 64-bit byte counts. Chunk strides are signed 64-bit
values. Keep the computation wide from the first multiplication. Check offsets
against capacity before subtracting to get the remaining span. Check host
addressability before mapping or copying. Array dimensions, buffer identifiers,
block counts and alignment keep their own limits.

## Limits at each interface

| Component | What limits the data |
| --- | --- |
| Core | ndarray, NuVu and HERMES decoder use the shared Rust port code. pyRTC stores the byte count as a double and requires an exact round trip. |
| ALPAO | A signed ndarray dimension counts actuators. One F64 command uses eight bytes per actuator. The device must match the requested count. |
| Andor3 | AT_QueueBuffer takes a signed int length. Keep the check in the SDK adapter. |
| Aravis | The pinned camera API returns payload size as a guint. An image offset and size are measured in bytes. The published span must fit the announced buffer. |
| EDT PDV | The driver reports image size and pitch as signed ints. The SPA descriptor retains the full capacity. |
| eGrabber | Mapped host memory supports wide offsets. The Euresys DMA-BUF announcement offset remains unsigned 32-bit. |
| FITS | Sample axes must fit positive SPA Int values. Check plane bytes and any converted or preloaded storage separately. |
| FliSdk | The SDK reports 16-bit dimensions. Widen pitch times height before computing frame bytes. |
| Hamamatsu | DCAM frame width, height and rowbytes are signed 32-bit. The frame byte count comes from a separate double property. |
| HEART | The padded telemetry payload is an unsigned 32-bit field, aligned to 64 bytes. The largest dense payload is 4 GiB minus 64 bytes. WFS and DM still use their own packet and segment limits. |
| HERMES | Host batch count is an ndarray axis. The FrontPanel block transfer takes a long length. Camera exposure and integration counts keep the device limits. |
| ImageStreamIO | The pinned reader accepts up to 10 billion elements. Byte length depends on the element type. |
| Iris | Use the GenTL producer's image span and row pitch. The SPA output is packed. Large logical frames still depend on producer and camera support. |

## Boundary tests

Run the Meson tests in each component with its documented dependencies.
The shared image descriptor tests cover the byte immediately below, at and
above 2 GiB and 4 GiB, an overlong span and arithmetic overflow. The format
tests use the nearest valid element, row, block or batch. FITS uses sparse
files. The HEART test checks the padded wire ceiling during negotiation.

To exercise real shared memory, run the following commands separately from
the core and ImageStreamIO repositories, respectively. Each round trip
writes an increasing U32 pattern, clears the local copy, reads through a
second stream handle and checks every word and the sequence. The six sizes
are 2 GiB and 4 GiB, each with offsets of −4, 0 and +4 bytes.
Allow more than 8 GiB of available memory per run and more than 4 GiB in
the relevant backing store (/dev/shm for pyRTC, /tmp for ImageStreamIO).

```sh
PIPEWIREAO_TEST_LARGE_BUFFERS=1 meson test -C build -t 6 spa-pyrtc-stream
PIPEWIREAO_TEST_LARGE_BUFFERS=1 meson test -C build -t 6 spa-imagestreamio-stream
```

## Progressive camera acquisition

The eGrabber row view borrows a mapped host buffer until the last consumer
returns it. Aravis already reports a committed prefix and copies completed
row blocks. A borrowed Aravis view would also require stable memory through
terminal completion and return of every outstanding block. Iris currently
copies completed images. Validate producer progress and buffer lifetime
before adding row views to any other camera. A wide length alone gives no
guarantee about when a row becomes readable.

Software tests, mock devices and loopback establish the SPA contracts.
Camera DMA, sustained throughput and frame deadlines require hardware tests.
