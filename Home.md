Having a good LLM Home Assistant pipeline on ARM (no ROCm) requires many puzzle pieces

## HA Integrations

### Ollama
* Utilizes the Ollama API
* Requires function calling capabilities

### Extended OpenAI
* Official OpenAI integration doesn't allow custom base_url
* Requires function calling support for operation

### Home-llm
* Supports OpenAI API specification
* Implements client-side function calling through various templates
* Home-3B works
* In context training doesn't work reliably

## Inference Engines

### Ollama
* Only supports CUDA and ROCm

### vLLM
* Supports CUDA, ROCm, OpenVino

### MLC-LLM
* Supports CUDA, ROCm, Vulkan, OpenCL
* Bus error: https://github.com/mlc-ai/mlc-llm/issues/2977

### Llama.cpp
* Supports Metal, SYCL, CUDA, HIP, Vulkan, Kompute (also Vulkan)
* No function calling

### Llama-cpp-python
* Supports function calling using Functionary
* Appears CPU bottlenecked

## Speech Pipeline

Home Assistant uses Wyoming to talk to Piper and Whisper

### wyoming-faster-whisper
* CPU or CUDA

### wyoming-whisper-cpp
* Upstream has Vulkan support
* Unclear status

### wyoming-whisper-api-client
* proxy server to upstream server
* more complicated setup

#### Piper
* Only runs on CPU so should be fine

## Deployment

TBD

## Current approach

The best solution I've found so far is Home-llm talking to llama.cpp with Home-3B.

Promising avenues
- MLC-LLM OpenCL target
- Functionary in Home-llm
- Debug llama-cpp-python performance and function calling