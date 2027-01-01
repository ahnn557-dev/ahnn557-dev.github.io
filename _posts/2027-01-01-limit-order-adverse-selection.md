---
title: "Your limit order filled right away. Why might that be bad news?"
description: You set the price, but the other side decides when to trade. The orders that get filled are not a random sample.
category: stocks
date: 2027-01-01 09:25:00 +0900
thumb: limit-order
---
You think a share is worth $50, so you place an order to buy it at $49.90. Seconds later it fills. You got your price. It feels like a small win.

It may not be. **Somebody just decided that selling to you at $49.90 was a good idea.** If that person knows something you do not, your order was filled because the share is worth less than you thought. Traders call this adverse selection.

## You choose the price, they choose the moment

A [limit order](https://www.investor.gov/index.php/introduction-investing/investing-basics/glossary/limit-orders) sets the worst price you will accept. To buy at $49.90 means $49.90 or less. It protects you on price, but it does not promise a trade.

It also gives something away. Your order sits in the market as an open offer, and anyone may take it whenever it suits them. If good news arrives, sellers disappear and your order is left behind. If bad news arrives, sellers rush to you before you can cancel.

So you tend to miss the trades you would have loved and get the ones you would have skipped.

Ricki Heicklen, a former Jane Street trader, [built a whole essay on this idea](https://www.lesswrong.com/posts/vyAZyYh3qsqcJwwPn/toward-a-broader-conception-of-adverse-selection). Its original title was "Conditional on Getting to Trade, Your Trade Wasn't All That Great". After a fill, the essay argues, the right question is what the other side knows that you don't.

## How much does it cost?

Here is a simple model. The numbers are assumptions.

- The share is worth $50 today. Tomorrow it will be $52 or $48, with equal chances.
- You place an order to buy at $49.90, so you expect to gain $0.10.
- Most possible sellers know nothing special. They sell to you half the time, whatever happens next.
- A few already know tomorrow's price. They sell to you only when it is going to be $48.

Suppose 20% of sellers are informed. Out of 100 orders, this is what happens on average:

{% include figure-hundred-orders.html %}

Before the trade, the chance of a fall was 50%. Among filled orders, it is 60%. **Nothing about the company changed. Being filled was the news.**

In this model, the value of the share once your order is filled is:

<div style="overflow-x:auto;margin:24px 0;font-size:1.05em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mi>E</mi><mo>[</mo><mi>V</mi><mo>|</mo><mtext>filled</mtext><mo>]</mo><mo>=</mo><mi>V</mi><mo>−</mo><mi>k</mi><mi>D</mi></math></div>

- **V**: your estimate before the trade ($50)
- **k**: the share of sellers who are informed
- **D**: how far the price will move, up or down ($2)

| Informed sellers | Value once filled | Result of buying at $49.90 |
| --- | --- | --- |
| 0% | $50.00 | +$0.10 |
| 5% | $49.90 | $0.00 |
| 10% | $49.80 | -$0.10 |
| 20% | $49.60 | -$0.30 |

It takes only one informed seller in 20 to erase the whole discount. The formula also shows when the danger is greatest: when more people may know something (*k* is high), or when the news could be large (*D* is high). Just before an earnings report, both can be true.

## Does this happen in real markets?

**Finland.** Juhani Linnainmaa studied the [trading records of all individual investors in the country](https://ideas.repec.org/a/bla/jfinan/v65y2010i4p1473-1506.html). They seemed to do badly after they traded, to lose money around earnings announcements and to sell winners too early. These are usually blamed on psychology. The study found that much of the pattern could be explained by their use of limit orders, which "suffer from adverse selection".

**Bitcoin futures.** A group of researchers [placed more than 230,000 small live orders](https://arxiv.org/html/2502.18625v2) on Binance in February 2024. The more likely an order was to be filled, the worse the price tended to do afterwards. Orders that would have made money often went unfilled.

These are very different markets, yet the same problem appears in both.

## Is a fast fill always a warning?

No. Speed is a clue, and it depends on where your order was.

| What happened | What it may mean |
| --- | --- |
| You set a buy price at or above the lowest asking price | Very little. The order was built to trade at once. |
| Your order was below the market and the price dropped to it quickly | Worth a check. Something may have pushed the price down. |
| A large order in a thinly traded share filled in full at once | Worth a check. Someone was keen to sell that much. |
| A small order in a large, busy share filled quickly | Usually ordinary trading. |

## What can an investor do?

- **Do not switch to market orders because of this.** A market order accepts whatever price is there, which can be far worse in a thinly traded share. Heicklen's own advice is to always set a limit, even a loose one.
- **Ask for a bigger discount when you know less.** In the model, a $0.10 discount fails at 5% informed sellers. A $0.50 discount would survive up to 25%.
- **Do not leave old orders lying around.** An order placed last week reflects last week's information. Cancel or review it before earnings and major announcements.
- **Look for news after a surprising fill**, before you buy more. Buying again at once repeats the trade without using what you just learned.
- **Check your own record.** Compare the price a day or a week after your filled orders with the orders that never filled. If the missed ones do better again and again, this is the cost you are paying.

## Where the argument needs care

- **Most sellers are not geniuses.** People sell to pay for a house, to rebalance or out of fear. A fill is weak evidence, not proof.
- **Informed traders can be wrong.** The other side only thinks it knows better.
- **A trade can be good for both sides.** In the comments on Heicklen's essay, the writer Gwern objected that most everyday trades leave the buyer better off, and that the examples lean on unusual situations. That is fair. The warning applies best where people trade the same thing for profit and one may know more.
- **It matters less over long periods.** If you plan to hold for ten years, a few cents on entry is small. Being wrong about the company is not.

## Conclusion

A limit order controls the price but not the company you keep. It gets filled most easily when someone else is happy to be on the other side. That does not make every fill a mistake. It means a fill is information, and the useful question is not "did I get my price?" but "why did they give it to me?"

## Note

The example assumes one trade, two possible prices and a fixed share of informed sellers who are always right. It ignores fees and taxes. The $0.50 case assumes the same chance of being filled, which is generous, since lower bids are filled less often. This is an explanation of a model, not a recommendation to buy or sell anything.
