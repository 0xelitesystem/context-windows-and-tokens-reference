# What the context window is

The context window is the maximum number of tokens a model can take into account in a single request, and it includes both what you send and what the model generates. It is the model's working memory for one call: everything it can see and produce has to fit inside it. When people say a model has a large or small context, they mean how many tokens fit in this window.

## Everything shares the budget

A common mistake is to think the window is only for your input. In fact the same budget covers the system instructions, the conversation history, any documents or retrieved content, the user's message, and the model's response, all together. If the window is a given size, and your input fills most of it, only a little room remains for the answer. Planning for output is part of planning the window: you reserve space for the response, because the model cannot generate beyond what the window leaves after the input.

## The window does not persist between calls

The model has no memory across separate requests beyond what you put in each one. It does not remember the previous conversation on its own; the application resends the relevant history in each call so the model can see it. This is why a chat application's cost and token use grow as a conversation lengthens: each turn resends more history. The window is per-request working memory, not a standing memory of everything that has been said. Anything you want the model to consider has to be present in the current request.

## Larger windows are not free capability

Models with large context windows can take in long documents or long histories, which is genuinely useful, but a large window has costs and limits of its own. Filling it costs more and runs slower, covered on the next page. More subtly, models do not always use every part of a long context equally well; information in the middle of a very long input can get less effective attention than information at the start or end. A large window lets you include more, but including more is not always better, and a focused, smaller context often produces a better answer than a sprawling one.

## Input versus output limits

Some models distinguish between how much you can put in and how much they will generate in one response, with a separate cap on output length that is smaller than the full window. This matters when you expect long output: even with room in the window, the model may stop at its output cap. Knowing both the total window and any separate output limit prevents the surprise of a response that cuts off not because the window was full but because the output cap was reached.

## Why the window shapes design

The window's size and shared nature drive many design choices: how much conversation history to keep, whether to summarize old turns, how much retrieved content to include, how to leave room for the answer. A system that ignores the window works until inputs grow, then fails or degrades in ways that are hard to diagnose. A system designed around the window, deciding deliberately what earns a place in each request, stays predictable as it scales. The following pages cover what the window costs and how to manage it.
