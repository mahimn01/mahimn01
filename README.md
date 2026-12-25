### Mahimn Patel

I’m a first-year student at the University of Toronto, where I plan to study applied mathematics.

I work on numerical computing and machine learning systems, with a particular interest in making models faster, more memory-efficient and more reliable.

I contribute to [MLX](https://github.com/ml-explore/mlx) and [JAX](https://github.com/jax-ml/jax). I helped [reduce peak memory in MLX’s checkpointed backward pass](https://github.com/ml-explore/mlx/pull/4907#issuecomment-7027258851) and added [the beta quantile function to JAX](https://github.com/jax-ml/jax/pull/41996).

I’m working on [MLX-LM’s prompt cache](https://github.com/ml-explore/mlx-lm/pull/2154). I [measured how much time and memory it takes](https://github.com/mahimn01/ai-lab/tree/main/bench/prefix_cache) to ask a second question about the same document on Apple silicon.

I wrote [rigel](https://github.com/mahimn01/rigel), a small engine that runs a few language models on a Mac’s GPU. It takes a list of prompts and writes up to 32 answers at the same time. With Qwen3.5-0.8B on an M1 Max, it wrote 32 texts of 512 tokens in 5.8 seconds. mlx-lm took 8.9 in the same number format, and oMLX, llama.cpp and vllm-metal took 15.2 to 17.3. On an M5 Pro, with a bigger model and long prompts, mlx-lm was about twice as fast.

I use [Alnair](https://github.com/mahimn01/alnair) every day. It starts Claude Code, Codex or Antigravity. It also has a checker for answers from my notes, which refuses one when the quote isn’t in the source it cites.

I also build tools for quantitative research and contributed [benchmark-relative portfolio statistics to NautilusTrader](https://github.com/nautechsystems/nautilus_trader/pull/4251).

[mahimn.dev](https://mahimn.dev) · [Research and projects](https://mahimn.dev/projects) · [Open source](https://mahimn.dev/open-source) · [Email](mailto:mahimn.patel@mail.utoronto.ca)
