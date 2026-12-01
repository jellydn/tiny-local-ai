# Step 7: Train your own model (optional)

[Fine-tuning](6-fine-tune.md) changes a model that already knows language. Training your own model, also called [pre-training](glossary.md#pre-training), starts from random weights and teaches the model language from nothing. This page explains the difference, why almost nobody should pre-train a useful model, and the cheaper options between the two. Then it shows how to train a tiny model to learn how training works.

[Back to the learning base](README.md) · Previous: [Step 6: Fine-tune](6-fine-tune.md) · Next: [Step 8: Watch your server](8-watch.md)

> **Not tested on this hardware.** Nobody has run the experiments on this page for this learning base. Costs and times are source-reported. Use them to plan, then measure.

**Sources checked: 1 December 2026.**

## Fine-tuning and pre-training are different jobs

| | Fine-tune an existing model ([Step 6](6-fine-tune.md)) | Pre-train your own model |
| --- | --- | --- |
| **Starts from** | Learned weights that already know language | Random weights |
| **Data** | A few hundred to a few thousand examples of your task. Liquid AI suggests 500 to 5,000 ([source](https://docs.liquid.ai/lfm/fine-tuning/overview)). | Billions to trillions of tokens of cleaned text. Meta reports about 15 trillion tokens for Llama 3.1 ([model card](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/MODEL_CARD.md)). |
| **Compute** | One Mac or one rented GPU for minutes to hours | Many GPUs for days to months. Meta reports 1.46 million H100 GPU hours for Llama 3.1 8B (same model card). |
| **Evaluation** | Compare with the base model on your test examples | Build your own benchmarks for general skills, safety and your task, and run them on many checkpoints |
| **Result** | The same model, better at one narrow task | A new base model that you must still fine-tune before it follows instructions |

All numbers in this table are source-reported.

### What pre-training costs

- **Data.** You must collect, clean, deduplicate and check the licence of a very large amount of text. A bigger model also needs more text: the Chinchilla paper reports that for every doubling of model size, the number of training tokens should also double ([Hoffmann et al., 2022](https://arxiv.org/abs/2203.15556)).
- **Compute.** The GPU hours above are for one finished 8B model. Failed runs and experiments come on top of that.
- **Evaluation.** A falling loss does not show that the model is useful. You must measure general skills and check for harmful output, and you have no earlier version of your model to compare with.

### Why almost nobody should pre-train

Open models such as Inkling 2 Mini, LFM2.5 or Llama already contain this work. A small budget does not train a model that competes with them. Karpathy's [nanochat](https://github.com/karpathy/nanochat) shows the scale: about $48 of rented time (about 2 hours on 8 H100 GPUs) trains a model that matches GPT-2 from 2019, and he compares talking to it with talking to a kindergartener (source-reported). A free open model of the same size is much more capable.

Pre-train only to **learn how training works**, or when you do research and have a real budget. For a useful result, start from an existing model.

## Middle options

When a prompt, [RAG](6-fine-tune.md#should-i-fine-tune) or a LoRA fine-tune is not enough, try these before you pre-train. Each one costs less than pre-training from scratch.

| Option | What it is | Good for | Source |
| --- | --- | --- | --- |
| **[Continued pre-training](glossary.md#continued-pre-training)** | Train an existing model more on plain text from one domain or language, with the next-token task | A language or field the model knows badly, such as legal or medical text | [Gururangan et al., 2020](https://arxiv.org/abs/2004.10964) reports gains from extra domain text. Liquid AI's [LFM3-1.7B model card](https://huggingface.co/LiquidAI/LFM3-1.7B) links a notebook that teaches it Turkish this way. |
| **[Distillation](glossary.md#distillation)** | Let a big model write answers, check them, then train a small model on them | A small, fast model for one task that a big model already does well | [Hinton et al., 2015](https://arxiv.org/abs/1503.02531). Check the teacher model's licence first. |
| **A tiny domain model** | Train a small, special model, such as a classifier that sorts text into labels or a router that sends each request to the right model or tool | A decision with a fixed list of answers, where a chat model is too big or too slow | [SetFit](https://github.com/huggingface/setfit) reports competitive accuracy with only 8 labelled examples per class on one sentiment dataset. |

A tiny domain model often starts from a small pre-trained model too. SetFit fine-tunes a small sentence model and adds a classifier on top. That is much cheaper than any chat model.

## Learn by training a tiny model

The rest of this page is for learning, not for making a useful model.

### 1. Train a tiny model first

Follow the [character-level Shakespeare experiment in the main handbook](https://github.com/jellydn/tiny-local-ai#train-a-small-model-from-scratch). Use a separate checkout and Python environment. Start on CPU to understand the workflow before trying GPU acceleration. nanoGPT reports that its CPU settings train in about 3 minutes and reach a validation loss of about 1.88 (source-reported, [nanoGPT](https://github.com/karpathy/nanoGPT)).

- A tokenizer maps text to numbers.
- A transformer predicts the next token.
- Loss measures prediction error; gradients describe how changing weights affects loss.
- An optimizer uses gradients to update weights.
- A checkpoint saves the learned weights and, for resuming training, optimizer state and progress.

Keep a separate validation dataset. Compare validation loss before and after training and generate text using the same prompts. A falling training loss alone does not prove learning generalises.

### 2. Try Apple MLX

[MLX](https://github.com/ml-explore/mlx) is an array and machine-learning framework for Apple silicon. Study the training examples in [MLX Examples](https://github.com/ml-explore/mlx-examples). For adapter training rather than pretraining, see [MLX LM](https://github.com/ml-explore/mlx-lm) and [Step 6](6-fine-tune.md).

Use your M1 Max first. A 10-million-parameter GPT is an illustrative next target, not a measured hardware limit. Start smaller, measure memory and tokens per second, and increase size gradually. Record the dataset licence, tokenizer, architecture, seed, optimizer settings, checkpoint and elapsed time.

### 3. Explore CrowdGPT

[CrowdGPT](https://www.crowdgpt.net/#home) is a project to explore collaborative model training with volunteer computers. Read its current documentation and inspect the client, coordinator and aggregation code before running anything. Participating in an existing shared model is different from creating your own model.

Study how workers receive model versions and training data, perform local updates, and return results for aggregation. Check the current supported hardware, licence, network requirements and upload behaviour upstream; these have not been independently verified for this chapter. Do not run an unreviewed installer or submit private datasets or credentials. Use a separate environment and a bounded experiment if the client supports it.

### 4. Design a two-Mac experiment

This is a proposed educational design, not a tested pipeline. Use the same tiny model architecture, tokenizer and initial checkpoint on both Macs.

```mermaid
flowchart TD
    A[Coordinator: initial checkpoint] --> B[M1 Max: train shard A]
    A --> C[M2 Pro: train shard B]
    B --> D[Validate and average updates]
    C --> D
    D --> E[Evaluate on held-out data]
    E --> A
```

Start with manual checkpoint exchange on a trusted local network. Later, optionally use FastAPI for a coordinator, SQLite for round metadata and MLX for workers. Keep all experiment code and weights outside this handbook.

For a simple synchronous federated averaging experiment, each worker starts from the same weights and trains on a different shard. Average corresponding weights, weighted by each worker's number of training examples. Reject incompatible model versions, shapes, non-finite values and duplicate submissions. Save the resulting checkpoint as the next round's starting point. This is a simplified baseline, not a claim about CrowdGPT's actual aggregation algorithm.

Compare against single-machine training on the same total data and comparable token budget. Record validation loss, elapsed time, tokens processed, network bytes and peak memory. Distributed training may be slower or converge differently. Untrusted workers introduce poisoning risks; basic validation does not eliminate them.

### 5. Publish what you learned

Publish a small model to [Hugging Face](https://huggingface.co/) only after checking dataset and model licences. Include a model card with intended use, architecture, training data, evaluation results and limitations. Do not commit large checkpoints to this handbook.

| Milestone | Evidence of completion |
| --- | --- |
| Tiny GPT | Saved checkpoint, validation loss and generated sample |
| Apple silicon experiment | Recorded hardware, settings, memory and speed |
| CrowdGPT exploration | Notes on the actual worker and coordinator protocol |
| Two-worker experiment | Reproducible aggregation and comparison with single-worker baseline |
| Model release | Model card, licence and evaluation |

## Read more

- [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero)
- [nanoGPT](https://github.com/karpathy/nanoGPT) and [nanochat](https://github.com/karpathy/nanochat)
- [llm.c](https://github.com/karpathy/llm.c)
- [Hivemind](https://github.com/learning-at-home/hivemind)
- [Training Compute-Optimal Large Language Models (Chinchilla)](https://arxiv.org/abs/2203.15556)
- [Don't Stop Pretraining: Adapt Language Models to Domains and Tasks](https://arxiv.org/abs/2004.10964)
- [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)

The learning plan in the second half of this page was drafted on 1 December 2026. The proposed experiments have not been executed, and current external compatibility and installation instructions require verification before use.
