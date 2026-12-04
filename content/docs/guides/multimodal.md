---
title: "Multimodal input"
linkTitle: "Multimodal"
type: "docs"
weight: 40
description: >
  Send images, audio, and video to a model.
---

`pkg/mtmd` sends more than text to a model. It handles images, audio, and video.

## Load the projector

A multimodal model needs a projector file. The projector turns the image, the sound, or the video into tokens.

```go
mtmd.Load(libPath)

mctxParams := mtmd.ContextParamsDefault()
mtmdCtx, err := mtmd.InitFromFile(projFile, model, mctxParams)
defer mtmd.Free(mtmdCtx)
```

## Check what the model accepts

```go
mtmd.SupportVision(mtmdCtx)
mtmd.SupportAudio(mtmdCtx)
```

Each one returns a boolean. Check before you send the input. `SupportVideo` is deprecated since yzma 1.34.0. Use `HelperGetCapabilities` for video.

`HelperGetCapabilities` gives all of them at once. It also reports chat, text generation, and audio generation. It needs yzma 1.31.0. `AudioDuplex` reports a model that speaks while it listens. It needs yzma 1.34.0. An older library returns `mtmd.ErrNoCapabilities`.

```go
caps, err := mtmd.HelperGetCapabilities(model, mtmdCtx)
if err == nil && caps.Vision {
	// send an image
}
```

## Images

Read an image from a file:

```go
bitmap := mtmd.BitmapInitFromFile(mtmdCtx, imageFile, false, mtmd.InitOptDefault())
defer mtmd.BitmapFree(bitmap.Bitmap)
```

Read an image file that is already in memory, such as a PNG or a JPEG:

```go
bitmap := mtmd.BitmapInitFromBuf(mtmdCtx, &data[0], uint64(len(data)), false, mtmd.InitOptDefault())
```

Make an image from raw RGB pixels, 3 bytes for each pixel:

```go
bitmap := mtmd.BitmapInit(width, height, rgb)
defer mtmd.BitmapFree(bitmap)
```

`BitmapInit` returns 0 when `rgb` is shorter than `width * height * 3`.

See [Vision](/docs/tutorials/vision/) for the complete program.

## Audio

`BitmapInitFromAudio` takes the samples as `float32` values.

```go
bitmap := mtmd.BitmapInitFromAudio(uint64(len(samples)), &samples[0])
defer mtmd.BitmapFree(bitmap)
```

The model expects one sample rate. `GetAudioSampleRate` gives it:

```go
rate := mtmd.GetAudioSampleRate(mtmdCtx)
```

Resample your audio to that rate before you send it. `HelperResamplerInit` makes a resampler that keeps its state between calls, so it works on a stream. It needs yzma 1.33.0.

```go
r, err := mtmd.HelperResamplerInit(48000, rate)
defer mtmd.HelperResamplerFree(r)

out, err := mtmd.HelperResamplerProcess(r, samples)
```

The output points to memory that the resampler owns. Copy it before the next call.

## Realtime audio

The audio stream takes audio while it arrives, such as from a microphone. It is experimental and needs yzma 1.31.0. Check `SupportAudioStream` first.

```go
params, _ := mtmd.AudioStreamParamsDefault()
stream, err := mtmd.AudioStreamInit(mtmdCtx, params)
defer mtmd.AudioStreamFree(stream)

mtmd.AudioStreamPush(stream, samples)

n := mtmd.AudioStreamStep(stream, llama.TokenNull)
if n > 0 {
	rows, _ := mtmd.AudioStreamGetOutputEmbd(stream, n, llama.ModelNEmbdInp(model))
	// decode the rows, then sample a token
}
```

`AudioStreamStep` returns the number of rows that are ready. It returns `AudioStreamStepNeedAudio` when the stream needs more samples. Pass the token you sampled to the next step. `AudioStreamFlush` pads the stream so that all the pending rows come out.

## Make speech

