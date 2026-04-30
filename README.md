# fork of original Ollama and llama cpp with turboquant implementation from TheTom

[Ollama](https://github.com/ollama/ollama)

[TheTom/Llama-cpp-turboquant](https://github.com/TheTom/llama-cpp-turboquant)

This uses turbo4 by default kv cache quantization by default.

env vars to set -> OLLAMA_CONTEXT_LENGTH=131072 / OLLAMA_KV_CACHE_TYPE=turbo4_0

Build the binary

```
 # 1. Configure cmake with CUDA 12 (nvcc 12.x, excludes sm_120 which needs CUDA 12.8+)
  cmake -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_CUDA_ARCHITECTURES="50;52;60;61;70;75;80;86;89;90;90a" \
    -DCMAKE_CUDA_FLAGS="-Wno-deprecated-gpu-targets -t 2" \
    -DOLLAMA_RUNNER_DIR="cuda_v12" \
    -DCMAKE_INSTALL_PREFIX="$(pwd)/dist"

  # 2. Build CUDA library
  cmake --build build --target ggml-cuda -j$(nproc)

  # 3. Install CUDA libs to dist/lib/ollama/cuda_v12/
  cmake --install build --component CUDA --strip

  # 4. Build all CPU variants
  cmake --build build -j$(nproc)

  # 5. Install CPU libs to dist/lib/ollama/cuda_v12/ (then promote to root)
  cmake --install build --component CPU --strip
  cp dist/lib/ollama/cuda_v12/libggml-base.so* dist/lib/ollama/
  cp dist/lib/ollama/cuda_v12/libggml-cpu-*.so dist/lib/ollama/

  # 6. Build Go binary
  go build -trimpath -o dist/bin/ollama .
```
