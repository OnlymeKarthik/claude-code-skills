---
name: safe-to-publish-review
description: Review a write-up, blog post, README, project page or portfolio entry before it goes public, and flag what it reveals that shouldn't be shared yet, then propose a safer version. Use this whenever the user is about to publish, post, deploy or push text about research, a paper, a startup idea, an internal project or personal details, and especially when they mention a paper under review, double-blind review, a thesis, a patent, an employer or client, or say "don't share the parts that shouldn't be shared". Use it even if they only say "is this okay to put on my site?".
---

# Safe-to-publish review

People write about their work in the order they understand it, not in the order that is safe to share. This skill is the pause between "I wrote it" and "it's public". The goal is to keep the post useful while removing only what could hurt the author.

## What to look for

Read the whole text, then check each category. Quote the exact sentence for every finding so the user can judge it themselves.

1. **Method details that may be the contribution.** Model names, dataset sizes, hyperparameters, training tricks, architecture choices, filter settings, novel constraints. If a paper is under review, these are what a reviewer or competitor would match. Plain-language descriptions of the idea and design are usually fine.
2. **Numeric results.** Accuracy, mAP, latency, sample counts. Unpublished numbers are often the paper's headline. Offer qualitative wording ("clearly separable", "runs live on one laptop") instead.
3. **Review-status leaks.** Phrases like "under review", "submitted to", a venue name, or a code comment mentioning double-blind review. These tell readers a paper exists and can link the author to an anonymous submission. Check code comments, commit messages, file names and `.gitignore` entries too, not only the visible page.
4. **Claims the evidence doesn't support.** A title or headline that states a result the text admits was never tested ("X > Y" with "the head-to-head test hasn't been run"). Suggest a claim that matches the evidence.
5. **Domain accuracy.** For medical, legal or financial content, look for statements that are subtly wrong or too broad, and for a missing disclaimer. Put the "not a medical device / not advice" line near the top, not the bottom.
6. **Real people and data.** Real names, patient or user records, phone numbers, private emails, employer or client names. Check whether examples come from restricted datasets whose terms forbid sharing record-level data.
7. **Things that contradict the code.** The text should describe what the system actually does (for example "either sense can raise the alarm", not "the senses think together" if they run side by side).

## How to report

Give a short table or list, most serious first. For each finding: the quote, why it matters in one sentence, and a concrete replacement. Then offer two paths and make a recommendation:

- **Publish a lighter version** with the replacements applied.
- **Hold it back** until a named condition is met (venue rules checked, paper accepted).

Do not rewrite the author's voice beyond the flagged lines. Keep what makes the piece honest, such as a "what we're careful about" section, because that is what makes readers trust it.

## If the text is going into a public repository or website

Removing a sentence from the page is not enough. Check where else it lives:
- Built JavaScript and HTML (search the output folder for a few distinctive phrases).
- Git history and branches. Once pushed, history is public even if the file is later deleted.
- A private repository is not a guarantee: say so, and ask before pushing.

If something must stay unpublished, suggest keeping the source file out of git entirely and excluding it from production builds, then verify by searching the build output for distinctive phrases.

## Tone

Be direct and short. The user usually wants to publish; the job is to make that safe, not to talk them out of it. Ask one question if a key fact is unknown (for example whether the paper is under double-blind review), rather than assuming.
