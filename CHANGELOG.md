# Changelog

All notable changes to the **EdgeFirst Profiler CLI** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.23.1] - 2027-01-01

### Fixed

- **RK3588 runs of quantized `.rknn` models with per-scale outputs no longer report zero detections.** A model whose file carries its decoder configuration failed to decode every frame on the default zero-copy I/O path and scored 0 AP; only `EDGEFIRST_RKNN_IO=copy` worked.
- **The release SBOM lists every dependency the Linux builds ship.** The `sbom.json` published with 1.23.0 left out some that only the Linux vendor backends use.

## [1.23.0] - 2027-01-01

### Added

- **Synaptics SL1680 boards can profile `.synap` models on the NPU.** The model input and outputs are shared with the NPU without copies, and a run on a board without DMA-BUF support copies them instead and says so. The labels and decoder configuration are read from the model bundle, so detection models produce predictions and accuracy metrics. Linux builds include the backend, and the linux-aarch64 release archives and wheels ship its shim library (`libedgefirst_synap.so`); the SyNAP runtime itself comes from the board's image, such as `torizon/tensorflow-lite-sl1680`.
- **Rockchip boards such as the RK3588 can profile `.rknn` models on the NPU.** Inference runs across the NPU cores, and the model input and outputs are shared with the NPU without copies. Linux builds include the backend; the RKNN runtime (`librknnrt.so`) comes from the board. `EDGEFIRST_RKNN_*` environment variables select core placement and the I/O path; see RKNN.md.

### Changed

- **A SAHI tile that cannot be merged into its parent frame no longer stops the run.** The profiler drops that frame, reports an error and continues.

### Fixed

- **QNN runs on Qualcomm no longer fail when `EFPI_ORT_LOG_LEVEL=verbose`.** The QNN execution provider registers zero-copy shared memory incorrectly when it logs at verbose, so at that level the profiler turns zero-copy off and prints a warning. Every other log level keeps zero-copy on.

## [1.22.0] - 2026-11-23

### Added

- **GPU utilisation is recorded on Jetson, Raspberry Pi 5 and Qualcomm Adreno boards**, in the trace and in the run metrics.
- **CPU load is now recorded for each core**, in the trace and in the run metrics.
- **Each run now records how much CPU time the system monitor itself used**, on Linux, Android and macOS.
- **Contiguous memory (CMA) free space is recorded during a run, with the number of failed CMA allocations.** The failure count covers the whole run, model load included. It also counts allocations the kernel retried successfully, so a non-zero value is a prompt to investigate and not proof that memory ran out. The platform record lists the CMA size and reserved memory pools.
- **A run now reports whether the board limited CPU or GPU frequency while it ran.** The platform record lists the temperature thresholds at which thermal limiting starts. Boards that expose no such limiter report the state as unknown.
- **Power is now recorded from single-channel hwmon power monitors that provide no channel label.**
- **`report --frames <FILE>` exports the timing of every pipeline stage for every frame of a recorded trace as CSV.**

### Changed

- **System metrics in the trace are stored at full precision.** A reprocessed trace now computes its system figures the same way as the original run.
- **The `report` command's system table shows more.** It gains a minimum column, per-core CPU, GPU, CMA, throttle and monitor-cost rows, and a line saying whether the run was throttled.
- **System monitoring does less work per sample on boards with many sensors.** Sensors are discovered once when monitoring starts, and samples are taken at a steady interval. A sensor that appears or disappears during a run is not noticed until the next run.
- **NOTICE lists every third-party component built into the Linux, macOS and Windows releases, with its licence.** It also names the vendor runtimes the profiler loads from the host and does not ship, and no longer refers to an `edgefirst-profiler --licenses` option, which the binary does not have.
- **TFLite on the Neutron and VX NPUs adds XNNPACK for the operators the NPU leaves on the CPU**, after the EdgeFirst delegate, as stock TFLite does. `--xnnpack-fallback false` or `EDGEFIRST_XNNPACK_FALLBACK=false` runs them on TFLite's reference kernels; `platform.yaml` records it under `observed.xnnpack_fallback`.
- **The `onnx` container image ships ONNX Runtime 1.30.0, and the amd64 `cuda` image and the `cuda` install extra ship ONNX Runtime GPU 1.26.0**, the newest release built for CUDA 12.

### Fixed

- **ONNX models run on the CPU again with ONNX Runtime 1.22 on Linux.** The profiler crashed with an `OrtEpDevice` assertion before the first inference, so EdgeFirst Studio validations on the default CPU cloud instance stopped at "Run Inference" and never finished. The CPU is now always the fallback for operations an accelerator chosen with `--provider` cannot run.
- **Queue-depth counters now show in Perfetto.** Traces carried each queue-depth value in the wrong field, so the Perfetto viewer and trace processor reported `track_event_counter_missing_value` and showed no `queue.*` counter track. The profiler's own `report` and charts were not affected, and they still read traces written by earlier versions.
- **Traces are 40 to 60 % smaller.** Every stage window, frame record, system sample and queue-depth sample was written twice: once on its own track and again as an instant named `event <file>:<line>` on the emitting thread. Only the first is written now. Nothing in `report` or the published metrics used the second.
- **Integer details on trace events carry the right sign in Perfetto.** Signed and unsigned values were stored under each other's field, which would have shown a negative value as a very large number.
- **Models with a planar (NCHW) input whose width is not a multiple of 64 now run on boards that prepare the input in a DMA-BUF.** Such a run, for example SegFormer at 512×672 on the Dragonwing IQ-9075 with `--provider cpu`, failed with `planar pixels with a padded row stride ... are not supported`. Before 1.20.0 it completed with a sheared input and accuracy near zero.

## [1.21.1] - 2026-11-16

### Changed

- **Studio app deployment updates are integrated.** The profiler itself is unchanged from 1.21.0.

## [1.21.0] - 2026-11-09

### Added

- **The EdgeFirst TFLite delegate runs the CPU part of NPU models.** `--edgefirst-delegate` hands the operators the Neutron or VX delegate leaves on the CPU, such as YOLO26 attention and DFL decoding, to EdgeFirst HAL kernels instead of TFLite's. It is on by default with Neutron (i.MX 95) and VX (i.MX 8M Plus), and off elsewhere; `--edgefirst-delegate false` or `EDGEFIRST_DELEGATE=false` runs stock TFLite. Accuracy is unchanged. `platform.yaml` records where it ran under `observed.edgefirst_delegate`.
- **`--tflite-threads` sets the TFLite interpreter threads for each inference slot.** `platform.yaml` records them under `resolved.thread_split`.

### Changed

- **TFLite on the Neutron and VX NPUs runs 2 inference slots × 2 threads by default**, up from 1 slot. With the EdgeFirst delegate, yolo26n on COCO rises from 30.8 to 69.2 FPS on the i.MX 95 and from 8.9 to 13.3 FPS on the i.MX 8M Plus. `--inference-depth 1` gives the old single slot at lower latency. [TUNING.md](TUNING.md) records the slots × threads sweep and how to repeat it.
- **On the i.MX 8M Plus, update the VX delegate to run 2 slots with the EdgeFirst delegate.** VX delegates without the fix from EdgeFirstAI/tflite-vx-delegate-imx#4 can return wrong detections on about 0.3% of frames with no error. Use `--inference-depth 1` until the board has the fixed delegate; [start.edgefirst.ai/nxp](https://start.edgefirst.ai/nxp/) offers BSPs for many platforms with this and other fixes.
- **Faster YOLO decoding, NMS and mask building on 64-bit Arm boards**, from EdgeFirst HAL 0.39, which runs these steps with NEON kernels. On an i.MX 95 with the Ara240, yolov8n postprocessing drops from 3.6 to 2.8 ms per frame and peak throughput rises from 230 to 248 FPS.
- **The NXP Ara240 on the i.MX 95 runs two preprocessing workers by default**, with two inference slots as before. One worker could not keep up with the NPU and held every inference depth near 190 FPS; the default now reaches 199 FPS for yolov8n. The new `ARA2.md` shows how to go further: `--inference-depth 4` reaches 238 FPS, and `--preprocess-depth 3 --inference-depth 8` the NPU's ceiling of about 248 FPS, at the same accuracy.
- **The `imx95` container image bundles the eIQ Neutron SDK 3.2.3 delegate and driver**, so it runs models compiled with SDK 3.2.3, the EdgeFirst Studio Neutron converter's default. Install the SDK 3.2.3 Neutron firmware on the host; [DOCKER.md](DOCKER.md#neutron-firmware--one-time-host-install) links it. Its host kernel needs the Neutron mailbox handshake from NXP BSP 6.18.37 (the EdgeFirst BSP has it); on BSP 6.18.20 and earlier the NPU reset hangs with this firmware.

### Fixed

- **The Ara240 backend now finds the proxy over TCP as well as a UNIX socket.** It connects to `ARA2_SOCKET` when set (`/path`, `unix:/path` or `tcp:IP:PORT`), then to `/var/run/proxy.sock`, then to any running proxy it can find, so it reaches an arart r3.0 proxy left on its default TCP 127.0.0.1:5000. Over TCP, tensors use host memory; DMA-BUF zero-copy needs the proxy on a UNIX socket (`interface_type: SOCKET`), as NXP's BSP images configure it.
- **The Ara240 connection error no longer tells you to check `ara2.service`**, a unit name only some images use. It now points at the proxy service, the `interface_type` in its configuration, and `ARA2_SOCKET`.
- **`.dvm` sessions report the Ara SDK detail (`Ara SDK (libaraclient)`) when the client library is outside `/usr/lib`.** The probe now looks for `libaraclient_<arch>.so`, `libaraclient.so` and `libaraclient.so.1` in `LD_LIBRARY_PATH` and the system library directories, as arart r3.0 installs `libaraclient_aarch64.so` under its own `lib/` directory.
- **`platform.yaml` records the slots and threads of every run.** Model-only runs (`--model` without images) and runs started from the TUI now write `resolved.depth` and `resolved.thread_split`, taken from what the engine built.

## [1.20.1] - 2026-10-30

### Changed

- **TFLite on the i.MX 95 Neutron NPU runs one inference slot by default**, like the i.MX 8M Plus VxDelegate already did: the lowest latency and memory, and safe with every delegate build. Pass `--inference-depth 2` or more for higher throughput (about 80 FPS against 55 for yolov8n).
- **The Jetson Orin Nano preprocesses on the CPU by default**, as it did before 1.20.0, which restores its throughput (233 against 140 FPS on average across 12 models). The run summary says which backend was chosen; `EDGEFIRST_FORCE_BACKEND` still overrides it.

### Fixed

- **i.MX 95 Neutron keeps full zero-copy input at every inference depth.** Each inference slot now receives its frame straight from the GPU preprocess into its own NPU input buffer, as the i.MX 8M Plus VxDelegate slots already did. In 1.20.0 every slot above depth 1 copied its input through host memory. Needs a Neutron delegate that keeps its DMA-BUF state per instance (EdgeFirst `tflite-neutron-delegate` `dd81103` or later); with an older delegate, several slots copy their input through host memory.
- **An i.MX 8M Plus VxDelegate that crashes with several instances no longer aborts a run with `--inference-depth` 2 or more.** The profiler rehearses two instances in a child process first, and stays at one slot with a warning if the delegate crashes.
- **Every fall back from NPU zero-copy or from the requested depth is reported.** A delegate without per-instance DMA-BUF state, a delegate without the DMA-BUF API, a kernel driver without DMA-BUF export, or a VxDelegate that cannot run several instances now prints a warning naming the cause and the fix, and is listed under `pipeline.issues` in `metrics.yaml`. Previously these were logged below the default log level, or not at all.
- **Neutron runs print their setup lines again**, including the `Preprocess:` line that says whether the input was zero-copy and the `Pipeline depth:` line. They were written into the delegate's profiling capture instead of the console.

## [1.20.0] - 2026-10-29

### Added

- **`--cpu-governor <name>` (or `EDGEFIRST_CPU_GOVERNOR`) runs the profiler on the given CPU governor, normally `performance`, and restores each CPU's previous governor afterwards, even when the run fails or is interrupted.** Needs root; without it the run continues on the current governors with a warning. Linux only.
- **Semantic segmentation validation.** `validate` runs semantic segmentation models, such as SegFormer exports and ModelPack segmentation models, against per-pixel class maps, for example an ADE20K ground truth converted with `edgefirst-client ade20k-to-arrow`. The summary and `metrics.yaml` report mIoU, mAcc, aAcc and per-class IoU and accuracy, computed the way mmsegmentation computes them, and `validate --predictions` scores saved class maps again offline. The model's classes are matched to the dataset's by name, including the dataset's synonyms, or by class count when the names don't match. These models are scored after the run; `--validation during` is refused for them.
- **Models configure their input and decoding from their own metadata.** Normalization, resize, letterbox placement and pad, interpolation, class names and task now come from the model's `edgefirst.json`, its Hugging Face `config.json` and `preprocessor_config.json` (embedded or beside the model), Ultralytics metadata, or Hugging Face tensor names, and the startup log names where each value came from. `--task`, `--normalize`, `--resize`, `--decode` and `--labels` override them on `profile` and `validate`, and the TUI's launch-time Customize dialog (`c`) sets the same overrides.
- **`--task detect` runs an instance segmentation model as a detection model**, scoring its boxes without building or scoring its masks.
- **The run summary and `metrics.yaml` report what each pipeline stage ran on.** The **Pipeline resources** lines and the new `pipeline` section of `metrics.yaml` list each stage's workers and backends (GPU or CPU), how many conversions left the GPU, the memory every buffer pool uses, and the run's skipped frames and decode or mask errors. A pool that mixes backends or memory types, or a conversion that fell back off the GPU, is listed under `issues` and logged as a warning, and metrics from a run with skipped frames or errors say so.

### Changed

