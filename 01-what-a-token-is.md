# What a token is

A model does not read text the way people do, letter by letter or word by word. It reads tokens, which are the units a tokenizer breaks text into before the model sees it. A token is often a common word, a word-piece, or a chunk of characters, and the exact split depends on the tokenizer the model uses. Everything about cost, limits, and throughput is measured in tokens, so it is the unit that actually matters when building on a model, even though people naturally think in words.

## How text becomes tokens

The tokenizer splits text using a vocabulary learned from large amounts of text, favoring common sequences as single tokens and breaking uncommon ones into smaller pieces. A frequent short word may be one token. A longer or rarer word may be split into several. Spaces and punctuation are part of the tokenization too. This is why you cannot perfectly predict a token count from a character count: the same number of characters can be more or fewer tokens depending on how common the sequences are.

## Rough conversions

For everyday English, a useful rule of thumb is that a token is around four characters, and a hundred tokens is roughly seventy-five words. These are approximations and vary with the content. The point of carrying a rough conversion is to estimate quickly whether a document will fit and what it will cost, not to count exactly. When precision matters, you count actual tokens with the model's tokenizer rather than estimating, but for planning, the rough ratio is enough to reason with.

## What inflates token counts

Several things use more tokens than you might expect. Code, with its punctuation and unusual sequences, often tokenizes less efficiently than prose. Languages other than English, and especially scripts the tokenizer was less trained on, can take more tokens per equivalent meaning. Numbers, unusual formatting, and repeated structure all add up. Whitespace and markup count too. When a prompt is unexpectedly large or expensive, the cause is often content that tokenizes inefficiently rather than content that is long in words.

## Why it matters that the model thinks in tokens

Because the model operates on tokens, the limits and costs you deal with are in tokens, and intuitions built on word or character counts can mislead. A document that looks short can be token-heavy if it is dense code or an unusual language; a document that looks long can be token-light if it is plain, common English. Building a habit of thinking in tokens, and of measuring rather than guessing when it matters, keeps you from being surprised by a prompt that does not fit or a bill that is larger than expected. The next pages build on this unit to explain the window, the cost, and how to manage both.
