# What happens when you exceed it

When a request would push past the context window, something has to give, and the way it gives depends on how your system is built. The outcomes range from a clean error to silent loss of important information, and the silent cases are the dangerous ones, because the system keeps working while quietly dropping what it needed.

## The hard error

The simplest outcome is that the request is rejected because it is too large. The model or the interface returns an error saying the input exceeds the limit, and nothing is generated. This is inconvenient but honest: you know immediately that the request did not fit, and you can respond by trimming it. A hard error is far better than the alternatives, because it surfaces the problem at the moment it happens rather than hiding it in a degraded answer.

## Silent truncation

A more troublesome outcome is truncation, where the system cuts the input down to fit, often by dropping the oldest or the overflow content, and proceeds. The request succeeds and an answer comes back, but the model never saw the dropped portion. If what got cut was important, the conversation's earlier context, a key instruction, part of a document, the answer is based on incomplete information, and nothing in the response signals that. This is how systems produce confidently wrong answers as inputs grow: the relevant material was silently removed before the model saw it.

## Losing the instructions

A specific and painful case of truncation is when the system instructions or the most important context get pushed out by accumulating history or content. If instructions sit at the start and old content is dropped from the start, or if instructions sit at the end and they get cut, the model can lose the very guidance that keeps it on task. The result is a model that suddenly behaves differently in a long conversation, ignoring rules it followed earlier, because those rules are no longer in the window. Diagnosing this is hard if you do not suspect truncation, because the prompt looks fine in your code; it is the assembled request that overflowed.

## Degraded use of long context

Even when everything fits, pushing close to the limit can degrade quality in subtler ways. A model may attend less effectively to information buried in the middle of a very long input, so a relevant detail that technically fit can still be underused. The answer is not wrong because something was dropped, but because the model did not weigh a distant part of the context strongly. This is a softer failure than truncation but a real one, and it argues for keeping context focused rather than maximal even when more would fit.

## Why you must design for the limit

The common thread is that exceeding the window rarely announces itself helpfully unless you make it. A system that does not track token counts will eventually overflow, and whether that surfaces as a clean error or a silent wrong answer is up to your design. Measuring the assembled request's token count before sending, reserving room for the output, and deciding deliberately what to drop when space runs short, rather than letting something be dropped arbitrarily, turns an unpredictable failure into a managed one. The next page covers how to do that.