- **Preprocessing runs one worker by default** until the throughput of several GPU workers is measured on each platform. `--preprocess-depth N` (or the Customize dialog's Preprocess slider) runs N workers.
- **Models with a normalization other than 0–1 scaling, such as SegFormer's ImageNet mean and standard deviation, are now letterboxed on the GPU without zero-copy input.** The GPU cannot write float images, so these models were preprocessed entirely on the CPU; the GPU now letterboxes and the normalization is applied afterwards, as for every other model. Their scores can shift slightly.
- **The cuDNN depthwise convolution workaround applies only to cuDNN 9.22 and 9.23**, the releases that compute those convolutions incorrectly. Earlier releases, including cuDNN 9.3 in JetPack 6.2, keep ONNX Runtime's default convolution path, which runs FP32 models up to 20% faster on a Jetson Orin Nano. On a Jetson the warning points to JetPack instead of a pip package.
- **ONNX Runtime's CUDA provider picks cuDNN convolution algorithms by cuDNN's heuristic** instead of timing every candidate per inference slot, so every slot computes the same way.
- **ONNX Runtime reads inputs and writes outputs in the profiler's own buffers on every provider**, as the QNN HTP path already did, so outputs are no longer copied or allocated on each run. On an RTX 3090 the CUDA provider runs yolov8n about 9% faster (305 to 330 FPS) with identical accuracy; CPU and QNN HTP throughput are unchanged.
- **EdgeFirst HAL updated to 0.38.2, ara2 to 0.24 and edgefirst-client to 2.20.** CPU preprocessing now resamples with two taps per axis when it shrinks an image, matching the GPU path and OpenCV, and converts YUV to RGB exactly. Before, CPU downscales were antialiased and CPU colours were off by up to two levels, so scores of runs that preprocess on the CPU can shift slightly. GPU preprocessing of greyscale images now fills every colour channel; it fed the model a red image before, so scores on datasets with greyscale images, such as COCO, can change.
- **Models whose `edgefirst.json` declares a normalization or resize are now preprocessed that way**, instead of always with 0–1 scaling and a centred letterbox, so their scores can change.
- **A `--labels` list whose length differs from the model's class count is ignored with a warning for detection models**, and the model's own class names apply. For semantic segmentation models it is an error.
- **Inference depth now defaults to 2 on every runtime** — CPU, GPU and NPU alike, except the i.MX 8M Plus NPU (VxDelegate), which stays at 1. Two inferences in flight is the best single setting across supported hardware: on a 16-thread desktop CPU it is 14% faster than one, where the previous default of 10 was 23% slower and used three times the memory. Targets that reach a higher peak with more, such as the i.MX 95 with Ara240 (8) or ONNX CUDA (4), get there with `--inference-depth`; TUNING.md lists them.
- **`--inference-depth 2` and higher now work on the i.MX 8M Plus NPU with zero-copy input.** Each inference worker gets its own NPU input buffer that preprocessing writes directly. On a yolo11n model this raises throughput by about 14% with identical accuracy. Before, a depth above 1 ran as depth 1. It needs a VxDelegate with the live-instance registry: the one in NXP's Linux 6.12 BSP aborts as the run exits (TFLITE.md), so the default stays at 1. Updated BSPs with the VxDelegate fixes backported, for many i.MX boards from various vendors, are at [start.edgefirst.ai/nxp](https://start.edgefirst.ai/nxp).
- **Validation stops before inference when the model cannot predict every class in the dataset.** The error lists the missing classes along with the model's and the dataset's classes, and the validation session's inference stage shows the same error in Studio. A model trained on other classes, such as one exported with COCO weights, is caught before any time is spent running it. Models that declare no class names are still validated, with a warning that their detections are matched by class index. Dataset classes that have no name are matched by class index.
- **Validation fails when no prediction belongs to a ground-truth image.** It names an example image from each side instead of reporting 0 mAP.

### Fixed

- **`--provider qnn-htp` on Linux names a missing QNN backend or FastRPC library** instead of failing with "Unknown exception occurred while creating QNN EP".
- **Predictions no longer depend on the number of preprocess workers or on thread timing.** Without zero-copy input (CPU staging, for example ORT on the CPU or CUDA, or float-input models), the first preprocess worker letterboxed on the GPU and the others on the CPU, and each frame went to whichever worker was free. The GPU and CPU produce slightly different pixels, so runs with `--preprocess-depth` above 1 gave different detections on about a third of the images from one run to the next. Every worker now converts on the GPU where it is available, and each pool's buffers share one memory type. Accuracy comparisons and staging-mode throughput measured with several preprocess workers should be re-run.
- **Tied detection scores no longer make mAP depend on the order predictions finished in.** Equal scores across images are ranked by image name, so the same predictions always give the same mAP. Low-precision (int8) models, whose scores often tie, were the most affected.
- **Tiled inference (`--sahi`) merges a frame's tiles the same way every run.** Overlapping boxes with equal scores were kept by tile arrival order, which varied with timing.
- **Tiled inference (`--sahi`) converts tiles with the model's own normalization and interpolation.** Tiles were always scaled to 0–1 with the default filter, so models with another normalization, such as ImageNet mean and standard deviation, scored lower with `--sahi`.
- **An ONNX Runtime run stops at model load when one of its inference slots cannot be built.** Before, the run continued and skipped the frames sent to that slot.
- **Validation no longer gives a model credit for classes it does not have.** Detections of a class the dataset lacks were scored as whichever dataset class sat at the same position, so a model trained on different classes reported a small but misleading mAP (0.034 for a COCO-weights model on a four-class dataset). Such detections now count as unmatched. Detections from models that declare no class names are still matched by position. Dataset classes that have no name are matched by class index.
- **Validating a sequence dataset no longer scores 0 mAP.** Datasets imported from video store each frame as `frame_NNNNNN.jpg` under its sequence, so none of their ground truth was matched. The profiler now downloads every dataset flat, with each frame named `{sequence}_{frame}`, and downloads again any cached dataset still in the nested layout from an earlier release.
- **After-mode validation and `validate --predictions` keep the detections of images with zero-padded or sensor-marked names**, such as `frame_000008.jpg` or `drive_7.camera.jpeg`. Before, those detections were dropped.
- **TensorRT engines built from Hugging Face exports, such as SegFormer, configure themselves from their tensor names** like the ONNX models they came from. Before, the engine's tensor names were not reported, so these engines stopped with a missing-configuration error unless an `edgefirst.json` sat beside them.
- **ONNX runs name the ONNX Runtime library they loaded, and `--provider cuda` stops at once with that library's path when it was built without CUDA.** Before, a CPU-only `libonnxruntime` with a CUDA plugin beside it, such as the `libonnxruntime1.22` apt package on Jetson, failed with ONNX Runtime's "CUDA execution provider is not enabled in this build", which named neither the library nor the fix. On a Jetson the CUDA errors now point to JetPack and EdgeFirst's ONNX Runtime build instead of pip packages that are not built for Jetson.
- **The run summary of a semantic segmentation model no longer prints a meaningless detection total or confidence and IoU thresholds.** Its header shows the class-map decode mode instead.
- **ModelPack segmentation-only models are scored as semantic segmentation.** They were treated as instance segmentation models and produced no masks.
- **i.MX 95 models converted with NPU profiling enabled now show every NPU kernel's measured time in the trace again.** With eIQ Neutron SDK 3.2 the NPU reports its timings in a format the profiler did not recognise, so these runs had no NPU detail at all. Each kernel now sits inside the NPU operator that ran it, next to the operators that ran on the CPU, at any `--inference-depth`. Kernels are named from the model when it was converted by a Neutron converter that embeds the SDK's kernel names; models from earlier converter releases show numbered kernel kinds instead. With more than one inference slot, each slot's operator and NPU kernel rows now sit under that slot's inference row in the trace, so overlapping frames no longer show cut-short timings.
- **A validation run no longer hangs when an NPU inference fails partway through.** The failed frame is skipped and the run finishes. Each skipped frame is logged as an error that names its image, so you can tell which images are behind the skipped-frame count in the summary. Before, on boards running several inferences at once (such as the i.MX 95 in throughput mode), one failed inference stopped the run until it was killed.
- **i.MX 8M Plus validation scores are correct again when the NPU's zero-copy input buffer cannot be allocated.** When the VX delegate could not provide its DMA-BUF input, for example on a board that is low on CMA memory, the profiler fell back to copying the input but never sent the image to the NPU, so the model scored about 0 mAP. The copy fallback now feeds every image and scores the same as the zero-copy path.

## [1.19.0] - 2026-10-12

### Added

- **The profiler CLI and TUI now run on Windows 10 and 11 (x86_64).** ONNX models can be profiled on the CPU, on any Direct3D 12 GPU with the new `--provider directml`, and on NVIDIA GPUs with `--provider cuda`. A `pip install edgefirst-profiler` wheel and a `windows-x86_64.zip` archive are published for each release, and the PowerShell installer now installs on Windows.
- **The Windows wheel and archive bundle ONNX Runtime 1.22 with DirectML, and ANGLE**, so `--provider cpu`, `--provider directml` and GPU preprocessing work straight after installing. The copy of ONNX Runtime that ships inside Windows is never used, because it has no GPU providers.
- **`pip install "edgefirst-profiler[cuda]"` installs everything `--provider cuda` needs on Linux x86_64 and Windows x86_64**: the CUDA build of ONNX Runtime and NVIDIA's CUDA 12 and cuDNN 9 runtime wheels. Without Python, the profiler-cli README lists the supported CUDA, cuDNN and driver versions and where to download them.
- **DirectML runs record the GPU they actually ran on.** The platform record names the adapter's vendor, with new `amd-gpu` and `intel-gpu` accelerator ids alongside `nvidia-gpu`.
- **Requesting `--provider cuda` or `--provider directml` on Windows now fails with an actionable message when the provider's runtime files are missing**, instead of silently running on the CPU.
- **Windows runs record CPU, memory and process telemetry, and on NVIDIA GPUs the GPU temperature and power**, in the dashboard and the trace.
- **GPU preprocessing on Windows uses the HAL's Direct3D 11 path through the bundled ANGLE.**

### Changed

- **Validating segmentation models is many times faster, and detection models are faster too.** Scoring now uses every CPU core and only processes the part of the image each mask covers. On an i.MX 8M Plus, scoring a full COCO validation run of a YOLOv8n segmentation model dropped from about 69 minutes to under 2 minutes, and the whole run now peaks at about 0.9 GB of memory. Validation scores are unchanged.
- **The CLI and TUI show a progress bar while validation scores predictions,** with images done, rate and time remaining, so the step no longer looks stalled before the Studio uploads start. Runs on a Studio session report the same progress to Studio.
- **Instance masks in `predictions.parquet` now cover only the object's area,** with their position on the image stored in the mask PNG, which makes segmentation prediction files about 20% smaller. This follows a clarification of the EdgeFirst Dataset Format 2026.10. Reading these files with other tools needs EdgeFirst Client 2.17.0 or later; prediction files from earlier releases still validate as before.
- **A pip-installed profiler finds ONNX Runtime and the NVIDIA CUDA wheels in its own Python environment even when that environment is not activated**, on Linux as well as Windows. Before, only an activated venv (`VIRTUAL_ENV`) was searched.

### Fixed

- **NXP Ara240 throughput is no longer understated for models built with a recent converter.** For DVMs whose embedded metadata lists the model's layers (converter 2.5.0 or later), the profiler split every frame's NPU compute time into one trace slice per layer, which slowed the run by about 20% (yolo11n: about 185 instead of 235 FPS) and made the trace about 16 times larger. The per-layer breakdown now appears only with `--layer-profile`. Throughput measured for these models with earlier releases, including Studio validation sessions, was understated by the same amount; accuracy was not affected.
- **Tiled (SAHI) validation no longer hangs at the end of a run on the Raspberry Pi 5 with Hailo-8L.** About half of these runs stopped making progress on their last image and never finished. Other zero-copy backends could hit the same hang, more rarely. On the Hailo-8L, VisDrone tiled models now complete every run with unchanged accuracy and throughput.
- **Validating dense segmentation models no longer runs out of memory on boards with limited RAM.** Models that report many detections per image, such as the `smart` TFLite segmentation exports, were killed on 2 GB i.MX 8M Plus boards when validation started. Peak memory during validation is now roughly halved, and validation scores are unchanged.
- **Segmentation masks from QNN models with uint8 or uint16 prototype outputs are no longer noise.** Models converted with the logical quantization split for the Qualcomm IQ-9075 lost most of their mask accuracy: yolov8n-seg scored 11.2 mask mAP50-95 at w8a16 instead of 29.3. The fix comes from HAL 0.35. Models with int8 or float prototypes, including every TFLite model, are unaffected.

## [1.18.1] - 2026-10-08

### Changed

- **GPU (OpenGL) preprocessing now resizes NV12 and NV16 camera frames with bilinear filtering and crops at their true edges.** Earlier releases resized these frames nearest-neighbour, which cost YOLOv8n about 0.012 mAP50-95 on VisDrone, and shifted every crop half a pixel inward. The fix comes from HAL 0.34.1, which also brings filtered NV12 sampling to Mali GPUs such as the i.MX 95's.
- **A successful run no longer floods the console.** ONNX Runtime's own session-setup messages, over a thousand lines per desktop run, are hidden unless you pass `-v` (or set `EFPI_ORT_LOG_LEVEL`). Expected facts about the host, such as running without real-time scheduling privileges or on a board without a power or temperature sensor, are recorded in `profiler.log` instead of printed as warnings.
- **`report` shows the run's accuracy.** When the run's `metrics.yaml` is beside the trace, `edgefirst-profiler report` adds its detection, segmentation and deployment results, in the console report and in `--json`/`--yaml` output. A new run removes any `metrics.yaml` an earlier run left in its output directory, so a profiling-only run's trace is never reported with another run's accuracy.
- **The Ultralytics tutorial now describes how YOLO26's head is chosen.** The NMS-free head comes from exporting with `nms=False`, not from the checkpoint, and the tutorial gives the export command for each head. Its install commands now need Ultralytics 8.4.142 or newer, the release that introduced this behaviour.
- **The `--training-session`, `--session-id` and `--no-publish` help and the README now say when a run publishes to Studio.** Runs on a Studio session publish by default, `--no-publish` keeps them local, and a training-session run in a project you can only read validates locally.

### Fixed

- **YOLO11 and YOLO26 FP16 models on the ONNX Runtime CUDA EP no longer lose accuracy on cuDNN older than 9.24.** Those cuDNN releases compute some depthwise convolutions incorrectly, costing up to about 0.1 mAP50-95. The profiler now warns and uses the NHWC convolution path, which avoids the bug. Upgrade with `pip install -U 'nvidia-cudnn-cu12>=9.24'`; see [ONNX.md](ONNX.md#cudnn-924-or-newer).
- **Re-validating a run no longer destroys that run's trace.** Re-scoring with `--predictions` and `--trace` into the directory that holds those files, which is the default `./results` for a run that used the default, used to wipe the trace, `metrics.yaml` and `profiler.log` and still report success. The profiler now refuses with an error asking for a different `-o` directory. A re-score also no longer writes an empty `trace.pftrace` of its own.
- **`report` on a trace now matches the summary the live run printed.** Capture time no longer includes time spent waiting for the next stage, and inference timing and worker concurrency now reflect every inference slot in flight rather than the single dispatch thread. Re-validating with `--trace` gets the same corrected concurrency and throughput figures. Traces recorded by earlier versions still report the old inference concurrency, and `report` says so.
- **No more spurious "Failed to stream ORT profile" warning** on ONNX runs without `--layer-profile`, and no empty `ORT profile:` line.
- **The TensorFlow Lite load error names the container images that include the runtime** (`tflite`, `imx95` and `imx8mp`), rather than implying every image does.
- **The README no longer says an offline validation writes charts.** Charts are produced only for runs that publish to a Studio session; the README now lists the files an offline run writes.
- **TensorRT validation with `EDGEFIRST_TRT_CUDA_ZEROCOPY=1` no longer fails at startup with "TrtPboRing: slot 4 out of range".** The opt-in GPU zero-copy input path now runs at any `--inference-depth`, with or without zero-copy outputs. On Jetson the default CPU staging path remains faster.

## [1.18.0] - 2026-10-04

### Added

- **Tile-trained models run with SAHI automatically.** A model whose metadata declares tiled deployment (`tiling.mode: tiled`) is validated on its tile grid without `--sahi`, and the run's setup log says so. `--sahi`, or the TUI `Tiling` toggle (now shown as `auto (on for tiled models)` when off), still enables SAHI for any other detection model.
- **Validations published to Studio now record the platform they ran on.** Alongside the uploaded `platform.yaml`, the profiler sends the capture host, processor, accelerator, runtime route and run settings to Studio as a structured platform record, so validations can be identified and compared by platform. Studio servers that do not yet accept this record log a warning, and the validation still publishes.
- **Qualcomm QNN models run on Linux, including the Dragonwing IQ-9075.** `--provider qnn-htp` loads `.qnn.onnx` models through the `onnxruntime-qnn` plugin installed in the same Python environment as ONNX Runtime. QNN support is built with the `linux` feature set (or the `qnn` feature alone) and requires ONNX Runtime 1.22 or newer; the default build does not include it.
- **Zero-copy GPU-to-NPU preprocessing on Qualcomm.** For 8-bit image models the Adreno GPU letterboxes each frame straight into NPU memory and the outputs are decoded in place, with no copies between stages; yolov8n reaches 618–630 FPS end to end on the IQ-9075. Set `EDGEFIRST_QNN_SHARED_MEMORY=0` to turn it off for comparison.
- **The Dragonwing IQ-9075 and IQ-9100 are recognised as host platforms.**

### Changed

- **SDK: `ValidateConfig`'s `conf_threshold`, `iou_threshold`, `pre_nms_top_k` and `sahi_overlap` are now `Option`s.** `None` means the run resolves the value from model metadata or the defaults; `iou_threshold_override` and `sahi_overlap_override` are removed. `RunReport` still carries the resolved thresholds.

### Fixed

- **Validation of models larger than 640x640 no longer drops candidates before NMS.** Validation runs pass up to 30 000 candidates to NMS, as Ultralytics `val` does, instead of 8400 (the anchor count of a 640x640 model), so mAP for inputs such as 1344x768 or 1920x1088 and for multi-class candidates matches Ultralytics. An explicit `--pre-nms-top-k` always applies, including `8400`, and throughput runs are unchanged.
- **SAHI runs of tile-trained Ultralytics models use the model's own tiling settings.** The tile overlap, per-tile score threshold and per-tile NMS IoU come from the model's `tiling` metadata when it has no `validation` block, so the profiler scores these models with the settings their trainer validated with (for example a per-tile score of 0.001 instead of 0.05).
- **An explicit `--conf-threshold` now applies under SAHI even when it equals the 0.001 default.** It was previously treated as unset and replaced by the model's per-tile score.
- **SAHI settings and tiled-model detection read the sidecar `edgefirst.json`.** A `tiling` or `validation` block that lives only in the sidecar file now turns on SAHI and sets its values, as an embedded one does.
- **Runs with ONNX Runtime 1.30 no longer crash intermittently at exit.** ONNX Runtime's telemetry, which could crash in a background thread as the run ended, is now disabled.
- **The Studio launch form lists only artifacts a cloud run can execute.** Edge-only formats such as `.hef` and `.engine`, which the dispatcher rejected at launch, no longer appear in the artifact dropdown.

## [1.17.2] - 2026-09-24

### Security

- **Updated the HTTP/2 and TLS libraries the profiler uses to talk to Studio, fixing two published advisories.** An HTTP/2 peer could stream unbounded empty data frames at the client (RUSTSEC-2026-0258), and TLS 1.3 handshake messages were accepted across encryption-level boundaries (RUSTSEC-2026-0285).

### Changed

- **The Ultralytics tutorial is now published with each release, and its fp16 export helper refuses models it cannot convert faithfully.** The helper that produces the matched fp16 CoreML/ONNX pair for Apple silicon previously accepted any checkpoint, and a segmentation, RT-DETR, or end-to-end model came out as a silently truncated or mismatched pair. It now stops with a message naming why. The tutorial's install commands now also state the minimum package versions the walkthrough needs, so an older Ultralytics already installed is upgraded rather than rejecting the export options the tutorial uses.

## [1.17.1] - 2026-09-22

### Fixed

- **A standard Ultralytics model no longer warns that its results may be silently wrong.** Every validation of a stock `yolo export` model reported that no class labels had been found, that predictions would be labelled `unknown`, and that grading would fall back to class index — a warning that accuracy could be quietly incorrect. None of it was happening. An Ultralytics export carries its class list under `names`, which the profiler reads and uses; the warning was raised while loading the model, before the class list had been resolved, and so described a fallback that the run then did not take. Scores were correct throughout; only the warning was wrong.

  The check now runs once the class list is known, whatever supplied it — the model, a `labels.txt` sidecar, or auto-detection — so it reports the case it names and stays quiet otherwise. It also covers every model format, where before it was raised for ONNX alone and a TFLite or CoreML model genuinely missing its labels said nothing at all.

## [1.17.0] - 2026-09-22

### Added

- **Validation now runs fully offline, with no connection to Studio.** Given a local model, a directory of images, and a converted ground-truth dataset, the profiler scores the same COCO accuracy metrics it produces online and writes the predictions and metrics to a local directory. Predictions from an earlier run can be re-graded against the ground truth without repeating inference on the accelerator.
- **Standard Ultralytics YOLOv8, YOLO11, and YOLO26 models exported to ONNX or TFLite now validate out of the box, with no EdgeFirst metadata embedding required.** The profiler recognizes these exports automatically — detection and segmentation, fp32 and quantized int8 TFLite, YOLO26's NMS-free outputs included — and reports the detected configuration at startup. A model's own `edgefirst.json` sidecar, when present, still overrides auto-detection.
- **Native CoreML models (`.mlpackage` and `.mlmodelc`) now run directly on Apple silicon, with no ONNX conversion step.** Point the profiler at a CoreML model and it runs through CoreML itself on the Neural Engine, GPU, or CPU. Where the platform can report it, the run also records which compute units the model actually landed on, not merely which were requested, so a model that silently falls back to the CPU for part of its work is visible rather than assumed. That reporting needs macOS 14.4 or newer and an ML Program model; on an older system, or for a model saved as a neural network or a pipeline, the run omits it rather than guessing — an absent report is not evidence that the requested placement happened. Accuracy matches the same network run as ONNX to four decimal places of AP. Per-inference speed on the Neural Engine is the same through either route; a whole 5000-image run is about 6% faster natively, and that gap is a fixed start-up saving which shrinks the longer the run goes. In-flight inferences default to two on the Neural Engine and three on the GPU, each measured for this route; `--inference-depth` overrides them.
- **The TUI file manager now recognizes datasets as well as models.** Selecting a model offers **Benchmark** (runs immediately) or **Validate** (pick a dataset next); selecting a dataset first asks for a model. Local TUI runs can now produce full validation metrics, not just timing.
- **The validation run report now prints the queue-depth table, including how many inference requests are outstanding at once.** The table was previously only produced when re-reading a saved trace. It now also carries an `inflight` row, counted inside the inference loop itself, showing whether the profiler is keeping the accelerator fed at the `--inference-depth` that was asked for — the question the Pipeline Worker Concurrency table above it cannot answer, since it always labels inference `Serialized` and estimates its worker counts from per-frame timings. Read the row as outstanding requests rather than as work executing in parallel: a device is free to serialize requests the profiler submits together — a single-NPU i.MX 8M Plus does exactly that — and a request that has already finished still counts until the profiler collects it. It is therefore an upper limit on real concurrency, while the concurrency table's estimate tends to read slightly low, so the two bracket what actually happened. A large gap between them is worth investigating.
- **New tutorial covering the complete offline workflow**: exporting an Ultralytics model, converting a COCO dataset, running validation, and reading the results in Perfetto ([ULTRALYTICS.md](ULTRALYTICS.md)). It also covers Apple silicon end to end — converting a checkpoint to a matched float16 CoreML/ONNX pair, why a stock CoreML export will not load, and how to choose between running the model through CoreML directly or through ONNX Runtime.

### Changed

- **Neutron DMA-BUF zero-copy now runs multiple inference workers.** On i.MX 95, `--inference-depth N` (and the platform auto-depth of 4) previously fell back to a single inference slot whenever DMA-BUF zero-copy was active, capping throughput; multi-slot runs required `NEUTRON_ENABLE_ZERO_COPY=0` (CPU staging). With a multi-context-capable Neutron delegate installed (EdgeFirst `tflite-neutron-delegate` with the per-instance DMA-BUF registry), each slot now runs its own zero-copy context and inferences overlap on the NPU — a YOLOv8n combined model on imx95-pro went from ~21 FPS at depth 1 to ~75 FPS at depth 4 with zero-copy retained. On boards with an older delegate the run detects the limitation at load, logs a warning naming the required upgrade, and falls back to CPU staging exactly as before. Direct camera-to-NPU buffer import remains a single-slot (`--inference-depth 1`) feature.
- **The ONNX CPU provider's automatic session count no longer over-provisions on desktop and workstation machines.** Auto depth previously climbed toward the same curve measured on 8-to-96-core cloud instances for every Linux host, desktop and workstation CPUs included, where it was never measured. On a 16-core desktop the old automatic choice cost 14% lower throughput, over 8x higher latency, and more than double the memory of the safer value now used — hosts under 32 logical cores no longer scale past the smallest measured session count. `--inference-depth N` still overrides Auto either way.
- **ONNX models on Apple silicon now default to two in-flight inferences, which cuts latency by about 40% at the same throughput.** The Metal-GPU provider previously defaulted to three. (Native CoreML models are a separate route with their own measured defaults — see the entry above.) Re-measured on an M2 Max (yolov8n and yolov5n fp16 at 640, 10 000 frames, two passes): the third slot raised throughput by less than the run-to-run variation of the measurement itself, while reliably adding 40% to per-frame latency (5.1 ms to 7.3 ms) and about 20 MB of memory for the extra copy of the model. A fourth slot was worse again on every count. The Neural Engine keeps the two slots it already used, now confirmed by the same sweep as the point where it stops gaining — it reaches its throughput ceiling at two and every further slot only adds latency and memory. Pass `--inference-depth` to override either. If you have published CoreML throughput from an earlier release, re-measure it: those runs are also affected by the overlap fix below.
- **Release candidates now publish the CUDA container image alongside the others.** The `cuda` variant was built only for final releases, so a release candidate could not be used to rehearse a GPU deployment of the release it was a candidate for. A candidate now carries the same set of images as a final.

### Fixed

- **Accelerator throughput is back to full speed — every release since 1.16.0 measured roughly 40% low.** Inferences stopped overlapping on the accelerator: the profiler ran one at a time and waited for each to finish before starting the next, regardless of `--inference-depth`. Every per-frame stage timing stayed correct, so the loss showed up only in the throughput figure, which is what made it easy to miss. On Apple silicon with the Neural Engine, a `yolov5n` fp16 model at 640 now measures about 825 FPS where it measured about 475; tiled runs (`--sahi`) were roughly 30% low and are the larger beneficiary, since they put many more inferences through the same pipeline. Hardware running at the default depth of 2 lost half its inference concurrency; deeper targets lost proportionally less. **Throughput published by any earlier 1.16.x release understates the hardware and should be re-measured** — accuracy metrics from those runs are unaffected.
- **`--inference-depth` is now honoured on i.MX 8M Plus instead of being silently discarded.** On the VX delegate the flag had no effect — every run used a single inference worker and the requested depth was dropped without a word. An explicit `--inference-depth N` now builds the workers asked for where the delegate can support them, while the automatic default stays at one worker on i.MX 8M Plus: the NPU serializes the work, so concurrency there costs latency without raising throughput. Where the request cannot be met — a VX delegate build that shares one DMA-BUF across delegate instances, which fails under concurrent use — the run names the reason and continues at depth 1 instead of aborting. More generally, any depth a backend has to reduce is now reported along with the cap that applied, rather than silently lowered.
- **Worker occupancy on tiled (`--sahi`) runs is no longer reported as near-zero for every stage.** A tiled run measures each tile of an image separately, but the Pipeline Worker Concurrency table counted only the first tile of each image and discarded the rest, dividing every stage's reported occupancy by the number of tiles. On a desktop run at `--inference-depth 8` the inference row read 0.5 of 8 workers active and 93% idle while the machine was in fact running about 7.5 inferences at a time; the same run now reads 6.4 active and 20% idle, agreeing with the new in-flight count. Untiled runs are unaffected, and their numbers are unchanged — they record one measurement per stage per image, which is exactly what the table already counted. Re-read any tiled run whose concurrency table was used to size `--inference-depth` or to conclude a stage was starved.
- **Tiled (`--sahi`) runs no longer understate their own published throughput ceiling.** The occupancy fix above landed for the Pipeline Worker Concurrency table but missed its twin: the `effective_parallelism`/`throughput_fps` figures in `metrics.yaml`'s `timing.throughput` block, `bottleneck_fps`, and the CLI's own headline `Throughput` line still counted only the first tile's window for preprocess, inference, and postprocess, silently dividing measured concurrency for each of them by the tile count. (Capture is unaffected — it is recorded once per parent frame, not per tile, so it was never being divided down.) `postprocess` specifically unions each tile's own NMS window with that same tile's mask-decode window — not the first tile's NMS with the first tile's mask-decode, and not all tiles' NMS unioned with all tiles' mask-decode into one span, either of which would still hide the real per-tile concurrency. On a desktop SAHI run at `--inference-depth 8`, the bottleneck stage's reported ceiling rose from 4.151 to 5.251 FPS and its `effective_parallelism` from 1.093 to 1.462; the inference stage's `effective_parallelism` rose from 1.095 to 2.828. **Re-measure any SAHI throughput number published before this fix** — it understates the hardware, same as the occupancy table did before its own fix above.
- **Tiled inference (`--sahi`) on the CPU staging path no longer converts tiles strictly one at a time.** Each worker letterboxed tiles through a single shared scratch buffer, so it had to finish and read back each tile before starting the next — the batching the GPU zero-copy path already used was unavailable precisely where conversions are most expensive. Each worker now has a small pool of scratch buffers and can keep several tile conversions in flight. The gain depends on how much of a run's time goes to conversion: on hardware where tiled preprocessing is a significant share it is a real saving, while on a machine whose tiled runs are dominated by inference it is neutral, as measured.
- **Tiled inference (`--sahi`) now runs per-tile NMS at the threshold the model was validated with, not the whole-image 0.7.** At the 0.7 Ultralytics `val` default, same-object duplicates survived each tile and carried through the tile merge into the final detections, so a tiled run no longer matched the numbers ModelPack's own tiled validator produces — it runs per-tile NMS at the model's `validation.iou`, which ModelPack exports set to 0.5. The per-tile NMS IoU now resolves like the other SAHI settings: an explicit `--iou-threshold` wins, else the model's embedded `validation.iou`, else **0.5**. On a 4K tiled detection dataset this cut a tiled run's prediction set by roughly 60% (duplicate detections) at the same accuracy. Re-run any SAHI validation whose `--iou-threshold` was left at the default.
- **ModelPack models are no longer scored at an NMS IoU their trainer never used.** Whole-frame runs applied the 0.7 Ultralytics `val` convention to every model, but ModelPack's trainer validates at `validation.iou` = 0.5 and embeds that value in the exported model. At 0.7, same-class duplicates the trainer's protocol suppresses stayed in the prediction set and pulled mAP down: on one tiled detection dataset a model scored 0.437 through the profiler against about 0.467 on the trainer's protocol, with 6 % of its detections being such duplicates. When `--iou-threshold` is left at its default, a model that carries `validation.iou` is now scored at that value, and the run's setup log names the threshold used and where it came from. Models without the key (inferred Ultralytics schemas) keep 0.7, and any explicit `--iou-threshold` is used as given. The confidence threshold is deliberately not taken from metadata: older ModelPack exports carry `validation.score` 0.25, which would truncate the precision-recall curve.
- **The Perfetto trace no longer grows by hundreds of megabytes a minute against HAL 0.28.3.** HAL 0.28 instruments its hot paths at TRACE level — a span per tensor map, an event per unmap, a span per JPEG MCU row — and 1.16.4 captured all of it: about 4 MB of trace per 4K SAHI frame, 187 MB/min on a desktop and 45 MB/min on an i.MX 8M Plus, whose rootfs cannot hold a run of that size. The trace now keeps every profiler span and caps the HAL crates at INFO, which brought growth down to 14 MB/min on the desktop and 4 MB/min on the board with unchanged throughput. None of the dropped spans feed the report's stage timings. HAL emits all of its spans at TRACE, so its diagnostics (`image_convert`, `nms`, ...) are absent from the default trace as well; set `EDGEFIRST_PFTRACE_FILTER=trace` (any `RUST_LOG`-style spec is accepted) on a short, bounded run when you need them.
- **The profiler no longer aborts (SIGABRT) at exit after reporting an error on the ONNX backend.** Once ONNX Runtime had been loaded, any exit could crash during process teardown with a glibc `corrupted size vs. prev_size` abort *after* the run's real output — most visibly on early error exits such as an empty images directory or an unreadable model. The teardown ordering between the runtime library and its environment release has been corrected; runs now end with their reported exit code.
- **Standard Ultralytics TFLite exports (float32 input/output) now run to completion instead of aborting at the first inference.** The interpreter's input and output buffers were addressed by element count rather than byte size, so a float32 model was fed and read back only a quarter of each buffer — aborting with an "input tensor lacks data" error before any frame was scored. On i.MX 8M Plus, a standard `yolov8n` float32 TFLite export now validates end-to-end. Quantized (uint8/int8) TFLite models are unaffected.
- **Float32-input TFLite models on NPU delegates now use CPU preprocessing instead of failing.** Zero-copy DMA-BUF feeds the accelerator a raw camera image and is valid only for models that take those pixels directly (uint8/int8 input); a float32-input model needs the normalization step, so the profiler now keeps it on the CPU staging path rather than binding an incompatible buffer.
- **Validation datasets whose images are symlinks are now loaded correctly instead of being reported as containing no images.** This affects, for example, a dataset staged with the EdgeFirst client's `--link` option.
- **Crowd regions (`iscrowd`) in converted COCO ground truth are now treated as ignore regions during accuracy grading, matching the official COCO evaluation behavior.**

## [1.16.4] - 2026-08-28

### Fixed

- **Ground-truth metrics after a validation run no longer stall the CPU for tens of minutes on large datasets.** Deployment matching (the CFP/LFP table) used to pad every image to a square 300×300 assignment, which on a poorly calibrated model — 300 boxes per image, all at score ≈ 1 — burned a core for ~45 minutes on a 5 000-image val set. Matching is now rectangular and scored across CPU cores; a re-run of the same path finished in a few minutes. `--max-det` (default **300**, the Ultralytics `val` limit) is the single per-image cap: post-NMS output, the COCO evaluation pool, and that matching table all use it. COCO AP still reports at maxDets 1/10/100 within that pool.

## [1.16.3] - 2026-08-27

### Fixed

- **The TUI launch modal no longer hides run toggles or lists execution providers that cannot run on this host.** SAHI tiling and per-operation profiling are shown as separate vertical rows (styled like the existing tiling control) with `t` and `p` shortcuts, instead of cramming every hint into a single footer line. Op profiling at launch follows the F4 Configure default and is off unless toggled on. Opening **Customize pipeline depths** (`c`) no longer crashes when the auto inference depth exceeds the slider cap on many-core hosts. On Linux, the ONNX provider list now shows only runnable EPs (CPU and CUDA when present) — Apple CoreML rows are omitted rather than listed as unavailable.

## [1.16.2] - 2026-08-27

### Fixed

- **The TUI's Profiler screen no longer captures a full per-operation trace by default.** Its `Op profiling` toggle started checked, so every run launched from that screen — even a quick local benchmark — recorded per-node/per-tick timing for every frame. On a longer run this could grow the trace file into the gigabytes, large enough that uploading it to Studio timed out. The toggle now starts unchecked, matching `--layer-profile` and the Studio validation flow; turn it on deliberately when you need the op-level breakdown.
- **A validation session's predictions and metrics no longer fail to publish just because the trace upload failed.** If `trace.pftrace` was very large or the upload was interrupted (e.g. a timeout), the whole publish to Studio used to abort — even though predictions had already uploaded successfully. A failed trace upload is now reported as a warning and the rest of the run still publishes normally. The upload popup also labels that case as "upload failed" instead of claiming the trace was never produced.
- **A run now warns when dataset images are silently skipped instead of saying nothing.** Some captured datasets contain image files with no file extension at all; those were invisible to both the dataset-cache completeness check and the run's own image loader, with no indication anything was missing — a dataset could be under-validated by a large margin with no error, and re-downloading it never fixed the count. Such files are now reported in a warning naming how many were found and where, so the gap is visible immediately instead of being discovered by cross-referencing counts across runs.

### Changed

- **Built-in help and reference docs corrected to match 1.16.1 behaviour.** The Hailo `--batch-size` help no longer claims a hard cap of 6 — device batching is under development, so values above 1 are accepted with a warning and the run proceeds per frame. The dashboard's help screen now lists all five pipeline-depth sliders, including Materialize Masks, and no longer advertises a file filter that does not exist. The reference docs now state the measured post-processing default of two workers, document the SAHI tile-overlap and score-threshold model metadata keys, list every environment variable the profiler accepts in the container images, and add a study of what per-tensor INT8 quantization costs against Studio's per-channel models ([QUANTIZATION.md](QUANTIZATION.md)).

## [1.16.1] - 2026-08-15

### Fixed

- **Tiled inference (`--sahi`) no longer loses frames on hosts without a zero-copy image path.** Wherever the profiler falls back to CPU staging — desktop Linux and the `profiler-cli` container images — sibling tiles of one frame competed for that frame's single decoded image buffer. The loser failed with `Tensor(PboMapped)`, and a single failed tile abandoned its entire frame, so a `--sahi` run reported a small fraction of the detections it should have, or ended in `All frames failed — cannot produce report`. Because a frame with no prediction is scored as a complete miss, affected runs that still produced a report show **understated accuracy**, and measured throughput covered fewer frames than requested. A run is affected only if it used `--sahi` **and** reports a non-zero skipped-frame count; such runs should be re-run. Hosts with a zero-copy convert were never affected, and keep their full pre-processing parallelism now as before — the embedded targets, and Apple silicon running the `.fp16.onnx` models.
- **`--images` is no longer ignored when profiling a training session.** `--training-session <id> --images <dir>` silently profiled the training session's own validation dataset instead of the directory given, unless `--no-publish` happened to be passed as well. The custom images now override the session's dataset as documented, with the same warning that validation is disabled for them because they carry no ground truth of their own.
- **Two profiler runs sharing one dataset cache no longer damage each other's download.** Starting a second `validate` while a first was still downloading — most easily two containers mounting the same cache volume — let the second judge the half-downloaded dataset incomplete and delete it underneath the first. That surfaced as `Failed to clear dataset cache: Directory not empty`, or, worse, as a run that quietly profiled fewer images than the dataset holds and scored the result anyway. A run that finds another already working on the same dataset now waits for it and reuses the finished download.

### Changed

- **Every run report now states whether tiled inference was used**, rather than mentioning SAHI only when it was on. Naming an existing validation session repeats that session with the flags given now — it does not restore the ones its earlier run used — so a re-run that left out `--sahi` was indistinguishable from the tiled run whose results it replaced. The help for `--session-id` now says this as well.
- **EdgeFirst HAL updated to 0.28.3.** Faster JPEG decoding, and image conversion now uses a single fused RGB path that measures faster than the previous two-stage route.
- **Documentation for `--preprocess-depth` corrected.** The help text and reference docs claimed pre-processing was limited to a single worker when staging images through the CPU. It has not been limited that way for some time — both pipeline shapes fan out, and the default is four workers. The documented behaviour, not the actual behaviour, was wrong.

## [1.16.0] - 2026-08-09

### Added

- **Qualcomm Hexagon HTP acceleration for ONNX models on Android, via `--provider qnn-htp`.** Takes a Qualcomm-precompiled `*.qnn.onnx` artifact and runs it on the NPU through ONNX Runtime's QNN execution provider, giving Snapdragon devices the same ONNX-against-TFLite comparison the profiler already offers on Apple silicon. Verified end to end on a Snapdragon 8 Elite Gen 5. The device must supply the Qualcomm runtime and an ONNX Runtime built with QNN support — the profiler ships neither, and records which libraries a run actually loaded. On any non-Android host the run falls back to the CPU provider and says so. Accuracy and residency reporting are not yet available for this route, so it is excluded from published hardware comparisons for now.

### Fixed

- **The Qualcomm QNN and GPU delegates can now be found on Android.** Both were previously reported as not installed on every Android device, however the application bundled them, because the profiler looked for them at a Linux filesystem path that does not exist on Android. They are now located the way Android locates native libraries, so a correctly packaged app gets the accelerator it asked for instead of a confident "not present".
- **Android measurements are less affected by other activity on the device.** The work that drives each inference now runs at a raised scheduling priority, as it already did on macOS, iOS, and Linux. Where the system declines the request the run continues as before, and says so.
- **Validation no longer fails at the very end of a run on datasets whose images are named like `20260710_141224`.** Any dataset with a flat (non-sequenced) annotation file and image names ending in an underscore followed by digits — timestamp-named captures being the common case — aborted after the full profiling run completed, with `unable to find column "frame"`. The run's predictions and trace were still written, but no accuracy metrics were produced and nothing was published. Such datasets now score normally; re-run, or re-score an existing run's predictions with `--predictions`, to get the metrics.

### Changed

- **The Qualcomm backend previously offered as `qnn-cpu` is now `qnn-dsp`.** There is no CPU backend in the Qualcomm delegate — `qnn-cpu` named something that could never run, while the real legacy DSP backend was missing. Sessions published with a `qnn-cpu` selector did not reach a Qualcomm accelerator.
- **Asking for a QNN delegate in a build that does not include QNN support now says exactly that**, and names the option to rebuild with. Previously it reported the vendor library as missing — a different problem with a different fix, and one the user could not act on.
- **A new `--sahi-convert <tiled|full>` option controls how each SAHI tile reaches the model.** `tiled` colour-converts every tile individually at the source; `full` converts the whole frame once and crops tiles out of it. Left unset, the shape is resolved per platform — every platform defaults to `tiled` today, since no platform has a measured crossover yet. Per-image results now report the tiling window time alongside the merge time that was already recorded, and how many tile conversions fell back off the accelerator during the run.
- **A new `--sahi-overlap <ratio>` option overrides the SAHI tile overlap for a run.** Previously the overlap came only from the model's own embedded configuration, so comparing overlap settings meant re-exporting the model. Now a single flag sweeps it: lower overlap plans fewer tiles per image (faster, fewer duplicate detections at tile seams), higher overlap gives small objects at tile boundaries more chances to land whole inside a tile. Left unset, the model's embedded value is used when present; otherwise the profiler falls back to **10%** overlap (was 20%), which is faster and has measured at least as accurate in initial testing without metadata.
- **Dependencies updated to their latest releases.** EdgeFirst Studio client to 2.13 (fractional organization credits deserialize correctly; JSON-RPC auth and permission failures are typed consistently across every Studio call), plus routine `cargo update` refreshes across the rest of the tree.

## [1.15.0] - 2026-08-04

### Added

- **Experimental GPU and Qualcomm QNN support in the TFLite interface.** `--delegate gpu` (built with `--features tflite`) and `--delegate qnn` (built with `--features qnn`) are available to try. Neither ships its vendor library, and neither can yet report how much of the model actually reached the accelerator, so both are excluded from published hardware comparisons for now.
- **`system-info --delegate`** previews the session name a real run would produce.

### Changed

- **Launching a run from EdgeFirst Studio now offers a model picker instead of two text boxes.** Choose the project, experiment, and training session from dropdowns, then pick the artifact from a list. The Hardware chooser is unchanged. Launching from the command line or from `docker run` is unaffected.
- **`--delegate` rejects unrecognized names** instead of treating a typo as a file path, and lists the valid options in the error.
- **`platform.yaml` is now schema version 2**, separating the accelerator from the route used to reach it. Older files remain readable; EdgeFirst Studio must be updated before schema-2 sessions are published into a shared corpus.

### Fixed

- **Accelerator labels on sessions published before this release are unreliable and should not be used for hardware comparisons.** A session could be tagged with hardware it never ran on: an explicitly chosen `--delegate` could be overridden in the label by an installed vendor NPU, and a `--provider coreml-*` or `--provider cuda` run that fell back to CPU kept the accelerator it had asked for. Both now report what actually ran. Re-run and republish to get a trustworthy label.
- **TFLite runs on an NPU delegate no longer get the concurrency setting meant for CPU**, which could start a single-inference NPU with a CPU-sized default.
- **CoreML runs on macOS no longer print per-operation device-placement diagnostics to the terminal.**

## [1.14.3] - 2026-07-30

### Fixed

- **ONNX FP32 accuracy on Arm CPUs is correct again.** Arm BF16 fast-math GEMM was enabled by default on every 64-bit Arm host, which quietly computed each model's `MatMul` and `Gemm` nodes in bfloat16 — a third of the precision — while the run was still reported as FP32. Models whose attention blocks use those operators were badly affected: on Linux Arm, YOLO11 and YOLO26 scored mAP 0.048 where the identical model file scores 0.378 on x86, with most objects never detected at all. YOLOv5 and YOLOv8 were unaffected, having no such operators, as were macOS and x86, whose ONNX Runtime builds do not include the option. Arm FP32 runs are now genuinely FP32 and match x86. Set `EDGEFIRST_ORT_BF16_FASTMATH=1` to opt back in for throughput experiments, bearing in mind that such a run is not an FP32 measurement. Previously published Arm results for the affected models should be re-scored.

## [1.14.2] - 2026-07-29

### Added

- **Cloud and Studio-connected validation runs now upload `platform.yaml` with the rest of the session artifacts.** The structured host-identity file written next to `metrics.yaml` is retained on the Studio session alongside predictions and the trace, so it can be listed and downloaded later. A typed Studio platform API for filtering and display is still to come; until then the file is the durable record.

## [1.14.1] - 2026-07-29

### Changed

- **The Studio launch form no longer asks for a validation session.** Cloud runs are started from a training session, an artifact, and the Hardware choice alone. The job that runs on the selected instance creates the validation session for that training+artifact pair and publishes into it. Re-scoring an existing validation session remains available from the profiler CLI (`dispatch --session-id`), not from the Studio form.

## [1.14.0] - 2026-07-29

### Added

- **A new `platform.yaml` is written alongside `metrics.yaml` with structured host identity.** Where `metrics.yaml` records the run's results, `platform.yaml` records the machine that ran it: architecture, processor, accelerator, board, OS, memory, and — for cloud-managed instances — the requested compute class and the actual EC2 instance type and id (queried from IMDSv2, best-effort). It mirrors the four-tier EFPI hardware taxonomy the profiler already uses internally, giving a machine-comparable source of truth where previously only the free-text session `description` existed. The `description` field is retained and gains a `Cloud:` line for AWS Batch runs; `platform.yaml` is the canonical record consumers group, filter, and join on.
- **[TUNING.md](TUNING.md) documents how to tune pipeline depth for your own hardware.** It covers what the defaults are based on and their limits, every flag and environment variable that overrides them, and a method for measuring your own — including how to tell a real improvement from measurement noise. Worth reading if you run the profiler on hardware or alongside a workload we have not measured, since the defaults assume a machine running the profiler and nothing else.

### Changed

- **The profiler now chooses how many inferences to run at once from the machine's core count, and runs many more of them on a multi-core CPU.** The previous choice — four on a 48-core machine, one on an 8-core machine — measured well below what the hardware could do: benchmarking across a range of machines found 25% more throughput on ONNX and 92% more on TFLite at 48 cores, and 37% / 140% more at 8 cores. Machines from 1 to 96 cores each have a default drawn from those measurements. `--inference-depth` and the `INFERENCE_DEPTH` environment variable override it as before, and hardware with its own measured tuning, such as the i.MX 95, is unaffected.
- **Accuracy scoring against ground truth now streams predictions and annotations instead of loading both tables fully into memory.** Segmentation validation in particular uses far less peak memory (about 1.2–1.6 GiB versus multi‑GiB before on a full COCO‑scale run), so scoring can finish on memory‑constrained devices and mobile apps without a separate host reprocess. Detection and segmentation scores stay the same as before.

### Fixed

- **Sequenced validation images now match predictions for metrics scoring.** Studio stores ground truth as `(sequence_name, frame)` while the profiler keys predictions by the image file stem (`{sequence}_{frame}`). Scoring previously joined on `name` alone, so every frame of a sequence collapsed into one bucket and sequenced-only runs reported near-zero true positives even when inference covered the full set. Ground-truth names are now canonicalised to the file-stem form (with zero-padding normalised), so Cups-style hierarchical datasets score correctly end to end.

## [1.13.2] - 2026-07-27

### Fixed

- **CPU inference no longer leaves part of the machine idle at most depths.** The cores were divided evenly between the concurrent inferences and whatever did not divide exactly went unused — at 14 concurrent inferences on a 48-core machine that idled 12 cores, about a third of it, and measured 20% slower than 13. The leftover cores are now distributed, so every depth uses the whole machine and neighbouring depths can be compared fairly.

## [1.13.1] - 2026-07-27

### Changed

- **`--inference-depth` now accepts up to 16 concurrent inferences on a CPU, rather than silently capping at 8.** On a 48-core machine throughput was still climbing at the old limit, so the limit — not the hardware — was setting the ceiling. Automatic selection is unchanged on every current target; only an explicitly requested depth can go higher. The depth dialog in the terminal interface still offers up to 8; use the flag for more.

## [1.13.0] - 2026-07-27

### Fixed

- **TFLite throughput on a CPU now scales with the machine's core count.** TFLite ran a single inference at a time regardless of the hardware, so a bigger machine bought almost nothing — a 48-core host measured within 4% of an 8-core one on the same model. It now runs several inferences at once, as ONNX Runtime already did. Targets with their own measured tuning, such as the i.MX 95, are unchanged, as are NPU delegates that can only accept one inference at a time. `--inference-depth` still overrides the automatic choice.
- **A CPU run no longer reports an inference capacity far below the frame rate it just measured.** Where several inferences ran at once, the reported capacity counted only one of them, so a run could publish a ceiling several times lower than its own measured throughput. Accelerator runs are unaffected.

### Changed

- **The hardware options in the launch form are now named for the EC2 instance they run on.** `graviton-few`, `graviton-many`, `cpu-x86-few`, `cpu-x86-many`, and `cuda-x86` become `m8g-2xlarge`, `c8g-12xlarge`, `m7i-2xlarge`, `c7i-12xlarge`, and `g5-2xlarge`. The old names described the shape of a class rather than its hardware, so a published throughput number could not be attributed to a specific machine without consulting a separate table — and two classes of the same "size" on different processor generations were indistinguishable in a session label. The menu entries also now state the processor, vCPU count, and memory. Saved launch configurations that name an old class must be updated; the default option is unchanged and keeps its name.

### Added

- **Every cloud validation session now records the exact instance type and hardware specification it ran on, in its description.** A session reads, for example, `Cloud run on c8g.12xlarge (AWS Graviton4, 48 vCPU (48 physical cores, no SMT), 96 GiB instance RAM)`. Physical cores are stated separately from vCPUs because they differ by processor: 48 vCPUs are 48 cores on Graviton and 24 cores plus SMT on Intel, so two equally-sized options do not deliver equal throughput. Memory is labelled as the instance's total, which is deliberately larger than the memory the run's container is given — the smaller request is what stops two runs sharing one machine, and a run that shared a machine could not be timed reliably. A session is now self-describing: reading it later needs no lookup against a configuration that may since have changed.

## [1.11.2] - 2026-07-26

### Fixed

- **A cloud validation's published metrics now include the measured `timing.trace` section.** Runs launched from EdgeFirst Studio uploaded their trace and its charts but left the metrics document itself without the trace-derived block — the measured frame count, FPS summary, per-stage timing statistics, and the model's top kernels by total execution time. Its absence was easy to miss precisely because the charts were there. Runs started from the profiler's own dashboard, and re-validations of an existing session, already included it; a dispatched run now matches them. A run whose trace cannot be read fails with a clear message instead of quietly publishing metrics that disagree with the charts beside them.
- **A run whose system monitoring produced no samples now recovers CPU, memory, power, and temperature from its own trace when publishing to Studio.** This fallback already applied to dashboard runs and re-validations; cloud runs published without the telemetry even though the trace had recorded it. Runs that did collect live samples keep them unchanged.

## [1.11.1] - 2026-07-26

### Fixed

- **Cloud validation sessions now include the run's execution trace, and the charts and measured timing that depend on it.** A validation launched from EdgeFirst Studio wrote its trace file into a different directory than the one it published from, so no session ever received a trace. Without it a session showed no device execution-timing charts and no system-telemetry charts (CPU, memory, power, temperature), no per-stage overlap or worker-occupancy detail, and its throughput was reported on an estimated basis rather than measured from the run's own timing. Re-validating such a session reported the same estimate rather than real numbers. New runs now publish the full set. Sessions published before this release cannot be repaired — their traces were never uploaded — so re-run any whose timing you intend to compare or publish.
- **Re-running validation on a session no longer destroys that run's trace.** `validate --session-id <id> --reprocess` downloaded the original run's trace on top of the trace the current run was still writing, and when the session had no stored trace to fetch, deleted the current one outright. The downloaded trace is now kept under its own name, so a reprocess keeps both.
- **A re-validation now writes its results beside the session, not into `./results`.** `--reprocess` left `metrics.yaml` and the predictions file in the default output directory while the rest of the run's files went to the session's own directory, so a single run's artifacts ended up split across two places. An explicit `--output` still overrides this, as before.
- **`--output-owner` now applies to the directory a session run actually writes to.** It was reassigning ownership of the default output directory instead, leaving the run's real artifacts owned by the elevated user.

## [1.11.0] - 2026-07-25

### Added

- **Pick the hardware a cloud validation runs on, from a new Hardware menu in the launch form.** Cloud runs previously always used the same small shared-CPU instance. The launch form now offers a choice of dedicated machines — Graviton4 at 8 or 48 cores, Intel Sapphire Rapids at 8 or 48 cores, and an NVIDIA A10G GPU — alongside the existing cost-optimized default. Each option runs on one instance type and nothing else shares that machine, so throughput measured on it is comparable between runs and against other models, which the default is not: it runs on Fargate, where the underlying processor varies from run to run and is not recorded. GPU runs use the CUDA execution provider automatically; the GPU option serves ONNX models only, since there is no CUDA build for TFLite. The default is unchanged, so an existing launch that ignores the new menu behaves exactly as before.

### Changed

- **Cloud validation no longer runs on interruptible capacity.** Validation runs previously used discounted instances that AWS can reclaim mid-run. Because downloading the dataset is the most expensive part of a run, an interruption did not cost the remaining work — it cost the entire download again, wiping out the saving, and the restarted run's timing was indistinguishable from a genuinely slow model. Every queue that runs a validation is now dedicated capacity. Only the short pre-launch step that starts a run still uses discounted capacity, where an interruption costs a few seconds.

## [1.10.1] - 2026-07-25

### Added

- **Image load and decode is now reported as its own `capture` stage, and is often the real bottleneck.** Previously the time spent reading and JPEG/PNG-decoding each image was folded into `preprocess`, so it never appeared in the timing summary and the reported bottleneck was whichever compute stage came next. On a fast accelerator this is usually wrong: a 5000-image COCO run that reported `inference` as the bottleneck at 914 FPS was in fact capture-bound at 864 FPS, with preprocess itself overstated at 3.13 ms instead of 0.64 ms. Capture now appears in the console summary, `metrics.yaml`, and the published charts alongside the other stages.
- **New "what could this run without the decode bottleneck" figures.** The timing summary now reports `capture_bound` — whether image load and decode is what limits the run — plus `compute_bottleneck_stage` and `compute_bottleneck_fps`, the stage that would limit throughput if capture were free, and at what rate. This separates a dataset/codec limit from a model limit: a benchmark fed by JPEG files can be bound by the host's decoder while the accelerator has headroom to spare, and a deployed camera delivers frames already decoded at its own frame rate. The compute ceiling is reported as a named stage rather than an inference-only number, because with a heavy postprocess it is not always inference that binds next.

### Fixed

- **Cloud validation runs launched from EdgeFirst Studio now work.** Every run launched as a Studio app failed immediately with a JSON parsing error, because the Studio-provided server address was combined with the API path twice and the request reached the web front end instead of the API. Runs started this way now connect correctly.

## [1.10.0] - 2026-07-25

### Added

- **Re-run validation fully offline with the run's own trace via `--trace <file>`.** When re-validating an existing predictions file (`--predictions`), you can now hand the profiler the `trace.pftrace` the original run wrote next to it. The reprocessed results then carry the run's real measured timing — per-stage execution windows, worker concurrency, and throughput on a measured basis — plus the full device-timing and system-telemetry chart set, all without any Studio session. Previously only a Studio-connected re-validation could recover the trace (by downloading it back from the session); a local `--trace` now takes precedence over that download too. Passing a `--trace` path that doesn't exist is a clear error rather than a silent fall-back to estimated throughput.
- **Offline and re-validated runs no longer lose system telemetry or measured timing in `metrics.yaml`.** A re-validation with a trace available (local `--trace` or fetched from the session) now writes the same `system` block (CPU utilization, memory, power rails, temperatures) a live run records, recovered from the trace itself, plus a new `timing.trace` section with the measured frame count, FPS summary, per-stage timing statistics, and the top model kernels by total execution time. Live validated runs also gain the `timing.trace` section, and pick up the trace's system telemetry as a fallback if live system sampling produced nothing.
- **The `report` command now works.** `edgefirst-profiler report <trace.pftrace>` prints a full summary of a recorded run — pipeline configuration, frame count, end-to-end latency, FPS, steady-state per-stage timing, top kernels, system telemetry, queue statistics, and the worker-concurrency verdict table. Pass `--json` or `--yaml` for a machine-readable report instead: the same `system` and `timing` sections as the standard metrics document, so trace reports are directly comparable with any validation run's published metrics. Previously this command printed a "not yet implemented" placeholder.

- **Validation now runs inside the profiler — no separate step or Studio round-trip.** `validate` can now compute accuracy and performance metrics itself, giving you full COCO detection and segmentation results (with per-class breakdowns) directly from a run, including fully offline with no Studio session. Previously the profiler only produced predictions and a separate service computed the metrics.
- **New `--validation` modes: `off`, `after`, and `during`.** `after` computes metrics once the run finishes, keeping them off the measured hot path; `during` evaluates as the pipeline runs; `off` skips validation and only profiles. The mode defaults automatically based on whether a ground-truth source is available.
- **Re-run validation on an existing predictions set with `--predictions <file>`.** Evaluate a previously produced predictions file against ground truth without re-running the model — useful when iterating on a model converter or re-checking results.
- **Validated Studio sessions now show their metrics directly.** When you validate a Studio session, its accuracy and timing metrics are published to the session without the separate validator step for that session.
- **Offline runs write `metrics.yaml`** and print a readable console summary — detection and segmentation metric tables, per-threshold precision/recall/F1, dropped-row warnings, and the validation wall-clock — so you get the full picture without Studio.
- **Validation result charts are now published straight to the Studio session.** Detection and segmentation accuracy charts (per-class precision/recall/F1, PR curves, mAP breakdowns), a deployment classification breakdown, and inline timing/throughput charts are now produced by the profiler itself and published directly to the session — the same charts a separate validation step used to produce.
- **Validated runs now also publish device-timing and system-telemetry charts, and re-running validation reproduces the full set.** Alongside the accuracy and timing charts, a validated run now publishes device execution-timing charts from the run's trace — per-stage overlap, inference sub-phase breakdowns, and per-operation timing — plus system-telemetry charts for CPU utilization, memory use, power draw, and temperature over the run. Re-running validation on an existing predictions set (`--predictions`) now fetches the original run's trace and reproduces this same complete set of charts on the session, so a reprocessed session shows the same charts as the live run instead of only its metrics.
- **Runs now report real per-stage worker concurrency instead of a configured guess.** The profiler measures how busy each pipeline stage's workers actually are and how full the queues between stages get, then flags each stage as over-provisioned (idle workers, empty inbound queue) or under-provisioned (workers saturated, queue backing up and holding back throughput). This shows up as a new `Pipeline Worker Concurrency` table in the console summary, a `timing.concurrency` block in `metrics.yaml`, and two new published charts — a queue-depth timeline and per-stage worker occupancy. Throughput is now always derived from the run's own measured execution timing rather than falling back to an assumed-linear estimate whenever real timing is available.
- **Copy the Studio validation link from the profiler dashboard with `c`.** While the "Profiling Complete" popup is showing a published run's Studio link, pressing `c` copies it straight to the system clipboard, so you don't have to select and copy the on-screen text by hand.
- **SAHI tiled inference for detecting small objects, with `--sahi` (CLI) or `[t]` (dashboard).** Detection models can now run each image as a grid of overlapping tiles instead of one letterboxed frame, then merge the per-tile detections back into full-image coordinates — improving recall on small objects at the cost of extra inference per image. Enable it with `--sahi` on the CLI, or toggle tiling on/off with `t` in the dashboard's launch modal before starting a run (shown as `Tiling: on/off`). Tile overlap and the per-tile confidence threshold are read from the model's own metadata when present (falling back to a 20% overlap and a 0.05 confidence threshold), and an explicit `--conf` set to any non-default value takes precedence. SAHI is detection-only — running it against a segmentation model fails fast with a clear error. Runs using SAHI record additional per-image metrics (tile count, overlap, end-to-end and merge timing) in the predictions Parquet output and, when validating, a new `sahi` block in `metrics.yaml` summarizing tile counts, frame e2e/merge latency, and mean per-tile preprocess/inference/postprocess timing across the run.
- **Publish a finished run's results to EdgeFirst Studio without re-running the model, with the new `publish` command.** Point it at files a run already produced — `--predictions <parquet>`, plus optionally `--metrics <file>`, `--charts-dir <dir>`, and `--trace <file>` — and it creates a validation session (`--training-session`, `--artifact`, `--name`) and uploads them. This separates profiling from publishing: measure on the target device, then publish from wherever the files ended up, on whatever machine has Studio credentials. Omitting `--metrics` uploads the predictions and leaves the session awaiting accuracy, which a host fills in afterwards with `validate --predictions <parquet> --session-id <id> --ground-truth <gt>`. That two-step route is what segmentation runs need on memory-constrained devices, where evaluating mask accuracy on-device runs out of memory even though the device writes the predictions file fine. Passing `--session <id>` publishes into an existing session instead of creating one, preserving its `v-XXXX` id, so metrics and charts can be backfilled onto an already-published session without disturbing its predictions. For scripting, `publish` prints one status line per outcome — `session-created <id>` before any upload begins, then `session-published <id> <url>`, `session-uploaded <id> <url>` when only predictions were sent, or `session-denied <dataset-id>` when the Studio project is read-only — so a caller can tell a read-only project apart from a mistyped flag or an older binary, which otherwise all fail the same way.
- **Reprocess a validation session's own predictions with the new `--reprocess` flag, without a local predictions file.** `validate --session-id <id> --reprocess` re-evaluates a session whose predictions were already uploaded to Studio, fetching that predictions file from the session instead of requiring a local `--predictions <parquet>` copy. This is for re-scoring a session — for example after a ground-truth correction — from a machine that never had the original predictions file on disk. Bare `--session-id` without `--reprocess` is unchanged and still runs the full validation (downloading the model and dataset and re-running inference).
- **Authenticate with an explicit token and Studio URL, with the new `--token`/`--url` flags.** Connect to EdgeFirst Studio using an already-issued bearer token and server address instead of a saved login — useful in CI jobs and other automated environments with no interactive session to log in from. Both can also be set via the `TOKEN`/`URL` environment variables, and take precedence over a saved login when both are supplied together.
- **Start a cloud profiling or validation run with the new `dispatch` command.** Point it at a training session and one of its model artifacts (`--training-session`, `--artifact`) and it creates the validation session, picks the cloud machine matching the model's format and the compute class you asked for (`--instance-class`, currently `default`), starts the run there, and exits — so the session link comes back in seconds instead of after the machine has finished starting up. Point it at an existing session instead (`--session-id`) and it re-scores that session's predictions without creating a new one. A model format with no cloud machine behind it (`.hef`, `.engine`) or an unrecognized compute class is rejected before anything is created, so a mistyped launch leaves no half-started session and costs no compute time; if a run it just created cannot be started at all, that session is marked with the failure rather than left waiting forever — while a session you pointed it at with `--session-id` is left untouched, since a launch that never started says nothing about results already published there. Like `publish`, it prints one status line per outcome — `session-created <id>` before the run is started, then `session-dispatched <id> <app> <job-id>` — so a script can record the session even when the launch fails afterwards. Every option can also come from the environment (`VALIDATION_SESSION_ID`, `TRAINING_SESSION_ID`, `ARTIFACT_NAME`, `INSTANCE_CLASS`), which is how a launch from Studio supplies them. Cloud timings on the default compute class are not benchmark-grade — that queue may run on shared, interruptible capacity, so its accuracy metrics are trustworthy but its throughput numbers are not comparable between runs.

### Changed

- **New libraries support the profiler and lay the groundwork for a Mobile SDK — native iOS and Android editions are now on the roadmap.** No effect on the CLI's behavior, output, or metrics.
- **Dependencies updated to their latest releases.** EdgeFirst HAL to 0.27 (which supplies the tiling API SAHI builds on) and the NXP Ara-2 backend (`ara2`) to 0.15 in lockstep — 0.15 is the 0.27-family release; the older 0.13 pulled an incompatible tensor stack. EdgeFirst Studio client to 2.12 (dataset APIs now accept an optional version tag; the profiler passes `None` to fetch HEAD, unchanged behavior), plus routine `cargo update` refreshes across the rest of the tree.

### Fixed

- **The Studio validation link is now clickable and no longer gets cut off.** The `View details:` link a CLI run prints after publishing now renders as a real clickable hyperlink in terminals that support it (falling back to plain text elsewhere), and the same link in the dashboard's completion popup no longer gets truncated for long URLs — the popup now widens to fit the full address instead of clipping it.
- **Validating against a training session with an explicit `--validation after` or `during` no longer fails.** `validate --training-session <id>` supplies its own ground truth (the training session's validation split), but passing `--validation after` or `--validation during` explicitly was rejected as if no ground-truth source were available. It's now accepted, the same as `--session-id` and `--ground-truth`.
- **Copying the Studio link with `c` now actually works on Linux.** On a Linux desktop (X11/Wayland), pressing `c` in the completion popup appeared to copy the link, but the clipboard contents were lost immediately afterward because nothing kept the clipboard open. The copied link now persists so it can be pasted elsewhere. macOS and Windows were unaffected.

## [1.9.0] - 2026-07-10

### Removed

- **The non-functional `--json` flag on `validate` has been removed.** It was accepted but had no effect — no JSON report was ever produced. Passing it now fails with an unknown-argument error; remove it from scripts. A machine-readable report may return in a future release as a properly implemented feature.

### Fixed

- **Incomplete cached validation datasets are now detected and re-downloaded.** The profiler previously skipped dataset downloads whenever any images were present in the cache, so a partial download (or an outdated copy from before hierarchical sequence folders were fully supported) could leave validation runs profiling only a handful of images. Before skipping a download, the profiler now compares the number of val images Studio reports for the dataset against a recursive count of cached images and re-downloads when they do not match.

### Changed

- **Skipped frames and other warnings now appear on the console by default.** `validate` previously wrote warnings (corrupt images, decoder errors, frame loss) only to `<output>/profiler.log` unless `RUST_LOG` was set, so a run could silently skip frames with nothing on screen. Warnings now print to stderr by default, and the `-v`/`-vv`/`-vvv` flags — previously accepted but non-functional — now raise the console verbosity to info/debug/trace. An explicit `RUST_LOG` still takes precedence.

- **Model-only runs (`validate --model` without `--images`) now produce the same rich output as the dashboard's benchmark.** The CLI and TUI now share one benchmark implementation, so a model-only CLI run gains a live progress bar, system telemetry (CPU/memory/thermal/power) in the trace, and a full device trace with per-iteration inference sub-phases (bind/compute/extract), Neutron per-tick breakdowns, and ONNX Runtime per-node profiling — previously these were only produced by the dashboard. TFLite model-only runs now capture Neutron profiling automatically, matching full-pipeline behavior; other backends capture per-layer profiling only when `--layer-profile` is passed.

## [1.8.2] - 2026-07-03

### Fixed

- **The Left arrow now goes up a directory in the dashboard's Files tab.** It previously did nothing there, even though it works as a "back" key in the Studio tab; the Files tab only responded to Backspace. Left and Backspace now both move up a directory, so navigation is consistent across tabs.
- **A clearer error when the TFLite runtime library can't be found.** A TFLite run that cannot locate the TensorFlow Lite runtime now explains that the native `libtensorflow-lite.so` is required — not the Python `tflite`/`tflite_runtime` package, which is why installing those appeared to do nothing — and points you to set `TFLITE_LIBRARY_PATH` to the library (the prebuilt container images already bundle it). Previously the failure was a bare "Failed to load TFLite library" with no guidance.
- **Running out of disk space while writing the trace is now reported instead of passing silently.** Trace writes were best-effort, so a full disk could quietly truncate the trace with no error and the run could appear to stall. The profiler now reports a clear "ran out of disk space" message the first time a trace write fails and stops writing the trace, rather than repeatedly retrying a full disk.
- **A failed connection to the NXP Ara240 NPU proxy now always explains that elevated privileges are usually needed.** Connecting to the proxy commonly fails because it requires elevated access while `ara2.service` is running; the error now says so — suggesting `sudo` or adding your user to the `ara2`/`render` group — whatever the underlying message was. Previously this hint only appeared when the system reported an explicit "permission denied", so a generic "connection refused" left the real cause unexplained.

### Changed

- **The Studio model explorer lists only recognized model files.** A training session's artifact list in the dashboard now shows just the recognized model formats (ONNX, TFLite, DVM, Hailo, TensorRT), hiding label files, archives, and other non-model artifacts. Previously you could select one of those and start a run, which downloaded the dataset and model assets — and even uploaded to Studio — before failing.
- **Clearer guidance when a read-only or Sample Project can't host a validation session.** The dashboard dialog now explains that you can still run the model locally to see its on-device performance without publishing (the "Continue profiling-only" choice), and that publishing results requires creating your own project. Previously it only stated that permission was denied and suggested copying the dataset, leaving the run-locally option unclear.
- **CUDA inference timing is now measured on the GPU's own clock.** On Linux, the per-frame run time for a model using the CUDA execution provider is now measured with the GPU's own clock instead of the host clock, removing host scheduling jitter from the reported number. This only affects the precision of the measurement — a run can still include an implicit data transfer, as before — and falls back to the previous host-clock measurement automatically if the GPU clock is unavailable.
- **CPU-only TFLite runs now show a `compute` phase instead of `invoke`.** Models run with no delegate or with the XNNPACK delegate — genuinely on the CPU, with no NPU hand-off — now label their inference phase `compute` in the trace and in `report` output, matching the label already used for CPU ONNX Runtime runs. Runs using an NPU or other external TFLite delegate are unaffected and still show `invoke`.

## [1.8.1] - 2026-06-27

### Added

- **A `--serialize-core` flag on `validate` for clean per-stage latency runs.** This is the command-line equivalent of the dashboard's **s** launch shortcut: it runs every core pipeline stage one frame at a time (no overlap), giving contention-free per-frame latency to compare against the overlapped, throughput-oriented default run. Image decode stays concurrent, and any explicit `--preprocess-depth` / `--inference-depth` / `--postprocess-depth` / `--mask-depth` you also pass takes precedence over the preset.

## [1.8.0] - 2026-06-27

### Added

- **A serialized-core latency preset in the launch dialog.** Press **s** in the dashboard's runtime launch dialog to run with every pipeline stage depth set to 1, so a single inference flows through with no overlap. This gives a clean per-stage latency measurement instead of the overlapped, throughput-oriented timing of the default **Enter** (Auto) launch. It joins the existing Auto and **c** Customize-depths options.
- **NXP Ara240 traces now show a per-layer breakdown of NPU compute time.** For models built with a recent converter (≥ 2.5.0), the NPU compute phase in the trace is split into one slice per layer, in execution order and named by layer (for example `model.22.dfl.Softmax`), so you can see which layers dominate the compute time rather than only its total. The split is an estimate of each layer's share of the measured compute time — the Ara240 reports no per-layer hardware timings — so treat it as relative guidance. Models from older converters show only the total, as before.

### Changed

- **`--model` is now rejected with a clear error when it cannot be used, instead of being silently ignored or misread.** Passing `--model <path>` together with `--session-id` did nothing (the validation session defines its own model); passing a local file path with `--training-session` — where `--model` selects a Studio artifact *by name* — failed later with a confusing "artifact not found". Both combinations now fail fast with an explanatory message. Validating a local model still works with `--model` on its own.

### Removed

- **The persistent CoreML compile cache.** macOS CoreML runs no longer keep a compiled-model cache on disk. The cache could grow without bound, and could serve a stale compiled model after a model file changed in place (for example a re-export or an in-place fix) — so a corrected model sometimes still failed to load. The model is now compiled fresh each run; this one-time compile happens during session setup and does not affect measured inference timings.

## [1.7.0] - 2026-06-25

### Added

- **Power monitoring on Linux devices with a supported power sensor.** Boards with an on-board power monitor now report live power draw on Linux, where the gauges previously always read zero. Each rail is shown under its real name — for example an NVIDIA Jetson's board-input rail and its per-component breakdown — and the session report now includes a board-power line. On targets with no supported sensor, power is reported as unavailable (with a one-time note) rather than shown as a row of zeros.
- **More temperature sensors are reported on Linux.** Sensors exposed only through the hwmon interface — such as the Raspberry Pi 5's RP1 controller and an i.MX95 on-board I3C sensor — are now captured alongside the standard thermal zones, so the temperature readout reflects more of what the board actually measures.

### Changed

- **Power meters now reflect the sensors the device actually has.** The profiler shows a power meter only for each rail it can detect: the CPU/GPU/ANE/DRAM meters on Apple Silicon, and the real board rails on Linux. Devices with no power sensor show no power meters at all, instead of four meters pinned at 0 W.
- **CPU inference runs now report a compute phase for more accurate throughput modeling.** When a model runs on the CPU, Studio can now derive a true compute-bound throughput estimate from the timing breakdown. Accelerator runs (such as Apple CoreML or NVIDIA CUDA) are unaffected.
- **`validate --training-session` now creates and publishes a Studio validation session by default.** Running `edgefirst-profiler validate --training-session t-XXX --model <artifact>` (without a `--session-id`) now creates the validation session, launches the validator, and publishes results to Studio — the same flow the interactive TUI performs — instead of only profiling the model locally. Pass `--no-publish` to keep the previous profile-only behavior (no session created; results written to disk). On read-only/public projects, where a session cannot be created, the run automatically falls back to a local profiling run.

### Fixed

- **Board power is no longer over-reported on devices with a multi-rail power monitor.** On hardware that exposes a board-total rail alongside its per-component rails (such as the NVIDIA Jetson Orin Nano), the total was added to its own components and to unrelated diagnostic channels, inflating the figure several-fold (a measured ~6.7 W board reported as ~29 W). Board power is now counted once, with its true per-rail breakdown.
- **macOS per-component power readings no longer spike to impossible values.** On Apple Silicon the CPU, memory, and Neural Engine power gauges could briefly report wildly high values (thousands of watts) because those sensors update less often than the GPU. Each gauge is now scaled correctly however frequently its sensor reports, including the very first reading.
- **Placeholder temperatures no longer skew the reported average.** On some NXP i.MX95 boards, PMIC thermal zones report a fixed 105 °C when not actively sensing; these are now excluded so the average temperature reflects the real die temperature rather than being inflated by the placeholder.

## [1.6.2] - 2026-06-24

### Added

- **Output files are owned by your user automatically in Docker.** When the profiler runs elevated (the Docker root default, or under sudo) and you bind-mount a working directory, results are reassigned to that directory's owner automatically — no `--output-owner` needed. The explicit `--output-owner` / `EDGEFIRST_OUTPUT_OWNER` still overrides.

### Changed

- **Validation now decodes boxes with multi-label accuracy by default.** Validation and local-prediction runs — any run that scores a model against a dataset of images — now emit one detection candidate per class above the confidence threshold per anchor, matching the Ultralytics `val multi_label=True` decode that COCO mAP evaluation expects, instead of collapsing each anchor to a single argmax class. The box DFL head also now always dequantizes per-channel when the model is per-channel quantized, rather than collapsing to a single per-tensor scale. Together these recover a systematic accuracy delta versus the reference validator — measured **+0.56 pp box / +0.45 pp mask mAP** on COCO val2017 (yolov8n-seg) and up to **~1.6–4.7 pp INT8 mAP** on per-channel-quantized yolo26 box heads. Throughput and model-only profiling are unaffected: they stay on the single-class argmax decode so latency and FPS numbers are never inflated by the extra per-class candidates.
- **Container images run as root by default.** The Docker images now default to the root user, so NPU/GPU device access and real-time scheduling work without passing `--user root`. To run unprivileged instead, pass `--user "$(id -u):$(id -g)"`.

### Fixed

- **Validation no longer appears to hang when a device cannot run a model.** If an accelerator rejects every inference (for example a firmware or driver mismatch on an embedded NPU), the run now stops promptly and reports the underlying device error, instead of silently skipping every frame while the dashboard appears frozen.
- **No crash when offering privilege elevation in a minimal container.** In a container image without `sudo`, the profiler now skips the elevation offer and continues at normal scheduling priority, rather than failing to start the run.

## [1.6.1] - 2026-06-22

### Added

- **Pre-built container images for NXP NPUs and CPU TFLite.** Alongside the existing `onnx`, `cuda`, and `core` tags, the profiler now publishes three more on the GitHub Container Registry: **`tflite`** — CPU TFLite inference, multi-architecture (x86_64 + aarch64); **`imx95`** — NXP i.MX 95 Neutron NPU (arm64); and **`imx8mp`** — NXP i.MX 8M Plus VSI/Vivante NPU (arm64). The two NXP images bundle the vendor delegate and TFLite runtime, so accelerated on-target inference needs no local install — pull the image and map the NPU device (`--device /dev/neutron0` for i.MX 95, `--device /dev/galcore` for i.MX 8M Plus) plus the BSP DMA-heap. See DOCKER.md for the full run commands and required flags.
- **CUDA GPU profiling on NVIDIA Jetson.** The CUDA execution provider (`--provider cuda`) now runs on Linux aarch64 (Jetson / L4T), not only x86_64. The `cuda` container image is correspondingly multi-architecture: x86_64 for discrete NVIDIA GPUs and aarch64 for Jetson (JetPack 6.2, CUDA 12.6); on Jetson, run it with `--runtime nvidia` and the container picks up the Tegra driver automatically. Orin-class devices can now measure GPU inference the same way desktop GPUs do.
- **Validation sessions now record the full machine identity — platform, processor, accelerator, and architecture.** When the profiler creates an EdgeFirst Studio validation session, the session description now spells out the hardware the run happened on across four levels: the **platform** (the productized board or system-on-module and its vendor — for example *NXP FRDM-IMX95-PRO*, *Toradex Verdin iMX95 SOM*, *PHYTEC phyFLEX-i.MX 95*, *Raspberry Pi 5*, or an x86 workstation identified by its motherboard and BIOS), the **processor** (the SoC or CPU with its core type and memory), the **accelerator** that actually ran the model (with live detail such as the Hailo device architecture and firmware version, the NVIDIA GPU model with driver and compute capability, or the Jetson L4T release), and the **architecture**. Boards that share a processor but come from different vendors — the various i.MX 95 development boards, for instance — are now told apart both in the session description and in the session name, which gains a board token (for example `…-verdin-imx95-neutron` versus `…-phyflex-imx95-neutron`). If a hardware-query tool such as `nvidia-smi` or `hailortcli` is not present, the profiler falls back to a generic label and the run is otherwise unaffected.
- **`system-info` subcommand.** Run `edgefirst-profiler system-info` to print how the current machine will be identified — its architecture, processor, accelerator, and platform, plus the session name it would produce — then exit. It loads no inference runtime, so it is a fast way to confirm a host's identity before starting a validation. Pass a model filename (for example `system-info model.hailo8l.hef`) to also see the accelerator and runtime that model would use.
- **Sudo retry after privilege failures on embedded Linux.** When a profiling run fails because the account lacks the privileges needed for NPU or GPU zero-copy access (for example a Kinara Ara240 connection refused for permissions while `ara2.service` is running), the dashboard now explains that elevated privileges are required and offers to re-run the run under `sudo`. If passwordless sudo is not configured, you are prompted for your password first; trace and prediction files are handed back to your user afterward so the EdgeFirst Studio upload still works.
- **Privilege diagnostics in `profiler.log`.** Each run now records whether it had the privileges it needed — the user it ran as, whether it was elevated via sudo, and whether inference obtained real-time scheduling priority or fell back to normal priority. This makes it easy to confirm from the log alone that an elevated retry took effect on targets such as the Raspberry Pi 5.
- **Elevation prompt before runs that can't get real-time scheduling.** On Linux targets where real-time inference scheduling requires elevation (typical on Raspberry Pi), the TUI now asks **before validation starts** whether to run under sudo — for lower and more consistent inter-inference latency — or to continue at normal priority. Passwordless sudo skips the password prompt after you choose “Run with sudo”.
- **`--output-owner` / `EDGEFIRST_OUTPUT_OWNER`.** When the profiler runs elevated, it can hand ownership of the output directory back to a target user (`uid:gid` or username) once results are written — applied automatically when the TUI re-runs under sudo, and available for Docker or root workflows so generated traces and predictions are never left owned by root.

### Fixed

- **Ara240 proxy connection failures now mention when sudo may be required.** If connecting to the Ara240 proxy is denied for permission reasons while `ara2.service` is running, the error message now states that elevated privileges are likely needed instead of implying the service is down.
- **`--max-det` now actually limits the number of detections per image.** The flag was being ignored: every validation run capped detections at the decoder's built-in default of 300 regardless of the value supplied, so lowering or raising `--max-det` had no effect on the results. The configured value is now applied as the post-NMS detection cap as documented (300 still being the default, matching the COCO evaluation protocol).
- **Hierarchical validation datasets are now fully profiled.** Datasets whose images live in sequence subfolders (not only at the dataset root) are now walked recursively, so every downloaded image is processed. Previously only top-level image files were picked up, which could make Studio validation metrics report far fewer images than the dataset actually contains.
- **A model that declares segmentation but produces no masks is now flagged instead of failing silently.** When a model's own metadata declares its task as segmentation but the profiler cannot actually produce masks from it (the model has no mask/prototype output), the profiler now prints a clear error explaining that segmentation was declared but cannot be produced, and surfaces the same notice to EdgeFirst Studio. Previously the run completed with an all-empty mask column and no explanation. The check is driven entirely by the model's declared task — the model or session name has no bearing on it. Detection and latency results are still produced and remain valid; only the segmentation masks are unavailable.
- **Mask materialization failures are no longer swallowed.** If building masks fails for some frames during a segmentation run, the profiler now reports how many frames were affected at the end of the run (and to EdgeFirst Studio) instead of quietly emitting empty masks for them. The run still completes with results for every frame.

## [1.6.0] - 2026-06-19

### Added

- **Docker images.** `edgefirst-profiler` now **also** ships as pre-built container images on the GitHub Container Registry, alongside the existing install script and release binaries — `docker pull ghcr.io/edgefirstai/profiler-cli:onnx` and run, with no Rust toolchain or local install required. Three runtimes publish as separate tags: **`onnx`** (CPU ONNX Runtime — also the default `latest`), **`cuda`** (NVIDIA GPU via the CUDA execution provider), and **`core`** (the bare binary, as a base image for bringing your own runtime). The `onnx` and `core` tags are multi-architecture (x86_64 + aarch64); `cuda` ships for x86_64. Mount a volume at `/config` to persist the decode cache and your EdgeFirst Studio login across runs.
- **`--mask-depth N` — parallelize segmentation mask materialization.** The Materialize Masks stage (build each detection's mask from the prototype tensor, then PNG-encode it) previously ran single-threaded and is the throughput gate for segmentation models — frames materialize one at a time even when the accelerator already has the next result ready. It now fans out across `N` parallel CPU workers, each materializing a different frame concurrently. The default (`0`) auto-selects 2 workers (capped from the host core count); detection-only models ignore the flag and keep a single pass-through worker (no masks to build). The launch-time **Customize pipeline depths** dialog gains a matching **Mask** slider, and the live dashboard and Perfetto trace now report the Materialize Masks stage's effective worker count so its per-stage utilization is shown correctly.

### Changed

- **ONNX CPU profiling is dramatically faster on multi-core machines.** The profiler now automatically balances inference and image-decoding work across the available CPU cores instead of letting every inference session contend for all of them. On a 48-core AWS Graviton4 instance, `yolov8n-seg` validation rose from 17.5 to 94 FPS (and `yolov5n` to 132 FPS) with no configuration changes. The per-session thread split can be overridden with the `EDGEFIRST_ORT_INTRA_THREADS` / `EDGEFIRST_ORT_INTER_THREADS` environment variables, and Arm BF16 fast-math can be turned off with `EDGEFIRST_ORT_BF16_FASTMATH=0`.
- **Faster image pre-processing via the updated EdgeFirst HAL.** This release moves to EdgeFirst HAL 0.25, which speeds up CPU-side image conversion on the file-load → model-input path and tightens its worst-case latency. On macOS the pre-processing stage now runs its GPU work across multiple threads in parallel — a multi-thread `--preprocess-depth` run on Apple Silicon previously serialized every thread on a single shared graphics context, so raising the depth now actually improves pre-processing throughput. Measurements, predictions, and pipeline behaviour are otherwise unchanged on every platform.

## [1.5.1] - 2026-06-16

### Added

- **`--list-models` flag for `validate`.** When `--training-session` is given without `--model`, the CLI now prints every available artifact for that training session and exits instead of silently auto-selecting the first `.onnx` file. The same listing can be requested explicitly at any time with `--list-models`. Re-run with `--model <artifact-name>` to proceed.
- **Custom images with `--session-id` now work.** Passing `--images <dir>` alongside `--session-id` overrides the session dataset for profiling. Validation is disabled automatically in this case (equivalent to `--no-validate`) because the custom images have no ground-truth annotations tied to the session; a warning is printed explaining the forced flag.

### Changed

- **Validator launch failures are now surfaced.** When the EdgeFirst Validator cannot be launched after a profiling run (for example, due to a permission error on the session), the CLI prints an actionable warning and suggests re-running with `--no-validate` to upload results without triggering analysis. Previously the failure was silent.

## [1.5.0] - 2026-06-16

### Added

- **TUI: launch-time "Customize pipeline depths" dialog.** Every run (F4 Start, Studio Validate, local profiling) now opens a launch modal — for ONNX it also picks the execution provider — offering `Enter` to launch with **Auto** depths or `c` to customize. The dialog's four sliders (Capture, Preprocess, Inference, Postprocess) each default to **Auto** and show the value Auto will resolve to for the selected model, runtime, and host; pinning `1-8` is equivalent to passing `--<stage>-depth N`. It warns when a platform limit holds a stage to single-thread concurrency (CPU staging, or the i.MX 8M Plus VxDelegate / i.MX 95 Neutron single-bind delegates). Launching with Auto behaves identically to a CLI run with no depth flags on every host, so a TUI run and the equivalent CLI command produce matching results.
- `--preprocess-depth N` — run the pre-processing stage across N parallel GPU image processor threads. The default (`0`) auto-selects: 4 threads in zero-copy mode, 1 thread in CPU staging mode. Detection results are unchanged; the pipeline is order-independent end to end.
- `--postprocess-depth N` — run the model decoder (DFL + NMS) stage across N parallel threads. The default (`0`) auto-selects based on available CPU cores. On fast NPUs a single post-processing thread limits overall throughput.
- **Per-frame identity on every stage span.** Each pipeline-stage trace slice now carries the `image_name` and `frame_id` it processed, so a slow frame can be attributed to a specific image and its per-stage chain reconstructed.
- **`frame_e2e` per-frame latency marker.** A trace event emitted when each frame's result is ready, carrying `image_name`, `frame_id`, and the frame's end-to-end work-time (`e2e_us`, the sum of its own stage durations).
- **`pipeline_config` trace event.** Each Perfetto trace now opens with a record of the full pipeline geometry — the slot count and concurrency for each stage — so the trace is self-contained and post-processing tools can derive expected FPS and per-stage utilization without reference to a separate copy of the CLI output.
- **Parquet latency columns** — `capture_ms` (file load + image-codec decode), `e2e_ms` (per-frame work-time latency), and `emit_ts_ns` (absolute wall-clock of result emission, for realized FPS) alongside the existing per-stage `timing` struct.
- **TFLite delegate selection dialog.** When running a TFLite model on i.MX 95 or i.MX 8M Plus, a delegate selection dialog now appears at launch — analogous to the ONNX execution-provider modal. Pick the NPU delegate explicitly (Neutron, VX, or CPU/XNNPACK) rather than relying on auto-selection. Models that require the Neutron delegate skip the general dialog and go straight to a Neutron-specific picker.
- **NXP i.MX 95 Neutron: multi-slot inference in CPU-staging mode.** When the kernel DMA-BUF zero-copy patch is absent (e.g. on NXP phytec boards, or when `NEUTRON_ENABLE_ZERO_COPY=0`), the Neutron backend now runs up to 4 independent inference slots in parallel instead of serializing to a single slot. Measured: ~73 FPS at depth 1 rising to ~97 FPS at the auto default of depth 4, with diminishing gains beyond. The launch dialog reflects the active mode and its Auto values.

### Changed

- **Auto inference depth is now tuned per platform.** Leaving inference depth on Auto (the default, or the launch dialog's Auto slider) now picks the value measured fastest for the detected board and runtime instead of a flat 2. The standout is **NXP Ara240 (i.MX 95): throughput roughly doubles at default settings — ~100 → ~200 FPS**. macOS with the CoreML GPU provider gains ~11% (~427 → ~476 FPS), and Raspberry Pi 5 Hailo-8L runs at its accelerator's full depth. Jetson Orin Nano with TensorRT also requests the device's full slot count (the GPU sustains ~357 FPS in MAXN_SUPER), and the offline-image benchmark now keeps those slots fed (see the Jetson throughput entry below). i.MX 95 Neutron and i.MX 8M Plus VX are unchanged (their delegates run one inference at a time). Passing `--inference-depth N`, or pinning the dialog slider, always overrides the Auto value. Per-platform figures are tabulated in the README and `ARCHITECTURE.md`.
- Validation throughput on NXP Ara240 (i.MX95) roughly doubles at default settings: yolov8n on COCO-5K goes from ~118 FPS to ~227 FPS, against a 248 FPS inference-only device ceiling.
- **Much faster TensorRT inference on the Jetson Orin Nano.** End-to-end throughput roughly doubles — to ~277 FPS (YOLOv5n at 640×640, MAXN_SUPER), up from ~150 FPS previously bottlenecked on CPU image decoding. Image capture and pre-processing now run in parallel with inference, and detection outputs are read straight from GPU memory instead of being copied back to the host first. Detection accuracy is unchanged, and runs fall back automatically on hardware without the required GPU memory support.
- **Capture stage renamed.** The file-load + JPEG/PNG decode stage is now named `capture` (was `decode`), distinct from the model-output `model_decode` (NMS + mask decode). The name extends naturally to live-camera capture, where codec time is part of capture. The unused `color_convert` stage is removed — that work is folded into `preprocess`.
- **Latency is reported as per-frame work-time**, not the capture→result wall sojourn. In offline batch the capture workers race ahead of the inference bottleneck, so sojourn balloons with queue backlog (Little's law) and overstates per-image cost; work-time is the stable path latency and matches the report's end-to-end figure. Glass-to-glass sojourn becomes the meaningful number with live-camera capture (documented in `ARCHITECTURE.md`).
- **Breaking:** `--pipeline-depth` renamed to `--inference-depth`; controls the number of concurrent in-flight inference slots. The default (`0`) auto-selects per backend at engine creation; pass an explicit value to override.
- **Breaking:** `--decode-threads` renamed to `--capture-depth`; controls capture stage parallelism (image load + decode). The default (`0`) auto-selects based on available CPU cores. Explicit values are honored unchanged.
- The F4 Pipeline Stages table now reflects actual per-stage parallelism when computing utilization, keeping the bottleneck indicator accurate with the new fan-out.
- **NXP Ara240 auto inference depth raised to 8.** At depth 8, all NPU inference slots stay in flight simultaneously, reaching the device throughput ceiling: ≈194 FPS for YOLOv5n and ≈249 FPS for YOLOv8n at 640×640 on i.MX 95. Passing `--inference-depth N` overrides the Auto value.
- **ONNX CUDA on Linux x86_64 now auto-selects inference depth 4 and preprocess depth 1.** Each additional ORT inference slot overlaps GPU execution with host staging, peaking at depth 4. A single preprocess thread avoids CPU contention with CUDA kernel dispatch. Measured on an RTX 4060 with yolov8n fp16 at 640×640: ≈352 → ≈447 FPS (+27%) over the previous generic defaults. The dialog shows the selected values when Auto is active.
- **CUDA OpenGL interop (zero-copy GPU input path) is now opt-in on x86_64 Linux.** CPU staging is used by default because it is faster on discrete GPUs — the GL→CUDA map step serializes against inference kernel dispatch, while the PCIe DMA path runs independently: measured 347 FPS (CPU staging) vs 238 FPS (GL interop) on an RTX 4060. Set `EDGEFIRST_ENABLE_CUDA_ZEROCOPY=1` to re-enable it for benchmarking or bandwidth-constrained targets where the path was originally intended to help. The previous `EDGEFIRST_DISABLE_CUDA_ZEROCOPY` env var no longer has any effect.
- **Inference dispatch threads now run at elevated scheduling priority.** On macOS, the threads driving device inference are raised to `USER_INTERACTIVE` QoS, biasing them onto performance cores — measured ~+13% throughput on Apple Silicon with the CoreML ANE provider. On Linux, they request `SCHED_FIFO` at a modest real-time priority to bound the idle gap between consecutive device executions when capture-stage CPU decoding competes for cores; the fallback to normal scheduling is silent on systems without the required permissions.

### Fixed

- **NXP i.MX 95 Neutron: clean fallback on boards without the kernel zero-copy patch.** Previously, loading a Neutron model on a board where the DMA-BUF zero-copy driver is not installed caused the profiler to crash immediately on the first frame (the delegate allocated NULL-backed tensors, resulting in a segfault). The profiler now probes DMA-BUF availability immediately after delegate setup; if the probe fails it rebuilds the interpreter in CPU-staging mode and continues normally. Verified on i.MX 95 phytec (no kernel patch → CPU-staging fallback at ~79 FPS) and i.MX 95 pro (patched → zero-copy at ~84 FPS).

## [1.4.0] - 2026-06-11

### Added

- F4 Profiler dashboard now shows a `Setup:` timer next to the elapsed clock, covering model load and warmup. The timer ticks while the engine loads and warms up, then freezes when the first measured frame completes — the same instant the main `Elapsed:` clock starts. The two readouts make it obvious how much of a session was spent preparing versus measuring, and the final on-screen elapsed time now matches the reported total instead of appearing to "rewind" when load/warmup time was subtracted at completion.
- Perfetto traces from multi-slot ONNX runs now place the `ort.bind` / `ort.run` / `ort.extract` device slices at their true wall-clock positions, on one track per inference slot (`ort.run.slot0`, `ort.run.slot1`, …). Overlapping inferences render as real cross-track overlap, and the device timeline ends when the run actually ended. Previously the three durations were packed back-to-back on a single shared track, which with overlapping slots extended the device timeline well past the end of the run (e.g. ~77 s of device slices for a 42 s CPU run). Backends that only report device-side durations without host start times (Ara240, Hailo, TFLite) keep the packed layout but per slot and anchored at each frame's inference start, so their tracks also stay within the real run span.
- V4L2 hardware JPEG decode is now supported on i.MX platforms. The hardware codec path is selected automatically when available, reducing decode latency and CPU load compared to the software decoder.

### Fixed

- The TUI no longer falls behind ultra-fast models. With execution providers sustaining several hundred FPS (e.g. CoreML ANE at ~730 FPS), the dashboard previously processed one progress event per ~100 ms redraw, so the progress bar and frame counter kept animating for several seconds after the run had actually finished. Terminal rendering is now capped at ~30 FPS independent of event arrival, progress events are drained in batches as they arrive, and per-frame statistics are recomputed once per redraw instead of once per frame — the display now tracks the backend in real time at any model speed (and key input latency improves from ~100 ms to ~33 ms).
- Validation runs now report the same `total_time_ms` semantics as inference-only runs: the span from first to last measured frame completion. Previously the validation path reported elapsed time including warmup, dataset prescan, and trace finalization, which inflated the figure relative to the FPS statistics computed over measured frames only.

## [1.3.2] - 2026-06-09

### Changed

- Updated to the latest EdgeFirst HAL library, bringing fixes and improvements to tensor view handling and the batch-tiling code path — the foundations that multi-frame decode and future batched-inference features build on. No change to measurements, predictions, or pipeline behaviour on any platform.

## [1.3.1] - 2026-06-08

### Added

- TensorRT validation now keeps two frames in flight by default — the GPU works on frame N while frame N+1 is being decoded and preprocessed on the CPU, matching the pipelined behaviour already available for ONNX Runtime and Ara240. The Perfetto trace gains `trt.h2d`, `trt.infer`, and `trt.d2h` per-frame timing tracks showing accurate GPU-side durations (measured with CUDA events rather than host-side wall clock, so pipeline overlap no longer inflates the inference figure). **Note:** this release requires rebuilding `libtrt_shim.so` on Jetson before deploying; see `shims/trt-shim/README.md`.

### Fixed

- Validation sessions on all platforms no longer silently produce zero detections when the runtime selects GPU-backed output buffers. Output buffers are now always allocated as host memory until a fix is available in the underlying HAL; inference and preprocessing paths are unaffected.
- Decoder failures are now reported as a warning at the end of every run. When any frame fails to produce detections due to a decoder error the run reports a count (e.g. "42 of 5000 frames had decoder errors") so unexpectedly low detection counts are visible rather than silently absorbed.

## [1.3.0] - 2026-06-08

### Added

- New `--batch-size N` option (also available in the TUI Profiler screen). In this release, any `--batch-size` value greater than 1 is capped to 1 and logs a warning, because accelerator support for N>1 device batching is still in development; the flag/UI are shipped now so batching can be re-enabled in a later release without changing your workflow.
- ONNX validation on macOS now uses a zero-copy GPU preprocessing path that hands preprocessed pixels straight to ONNX Runtime without an extra CPU normalize or transpose pass. For half-precision (FP16) models this engages automatically on every CoreML variant and on the ONNX CPU run, removing the per-frame CPU copy from the pipeline. Models exported with full-precision (FP32) inputs continue to run on the existing CPU staging path with no change in behaviour — re-export with FP16 inputs to opt into the new fast path. Falls back transparently on macOS configurations where the required GPU extensions aren't exposed.
- ONNX validation on Linux x86_64 with the CUDA execution provider (`--provider cuda`) now has a true zero-copy GPU preprocessing path: the letterboxed, normalized FP32 input is rendered straight into a GPU buffer (an OpenGL PBO registered with CUDA) and bound directly into ONNX Runtime as device memory, eliminating the per-frame host normalize and the host-to-device input copy. It engages automatically for FP32 models and works at any `--pipeline-depth` — the profiler gives each inference slot its own CUDA stream and orders each frame's GPU render→read with a CUDA event, so overlapping inferences stay correct. Detections are identical to the staging path (validated bit-exact on yolov5n across depths 1/2/4). Note on throughput: on a fast discrete GPU (tested on an RTX 3090) this path is *not* faster than the existing staging path — moving the normalize onto the GPU as a float render, and synchronizing it per frame, costs more than the host↔device copies it removes, which are cheap over PCIe. Its expected benefit is on bandwidth-constrained / integrated targets (where the copy is the bottleneck), still to be measured on-device. Falls back transparently to CPU staging when the CUDA-GL interop isn't available.
- macOS ONNX runs can now pin which CoreML compute unit handles the model: ONNX CPU (the existing baseline, unchanged), CoreML CPU (Apple's CoreML CPU kernels), CoreML GPU (Metal Performance Shaders with CPU fallback for unsupported ops), or CoreML NPU (Apple Neural Engine with CPU fallback only). The previous single "CoreML" mode let CoreML's scheduler pick the unit per subgraph, which made the same model land on different hardware across runs and OS releases — the four explicit modes are now the only way to select CoreML, so every measurement reflects exactly the hardware the user asked for. Available via `--provider coreml-cpu` / `coreml-gpu` / `coreml-ane` on the CLI and via the launch-time modal in the TUI; the bare `--provider coreml` value is no longer accepted and prints an error listing the three replacements.
- TUI execution-provider modal is now a navigable list rather than a fixed two-key prompt. Use ↑/↓ to highlight an option and Enter to launch, or press the number shown next to the row (1 through the number of options offered, up to 9) to jump straight to it and launch in one keypress. The same list layout is now used on Linux x86_64 with CUDA available, so the keystroke flow for picking an EP is identical across hosts.
- Traces from NXP Ara240 NPU runs now show a per-frame device timing breakdown — PCIe host-to-device transfer, NPU compute, and PCIe device-to-host transfer on their own timeline tracks (`npu.h2d`, `npu.compute`, `npu.d2h`) — so you can see where each inference spends its time and confirm the NPU stays busy across the run. The track namespace is vendor-neutral (`npu.*` rather than `ara2.*`) so traces from future NPU backends land on the same set of tracks.
- F4 Profiler dashboard now reports live system CPU, application CPU, system memory, and application memory on macOS. All four gauges previously read 0% on every Apple Silicon run because the underlying probes only knew the Linux `/proc` paths; they now use mach / sysctl / `proc_pid_rusage` readers and behave the same as on Linux. The application-CPU reader applies the mach-timebase conversion that Apple Silicon's `proc_pid_rusage` requires (it returns mach ticks, not nanoseconds, so the previous code was reporting roughly 42× too low — typically rounding to 0%). The system-memory denominator is correct from the very first frame instead of starting at 0% until the first per-second sample tick arrives.
- F4 Profiler dashboard now shows live per-component power draw on macOS — CPU package, GPU, Apple Neural Engine, and DRAM controller — alongside the CPU/memory gauges. Readings come from Apple's IOReport framework directly, the same source `powermetrics` uses, so the values match what you'd see in Activity Monitor's Energy tab. No sudo required. On Linux and Windows the rows are present but read 0.0W until a per-platform backend is wired; the trace omits zero readings to keep those files tight.
- F4 Profiler dashboard now shows live CPU and GPU die temperatures on macOS, populated from the SMC sensor namespace (`Tp*`/`Te*`/`Ts*`/`Tg*` keys). The TEMP row used to read N/A on every Apple Silicon run because the previous reader was Linux-only; it now reports the hottest sensor in each zone family, matching what Activity Monitor's CPU temperature shows.
- Recorded pftrace files now capture every system metric the live dashboard displays — system CPU, application CPU, system and process memory, all four power components, per-zone temperatures, and aggregate max-CPU / max-GPU temperature tracks. Each metric lands on its own dedicated track in Perfetto Trace Viewer so post-processing tools (Trace Viewer, `trace_processor` SQL) can reconstruct the same time series after the run. Power and per-sensor temp tracks are omitted on samples where the platform reports zero, keeping Linux and Windows traces tight rather than carrying rows of `0.0W` markers.
- Image decoding now runs across several worker threads, so JPEG decode is no longer the throughput ceiling on fast execution providers. A new `--decode-threads N` flag sets how many decode workers run; the default `0` auto-selects from the available CPU cores (clamped to a measured-safe range), or pass an explicit count to pin it. Detection results are unchanged.
- Starting a Studio validation against a project you can't write to (for example a read-only public project) no longer fails outright. The profiler explains the problem and offers a choice: cancel, or continue with a profiling-only run that still measures the model on the project's dataset and writes `predictions.parquet` and `trace.pftrace` locally without publishing to Studio. The message links to the documentation for creating your own project and copying the dataset over.
- Studio validation now reports live per-stage progress to the web app: download, inference, and upload each advance incrementally (time-throttled to about every 5 seconds) instead of jumping straight from 0% to 100%. The inference stage reports frames processed (e.g. `3100/5000 frames`) and uploads report per-artifact percent. Reporting is best-effort — a failed progress update never blocks or fails the run.

### Changed

- macOS validation runs of FP16 ONNX models now show a lower per-frame CPU cost in the F4 Pipeline Stages panel because the legacy CPU normalize step is bypassed in favour of the new GPU preprocessing path. CPU usage and inference numbers on every other platform / backend pair are unchanged.
- NXP Ara240 NPU validation now keeps several frames in flight at once and feeds the NPU with zero copies: preprocessed images are written straight into the NPU's input buffers and results are read straight from its output buffers. On a representative YOLOv8n model this roughly doubled throughput (about 55 to 99 FPS at `--pipeline-depth 4`) with identical detections. Increase `--pipeline-depth` to keep the NPU busier; other backends are unaffected.
- ONNX validation now honours `--pipeline-depth N` to keep several inferences in flight concurrently, matching the existing Ara240 behaviour. Throughput gain depends on the execution provider: macOS CoreML GPU shows a noticeable lift at depth 2–4; CoreML Neural Engine and the ORT CPU EP benefit mostly from overlapping preprocess with inference because their per-frame device work is serialised by the hardware (ANE) or by CPU contention. Memory usage rises with depth — depth ≥ 2 doubles the model footprint per additional slot — so values above 4 are clamped. Default depth (`2`) keeps memory close to today's single-session footprint while unlocking the preprocess overlap for every provider.
- F4 Profiler trace now shows a three-track per-frame device breakdown for ONNX runs at `--pipeline-depth > 1` — `ort.bind`, `ort.run`, and `ort.extract` Perfetto tracks for input binding, inference, and output extraction respectively. Mirrors the breakdown the Ara240 backend reports and lets you see at a glance whether the macOS IOSurface fast path is collapsing the `bind` time to near-zero.
- Hailo NPU validation now runs through HailoRT's asynchronous inference API with DMA-BUF zero-copy buffers, replacing the previous VStream path. Per-frame device timing lands on the same vendor-neutral `npu.h2d` / `npu.compute` / `npu.d2h` Perfetto tracks as the other NPU backends. Detections are identical and throughput is unchanged on the models tested — the validation pipeline is bound by NPU compute time, so the Hailo NPU is already kept busy and `--pipeline-depth` has little effect on this workload. The Hailo backend now requires an additional support library; see HAILORT.md for build and setup instructions. Validated on Raspberry Pi 5 with Hailo-8L; other Hailo configurations have not been verified yet.
- F4 Profiler dashboard layout: the FPS, Latency, Frames, and Elapsed run statistics moved out of the System panel into a new Run Stats panel directly under the Pipeline Stages table, freeing vertical space in the System panel for the new power gauges. No metrics were lost — the same numbers appear in the same dashboard, just regrouped to be easier to scan at a glance.
- F4 Profiler's Pipeline Stages panel now reflects live performance instead of looking frozen mid-run. While a run is in progress the panel reports each stage over a rolling one-second window, then switches to full-session statistics once the run finishes — previously it showed a cumulative average that gradually settled to a fixed value and stopped visibly moving. Each row now lists the stage's p99 latency, its concurrency, and a utilization figure, and the rows are sorted so the bottleneck stage sits on top, marked with a ◀ indicator. Because utilization accounts for how many frames a stage handles in parallel, the panel now points at the true throughput-limiting stage even when stages overlap or run multi-threaded — something raw per-stage latency alone could not reveal.
- Inference-only profiling (a run with no images directory) now keeps several inferences in flight at `--pipeline-depth > 1`, the same way the full validation pipeline does. On discrete NPUs (NXP Ara240, Hailo) the input and output tensors still cross the PCIe bus on every inference, so overlapping those transfers raises the reported throughput to reflect real sustained FPS rather than a single-inference round-trip. A new `--iterations N` option sets how many inferences a model-only run measures (default 100). Backends that can't run concurrent inferences are unaffected and continue to run one at a time.
- Studio validations now start the Validator app as soon as the session is created, rather than after results are uploaded. The validator downloads the ground-truth annotations while profiling runs, so analysis begins sooner once the run finishes and the results are published.

### Fixed

- Validation detection counts are now deterministic and independent of `--decode-threads`. A geometry-aware EGLImage-cache fix in the HAL stops recycled zero-copy decode buffers from being sampled at a stale geometry by the GPU letterbox — which previously produced slightly wrong counts that also varied run-to-run once parallel decode was enabled. Decode stays zero-copy DMA-BUF.
- Validation on a desktop x86_64 host without DMA-heap access (the common case for a developer workstation) now returns detections instead of silently reporting zero. Previously the per-frame output buffers fell back to shared-memory (SHM) backing that the output decoder couldn't sub-view, so every frame was dropped with an internal error and `predictions.parquet` came out empty. Fixed via the updated EdgeFirst HAL, which prioritises plain host-memory backing and handles the decoder sub-view. Embedded and macOS hosts, which already had DMA / IOSurface backing, are unaffected.

## [1.2.1] - 2026-05-29

### Fixed

- Command-line validation now launches the EdgeFirst Validator app the same way the TUI does — early, right after the session is created, so it analyses results as soon as they upload. The CLI and `publish` flows previously had their own copy of the launch logic, which could behave differently from the TUI; all three now go through a single launch path, so they can no longer drift apart.
- Models with float16 (fp16) inputs and outputs now produce detections. Previously these models — including every TensorRT engine produced by EdgeFirst Studio with `fp16` precision — completed without errors but returned no predictions, leaving `predictions.parquet` empty. fp16-input ONNX models now run on the Linux CUDA and CPU execution providers as well; these previously aborted the run outright with an "Unsupported input dtype" error. Validated on Jetson (TensorRT) and x86_64 CUDA (yolov5n fp16); other platforms and runtimes have not been verified yet.

## [1.2.0] - 2026-05-27

### Added

- The F2 Studio explorer now shows a coloured deployability indicator next to every artifact in a training session. Green means this build of the profiler on this host can run the artifact; yellow means the artifact targets accelerator hardware that can't be confirmed without a runtime probe; red means the artifact targets a different SoC or the matching backend isn't built into this profiler. For yellow and red, a short inline reason explains the diagnosis at a glance — for example `[Hailo-8L] (Hailo runtime and accessory not confirmed)` or `[NXP i.MX 95 Neutron] (TFLite backend not built into this profiler)`. A short legend appears below the list. The indicator is informational only and does not block selection — you can still attempt to profile any artifact.
- New pipelining guide explaining how the validation pipeline overlaps its six stages so the NPU stays busy while the CPU prepares the next frame, what guarantees the bounded-channel design gives you about latency and memory, and how to read stalls in the F4 Pipeline Stages panel. Linked from the README and the architecture overview.

### Changed

- The training session list in the F2 Studio explorer now shows the most recently trained model at the top instead of the bottom. The session you most likely want to validate is the first one highlighted when you open an experiment.
- TensorRT engine-load failures now surface the underlying TensorRT runtime reason — plan-header size mismatch, version mismatch, compute-capability mismatch — instead of the previous generic "deserializeCudaEngine failed" message. Incompatible-artifact failures are now actionable from the profiler's error output alone.

### Fixed

- Validation sessions in EdgeFirst Studio no longer show as "complete" while the profiler CLI is still running. Each stage of a newly-created validation session is now correctly displayed as not-yet-started until work for that stage begins, and the post-profiling analysis step stays visible as a separate stage that remains pending until the EdgeFirst Validator app picks it up and runs. If the validator fails to launch after the profiler finishes uploading results, the analysis stage is now marked with an error instead of being left in a misleading "queued" state.
- EdgeFirst Studio validation sessions launched from the F2 Studio tab for ONNX models now record the actual execution provider in the session name. A CUDA run on a Linux x86_64 host produces a session named like `…-x86_64-onnx-cuda`; a CoreML Neural Engine run on macOS produces `…-macos-onnx-coreml-ane` (similarly `…-coreml-gpu` and `…-coreml-cpu` for the other CoreML compute units); a plain CPU run produces `…-onnx-cpu`. Previously every ONNX session ended in `…-onnx-cpu` regardless of which provider actually ran, which made CPU runs and accelerated runs indistinguishable in Studio's session listings. The execution-provider modal also now opens before the Studio session is created instead of after, so the name is correct on the first attempt rather than relying on a rename afterwards.
- TensorRT `.engine` artifacts produced by EdgeFirst Studio training sessions now load on Jetson targets. Previously every such artifact failed at deserialization, so TensorRT validation on Jetson required pointing the profiler at an `.onnx` and rebuilding the engine locally.
- F4 Pipeline Stages panel now reports correct per-stage timing averages on the second (and any subsequent) validation session launched in the same TUI process. Previously the per-run accumulators were never reset between sessions, so the panel mixed numbers from both runs together — a fast second run could show a mean inference time of 6 ms while the FPS gauge correctly read 300+ frames per second. Each new session now starts from a clean slate, and the displayed averages match the FPS gauge again.
- TUI execution-provider modal no longer drops the last option when the terminal is too short to display the full dialog. The constraint-based layout previously gave the bottom row zero rows when the window was tight, so pressing the number for the last provider on a short terminal had no effect. The modal now reserves space for every option even when it has to shrink other rows, so every choice is selectable regardless of terminal height.

## [1.1.0] - 2026-05-26

### Added

- Hailo accelerator support no longer requires building HailoRT yourself. Release archives and PyPI wheels for Linux aarch64 (Raspberry Pi 5 / AI Kit) and Linux x86_64 (Hailo-8 PCIe) now bundle the prebuilt Hailo shim, so `pip install edgefirst-profiler` or the install script is enough to run `.hef` models out of the box.
- CUDA runs now fail with an actionable error when the CUDA or cuDNN libraries the model needs aren't loadable, instead of silently falling back to CPU. The error names the missing library and prints the exact `pip install nvidia-*-cu12 …` command to fix the install. CPU users on partial setups never see CUDA-specific warnings — the check only runs when `--provider cuda` is selected.
- The F4 Profiler completion popup now shows persistent per-artifact progress bars for `predictions.parquet` and `trace.pftrace` during Studio uploads, with byte and percent labels and pending / active / done / skipped colouring. The previous spinner icons flashed past too quickly on fast uploads; each bar now stays at 100% green once its artifact finishes so the visual trail is preserved. When a run produced no trace file, the trace bar is rendered dim with a "skipped (not produced)" label instead of spinning indefinitely.
- The F2 Studio validation screen now has an explicit "start a new session" affordance on the Complete and Failed pages. Pressing Enter returns you to the Explorer with a freshly-loaded projects list ready for another run; Esc returns to the current breadcrumb level. Previously there was no way out of the completion screen other than quitting and relaunching the binary.

### Changed

- The TUI execution-provider modal now binds **`g`** (for GPU) to CUDA instead of `u`, with the hint text shortened to "Run with CUDA". `m` for CoreML and `c` for CPU are unchanged.
- Studio validation sessions created from the TUI now carry a platform-aware name and a multi-line description. Names look like `yolov5m-t-27e4_quant-u8-i8_smart-imx95-neutron` — the model filename followed by a `host-npu` tag derived from the machine you're running on. The description block lists hostname, kernel, SoC and core count, NPU with a short detection note, total memory, and the profiler version. Studio's session listings are now self-describing — you can tell at a glance which SoC and accelerator each run came from without opening the session.
- The TUI validation workflow now downloads the model before creating the Studio session, so the platform-aware session name and description are correct on the first request instead of being renamed afterwards. From the user's perspective the "Downloading model" progress bar is unchanged.

### Fixed

- 5000-image validation runs no longer drop the last several frames at the end of the run with a pipeline disconnection error. Long runs now complete with the full frame count actually processed.
- When the profiler skips a frame during inference, the warning now names the file that failed, matching the behaviour of the decode and preprocess skip warnings. Tracking down a bad image in a 5000-image dataset no longer requires guessing.
- The end-of-run pipeline summary now splits the skip count by stage (`decode=N preprocess=N infer=N`) instead of a single lump-sum "decode or processing failure" count, so it's clear which stage actually dropped the frame.
- YOLOv26 ONNX exports with `model.end2end = false` (pre-NMS head) now decode correctly and produce `predictions.parquet`. Previously these models were silently rejected as misconfigured and the run fell back to timing-only mode with no predictions.
- TUI validation sessions no longer stay stuck on the "Running" dashboard forever when the underlying pipeline reports a fatal error (for example, `libonnxruntime.so` not found). The dashboard now transitions to a clearly-marked Failed state with the error message, and the F2 Studio tab no longer keeps showing "Running inference" for a run that has already died.
- The TUI also now surfaces silent crashes — panics, `SIGKILL`, or any path where the child profiler process exits without reporting completion or an explicit error — as a Failed run with a clear message, instead of leaving the dashboard counting elapsed time on a dead run.
- Partial-failure benchmark runs (an error mid-loop with some successful iterations still reported) now correctly stay in the Failed state. The completion popup no longer masks the error popup with stale "success" stats from the iterations that happened to finish first.
- The Failed-state TUI dashboard no longer counts elapsed time on a dead run. The progress bar and FPS row freeze at the moment of failure and switch to red with an explicit "Failed" label, so the failed state is visually distinct from a live run.
- Launching a new run or pressing the stop key now clears any leftover failure state from the previous run. Previously a stale error from a prior failure could be re-reported to Studio, and the old error popup could cover the new dashboard.
- Studio upload progress no longer corrupts the TUI display. Parquet and trace uploads now render through the dashboard's native progress widgets instead of writing terminal escape codes that smeared across the screen.
- The F2 Studio validation screen now resets correctly after a run completes. Switching away to another tab and back no longer redisplays the stale "Complete" or "Failed" page from the previous session.
- The F2 in-dialog progress gauge now also drives upload progress, not just downloads. The gauge stays populated across the parquet-to-trace transition instead of going blank between the two upload steps.
- The F4 Profiler completion popup no longer carries stale upload state into the next run. Launching a second validation run opens a clean popup instead of briefly flashing the previous run's bars at 100% before the new upload starts.

## [1.0.3] - 2026-05-25

### Fixed

- Validation sessions no longer hang at 100% inference. Runs that had completed every frame would previously sit forever with the progress bar pinned at the final frame count, no CPU activity, and no further output — the publish step is now reached every time.
- ONNX Runtime per-op profiling no longer spams `Maximum number of events reached, could not record profile event.` partway through long runs. Per-op data is now collected for roughly the first 3 000 frames (enough for stable per-op statistics on YOLO-class graphs); aggregate stage timing keeps running for every subsequent frame, so the run still produces complete timing output.

### Changed

- Long inference runs now use far less memory at the end. The multi-second pause that used to happen between the last inference and the start of the publish step is gone, and the post-loop ORT profile no longer holds the whole event list in memory at once.
- The CLI now renders dataset, model, predictions, and trace transfers as progress bars in the same style as `edgefirst-cli`, with decimal byte counts (or item counts for dataset enumeration) and ETAs. The TUI is unchanged — it continues to drive its dashboard from the profiler's structured event stream.
- The CLI inference loop is now a single progress bar with elapsed time, ETA, current and total frame counts, and an FPS readout, instead of a one-line `[N/Total] X.X FPS | elapsed: Ys` log every 100 frames.
- The CLI and the TUI parent no longer go silent at the end of a long run. New status lines explain what's happening — "Inference complete. Finalizing results…" between the last frame and stats, "Finalizing trace file…" before the trace is closed, and "Publishing results to Studio…" before the upload — so the gap between the last frame and "results published" is visibly attributed instead of looking frozen.

## [1.0.2] - 2026-05-25

### Added

- The TensorRT shim now ships prebuilt in Linux aarch64 release archives and PyPI wheels. Jetson Orin users on JetPack 6.x can `pip install edgefirst-profiler` or run the install script and immediately use TensorRT models out of the box — no more "TensorRT shim not found" followed by a "build it on the Jetson" detour. Users on other JetPack versions can still build from source.

### Changed

- The profiler now finds its TensorRT shim next to the profiler binary first — both the flat layout used by release archives and the `lib/` sibling used by pip-installed wheels are picked up automatically. The previous `$TRT_SHIM_PATH`, `LD_LIBRARY_PATH`, and `/usr/local/lib` / `/usr/lib` fallbacks still apply.

## [1.0.1] - 2026-05-25

### Fixed

- GitHub Release archives now ship a `.sha256` sidecar alongside each `.tar.gz` / `.zip`. The v1.0.0 release was missing these sidecars, so `install.sh` and `install.ps1` failed their checksum-verification step with a 404 on first install.
- `install.sh` no longer prints `tmpdir: unbound variable` during cleanup on a successful install.

## [1.0.0] - 2026-05-25

Initial public release of the EdgeFirst Profiler CLI — an on-target profiling agent for AI vision pipelines, designed to characterize real-world inference performance on the hardware your model will actually run on.

### Platforms

- Linux x86_64 (glibc 2.17+ / manylinux2014)
- Linux aarch64 (glibc 2.17+ / manylinux2014)
- macOS arm64 (macOS 11+)

Windows support is planned and not yet shipped; the installer prints a clear message for Windows users in the meantime.

### Edge hardware support

- NVIDIA Jetson Orin / Orin Nano — CUDA via ONNX Runtime, optional TensorRT execution provider.
- NXP i.MX 95 — Neutron NPU via the TFLite delegate.
- NXP i.MX 8M Plus — VSI NPU via the TFLite delegate.
- Raspberry Pi 5 — CPU baseline plus optional accelerators.
- Kinara Ara240 — DVM models via the `ara2-proxy` daemon.
- Hailo-8 / Hailo-8L — via HailoRT.
- Apple Silicon — CoreML execution provider via ONNX Runtime.

### Execution providers

ONNX Runtime is the default, lowest-common-denominator backend. Vendor backends opt in per build: TFLite (with NXP Neutron and VSI delegates), Hailo, TensorRT, Apple CoreML.

### Features

- Per-operator timing dashboard with a live terminal UI (TUI).
- Pipeline orchestrator with 4-thread pipelined validation for realistic-throughput measurements.
- EdgeFirst Studio integration: launch profiling sessions from Studio, report status and progress, publish traces and validation runs to your Studio account.
- Offline-first: runs without a Studio account; Studio sign-in is only required to publish or pull data.

### Distribution

- Standalone binary archives via GitHub Releases on [EdgeFirstAI/profiler-cli](https://github.com/EdgeFirstAI/profiler-cli) (`install.sh` / `install.ps1` resolve the latest version).
- Python wheels on PyPI as `edgefirst-profiler` — the wheel ships the same native binary as the standalone archive, installed onto your `PATH` via `pip install edgefirst-profiler`.
