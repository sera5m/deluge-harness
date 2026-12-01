# Model Manipulation Techniques (Notes)

Notes on post-training / weight-space techniques that can be added as specialist organs or offline jobs in Deluge. These produce modified checkpoints that can then be registered with Ollama and appear in the normal presence/routing pool.

These are not core harness features today. They are optional specialist tasks a node can run on local weights.

## Abliteration (refusal direction removal)

Identifies a single “refusal direction” in residual-stream activations (Arditi et al. 2024) by contrasting harmful vs. harmless prompts, then projects that direction out of the weights (orthogonalization). No full retrain. Produces models that refuse far less while keeping most other behavior. Tools such as Heretic automate the search for good settings.

Practical for Deluge: long-running specialist task on a node that holds the original weights. Output a new checkpoint and register it.

## Activation steering / representation engineering

Generalization of the same idea. Find a direction in residual-stream activations that correlates with a behavior (truthfulness, sycophancy, style, refusal, etc.) and add or subtract a scaled version of that vector at inference time. Can also be baked into weights. Useful for temporary, reversible control or for testing a direction before committing to a permanent edit.

## Model merging (TIES, DARE, SLERP, task arithmetic)

Combine two or more fine-tunes (or base + task vectors) by arithmetic on weights. No additional training.

- **SLERP**: spherical interpolation between two models.
- **TIES**: trim small deltas, elect dominant signs, merge only agreeing parameters.
- **DARE**: randomly drop most of each task vector’s deltas and rescale the survivors.
- **Task arithmetic**: add or subtract fine-tuning deltas.

mergekit is the standard tool. Minutes-long job. High practical value for stitching capabilities (coding + instruction-following + domain specialty) or subtracting unwanted behaviors. One of the easiest to automate first on local nodes.

## Knowledge / fact editing (ROME, MEMIT)

Closed-form linear algebra edits that rewrite specific factual associations stored in MLP weights.

- **ROME**: rank-one update to insert or change a single fact.
- **MEMIT**: scales the same idea to thousands of simultaneous edits by distributing residuals across layers.

Useful for narrow corrections. Later work shows some edits suppress retrieval rather than cleanly overwrite knowledge, so post-edit evaluation is required.

## Weight-space programming / self-rewriting (emerging)

Models can inspect another model’s (or their own) weights, diagnose failures, and write targeted edits without gradients. 2026 results include small models being repaired by a larger editor and a 27B model rewriting its own weights to improve held-out accuracy. Still experimental and scale-dependent.

## Sparse pruning + targeted repair

Zero out or prune specific neurons/weights, then apply small compensatory edits to recover performance. Can be driven by an agent optimizing a metric. Useful for shrinking models or removing circuits.

## Integration notes for Deluge

- Frame any of these as a specialist task: head sends model name + parameters, node runs the job, returns a new checkpoint path or registers it with Ollama.
- Hardware: scythe (~31 GB RAM, 6 GB VRAM) is tight for large models in full precision; ash-laptop is better suited when online. Prefer smaller models or quantized intermediates.
- Evaluation after the edit is mandatory; side effects are common.
- Director decides when an edit is worth running. The harness just needs to support the task type and result registration.
- Lowest-friction starting points: model merging (mergekit) and activation steering. Abliteration and knowledge editing are next. Weight-space programming is further out.

## References (high-level)

- Arditi et al. 2024 — refusal mediated by a single direction (basis of abliteration).
- mergekit — TIES, DARE, SLERP, task arithmetic.
- ROME / MEMIT — rank-one and mass knowledge editing.
- Recent weight-space programming / self-rewriting work (2026).
