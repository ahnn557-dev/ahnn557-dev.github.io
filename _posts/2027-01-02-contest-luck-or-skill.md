---
title: "Does the winner of an investing contest have the most skill?"
description: The overall winner of a year-long contest wrote that rank was mostly chance. Simple arithmetic shows why.
category: stocks
date: 2027-01-02 09:00:00 +0900
thumb: contest-luck
---
An investor beats 162 rivals over a full year. Would you hand over your savings?

The short answer: **not because of the ranking alone.** With enough players, somebody always gets very lucky. First place shows that a result happened. It is weak proof that it will happen again.

One person who says so is a winner.

## The winner who credited chance

The M6 competition ran for a year. Teams had to forecast 100 stocks and funds, and also build a portfolio from them every four weeks. A combined ranking, called the duathlon, joined the two parts.

Filip Staněk, then a doctoral student in economics, finished [first overall](https://arxiv.org/pdf/2407.20352v1.pdf): fourth in forecasting and sixth in investing. In the paper describing the method, Staněk wrote that the investment rank was "still predominantly the result of mere chance", and that sixth place would probably not be repeated if the contest were held again. In [an interview](https://blog.cerge-ei.cz/?p=4255) with the university, Staněk said much the same: "luckier than most".

The [organizers' results](https://arxiv.org/pdf/2310.13357) point the same way for the field as a whole:

| M6 result | Figure |
| --- | --- |
| Teams on the full-year leaderboard | 163 |
| Teams whose portfolio beat the simple benchmark | 47 (28.8%) |
| Teams that beat the benchmark in both parts | 11 (6.7%) |
| Teams that beat the investment benchmark in all 12 months | 0 |
| Correlation between forecasting and investing scores | 0.04 |

A correlation of 0.04 is close to nothing. Across all teams, being good at forecasting said almost nothing about being good at investing.

## How lucky does the luckiest team get?

Imagine 163 teams with no skill at all. Each one's yearly result is pure noise. Measure it with the Sharpe ratio, which is return above cash divided by volatility. A long-run Sharpe ratio of 1 is considered very good.

Over a single year, luck alone spreads the results with a standard deviation of about 1. The expected score of the best team out of *N* is then roughly:

<div style="overflow-x:auto;margin:24px 0;font-size:1.05em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mi>E</mi><mo>[</mo><mtext>best of</mtext><mspace width="0.3em"/><mi>N</mi><mo>]</mo><mo>≈</mo><msqrt><mrow><mn>2</mn><mspace width="0.17em"/><mi>ln</mi><mspace width="0.17em"/><mi>N</mi></mrow></msqrt></math></div>

This simple version runs a little high. For 163 teams it gives 3.2, and a more exact calculation gives 2.7. **So the winner of a contest with no skill in it would show a Sharpe ratio of about 2.7.** On paper, that team would look like one of the best investors alive.

## Would a skilled team win?

Now give one team real skill and leave the others with none.

{% include figure-contest-odds.html %}

A team with a true Sharpe advantage of 1 has ten times the usual chance of winning. It still fails to win about 94% of the time. The blue bars show why both of these statements are true:

- Skill helps.
- The winner is usually someone else.

The red bar is more troubling. That team has no skill and a *lower* expected return than everyone else. It simply takes twice the risk. Its chance of winning is more than eight times the average team's. Its chance of finishing last is about 16%, compared with 0.6%.

**A contest pays for first place and does not charge extra for last place.** So it rewards risk, not only judgment.

## Playing for rank

Staněk studied this directly. The idea was to look at the current standings and adjust. A team that is behind needs to be different from the leaders, so it takes more risk. A team that is ahead stays close to its rivals to protect its position.

In Staněk's simulations, a strategy of this kind made first place about three times as likely as chance would. It did so with a *negative* expected return and a higher chance of a terrible rank. In the contest itself, the method was used in a milder form. In one four-week period every position was a bet on falling prices, and when prices mostly fell, the rank improved.

This is clever play under the rules. It is a poor way to manage savings, where there is no prize for first place.

## The same problem outside contests

Any list of winners works like a contest. Think of the year's best funds, a trading app's leaderboard, or a stranger posting a 300% return.

Before trusting a ranking, ask:

1. **How many were in the race?** First of 10 and first of 10,000 mean very different things.
2. **How long did it last?** With a true Sharpe ratio of 0.5, it takes about 16 years of returns before skill clearly stands out from luck by the usual statistical test.
3. **How much risk was taken?** Look at the largest fall as well as the return.
4. **What happened to the losers?** Closed funds and deleted accounts do not appear on the list.
5. **Did it happen again?** A good result in a new period says more than a great result in the old one.

## Where the argument needs care

- **Luck does not mean there was no skill.** Staněk also came fourth in forecasting, and credited part of the result to a model built for the dissertation. Three teams beat the forecasting benchmark in all 12 months, which is hard to do by chance.
- **Contests still teach something.** They produce public methods and honest records, which are rare in finance.
- **Real teams are not independent.** Many held similar portfolios. That changes the exact odds, but not the basic point.

## Conclusion

A winner is the product of skill, luck and the amount of risk taken, and a ranking shows only the sum. The more players there are and the shorter the contest, the more of that sum is luck. The winner may well be good. The ranking alone cannot tell you, and in this case the winner was the one who said so.

## Note

The figure assumes yearly scores that follow a normal distribution. For the blue bars, teams are ranked by Sharpe ratio. For the red bar, teams are ranked by return: the others expect 5% with 15% volatility, and the risk-taker expects -5% with 30% volatility. The M6 figures come from the papers linked above. This is an explanation of a model, not a recommendation to buy or sell anything.
