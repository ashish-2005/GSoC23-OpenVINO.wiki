# High-level Performance Hints

![Screenshot from 2023-08-23 21-20-48](https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/79bd9b4c-ce23-41c5-bbf4-27df840f4dd5)


Even though all [supported devices](https://docs.openvino.ai/2023.0/openvino_docs_OV_UG_Working_with_devices.html) in OpenVINO™ offer low-level performance settings, utilizing them is not recommended outside of very few cases. The preferred way to configure performance in OpenVINO Runtime is using performance hints. This is a future-proof solution fully compatible with the [automatic device selection inference mode](https://docs.openvino.ai/2023.0/openvino_docs_OV_UG_supported_plugins_AUTO.html) and designed with portability in mind.

The hints also set the direction of the configuration in the right order. Instead of mapping the application needs to the low-level performance settings, and keeping an associated application logic to configure each possible device separately, the hints express a target scenario with a single config key and let the device configure itself in response.

## Optimal Number of Inference Requests

While an application is free to create more requests if needed (for example to support asynchronous inputs population) it is very important to at least run the `ov::optimal_number_of_infer_requests` of the inference requests in parallel. It is recommended for efficiency, or device utilization, reasons.

## Results

Configuration | Number of inference requests | FPS achieved (avg)
-- | -- | --
Performance Hint : Latency | 2 for each model | 1.1880
Streams : 2 + Threads : 6 + Affinity : NUMA | 4 for each model | 1.2124
Performance Hint : Latency + Multi-Threading | 4 for each model | 1.2516

(***all the result were calculated on CPU with 6 cores only***)

For more information visit, [OpenVINO Docs](https://docs.openvino.ai/2023.0/openvino_docs_OV_UG_Performance_Hints.html) .