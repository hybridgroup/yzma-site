---
title: "Typed decisions"
linkTitle: "Decisions"
type: "docs"
weight: 55
description: >
  Ask a System One model a typed question and get a probability for each answer.
---

The `exp/decide` package runs System One models. You give one of these models a state and a typed question, and it gives back a probability for each option instead of text. One decode gives the answer, so it is fast, and the probabilities are calibrated so you can trust them as a confidence.

Use it to route a ticket to a team, to check a fact against a text, or to rate a reply.

The package is experimental. Its API can change in a later release.

## The models

| Family | How to load | Config |
| --- | --- | --- |
| [Jev-Style](https://huggingface.co/chaoliangUNSW/Jev-Style-0.8B-Decision-v3-GGUF) | `decide.New` | `readout_config.json` |
| [JevK5](https://huggingface.co/alibiserikbay/JevK5-GGUF) | `decide.NewJevK5` | `jevk5_config.json` |
| [decider](https://huggingface.co/Mapika/decider-0.8b) | `decide.NewDeciderModel` | `decider_config.json` |
| [Lev](https://huggingface.co/ggml-org/lev-GGUF), [OpenJev](https://huggingface.co/ggml-org/OpenJev-GGUF), [Laya](https://huggingface.co/ggml-org/Laya-GGUF), [Julia-1](https://huggingface.co/ggml-org/Julia-1-GGUF), [Kev](https://huggingface.co/ggml-org/Kev-4B-GGUF), [Clef](https://huggingface.co/ggml-org/Clef-GGUF), [pplx-decider](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b), [d1](https://huggingface.co/LiquidAI/d1-3B-GGUF), [Decision 2.0](https://huggingface.co/collections/vllm-sr/decision-20), [Decision 3.0](https://huggingface.co/collections/vllm-sr/decision-30), d1 2B, d1-Omni, Nimble, Granite Switch, H2O Lightning | `decide.Open` | None. The GGUF file holds it. |

The config file holds the token ids and the calibration temperatures. Download it from the same model page as the GGUF file. Laya, Julia-1, Kev and Clef need `llama.cpp` v0.6.0 or later. pplx-decider, d1, Decision 2.0 and Decision 3.0 need `llama.cpp` v0.7.0 or later. d1 2B, d1-Omni, Nimble, Granite Switch and H2O Lightning need yzma 1.33.0 and `llama.cpp` v1.0.0 or later.

Some of these families work in a different way.

- d1 and Decision 3.0 take a nil state. Decision 3.0 also takes a question with no text.
- Clef and Decision 2.0 have a decision head in the `llama.cpp` graph. yzma marks the question and each option as a pool span in an extended batch. Since yzma 1.35.0 this needs `llama.cpp` b12921 or later, which is v1.1.1.
- Clef reads all the questions of `DecideMany` in one prompt, so one answer depends on the others.
- lfm3-d1 reads up to 16 questions of `DecideMany` in one pass, as llama-server does. So one answer depends on the others. This needs yzma 1.34.0 and `llama.cpp` v1.1.0. An older library reads each question on its own.
- For Decision 2.0, the confidence is 1 minus the normalized entropy.

## Three kinds of question

| Type | Helper | Answer |
| --- | --- | --- |
| Choice | `decide.Choice`, `decide.ChoiceDesc` | One option from a list. |
| Score | `decide.Score` | One of 2 to 10 ordered levels, level 0 first. |
| True or false | `decide.Noul` | `true` or `false`. |

## Ask a question

```go
package main

import (
	"fmt"
	"log"

	"github.com/hybridgroup/yzma/exp/decide"
	"github.com/hybridgroup/yzma/pkg/llama"
)

func main() {
	if err := llama.Load(""); err != nil {
		log.Fatal(err)
	}
	llama.LogSet(llama.LogSilent())
	if err := llama.Init(); err != nil {
		log.Fatal(err)
	}
	defer llama.Close()

	d, err := decide.Open("lev-Q8_0.gguf", decide.Options{})
	if err != nil {
		log.Fatal(err)
	}
	defer d.Close()

	q := decide.ChoiceDesc("Which team should handle this?",
		decide.Option{Name: "billing", Description: "Charges, invoices, refunds"},
		decide.Option{Name: "technical", Description: "Bugs, outages"},
	)

	res, err := d.Decide("I was charged twice for order A-104.", q, "")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println(res.Answer, res.TopProbability)
}
```

The state can be a string or any value that encodes as JSON. The last argument of `Decide` is a category, such as `theme_routing` or `general_sentiment`. A Jev-Style model has a calibration temperature for each category. An empty category uses the global temperature.

`Result` holds the answer, the options, a probability for each option, and the number of input tokens. `res.Probability("billing")` gives the probability of one option.

## Many questions about one state

`DecideMany` reads the state once and then asks each question.

```go
results, err := d.DecideMany(state, []decide.Question{q1, q2, q3}, "")
```

`Options.ManyMode` picks how.

| Mode | What it does |
| --- | --- |
| `decide.ManyExact` | The default. The results are the same as from `Decide`. |
| `decide.ManyBatched` | Decodes up to 16 questions at once. It is faster, but a probability can move by a few hundredths. |

## Options

| Field | What it does |
| --- | --- |
| `Threads` | The CPU threads. 0 uses the default. |
| `ContextSize` | The context in tokens. 0 uses the default for the model family. |
| `MaxOptions` | The most options one question can have. 0 uses 256. |
| `BothOrders` | Also reads each choice question with the options in reverse order, and averages the two. This cancels a preference for the first option. |

## The llama-server API

`decide.ParseRequest` reads the JSON of the `/v1/systemone` API that `llama-server` serves, and `Decider.Answer` answers it. So a Go program can take the same requests as the server.

## In the browser

The package also builds with TinyGo for the browser and runs on `pkg/llamawasm`. Asking many questions about one state needs a `llama.cpp` module with ABI 10 or later. An older module still works, and decodes each question on its own. See the [`wasm/decide`](https://github.com/hybridgroup/yzma/tree/main/examples/wasm/decide) example.

A model that loads with `decide.Open`, such as Julia-1 or Laya, needs yzma 1.29.1 or later in the browser. Clef and Decision 2.0 need yzma 1.30.0 and a `llama.cpp` module with ABI 11 or later, which is v0.7.0 or later. With yzma 1.35.0 they need ABI 16, which is v1.1.1.

[Jeyzma](https://jeyzma.com) runs these models in a page. Its list has Julia-1, Laya, d1-omni 600M, Decision 3.0 edge, d1 2B, d1 3B and d1-Omni 2B, which load with `decide.Open`. It also has Jev-Style, JevK5 and decider, which load with their config files. A model file must be smaller than 2 GB to fit in a browser, so the larger models such as Lev, Kev and Clef do not run there.

## The example

The [`decide`](https://github.com/hybridgroup/yzma/tree/main/examples/decide) example runs all of the model families from the command line.

```shell
go run ./examples/decide/ -readout gguf -model ~/models/lev-Q8_0.gguf \
    -state '{"ticket": "I was charged twice for order A-104. Please refund the duplicate."}' \
    -question "Which team should handle this?" \
    -options '{"billing": "Charges, invoices, refunds", "technical": "Bugs, outages", "other": ""}'
```

`-readout` takes `jev`, `jevk5`, `decider` or `gguf`. Leave out `-options` for a true or false question, and add `-type score` with a JSON list of levels for a score question.
