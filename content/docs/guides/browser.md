---
title: "Build for a browser"
linkTitle: "Browser"
type: "docs"
weight: 90
description: >
  Threads, headers, WebGPU, and page limits.
---

This page has the details for a program that runs in a browser. See [the tutorial](/docs/tutorials/browser/) to build and run one, and [WebAssembly](/docs/concepts/webassembly/) for how the parts fit together.

## Select the build

`yzma-loader.js` selects the best build that the browser can run.

| Build | What the browser must have |
| --- | --- |
| `yzma_wasm_webgpu` | WebGPU with f16 shaders, and JSPI. Chrome and Edge 137 or later, or Firefox 153 or later. Auto mode skips it in Firefox, which is faster on the CPU. The loader also drops this build if the GPU self test fails. |
| `yzma_wasm_mt` | `SharedArrayBuffer`, so a page with the COOP header and the COEP header. |
| `yzma_wasm` | Nothing. It works in every browser. |

A page can set the choice with `globalThis.yzmaMode`. The values are `auto`, which is the default, `webgpu`, and `cpu`. A page URL also accepts `?mode=cpu` or `?mode=webgpu`.

A machine with an integrated GPU and a discrete GPU gives the browser a choice. A page picks one with `globalThis.yzmaPowerPreference`, which takes `high-performance` or `low-power`. A page URL also accepts `?gpu=high-performance` or `?gpu=low-power`. With no value the browser picks. The loader tests that GPU and makes `llama.cpp` ask for the same one.

With `webgpu` the loader still falls back to the CPU when the browser cannot run that build. A slow page is better than a page that does not work.

Ask `llama.cpp` which device does the work, not the browser. A page can have WebGPU while `llama.cpp` finds no device.

```go
backend := llamawasm.Backend()
device := llamawasm.GPUDevice()
```

## Headers for more than one thread

The faster CPU build needs `SharedArrayBuffer`. A browser gives that only to a page with these headers.

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

`wasm/serve/main.go` sends them. When a host sends no headers, the loader uses the single thread build. `llamawasm.Threaded()` reports the selection.

A host such as GitHub Pages sends no headers. A page there gets them from a service worker such as `coi-serviceworker`. Such a worker must not send the model download through `respondWith`. Firefox stops a service worker that holds a response open for a long time, and the download then fails with `TypeError: Error in input stream`. Let the browser make the cross origin request instead, for example with `event.stopImmediatePropagation()` in a listener that runs before the worker's listener.

An isolated page can get a model from another origin only when that origin sends the CORS headers. Hugging Face sends them. A model on a host with no CORS headers must be copied to the page's origin.

## Threads

`llama.cpp` asks for four threads unless a caller changes it. A machine with more cores then loses a lot of speed.

| Tokens a second, in Chrome | Four threads | Every thread |
| --- | --- | --- |
| SmolLM-135M Q2_K | 55.9 | 63.3 |
| Gemma 3 1B Q2_K | 8.7 | 18.5 |
| SmolVLM-256M Q8_0, the answer | 56.3 | 96.9 |

So `ContextDefaultParams` and `MtmdContextParamsDefault` send `llamawasm.Threads()`, which the JavaScript glue reads from the machine.

The threads have no effect on an image. The projector used 30.4 seconds on four threads and 33.3 seconds on sixteen. The GPU makes an image fast, not the CPU.

## Speed

