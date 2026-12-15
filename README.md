# KB-PU — Processing Units Knowledge Base

Shared hardware knowledge for PlantOps, KB-VISION and local AI.

## Scope
CPU, GPU, TPU, NPU, VPU, DSP, ISP, DPU, FPGA, ASIC, video codecs, memory architecture and heterogeneous computing.

## Interactive lab
Open [index.html](index.html) for a camera compute and latency calculator.

## Principles
- Separate decode, preprocessing, inference, tracking and business logic.
- Compare measured latency, throughput, accuracy, power and cost; never equate TOPS with FPS.
- Record model, precision, runtime, hardware, input shape and measurement method for every benchmark.
- Distinguish measured, vendor-reported and simulated values.

## Related knowledge
- [KB-VISION](https://github.com/plantops/kb-vision)
- [Local LLM](https://github.com/ngtrthanh/local-llm)
- [CEMAXIS](https://github.com/plantops/cemaxis)

## References
- https://developer.nvidia.com/video-codec-sdk
- https://docs.openvino.ai/
- https://developer.apple.com/documentation/coreml
- https://cloud.google.com/tpu/docs
- https://coral.ai/docs/
