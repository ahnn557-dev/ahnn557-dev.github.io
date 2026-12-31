---
title: "Why do negative-beta assets survive in the CAPM?"
description: On its own, an asset that earns less than cash and carries risk looks like a bad deal. Inside a portfolio, it works like insurance.
category: stocks
date: 2026-12-31 05:00:00 +0900
thumb: negative-beta
---
The capital asset pricing model (CAPM) says an asset with a negative beta should earn less than the risk-free rate. It is also risky. So why would anyone hold something that pays less than cash and moves around more?

The short answer: **a negative-beta asset is insurance.** Judged alone, it loses to cash. Judged as part of a portfolio, it cancels some of the risk the investor already has. Investors accept a low return in exchange, and that keeps the asset in the market.

## Why it looks like it should disappear

Beta measures how an asset tends to move with the market. In the CAPM, the expected return is the risk-free rate plus beta times the market premium, which is the extra return investors expect from the market over cash.

Take a simple example. These inputs are assumptions, not market data.

| Asset | Beta | Expected return | Volatility |
| --- | --- | --- | --- |
| Cash (risk-free) | 0 | 4.0% | 0% |
| Market | 1 | 9.0% | 20% |
| Asset N | -0.5 | 1.5% | 20% |

Asset N earns 4% + (-0.5 × 5%) = 1.5%.

Now apply the dominance principle: if one choice offers at least as much return with less risk, a rational investor picks it. Cash returns more than N and has no risk. Cash dominates N, so N should have no buyers.

## What that argument gets wrong

**The dominance principle compares whole portfolios, not the pieces inside them.** Almost nobody puts all their money in N. What matters is what happens to total risk when N is added to everything else.

For a portfolio with a share *w* in asset N and the rest in the market M, the variance is:

<div style="overflow-x:auto;margin:24px 0;font-size:1.05em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><msubsup><mi>σ</mi><mi>p</mi><mn>2</mn></msubsup><mo>=</mo><msup><mi>w</mi><mn>2</mn></msup><msubsup><mi>σ</mi><mi>N</mi><mn>2</mn></msubsup><mo>+</mo><msup><mrow><mo>(</mo><mn>1</mn><mo>−</mo><mi>w</mi><mo>)</mo></mrow><mn>2</mn></msup><msubsup><mi>σ</mi><mi>M</mi><mn>2</mn></msubsup><mo>+</mo><mn>2</mn><mi>w</mi><mo>(</mo><mn>1</mn><mo>−</mo><mi>w</mi><mo>)</mo><msub><mi>β</mi><mi>N</mi></msub><msubsup><mi>σ</mi><mi>M</mi><mn>2</mn></msubsup></math></div>

- **σ<sub>p</sub>, σ<sub>N</sub>, σ<sub>M</sub>**: the volatility of the portfolio, asset N and the market
- **w**: the share of the portfolio in N
- **β<sub>N</sub>**: the beta of N

The first two terms can never be negative. The last one takes the sign of beta. **When beta is below zero, that term subtracts risk.** This is the diversification effect, and it does not show up when N is judged alone.

| Share in N | Expected return | Volatility |
| --- | --- | --- |
| 0% | 9.00% | 20.0% |
| 10% | 8.25% | 17.1% |
| 20% | 7.50% | 14.4% |
| 30% | 6.75% | 12.2% |

N is as volatile as the market, yet adding it makes the portfolio calmer.

## Why the return stays low

Lower risk alone does not settle it. An investor could also cut risk by holding more cash. So what return does N have to offer to be worth buying?

Suppose N returned 4%, the same as cash. A portfolio with 20% in N would then compare like this:

| Portfolio | Expected return | Volatility |
| --- | --- | --- |
| 80% market, 20% N | 8.0% | 14.4% |
| 80% market, 20% cash | 8.0% | 16.0% |

The mix with N gives the same return with less risk. This time the dominance principle favours N. Investors would buy it, its price would rise, and its expected return would fall. In the CAPM, that continues until N returns 1.5%.

It works in the other direction too. If everyone dropped N, its price would fall and its expected return would rise above 1.5%. A small holding would become worth buying again. **The market does not remove the asset. It changes its price.**

## The insurance comparison