The numbers are on the [Benchmarks](/docs/reference/benchmarks/#in-a-browser) page. With `SmolLM-135M.Q2_K` on an Intel Core i9-13900HX in Chrome, the build with more threads gives 93.3 tokens a second. WebGPU gives 66.2 on an RTX 4070 and 19.6 on the Intel graphics of the same machine.

To measure a build, run `./benchmarks/run.sh --backend wasm` in the yzma repository for Node. For a browser, which WebGPU needs, paste `benchmarks/browser-bench.js` in the page's console. Set `gpu` in the script to pick the GPU.

On a small model the CPU with more threads is faster than the GPU, because each operation is too small to be worth the transfer to the GPU. The GPU does better on a larger model. Test both with `?mode=cpu` and `?mode=webgpu`.

An image gives a different result. A photo of 960 by 720 through the SmolVLM-256M Q8_0 projector takes 42.7 seconds on the CPU with more threads and 1.6 seconds with WebGPU.

A projector does many calculations at the same time, which is what a GPU is built for. That makes the GPU 25 times faster. A page with images needs WebGPU more than a page with text only.

The CPU builds give the same text each time. The GPU gives the same text for the first tokens and then different text, because the shaders do the calculations in a different order.

## Images

The page decodes the image, not `llama.cpp`. It draws the file on a canvas and sends the pixels to the program.

```js
const bitmap = await createImageBitmap(file);
context.drawImage(bitmap, 0, 0, width, height);
const { data } = context.getImageData(0, 0, width, height); // RGBA
worker.postMessage({ kind: "describe", prompt, width, height, rgba: data.buffer }, [data.buffer]);
```

So every format that the browser can read works, and the WebAssembly build needs no image library. The Go side removes the alpha byte and sends the RGB to mtmd.

The multimodal calls have an `Mtmd` prefix, because the same package has the llama calls too.

```go
mctx, err := llamawasm.MtmdInitFromFile("/models/mmproj.gguf", model, 0, onGPU)
bitmap, err := llamawasm.MtmdBitmapInit(width, height, rgb)
chunks, err := llamawasm.MtmdInputChunksInit()
llamawasm.MtmdTokenize(mctx, chunks, prompt, true, true, []llamawasm.MtmdBitmap{bitmap})
nPast, err := llamawasm.MtmdHelperEvalChunks(mctx, ctx, chunks, 0, 0, nBatch, true)
```

Then the usual loop of `SamplerSample` and `Decode` follows, the same as for text.

The prompt must hold one marker for each image. `MtmdMarker` returns the model's marker.

This downloads two files, the model and its projector.

## Tool calling

`pkg/template` and `pkg/message` are pure Go, so they build for WebAssembly. The browser gets the same tool calling as a host.

```go
tmpl := llamawasm.ModelChatTemplate(model, "")
prompt, err := template.ApplyWithTools(tmpl, messages, tools, true)
```

`message.ParseToolCalls` reads the calls out of the answer. The program runs them, appends a `message.Tool` and a `message.ToolResponse`, and renders again for the final answer.

A model must be trained for tool calls to make one. Qwen2.5-0.5B-Instruct is about the smallest that works.

`llamawasm.ChatApplyTemplate` takes one message only. `llamawasm.ChatApplyTemplateMessages` takes a conversation with turns. It needs ABI 17, which is v1.2.0, and it only knows the templates built into `llama.cpp`. Use `pkg/template` for a Jinja template or for tools.

The shim has no end of turn token, so the WebAssembly build uses the end of sequence token's text and tries a short list of the usual markers. A host build reads the token itself.

## Typed decisions

The [`exp/decide`](/docs/guides/decisions/) package also builds for the browser. It runs a System One model that answers a typed question with a probability for each option. The [`wasm/decide`](https://github.com/hybridgroup/yzma/tree/main/examples/wasm/decide) example is a page for it. [Jeyzma](https://jeyzma.com) is a larger page with ten models. See [Typed decisions](/docs/guides/decisions/#in-the-browser) for the list.

`DecideMany` reads the state once and then asks each question. For this it needs a context where the sequences share one cache. Set these `ContextParams` fields to make one.

| Field | What it does |
| --- | --- |
| `KVUnified` | 1 for the sequences to share one cache. |
| `NOutputsMax` | The largest number of outputs in one batch. 0 uses `NBatch`. |

Both need a `llama.cpp` module with ABI 10 or later, which is v0.6.0 or later. An older module returns `llamawasm.ErrNoKVUnified` when `KVUnified` is set. `exp/decide` then decodes each question on its own, so it still works, only slower.

Clef and Decision 2.0 models read a decision head through an extended batch. This needs a module with ABI 11 or later, which is v0.7.0 or later. yzma 1.35.0 reads the head through pool spans, so it needs ABI 16, which is v1.1.1. An older module returns `llamawasm.ErrNoPoolSpan`. H2O Lightning needs ABI 12 or later, which is v1.0.0 or later. The lfm3-d1 models read their questions in one pass with ABI 15, which is v1.1.0 or later.

## Stop a long prompt

A module with ABI 13 or later has an abort flag. Connect it to a context with `SetAbortCallback`, and call `Abort` to stop. The call that runs the batch then returns 2. The flag stays set, so call `AbortReset` before the next request.

```go
if llamawasm.AbortSupported() {
	llamawasm.SetAbortCallback(ctx, true)
}
```

The CPU backend reads the flag after each node. The WebGPU backend doesn't read it. Only the build with threads shares its memory, so only there can the page set the flag during a decode, through `AbortFlagView`.

## WebGPU settings

### f16 shaders and NVIDIA

The `llama.cpp` backend needs `shader-f16` and reports no device without it. In a browser the backend uses the browser's adapter and sets no options.

- An Intel integrated GPU supports f16 and the WebGPU build works.
- A discrete NVIDIA card does not support f16 in a browser. Dawn has the `vulkan_enable_f16_on_nvidia` option, and `llama.cpp` sets it outside a browser but not in one. A page cannot set it, because it is a browser flag. Start Chrome with this command:

```shell
google-chrome --enable-dawn-features=vulkan_enable_f16_on_nvidia
```

On Linux this switch alone is not enough. See [Vulkan in Chrome on Linux](#vulkan-in-chrome-on-linux).

### The GPU self test

A GPU that `llama.cpp` accepts can still compute wrong values. The model's answer is then random tokens, and nothing in the text shows that the fault is the GPU and not a weak model. So the loader measures the device.

Before it gives the module to the page, `yzma-loader.js` runs one small matrix multiply on the GPU and the same one on the CPU. It compares the two results with the normalized mean squared error. A good device gives about 3e-8 and noise gives about 1. The limit is 1e-2. The test needs no model and takes a few milliseconds.

When the test fails, the loader drops the GPU build and uses a CPU build. `globalThis.yzmaGPUReject` holds the reason. A Go program gets the same answer from `llamawasm.BackendOK()`.

```go
if !llamawasm.BackendOK() {
	// The GPU computed wrong values, so the page runs on the CPU.
}
```

`BackendOK` is true for a build with only the CPU, and for a module older than ABI 8, which has no test.

### Test WebGPU without a browser

The yzma repository can run the WebGPU build outside a browser, with the same WebGPU code that the browsers use.

```shell
make test-wasm-dawn NODE=/path/to/node26
make test-wasm-wgpu
```

| Target | WebGPU | Needs |
| --- | --- | --- |
| `test-wasm-dawn` | Dawn, as in Chrome, from the npm package `webgpu` | Node 25 or later for JSPI. |
| `test-wasm-wgpu` | wgpu, as in Firefox | Deno 2.9 or later. |

Set `GPU=high-performance` or `GPU=low-power` to pick the GPU. `DAWN_FLAGS` passes flags to Dawn, for example `backend=vulkan,adapter=NVIDIA`. `DAWN_FLAGS=backend=opengles` runs the same OpenGL ES path as Chrome on Linux. Dawn then uses its compatibility mode, as Chrome does.

These tests need a GPU, so they are not in CI.

### Vulkan in Chrome on Linux

Chrome on Linux keeps Vulkan off. WebGPU then uses ANGLE's OpenGL ES backend, in Dawn's compatibility mode. `chrome://gpu` shows `Vulkan: Disabled`, and the first adapter in Dawn Info is an `OpenGLES backend` line with `(Compatibility Mode)` at the end.

This path gives one of two results, and neither is good.

- On many cards the adapter has no `shader-f16`. `llama.cpp` then finds no device and the loader uses the CPU. The page is slow but correct.
- On an Intel Xe with Mesa the adapter has `shader-f16`, `llama.cpp` takes it, and it computes wrong values. The [self test](#the-gpu-self-test) catches this case and falls back to the CPU. See [issue #341](https://github.com/hybridgroup/yzma/issues/341).

These three switches give Chrome the Vulkan backend. Close all Chrome windows first, and make sure no Chrome process keeps running in the background.

```shell
google-chrome --enable-unsafe-webgpu --enable-features=Vulkan \
  --enable-dawn-features=vulkan_enable_f16_on_nvidia
```

| Switch | Why |
| --- | --- |
| `--enable-unsafe-webgpu` | Turns off Dawn's list of blocked adapters. Without it Chrome hides the Vulkan adapters and offers only the OpenGL ES adapter. |
| `--enable-features=Vulkan` | Turns on Vulkan in Chrome's GPU process. |
| `--enable-dawn-features=vulkan_enable_f16_on_nvidia` | Enables `shader-f16` on an NVIDIA card. |

All three are needed. `--use-angle=vulkan` is not. If a switch seems to do nothing, check the command line in `chrome://version`.

On Chrome 154 with Ubuntu 24.04, an Intel Raptor Lake, and an RTX 4070, the three switches give a Vulkan adapter for each GPU, both with `shader-f16`. Run this in any page's console to list them.

```js
for (const p of ["low-power", "high-performance"]) {
  const a = await navigator.gpu.requestAdapter({ powerPreference: p });
  console.log(p, a && a.info.vendor, a && a.info.architecture,
    a && a.features.has("shader-f16"));
}
```

A good result names a GPU on each line, not `swiftshader`, and ends with `true`.

Issue #341 was tested with only the last two switches. On Ubuntu 22.04 with Mesa 23.2.1, Dawn then still gave the OpenGL ES adapter. Such a machine can try all three. Without them the self test falls back to the CPU.

### Firefox

Firefox runs the WebGPU build, but WebGPU is not on by default. Set both of these in `about:config` and restart the browser.

| Switch | Why |
| --- | --- |
| `dom.webgpu.enabled` | WebGPU on Linux is still behind this switch. |
| `dom.webgpu.workers.enabled` | `llama.cpp` loads in the worker, so WebGPU in a page is not enough. |

JSPI arrived in Firefox 153, so 153 or later needs no other switches.

Firefox 154 gave `llama.cpp` wrong values. Firefox 156 gives the right text, but very slowly.

| Firefox 156 | Tokens a second |
| --- | --- |
| WebGPU, Intel graphics | 0.66 |
| WebGPU, RTX 4070 | 0.71 |
| CPU, more threads | 123 |

The RTX 4070 is no faster than the Intel graphics, so the time goes to Firefox and not to the GPU. Auto mode uses the CPU in Firefox. Mode `webgpu` still selects the GPU, which makes it easy to test a new Firefox.

## Limits

- WebGPU needs an adapter with f16 shaders, and Chrome or Edge 137 or later. Firefox 153 or later can run it, but the loader uses the CPU there because it is faster. Every other browser uses the CPU with SIMD.
- A browser does not expose subgroup matrix instructions, which `llama.cpp` uses only outside a browser. So the GPU is slower in a page than the same backend on a desktop.
- Some drivers expose an adapter that `llama.cpp` accepts and that computes wrong values. The loader then uses a CPU build.
- An operation larger than `maxStorageBufferBindingSize` goes back to the CPU.
- A JavaScript ArrayBuffer holds at most 2 GB, so a larger model must come in splits.
- `pkg/llamawasm` has text generation, embeddings, images, and audio input. It doesn't make audio, and it doesn't support video, LoRA adapters, saving state to a file, or quantization. It saves context state in memory. Audio input and embeddings in the extended batch need ABI 14, which is v1.0.0 or later.
- The shim has no grammar sampler, so a tool call cannot be forced by a grammar as it can on a host.
