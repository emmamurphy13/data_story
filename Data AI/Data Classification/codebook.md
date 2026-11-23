# D.R. Horton Buyer Incentives Codebook

Emma · November 2026

You'll read 50 short web pages from the homebuilder D.R. Horton and answer one question about each. No coding is needed. It takes about 30 minutes.

## The question

**Does this page offer home buyers something extra, beyond D.R. Horton's usual low mortgage rate?**

Almost every D.R. Horton page advertises a "Special Interest Rate" (a lower mortgage rate). Because it's on nearly every page, it doesn't count. You're looking for deals **on top of** that rate.

## Answer YES if the page offers any of these

If you answer Yes, tick every type that fits.

| What to look for | Example from a real page | Tick this type |
| --- | --- | --- |
| Money toward closing costs | "$1,000 Towards Closing Cost" | closing\_costs |
| A lower rate for just the first 1–3 years (a "buydown") | "2/1 Buydown Program: a reduced interest rate for the 1st year and 2nd year" | buydown |
| Help with the down payment | "Our Home Now program provides down payment assistance" | down\_payment |
| A lower price | "price reduction" or "$10,000 off" | price\_cut |
| Flex cash or free upgrades | "up to $10,000 Flex Cash" or "Half off options" | flex\_cash\_or\_upgrades |
| Anything else with a dollar amount or a named item, like a deal for teachers or the military | "Military Fence incentive" | other |

**The key test:** the offer must name an amount (like $1,000), a program (like Home Now), or a thing (like a free fence).

## Answer NO if the page only has these

- The usual special interest rate, which looks like "4.99% 6.031% APR" or a table of FHA/VA rates
- Estimated monthly payments, or a starting price like "From $310,900"
- Normal features of the house, like smart-home tech or quartz countertops
- Vague lines with no amount, like "ask about our incentives"
- Bonuses for real estate agents (not buyers)

## Tricky cases

Most mistakes come from deal-sounding words in the fine print. Ask: **is the page actually giving the buyer something?**

| If you see… | Answer | Why |
| --- | --- | --- |
| "Additional closing costs will apply" | No | A warning, not money for the buyer |
| "3.5% down payment required" | No | A loan rule, not help with the down payment |
| A program named with no amount ("ask about our Main Street Stars program") | No, and press **I** for Interesting | Nothing specific is offered |
| A program named with an amount ("Main Street Stars: $1,000 towards closing cost") | Yes: other + closing\_costs | The value is stated |
| "Must use DHI Mortgage" (their lender) | Still Yes | A condition doesn't cancel the offer |
| A deadline ("until December 31st, 2026") | Still Yes | Dated offers count |
| One pot of money with several uses ("Flex Cash for closing costs or buydowns") | Yes: flex\_cash\_or\_upgrades only | Tick what the page calls it |
| Text starting with \[image\] | Treat it like any other text | It's the caption of a picture on the page |
| An offer cut off at the end of the text | Judge only what you can see | Some long pages were trimmed |

Still can't decide? Press **S** to skip and write why in Notes. Use it rarely.

## Three examples

These are real D.R. Horton pages, not among the 50 you'll code.

| The page says | Answer | Types |
| --- | --- | --- |
| "Now until December 31st, 2026, you can receive up to $10,000 Flex Cash... can be applied to closing costs, prepaids, or rate buydowns" | **Yes** | flex\_cash\_or\_upgrades |
| "Special Interest Rate 4.99% 6.031% APR. 3.5% down payment required. Additional closing costs will apply." | **No** | none (only the usual rate) |
| "Make sure to ask about our Main Street Stars program that offers additional perks for local educators!" | **No**, press **I** | none (no amount stated) |

## How to do it

1. Double-click the file **annotator.html**. It opens in your web browser.
2. Type your name in the box at the top right.
3. Read the page text on the left, then press **Y** (yes) or **N** (no).
4. If Yes, tick the matching types on the right (or press **1–6**). You can paste the phrase that shows the deal into **Quote**.
5. Press **→** for the next page and **←** to go back.
6. When all 50 are done, click **Download CSV** and email that file back.

**Tips**

- Your progress saves automatically, so you can close the page and come back later on the same computer and browser.
- Press **Ctrl+F** (Cmd+F on a Mac) and search for **$** to find offers quickly. Then read the sentence around each one.
- Don't look the community up online. The live website changes, so judge only the saved text.
- Work on your own. Don't compare answers until you're both done.

## Data and method

- **Data:** 2,022 D.R. Horton community pages scraped in 2026. A random sample of 200 pages was drawn, and 50 of those were hand-coded (`annotation_packet.csv`). Page text was cut at 6,000 characters.
- **Hand coding:** I coded all 50 pages myself using this codebook and `annotator.html`. There was no second coder, so there is no intercoder reliability score.
- **Automated method:** Claude Haiku 5.5, run through Claude Code, labeled the same 50 pages using a prompt with the same rules as this codebook. I used Claude because Ollama does not run on my computer (macOS 13).
- **Baseline:** a simple keyword search (words like "closing cost", "flex cash", "buydown") that does not follow the codebook's rules.
- **Scoring:** only the yes/no answer is scored against my hand codes. Incentive types are compared but not scored.

## Results: how did the automated approach fare?

| Method | Accuracy | Precision | Recall | F1 | Cohen's κ |
| --- | --- | --- | --- | --- | --- |
| **LLM (Claude Haiku)** | **0.94** | 0.92 | 0.96 | 0.94 | **0.88** |
| Keyword baseline | 0.68 | 0.60 | 0.96 | 0.73 | 0.38 |

I coded 23 of the 50 pages as Yes. The LLM said Yes on 24 and the keyword search on 37.

**The LLM did well on the main question.** It agreed with me on 47 of 50 pages (κ = 0.88). The keyword search found almost every real incentive but flagged 15 pages that only mention closing costs or down payments in the fine print. Those are exactly the cases the codebook's "Tricky cases" rules are written to exclude.

**The three disagreements:**

| Page | Me | LLM | What happened |
| --- | --- | --- | --- |
| dh0040, Kimberley Crossing (IA) | No | Yes | The fine print says the seller will pay closing costs "in accordance with the amount disclosed above", but no amount is ever given. Under the key test, this is a No. The LLM was misled by fine print. |
| dh0190, Retreat at Winding Creek | No | Yes | The fine print mentions an "upgrade allowance" with no amount. This is a real edge case, but the LLM again read too much into the fine print. |
| dh0184, Patriot Ridge (FL) | Yes | No | The saved text contains no incentive wording, so this looks like my own coding error, not the LLM's. |

**The LLM was much weaker on incentive types.** On the 22 pages where we both said Yes, our types matched exactly on only 7. The LLM used "other" 19 times against my 7, adding it for group programs and extras I didn't count. It also used "closing\_costs" less often than I did (12 vs. 15), because it followed the "one pot of money = one type" rule more strictly.

**Conclusion:** an LLM given a clear codebook is a reliable replacement for hand coding on a simple yes/no question, and far better than keyword matching. Its mistakes come from fine-print offers with no stated amount, so that rule could be made even more explicit in the prompt. For finer categories like incentive type, its labels would need human review.
