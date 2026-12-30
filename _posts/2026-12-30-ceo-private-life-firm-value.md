---
title: "What is trust in a CEO worth? Nvidia and Jensen Huang"
description: An event-by-event look at Nvidia's share price, and a simple way to put lost trust into a valuation.
category: stocks
date: 2026-12-30 12:00:00 +0900
thumb: ceo-gaps
---
On Sunday, 8 November 2026, Nvidia CEO Jensen Huang told employees he had been [unfaithful to his wife](https://www.yahoo.com/news/us/articles/jensen-huang-married-wife-lori-185341531.html). The next day Nvidia fell 4.3% while the Nasdaq rose 2.7%. Three days later he resigned, and 11 days after that announcement he was back.

How much should a scandal like this take off the value of a company? My answer has two parts. Lost trust deserves a discount, and its size depends mostly on how long trust takes to recover. But the largest price moves were about something else: whether Nvidia would keep its CEO.

## What past cases suggest

In a [column published by the Korea Development Institute](https://www.kdi.re.kr/share/pressContriView?bd_no=53848) (KDI), KDI School professor Park Jae-hyuk describes a study of 219 cases of executive misconduct at US listed companies from 1978 to 2012. When a CEO was involved, the share price fell 4.06% on average over three days. Direct costs averaged $0.6 million. The loss of reputation averaged $109 million.

The column also reports what followed: weaker margins, fewer new major customers and more shareholder lawsuits. Private conduct had become a business problem.

## What happened at Nvidia

I subtracted the Nasdaq Composite's daily return from Nvidia's to get a rough measure of the move specific to Nvidia. From 1 September to 28 October, before the story broke, that gap stayed within 1.3 percentage points on seven days out of ten.

| Trading day | What investors had just learned | Nvidia | Nasdaq | Gap (pp) |
| --- | --- | --- | --- | --- |
| 9 Nov | Huang admits infidelity; board opens a probe into a reported foreign intelligence effort | -4.3% | +2.7% | **-7.0** |
| 12 Nov | Report of an affair with an Nvidia employee; Huang resigns | -4.3% | -0.4% | **-4.0** |
| 20 Nov | Report of an SEC accounting probe; wider tech sell-off | -14.0% | -5.3% | **-8.7** |
| 23 Nov | Board reinstates Huang | +31.5% | +6.5% | **+25.0** |
| 4 Dec | Quarterly filing delayed; control weaknesses | -7.8% | -2.4% | **-5.4** |
| 16 Dec | [Report](https://www.abc.net.au/news/2026-12-17/jensen-huang-multiple-affairs-nvidia/107509628) that Huang told Congress of more affairs | +3.4% | +1.5% | **+1.9** |
{: .events}

Source: closing prices from [Yahoo Finance](https://finance.yahoo.com/quote/NVDA/history/) and [FRED](https://fred.stlouisfed.org/series/NASDAQCOM); my calculations. Gaps are calculated before rounding.

**Before his return, I think investors feared a fight between Huang and the board.** Lost trust put the two on opposite sides. On 17 November the chair [ruled out bringing him back](https://www.outlookindia.com/international/boardroom-faction-pushes-for-jensen-huangs-return-nvidia-rules-it-out) while some directors were reported to want him. Nvidia had just reported revenue [up 103%](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027), yet the shares kept falling. This is my interpretation. The SEC report and the tech sell-off hit in the same week.

**His return mattered more than his admission.** Nvidia gained about [$952 billion](https://qz.com/timeline-nvidia-stock-spy-report-to-jensen-huang-reinstatement) in one day, although everyone already knew about the infidelity. Short covering probably [exaggerated the jump](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-november-24-2026/).

**Then the damage reached the accounts department.** Nvidia said senior managers had [failed to disclose relationships](https://www.governance-intelligence.com/nvidia-files-delayed-10-q-after-governance-failures-exposed-by-huang-investigation/) that could create conflicts of interest, and reported material weaknesses in its financial controls. It said this caused no misstatement in its accounts.

## A trust discount

To put lost trust into a valuation, I use four variables:

`D = p × L × (1 − G) × [1 − ((1 + g) / (1 + r))^T]`

- **p**: the chance that the scandal reduces cash flow at all
- **L**: the share of cash flow lost if it does
- **G**: how well the board contains the damage, from 0 to 1
- **T**: the years it takes to regain trust

Here r is the discount rate and g is long-term growth. The part in square brackets is the share of today's value that comes from the next T years. The adjusted value is the original value times (1 − D).

**Every input below is my assumption, not a measurement.** Growth is 4%. The first discount rate is a round 10%. The second, 15.6%, comes from CAPM: a 4% risk-free rate plus Nvidia's [beta of 2.32](https://stockanalysis.com/stocks/nvda/) times a 5% market premium.

| Scenario | p | L | G | T | D at 10% | D at 15.6% |
| --- | --- | --- | --- | --- | --- | --- |
| Quick recovery | 30% | 5% | 0.7 | 1 year | 0.02% | 0.05% |
| Middle | 60% | 10% | 0.5 | 3 years | 0.5% | 0.8% |
| Severe | 90% | 20% | 0.2 | 5 years | 3.5% | 5.9% |
| Never recovers | 90% | 20% | 0.2 | no end | 14.4% | 14.4% |

The last two rows describe the same scandal. Only the recovery time differs, and at a 10% rate the discount is four times larger.

G should not be read off the number of independent directors. Nvidia had [10 out of 11](https://www.winus.ai/blog/nvidia-board-of-directors) when Huang returned, and its controls still failed.

## Why I leave the discount rate alone

I use CAPM as a reference point, but I don't take its answer on trust. With 4% growth, moving the rate from 10% to 15.6% cuts the value by about 48%. That is far more than any trust discount in the table. Hiding trust risk inside the rate would make it impossible to see. Adding it in both places would count it twice.

So I handle it in two steps:

1. **Cash flow scenarios.** Weighting the four rows 30%, 40%, 20% and 10% gives an average discount of 3.0% at the CAPM rate.
2. **A margin of safety.** Taking off another 25% means I would pay at most about 73% of the original value. That is a limit on what I would pay, not an estimate of fair value.

The weights and the 25% are also my choices.

## What the model leaves out

From 11 November, the last close before the resignation was announced, to 28 December, Nvidia fell 18.4%. The Nasdaq fell 1.5%. Even my worst scenario gives only 14.4%, so I would not blame the whole fall on trust.

- **Losing a key person.** The formula has no term for it, and the 25-point gap on 23 November suggests it was the largest piece.
- **Regulation.** Export-control investigations could bring costs that need their own estimate.
- **Overlapping news.** Almost every event day carried several stories. The gaps show how much Nvidia moved, not why.
- **Rates.** The 10-year US Treasury yield was [5.04%](https://fred.stlouisfed.org/series/DGS10) on 28 December, above my 4% assumption. Using it raises the CAPM rate to 16.6%, but the average discount only moves from 3.0% to 3.1%.

## Conclusion

A CEO's private life affects firm value once it damages trust inside the company: between the CEO and the board, and between the company and its investors. The price of that damage depends less on the scandal than on how long the repair takes. For Nvidia, I will watch two things before the share price: whether the board's new controls work, and how quickly trust returns.

## Note on the facts

Huang has admitted being unfaithful. US officials' reported suspicion that one of the women was linked to Chinese intelligence is an allegation. [China denies it](https://www.abc.net.au/news/2026-12-17/jensen-huang-multiple-affairs-nvidia/107509628). Huang [says](https://www.pbs.org/newshour/politics/nvidias-jensen-huang-appears-for-questioning-on-capitol-hill) he did not believe she was a spy and does not believe he gave her confidential information.

This is a valuation exercise, not a recommendation to buy or sell. Prices are as of 28 December 2026.
