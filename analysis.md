# Analysis

## Layer 6, Head 11

This attention head appears to have learned to attend to the token that
immediately precedes each token in the sequence. In both example sentences,
each word's highest attention weight is placed on the word directly before
it, forming a clear sub-diagonal pattern in the attention diagram. This
is the complement of the next-token pattern: where Layer 3 Head 10 looks
forward, this head consistently looks backward, suggesting BERT dedicates
separate attention heads to both directions of local context.

Example Sentences:

- "Every morning she [MASK] coffee before leaving the house."
- "She carried a heavy [MASK] up the stairs."

## Layer 8, Head 11

This attention head appears to have learned to capture the relationship
between verbs and their direct objects. In both example sentences, the verb
in the sequence attends most strongly to the noun phrase that directly
follows it as its object: "carried" attends brightly to the masked noun
(the thing being carried), and the masked verb in the second sentence
attends strongly to "coffee" (the thing being consumed). Additionally,
the preposition "before" attends toward "leaving", suggesting this head
may more broadly track verbs and the complements they govern.

Example Sentences:

- "She carried a heavy [MASK] up the stairs."
- "Every morning she [MASK] coffee before leaving the house."
