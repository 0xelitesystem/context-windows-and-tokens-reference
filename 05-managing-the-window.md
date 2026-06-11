# Managing the window

Keeping requests within the context window, without losing what matters, is a core part of building on a model. The goal is to fit the task into the token budget deliberately, deciding what earns a place, rather than letting the system overflow and drop content arbitrarily. A handful of techniques cover most cases.

## Measure before you send

The foundation is knowing how many tokens a request will use before you send it. Counting the assembled request, system instructions, history, retrieved content, and user message, against the window, and reserving room for the expected output, lets you act before overflowing rather than after. A system that tracks its own token use can decide what to trim while it still has the information to choose well, instead of letting a truncation mechanism cut blindly. This measurement is the difference between managing the window and being managed by it.

## Bound the conversation history

In a chat, the history grows without limit unless you bound it, driving both cost and the risk of overflow. Two common approaches help. You can keep only the most recent turns, dropping older ones once the conversation is long, which works when old context stops being relevant. Or you can summarize older turns into a compact recap that preserves the important points in far fewer tokens, replacing the verbose history with its essence. Summarizing keeps long-running context alive within budget, at the cost of an extra step and some lost detail. Many systems combine the two: a running summary plus the last few verbatim turns.

## Retrieve, do not include everything

When the model needs information from a large body of content, do not put all of it in the prompt; retrieve only the relevant pieces, as covered in the RAG reference. This keeps the context focused on what the current question needs and leaves the rest out of the budget. The discipline of retrieving the relevant subset rather than including the whole corpus is both a window-management technique and a quality technique, because a focused context usually produces a better answer than one padded with material the model did not need.

## Keep instructions safe from truncation

Place the content that must never be lost, the system instructions and the most critical context, where your truncation strategy will not cut it, and make sure your trimming logic protects it explicitly. If you drop old history to make room, ensure the instructions are not part of what gets dropped. The failure where a model loses its guidance in a long conversation is preventable by treating the instructions as protected and trimming only the expendable content around them. Decide what is sacred and what is sacrificial, and enforce that in the assembly logic.

## Trim the content itself

Beyond managing what to include, you can reduce the tokens each piece costs. Concise instructions do the same job as verbose ones in fewer tokens. Removing redundant boilerplate, trimming retrieved chunks to their relevant portion, and asking for concise output where long output is not needed all stretch the budget. The aim is not to starve the model but to spend tokens on what affects the answer and not on what does not. A request assembled this way, measured, bounded, focused, and trimmed, stays within the window predictably and tends to produce better answers than one that fills the window for its own sake.
