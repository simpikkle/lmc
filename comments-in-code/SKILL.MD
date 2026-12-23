---
name: comments-in-code
description: "Write, update and review code comments that tell readers what the code cannot. Use whenever writing or changing code, adding docstrings or API documentation, reviewing a diff, or when the user mentions comments, documentation or unclear code, even if they do not ask for comments directly."
---

# Writing code comments

Comments exist to record what was in the designer's mind but cannot be expressed in code. Judge each one by whether it saves the next reader from working something out or getting it wrong.

## Workflow

1. Read the surrounding code first. Note its comment format, its terms, and what is not obvious from the code.
2. Comment interfaces first, then the parts inside that need it.
3. Reread each comment as a newcomer. Delete it if it adds nothing, and sharpen it if it leaves a question open.
4. When asked to review, check the comments against the rules below. List each problem with its location, why it matters and a suggested rewrite, starting with comments that are wrong or misleading. Do not edit files unless asked.

## Scope

- Give every public class, function and non-obvious field an interface comment. Inside bodies and on private helpers, comment only what is not obvious.
- Match the codebase's existing comment format. If there is none, use the language's standard one.
- Correct existing comments that your change makes wrong. Leave unrelated ones alone.

## What to say

### Don't repeat the code

Before keeping a comment, ask whether someone could write it just by reading the line beside it. If so, delete it.

Instead of:

```
// Increment the retry count
retryCount++;
```

Write:

```
retryCount++;
```

### Reference values

Do not put literal values in the comment - this is duplication and can be stale. Instead, reference where the values can be looked up.

Instead of:

```
// The timeout is 20s by default
timeout: number | null;
```

Write:

```
// Timeout is specified per region in manifest/env-[region].xml
timeout: number | null;
```

### Give the bigger picture

Above a block of non-trivial code, say in a sentence what it achieves overall and why it exists. The reader should be able to predict the code from the comment.

Instead of:

```
// Loop over jobs, check the host, push to the batch
for (const job of queue) { ... }
```

Write:

```
// Pack as many queued jobs as possible into one request per host.
for (const job of queue) { ... }
```

## Interface comments

### Include a WHY behind a method where known

instead of constructing a comment solely from the code, reference the materials used to work on the task to specify why the method exist (when appropriate).

Instead of:

```
/** Gets the user. */
function getUser(id: string): User | null
```

Write:

```
/**
 * Looks up a user, including deactivated ones - see TICKET-123 for details
 */
function getUser(id: string): User | null
```

### Keep internals out

Leave implementation details out of interface comments unless the caller has to know them. Put them inside the body instead. Exposed internals invite callers to depend on them and make the comment go stale.

Instead of:

```
/** Walks the LRU list and unlinks tail nodes until size < max. */
function trim(): void
```

Write:

```
/** Frees up space by dropping the entries unused for longest. */
function trim(): void
```

## Comments inside the code

### Explain what and why, not how

Inside a method, explain what a block is for and why it is done this way: the constraint, the bug being avoided, the ordering. The code already shows how. Short, clear methods often need no inner comments.

### Document each decision once

Pick the most obvious place for a fact and point to it from elsewhere. For something already documented outside the code, link to it.

### Record cross-module decisions

When a decision ties several files together, write it where a developer changing it is sure to look. With no natural place, use the project's design notes file and add a short pointer in each affected file.

Instead of:

```
// 7 is the new status
```

Write:

```
// Adding a status? See "Status codes" in design-notes.md
// for the other places that must change.
```

## When to write and update

### Check comments against the diff

Before finishing, read through the whole change and make sure every comment is still true, including interface comments of methods whose behaviour changed.

## Agent habits

### Report stale or conflicting comments

AI agents rely on the comments to understand the codebase. If you notice a stale comment while reading the code, it needs to be addressed or at least reported.

### Don't invent reasons

Write a reason only if the code, tests, history or the user supports it. If the reason matters and is unknown, ask or tell the user. A confident wrong comment is worse than none.

### Preserve hard-won knowledge

Don't delete warnings, workarounds, issue links, licence headers or tool directives just because they look odd. Move them with the code they describe, and remove them only when you can show they no longer apply.

### Be concise

Try to keep the comments or documentation short while including all the necessary information. Avoid repetition and use common software engineering terminology.
