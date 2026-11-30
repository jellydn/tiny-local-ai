# 7. Train your own AI model (optional)

Training from scratch starts with random weights. Fine-tuning starts with learned weights. This chapter teaches the first approach and introduces collaborative training. It is not a recipe for recreating Inkling 2 Mini.

## 1. Train a tiny model first

Follow the [character-level Shakespeare experiment in the main handbook](https://github.com/jellydn/tiny-local-ai#train-a-small-model-from-scratch). Use a separate checkout and Python environment. Start on CPU to understand the workflow before trying GPU acceleration.

- A tokenizer maps text to numbers.
- A transformer predicts the next token.
- Loss measures prediction error; gradients describe how changing weights affects loss.
- An optimizer uses gradients to update weights.
- A checkpoint saves the learned weights and, for resuming training, optimizer state and progress.

Keep a separate validation dataset. Compare validation loss before and after training and generate text using the same prompts. A falling training loss alone does not prove learning generalises.

## 2. Try Apple MLX

[MLX](https://github.com/ml-explore/mlx) is an array and machine-learning framework for Apple silicon. Study the training examples in [MLX Examples](https://github.com/ml-explore/mlx-examples). For adapter training rather than pretraining, see [MLX LM](https://github.com/ml-explore/mlx-lm) and [Step 6](6-fine-tune.md).

Use your M1 Max first. A 10-million-parameter GPT is an illustrative next target, not a measured hardware limit. Start smaller, measure memory and tokens per second, and increase size gradually. Record the dataset licence, tokenizer, architecture, seed, optimizer settings, checkpoint and elapsed time.

## 3. Explore CrowdGPT

[CrowdGPT](https://www.crowdgpt.net/#home) is a project to explore collaborative model training with volunteer computers. Read its current documentation and inspect the client, coordinator and aggregation code before running anything. Participating in an existing shared model is different from creating your own model.

Study how workers receive model versions and training data, perform local updates, and return results for aggregation. Check the current supported hardware, licence, network requirements and upload behaviour upstream; these have not been independently verified for this chapter. Do not run an unreviewed installer or submit private datasets or credentials. Use a separate environment and a bounded experiment if the client supports it.

## 4. Design a two-Mac experiment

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

## 5. Publish what you learned

Publish a small model to [Hugging Face](https://huggingface.co/) only after checking dataset and model licences. Include a model card with intended use, architecture, training data, evaluation results and limitations. Do not commit large checkpoints to this handbook.

| Milestone | Evidence of completion |
| --- | --- |
| Tiny GPT | Saved checkpoint, validation loss and generated sample |
| Apple silicon experiment | Recorded hardware, settings, memory and speed |
| CrowdGPT exploration | Notes on the actual worker and coordinator protocol |
| Two-worker experiment | Reproducible aggregation and comparison with single-worker baseline |
| Model release | Model card, licence and evaluation |

## Further reading

- [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero)
- [nanoGPT](https://github.com/karpathy/nanoGPT)
- [nanochat](https://github.com/karpathy/nanochat)
- [Hivemind](https://github.com/learning-at-home/hivemind)

This learning plan was drafted on 1 December 2026. The proposed experiments have not been executed, and current external compatibility and installation instructions require verification before use.
