---
name: fix-ai-slop-text
description: Use when text for readers must sound as if a person wrote it, either while drafting it or when existing text of any kind reads as AI-written.
---

# fix-ai-slop-text

AI text is recognised by its shapes more than by its words. The same few shapes come back in every paragraph, label and list. This skill removes the shapes and keeps the meaning.

## When to use

- A draft for readers is ready: an article, a product page, an email, a guide, a caption, a label, a script to say aloud.
- Somebody says that a text sounds like AI, like marketing or like a template.
- You are about to write such a text. Apply the rules while you write, then run the method once over the result.

## When not to use

- **Quotations, legal wording, code, data and defined terms.** Leave them exactly as they are.
- **A text that a person wrote and likes.** Correct what was asked for. Their habits are their voice.
- **Missing or doubtful facts.** Ask for them or mark the gap. Better wording cannot repair a claim that nobody can support.

## Method

1. **Read** the whole text once, and all items of one kind in a row: all labels, all openings, all reasons, all list items. Most shapes show only in a row.
2. **Note** the reader, the job of each part and any house style that comes with the text. House style wins over the rules below.
3. **Mark** each place where one of the six rules applies. Leave everything else alone.
4. **Rewrite** the marked places. Say what the original says: same facts, numbers, names, conditions and degree of certainty.
5. **Read** the result aloud, again in a row. Look for new shapes that the rewrite brought in, such as five sentences that now start with "If you".
6. **Compare** each rewritten line with its original. Where the original was clearer or more natural, put it back. If the same line appears in two places, change both.

### Rule 1. A label names the text; it does not comment on it

A heading or label describes the content below it in the fewest ordinary words, often one to three. It does not tell the reader what to think of the content, how to feel about it or that it works. The same goes for a sentence whose only message is that something is important, essential, powerful or worth knowing: cut it, or say what happens. Cut empty promises such as "peace of mind" or "with confidence" as well; do not replace them.

Leave out "the" at the start of a short label. "The" stresses the word after it and says that there is only one: "The reason" claims a single reason, "Reason" does not. Use it only when you mean that. A row of labels that all start with "The" is a mould of its own.

A plain label may repeat across pages. Do not make it clever or specific to look original. A longer heading is fine when it is a real question or instruction, or when it names a situation: "When the guest arrives late". Rule 2 applies to labels too.

| Before | After |
|---|---|
| Why this works | Reason |
| What changes when you do this | Result |
| The mistake that costs you | Common mistake |
| Sleep matters because it is essential for recovery. | Muscles repair themselves while you sleep. |

### Rule 2. Say the thing and stop

Cut the half of the sentence that says what the thing is not: "X, not Y", "X rather than Y", "not just X but Y", "it's not about X, it's about Y". Keep the contrast only if the reader would really mix up the two, or if the difference is the point of the text.

| Before | After |
|---|---|
| Write down the total, not a rough guess. | Write down the total. |
| It's not about spending less. It's about knowing where the money goes. | Know where the money goes. |
| Butter, not margarine: margarine will not brown. | Keep it. The reader needs the difference. |

### Rule 3. Vary the wording in a set, and only where it stays natural

Parallel items may keep the same structure and the same order of parts. Their wording should not come from one mould. When most items in a row open with the same word or the same phrase, change some of them: a time, a place, a situation, a question from another angle. Split a sentence that carries three ideas. Vary a question only if the same answer still fits it.

Variation never costs clarity. Do not use the passive voice, a bare noun phrase or a synonym only to be different. A short list of commands or a list of "-ing" forms can stay as it is if it reads well.

| Before | After |
|---|---|
| Use when the pan is too hot. / Use when guests are late. / Use when the sauce splits. | When the pan is too hot. / Your guests are late. / For a sauce that has split. |
| What is a budget? / What is a buffer? / What is a sinking fund? | What is a budget? / How big should a buffer be? / When do you need a sinking fund? |
| You skip the rest day. | Keep it. "The rest day is skipped" is only different, and worse. |

### Rule 4. Give a cause in plain words

A reason says what happens. It is no small theory. The typical shape is one balanced sentence, "X does this, so / which / while Y does that", with an ending that sums up the effect. Break it: say what a person does and what follows. Two short sentences, or one simple "if" sentence, are enough. Do not give all reasons in a set the same new shape.

| Before | After |
|---|---|
| Dim light signals the body to rest, which allows sleep to arrive before worry takes hold. | Bright light keeps you awake. Turn it down an hour before bed. |
| A written list externalises the decision, so the shopper resists impulse. | If you have a list, you buy what is on it. |

### Rule 5. People do things

Put a person or a physical thing in front of the verb. An idea, a process or a document does not invite, surface, land, hide, unlock, anchor or shape anything. Replace the abstract noun with what somebody does, sees or says.

| Before | After |
|---|---|
| A budget creates clarity around spending decisions. | With a budget you can see what is left before you buy. |
| A long report hides the main point. | Nobody finds the main point in a long report. |

### Rule 6. Speech must be sayable

Read every line that somebody will say or that a character says. If you would not say it to a person you know, rewrite it. Use contractions, ordinary words and one question at a time; two short questions that belong together may stay. Put one thought in each sentence: no reason inside the question. Do not announce to people what they feel as if it were a fact, and do not speak in the terms of a method. If the text teaches a method that names feelings, keep the feeling and ask about it: "Are you worried about the extra work?"

Softeners such as "Sounds like" and "I might be wrong, but" are a mould too. Use each at most once in a set, and prefer a plain question.

| Before | After |
|---|---|
| "You are tired, and you require an earlier end to the evening." | "You look tired. Shall we call it a night?" |
| "I would like to understand what prevented the payment." | "What happened with the payment?" |

## Quality standards

- Is every fact, number, name and condition of the original still there, and nothing added?
- Does each label describe its content without judging it?
- Does every remaining contrast carry a difference that the reader needs?
- Read in a row, do the items of one kind avoid one shared opening?
- Does each reason say what happens, in words a friend would use?
- Is a person or a physical thing the subject wherever somebody acts?
- Would you say each spoken line aloud?
- Is every changed line at least as clear as its original?

## Output artifacts

The skill produces text and no file of its own. It returns the finished text in the format it came in. For a rewrite, add a short list of the changed lines with the number of the rule, unless the caller wants the text alone.

## Guardrails

- **Never change the meaning.** Test: a person who relies on the original would act in the same way after reading the rewrite.
- **Never add colour.** No invented detail, story, opinion, joke or typing error to look human. Test: each new word has a source in the original.
- **Never rewrite for the sake of it.** Test: for each changed line you can name the rule that required it.
- **Never trust one reading.** AI models miss shapes that people see at once. When a person says that a line sounds like AI, treat it as true, find the shape and look for it in the rest of the text.

## Examples

**Bad.** The text asserts, contrasts and theorises:

> **Why it works.** Regular watering isn't just a chore, it's the foundation of a healthy garden. Consistent moisture signals the roots to grow deeper, which allows the plant to withstand heat.

**Good.** The label names the content and the text says what happens:

> **Reason.** Water the garden regularly. The roots grow deeper, and the plant copes better with heat.

**Bad rewrite.** It only swaps one mould for another: "If you water regularly, the roots grow deeper. If you prune in spring, the plant branches out. If you mulch, the soil stays moist."

**Good rewrite.** "Water regularly and the roots grow deeper. A plant that you prune in spring branches out. Mulch keeps the soil moist."
