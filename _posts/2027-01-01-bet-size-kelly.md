---
title: "If the odds are in your favor, why can a big bet still ruin you?"
description: A good strategy has a best bet size. Go to twice that size and the typical investor ends up with nothing to show for it.
category: stocks
date: 2027-01-01 09:20:00 +0900
thumb: bet-size
---
Suppose you have found a bet that you win 60% of the time. Each win doubles your stake and each loss takes it. The odds are clearly on your side. How much of your money should you put on each round?

The short answer: **20%, and much more than that will hurt you.** At 40%, the typical player loses money on a winning bet. An edge tells you whether to bet. It does not tell you to bet big.

## The same coin, four different bet sizes

Start with 100 and play 100 rounds. Each time, stake a fixed share of whatever you have. Only the share changes.

| Stake each round | Average result | Typical (median) result | Chance of ending below 100 |
| --- | --- | --- | --- |
| 10% | 724 | 450 | 6% |
| 20% | 5,050 | 749 | 18% |
| 40% | 219,976 | 78 | 54% |
| 60% | 8,352,227 | 0.02 | 91% |

The two middle columns tell opposite stories. The average keeps rising with the stake. The typical result rises, peaks and then collapses.

**The average is pulled up by a few players with extraordinary luck.** The median is the player in the middle: half do better and half do worse. At a 60% stake, the average player looks like a millionaire many times over, and about nine players in ten have lost money.

{% include chart-bet-size.html %}

## Why losses hurt more than wins help

Gains and losses multiply. They do not add. Win 40% and then lose 40%, and 100 becomes 140 and then 84. One win and one loss leave you 16% poorer. With a 10% stake, the same pair costs only 1%.

The damage grows with the square of the stake. The benefit of your edge grows only in a straight line. Past some point, damage wins.

That point comes from the Kelly criterion, which finds the stake with the fastest long-run growth. For a bet that pays even money, it is:

<div style="overflow-x:auto;margin:24px 0;font-size:1.05em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><msup><mi>f</mi><mo>*</mo></msup><mo>=</mo><mi>p</mi><mo>−</mo><mo>(</mo><mn>1</mn><mo>−</mo><mi>p</mi><mo>)</mo><mo>=</mo><mn>2</mn><mi>p</mi><mo>−</mo><mn>1</mn></math></div>

- **f\***: the share of your money to stake
- **p**: the chance of winning

With a 60% chance of winning, the stake is 2 × 0.6 − 1 = 20%.

For an investment with returns that move up and down smoothly, a common approximation gives the best amount of leverage:

<div style="overflow-x:auto;margin:24px 0;font-size:1.05em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><msup><mi>L</mi><mo>*</mo></msup><mo>=</mo><mfrac><mi>μ</mi><msup><mi>σ</mi><mn>2</mn></msup></mfrac></math></div>

Here **μ** is the expected return above the cost of borrowing and **σ** is the volatility. Suppose a stock index is expected to beat borrowing costs by 5% a year, with 20% volatility. Then L\* is 0.05 ÷ 0.04 = 1.25 times your money. At twice that, 2.5 times, the extra long-run growth is zero. You carry all of that risk for the same growth as cash.

## The $50,000 bet

In December 2020, FTX founder Sam Bankman-Fried posted [a thread on bet sizing](https://threadreaderapp.com/thread/1337250686870831107.html). He described a bet that wins only 10% of the time but pays 10,000 times the stake. With $100,000, he wrote, Kelly suggests betting $10,000. He would do "more like $50k", because his own view of money was "closer to linear". In other words, he treated a second billion as worth nearly as much as the first.

Rob Carver, who used to trade at the hedge fund AHL, [took that reasoning apart](https://qoppac.blogspot.com/2022/11/if-youre-so-smart-how-come-youre-not.html) in 2022. His point was simple. If you care about the average, betting more always looks better. **If you care about what is likely to happen to you, the Kelly stake is the ceiling.** In his example, a strategy with a 10% return and 20% volatility is best run at 2.5 times leverage. Five times Kelly means 12.5 times leverage, and nearly all the money is gone in the typical case.

The long-shot bet shows the same thing. It loses nine times in ten, so four losses in a row happen about 66% of the time. After four losses, someone staking 10% each time still has about $65,600. Someone staking half has $6,250.

This does not explain the fall of FTX by itself. Bankman-Fried was [sentenced to 25 years in prison](https://www.justice.gov/usao-sdny/pr/samuel-bankman-fried-sentenced-25-years-prison) for fraud. Taking customers' money is a crime at any bet size.

## People overbet even when they know the odds

Victor Haghani and Richard Dewey [tested this with real money](https://arxiv.org/pdf/1701.01427). They gave 61 people $25 and a coin that landed heads 60% of the time. The players were told the odds and had 30 minutes, with winnings capped at $250.

- **28% went bust**, finishing with less than $2.
- 18 people bet everything on a single flip.
- Two-thirds bet on tails at least once, although they knew heads was more likely.
- Only 21% finished at or near the cap.

They had an edge that most investors would envy. Many of them still lost to their own bet size.

## Why professionals bet less than Kelly

In the coin game, you know the odds. In markets, you guess them. And a small error matters.

Say you believe you win 60% of the time, so you stake 20%. The true figure is 55%. The correct stake was 10%, and you are betting double. Your growth falls to about zero.

Now suppose you had staked only 10% from the start:

| True chance of winning | Growth per bet, 20% stake | Growth per bet, 10% stake |
| --- | --- | --- |
| 60% | 2.01% | 1.50% |
| 55% | -0.01% | 0.50% |

If you were right, half the stake still earns about three-quarters of the growth. If you were wrong, it keeps you in the game. **Betting too little costs you some growth. Betting too much can cost you everything.**

This is why many professionals use a fraction of Kelly. Carver writes that he uses less than a quarter, and that even half is "a little reckless" once you admit that your estimates may be too optimistic.

## Where the theory needs care

- **Kelly is not the only reasonable goal.** It maximizes long-run growth. Someone who needs the money in two years should usually take less risk than that.
- **The median ignores the worst cases.** A strategy that earns a little most of the time and occasionally loses a lot can have a fine median. Such strategies call for much smaller bets.
- **Real returns are not coin flips.** Markets can fall further and faster than the smooth approximation assumes, which is another reason to stay below the formula.
- **You never quite reach zero on paper.** Staking a share of what is left always leaves something. In practice, a margin call or a minimum trade size ends the game earlier.

## Conclusion

Finding an edge is half the job. The other half is surviving long enough for it to pay. There is a best bet size, going to about twice that size wipes out the benefit, and nobody knows exactly where the line is. So the sensible place to stand is well below it.

## Note

The coin results are calculated from exact probabilities, with fixed shares, no fees and no taxes. "Growth per bet" is the expected logarithmic growth rate. The index figures are assumptions, not forecasts. This is an explanation of a model, not a recommendation to buy or sell anything or to use leverage.