A text to speech model, such as [Chatterbox Turbo](https://huggingface.co/ggml-org/chatterbox-turbo-GGUF), turns text into audio. The audio generation helper needs yzma 1.33.0 and `llama.cpp` b12219 or later. The context must have embeddings on, because the helper reads the hidden state of the model.

```go
gen, err := mtmd.HelperGenAudioInit(lctx, mtmdCtx)
defer mtmd.HelperGenAudioFree(gen)

input, _ := mtmd.HelperGenAudioInputDefault()
input.SetPrompt("Hello from yzma.")
input.OutType = mtmd.HelperGenAudioOutTypeWAV
mtmd.HelperGenAudioSetInput(gen, &input)

for {
	left, _ := mtmd.HelperGenAudioStepPrompt(gen, 512)
	if left == 0 {
		break
	}
}

token := llama.SamplerSample(sampler, lctx, -1)
state, _ := llama.GetEmbeddingsIth(lctx, -1, llama.ModelNEmbd(model))
for {
	next, stop, _ := mtmd.HelperGenAudioStepGen(gen, token, state)
	if stop || next == nil {
		break
	}
	state = next
	token = llama.SamplerSample(sampler, lctx, -1)
}

out, _ := mtmd.HelperGenAudioGetOutput(gen)
os.WriteFile("hello.wav", out.Data, 0o644)
```

`GenAudioVoiceName` lists the preset voices of the model, and `GenAudioGetVoice` gives one as a bitmap. Put it in `input.SpeakerRef`. A short audio clip in `SpeakerRef` clones that voice. `SetSpeakerRefText` gives the words of that clip.

yzma 1.34.0 adds more input fields. A value of 0 uses the model default.

| Field | What it does |
| --- | --- |
| `Speed` | The speaking speed. 1 is the pace of the model. |
| `Loudness` | The target loudness in LUFS, below 0. |
| `CFGScale` | The classifier free guidance scale. 1 is no guidance. |
| `FlowSteps` | The number of flow matching solver steps. |

`GenAudioG2P` gives the phonemes of a word, for a model that has a letter to sound model. It returns an empty string when the model has none.

yzma 1.35.0 adds a lower level API. `GenStateInit` makes a state of its own for one speech stream, and `GenAudioProcess` runs one step with it. Your program drives the model and collects the audio. Calls with different states can run at the same time. `GenAudioGetInfo` reports the audio generation model, and `GenInputDefault` gives its tuned input.

See the [`tts`](https://github.com/hybridgroup/yzma/tree/main/examples/tts) example for the complete program.

## Video

Video needs `ffmpeg` and `ffprobe` on the PATH. mtmd calls them to read the frames.

```go
params := mtmd.VideoInitParamsDefault()
params.FPSTarget = 1.0
params.TimestampIntervalMs = 10000

video := mtmd.VideoInit(mtmdCtx, videoFile, params)
```

| Field | What it does |
| --- | --- |
| `FPSTarget` | How many frames to take each second. A value of 0 or less uses the video's native rate. |
| `FFmpegBinDir` | The directory that contains `ffmpeg` and `ffprobe`. A nil value searches the PATH. Use `utils.BytePtrFromString` to make the value. |
| `TimestampIntervalMs` | How often to put a time marker in the tokens, such as `[10m50.5s]`. A value of 0 or less adds no markers. |
| `NoSoundtrack` | Read only the frames, also for a model that can hear the soundtrack. It needs yzma 1.31.0. |
| `Decoder` | A pointer to a C `mtmd_helper_video_decoder`. 0 uses ffmpeg. It needs yzma 1.34.0. |

A lower `FPSTarget` gives fewer frames. Fewer frames need less time and less memory. Start with 1.0.

`VideoInitFromBuf` reads a video from memory.

## Send the input to the model

The steps are the same for every kind of input.

```go
output := mtmd.InputChunksInit()
defer mtmd.InputChunksFree(output)

input := mtmd.NewInputText(prompt, true, true)
mtmd.Tokenize(mtmdCtx, output, input, []mtmd.Bitmap{bitmap.Bitmap})

var n llama.Pos
mtmd.HelperEvalChunks(mtmdCtx, lctx, output, 0, 0, nBatch, true, &n)
```

The prompt must hold the marker that says where the input goes. `mtmd.DefaultMarker()` gives it.

## More than one image

Put more bitmaps in the slice, and put one marker in the text for each one.

```go
mtmd.Tokenize(mtmdCtx, output, input, []mtmd.Bitmap{first, second})
```

## Parts

`TokenizeFromParts` builds the input from a list of parts. Use it when you need text, then an image, then more text.

```go
parts := []*mtmd.InputPart{
	mtmd.NewInputTextPart(mtmd.NewInputText("Look at this:", true, true)),
	mtmd.NewInputBitmapPart(bitmap.Bitmap),
}

mtmd.TokenizeFromParts(mtmdCtx, output, parts, true)
```

`InputChunkSave` saves the metadata of a chunk, for example with the KV cache. It does not save the image or audio data. `InputChunkLoad` restores it as a placeholder that cannot be encoded. These need yzma 1.35.0.

## Speed

The projector runs once for each image. This is the slow part. On a CPU it takes half a minute or more. On a GPU it takes a second or two.

Use a GPU for a program that reads images. See [Hardware acceleration](/docs/concepts/acceleration/).

## In a browser

The browser package reads images. It has no audio and no video. See [WebAssembly](/docs/concepts/webassembly/).
