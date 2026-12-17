# One proposal, nine claims, one ledger

A single static page that takes one published Wikithon proposal, splits it into nine claims, and ties each claim back to the sentence it came from.

- `index.html` is the whole page: content, styles and one small script. No framework, no build step, no backend.
- `og.png` is the 1200x630 preview image referenced by the Open Graph and Twitter card tags.

## The nine claims

Each claim carries one status, and every status means the same thing everywhere on the page (in the card badge, in the legend under the list, and in the bar over the proposal):

- **Quote present**: the sentence names the source (a survey, a regulation, a programme). No link to the source itself, so the number still cannot be traced from this page.
- **No source**: no study, survey or dataset is named.
- **Held**: the claim cannot be judged until a reviewer of the source language settles what it refers to. Claim 2 is held on purpose.
- **Empty**: the text recommends something and cites nothing showing it works.

A caveat such as *Illustration* or *Conflicting versions* sits beside the status as a flag, not as a status of its own.

Each gloss states the claim the proposal actually makes, not a stronger version of it: "dinilai mampu" stays an assessment, "sebaiknya dilakukan" stays a recommendation, "berpotensi" stays a possibility, and the 7.4% keeps the ambiguity the sentence has.

## Reading it on a wide screen

The proposal column is pinned beside the list, capped to the height of the window, and scrolls on its own. A bar at the top of that column shows which claim is selected with its number and status, carries the way back to the list, and stays visible however far the text scrolls. Room at the end of the list keeps the column pinned until the last claim has been read.

Selecting a claim with the script on sets the fragment without the browser's scroll-to-anchor, which would otherwise drag the pinned column off screen. The sentence lights up from `:target` in both cases.

## Reading it without JavaScript

Every word is in the HTML: the proposal text, all nine claims, each claim's original quote, its English gloss, its status, the held-claim box, the two-version block, the ledger and the closing note. No script inserts content.

Each claim is a link to an anchor on its sentence (`#q1` through `#q9`), and the sentence is lit by `:target` in CSS. Selecting a claim therefore works with scripts turned off, and opening `#q5` directly lands on the page with claim 5 already lit and its number and status shown in the bar. The script only mirrors the current anchor onto the claim card and the bar, for browsers that do not support `:has()`.

## What this is, and what it is not

This is a demonstration on one proposal. The claims were split and labelled by hand to show the shape of the output the work aims for. There is no language model, no extraction pipeline and no automatic checking behind the page. The response ledger and the steward hold on the page are marked as illustrations and involve no real institution; the ledger carries no real date.

## Source

The proposal text is reproduced as published, with the author's name removed, from the Ngirangin Lanjaran Wikithon response page:
https://basaibubali.org/WikithonResponse:A_Smoke-Free_Future_Starts_Today:_Strengthening_Education_and_Tobacco_Control_in_Indonesia

The numbers on the page are the ones the proposal itself states. None of them was verified independently.

## Hosting

Static hosting on a pages.dev project. Deploying again is a matter of uploading this directory.
