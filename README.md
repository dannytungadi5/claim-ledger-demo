# One proposal, nine claims, one ledger

A single static page that takes one published Wikithon proposal, splits it into nine claims, and ties each claim back to the sentence it came from.

- `index.html` is the whole page: content, styles and one small script. No framework, no build step, no backend.
- `og.png` is the 1200x630 preview image referenced by the Open Graph and Twitter card tags.

## Reading it without JavaScript

Every word is in the HTML: the proposal text, all nine claims, each claim's original quote, its English gloss, its status, the held-claim box, the two-version block, the ledger and the closing note. No script inserts content.

Each claim is a link to an anchor on its sentence (`#q1` through `#q9`), and the sentence is lit by `:target` in CSS. Selecting a claim therefore works with scripts turned off, and opening `#q5` directly lands on the page with claim 5 already lit. The script only mirrors the current anchor onto the claim card, for browsers that do not support `:has()`.

## What this is, and what it is not

This is a demonstration on one proposal. The claims were split and labelled by hand to show the shape of the output the work aims for. There is no language model, no extraction pipeline and no automatic checking behind the page. The response ledger and the steward hold on the page are marked as illustrations and involve no real institution.

## Source

The proposal text is reproduced as published, with the author's name removed, from the Ngirangin Lanjaran Wikithon response page:
https://basaibubali.org/WikithonResponse:A_Smoke-Free_Future_Starts_Today:_Strengthening_Education_and_Tobacco_Control_in_Indonesia

The numbers on the page are the ones the proposal itself states. None of them was verified independently.

## Hosting

Static hosting on a pages.dev project. Deploying again is a matter of uploading this directory.
