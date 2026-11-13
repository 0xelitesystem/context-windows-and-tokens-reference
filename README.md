# Context Windows and Tokens Reference

A language model reads and writes in tokens, which are chunks of text roughly the size of a short word or word-piece, not in characters or whole words. The context window is the maximum number of tokens the model can consider at once, covering everything in the request and the response together. Tokens drive what fits, what it costs, and how long it takes. Understanding them is the difference between a system that behaves predictably and one that fails in confusing ways when inputs grow.

## What is inside

- [01-what-a-token-is.md](01-what-a-token-is.md) how text becomes tokens and rough conversions
- [02-what-the-context-window-is.md](02-what-the-context-window-is.md) what the window includes and what it does not carry between calls
- [03-cost-and-latency.md](03-cost-and-latency.md) how tokens map to money and speed
- [04-what-happens-when-you-exceed-it.md](04-what-happens-when-you-exceed-it.md) truncation, errors, and lost instructions
- [05-managing-the-window.md](05-managing-the-window.md) keeping inputs within budget without losing what matters

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright (c) 2026 RBL Industries LLC.
