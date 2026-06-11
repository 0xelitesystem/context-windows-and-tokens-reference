# Cost and latency

Tokens are the unit you are billed in and a major driver of how long a response takes. Both cost and latency scale with how many tokens go in and how many come out, so managing tokens is managing your bill and your speed at the same time. A system that treats tokens carelessly is one that gets expensive and slow as it grows, often without the team noticing why.

## How billing usually works

Usage-based pricing for models is typically per token, and commonly input tokens and output tokens are priced separately, with output often costing more than input. This means a request's cost is the input tokens times the input rate plus the output tokens times the output rate. A request with a large input and a short answer is dominated by input cost; one with a short prompt and a long generated answer is dominated by output cost. Knowing which side dominates for your use tells you where to focus when trimming cost.

## Why long conversations get expensive

Because the model has no memory between calls, a chat resends the conversation history each turn, and that history grows. The tenth message in a long thread carries the cost of resending the previous nine alongside it. Cost per turn therefore climbs as a conversation lengthens, sometimes steeply. This is one of the most common sources of surprising bills: not any single expensive request, but many requests each carrying a growing tail of history. Strategies to bound the history, covered later, are largely cost-control strategies.

## Latency follows tokens too

The time to a response has two main parts: the time to process the input and the time to generate the output, and generation is usually the larger factor because the model produces output one token at a time. A long input adds processing time; a long output adds generation time roughly in proportion to its length. If responses feel slow, the output length is often the lever, because asking for a more concise answer both speeds it up and lowers its cost. Streaming the output to the user as it generates does not reduce total time but makes the wait feel shorter, since the user sees progress.

## Caching repeated input

When many requests share a large common prefix, such as a long system prompt or a fixed document, some providers offer ways to cache that repeated portion so it does not have to be reprocessed every time, reducing cost and latency for the shared part. Structuring prompts so the stable, repeated content comes first and the variable content comes last makes this kind of caching effective. Even without provider-side caching, being aware of what repeats across requests points you toward what is worth keeping constant and reusable.

## Treat tokens as a budget

The healthiest framing is to give each request a token budget and decide deliberately what earns a place in it, the same way you would budget any scarce resource. Every chunk of retrieved content, every retained turn of history, every verbose instruction competes for that budget and adds cost and latency. This does not mean starving the model of context; it means not spending tokens out of habit. A request that includes exactly what the task needs is cheaper, faster, and often produces a better answer than one padded with content the model did not need, because focused context beats bloated context on quality as well as cost.