Home insurance has a negative expected return for most buyers, because premiums must also cover the insurer's costs. People buy it because it pays when they have suffered a loss.

A negative-beta asset does this for a portfolio. In the example, if the market falls 30%, beta alone points to a gain of about 21% on N. A portfolio with 20% in N would lose about 20% instead of 30%. The low return in normal years is the premium.

Finance professor Aswath Damodaran [describes negative-beta investments](https://aswathdamodaran.blogspot.com/2009/02/can-betas-be-negative-and-other-well.html) in the same way: insurance that investors pay for by settling for a very low or even negative return. Put options on stocks, which gain when share prices fall, are one of his examples.

## What happens when a crash comes every five years

Suppose shares crash once every five years. One investor holds only the market. The other keeps 20% in asset N as a hedge.

{% include chart-crash-hedge.html %}

**The hedged investor finishes ahead, with 312 against 283.** In normal years the hedge costs money, so the unhedged line climbs faster and is even in front just before each crash. In each crash the hedged investor loses less, and has a smaller hole to climb out of. A 40% loss needs a 67% gain to recover. A 26.8% loss needs 37%.

| | Hedged | Not hedged |
| --- | --- | --- |
| Return in a normal year | +16.1% | +21.25% |
| Return in a crash year | -26.8% | -40.0% |
| Simple average per year | 7.5% | **9.0%** |
| Compound return per year | **5.9%** | 5.3% |

The simple average still favours the investor without a hedge, as the CAPM says it should. What the investor keeps is the compound return, and large losses damage that most.

**Assumptions.** The market returns 9% a year on average, as in the example above. It falls 40% in one year out of five, close to the KOSPI's [40.7% fall in 2008](https://topforeignstocks.com/indices/the-kospi-index-returns-by-year/), and gains 21.25% in the others. N follows its beta of -0.5 exactly: it loses 4.6% in a normal year and gains 26% in a crash. The portfolio is reset to 80/20 every year, with no costs or taxes.

**The result depends on the size of the crash.** With a 30% crash and the same average return, the unhedged investor would finish ahead, 375 to 352. Holding 20% in cash instead of N would give 308, so part of the benefit comes from simply owning fewer shares.

## What can play this role?

{% include figure-hedge-assets.html %}

Of the four, only the put option has a negative beta built into it. For the others, beta is an average of the past, and it is small. [Research on gold](https://econpapers.repec.org/RePEc:bla:finrev:v:45:y:2010:i:2:p:217-229) by Baur and Lucey found that it protects against extreme falls in shares, but that the effect is short-lived.

Not every metal works this way. Copper is often treated as [a gauge of global industry](https://www.cmegroup.com/education/featured-reports/sp-500-versus-copper-seven-performance-drivers.html), and its price has tended to move in the same direction as shares. Its beta over the same period was about 0.8, clearly positive.

## Where the theory needs care

- **Not all insurance has a negative beta.** A house fire has little to do with the stock market, so a home policy's market beta should be close to zero. An index put option is the closer match.
- **Beta is not the whole price.** A [study of S&P index options](https://econpapers.repec.org/RePEc:bla:jfinan:v:56:y:2001:i:3:p:983-1009) by Coval and Shumway found that option positions built to have zero beta still lost about 3% a week on average. Investors seem to pay for protection that beta does not measure.
- **Beta can change sign.** Government bonds and stocks tended to move together in the late 20th century and [in opposite directions](https://econpapers.repec.org/RePEc:nbr:nberwo:34323) in the first quarter of this one. In parts of 2022 and 2023, [both fell at once](https://harris.uchicago.edu/news-events/news/why-stocks-and-bonds-are-moving-together-again). A hedge based on past beta can fail when it is needed.

## Conclusion

A negative-beta asset looks dominated only when it is judged alone. Investors hold portfolios, and there its negative beta removes risk that cash can only dilute. That benefit has a price, and the price is a return below the risk-free rate. The asset stays in the market for the same reason insurance does: people pay to lose less when everything else is going wrong.

## Note

The example uses a 4% risk-free rate, a 5% market premium and 20% volatility for both the market and asset N. The crash example uses the same average returns with larger swings. It ignores taxes and trading costs. This is an explanation of a model, not a recommendation to buy or sell anything.
