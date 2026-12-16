---
layout: post
title: "pricing options"
category: 1
---

## Say you have some money.

If you were to purchase a stock...
> Buy 10 shares of Z stock at $100 per share. Costs $1000.<br>
> After 1 month, Z stock rises to $120 per share.<br>
> Profit is (120-100) * 10 = $200.<br>
> OR After 1 month, Z stock falls to $80 per share.<br>
> Loss is (80-100) * 10 = -$200.

If you were to purchase an option...
> Buy a call option contract w/ strike price of $100 & expires in 1 month.<br>
> Option costs $2 per share. Total cost of option is $2 * 10 shares = $20.<br>
> After 1 month, Z stock rises to $120 per share.<br>
> Profit is (120-100) * 10 - 20 = $180.<br>
> OR After 1 month, Z stock falls to $80 per share.<br>
> The option expires worthless. Loss is the premium -$20.<br>
> OR After 1 month, Z stays at $100 per share.<br>
> The option still expires worthless, because there's no benefit to buying at $100 when that's already the market price. Loss is the premium -$20.

| | Stock | Call option |
|---|---|---|
| Cost | $1,000 | $20 |
| Z rises to $120 | +$200 (+20%) | +$180 (+900%) |
| Z stays at $100 | $0 (0%) | -$20 (-100%) |
| Z falls to $80 | -$200 (-20%) | -$20 (-100%) |


## Options = leverage.

An options contract provides the right to buy or sell a specified quantity of an (underlying) asset at a fixed (strike) price at or before an expiration date. The value of an option is determined by the underlying asset's price, the strike price, market volatility, time until expiration, and current interest rate.

An option lets you profit from a stock's rise for a small fraction of what the stock costs, so the same price move gives you a much bigger percentage gain, or a total loss.


## Option contracts are either calls or puts.

- call = the right to buy at a fixed price; you're betting the stock rises
- put = the right to sell at a fixed price; you're betting the stock falls

- **strike price** = the fixed exercise price
premium = the fee you pay for the option contract
expiration = the day the deal ends
exercise = actually using your right to sell/buy

**A buyer can never lose more than the premium.

Share prices rise and fall. Options let you buy or sell shares at a set price.
To get a call option, you pay a seller a fee called the premium, here $3 a share.
A call lets you buy the share at $50 within 30 days, but you don't have to.
When the price climbs to $65, you buy at $50, sell at $65, and make $12 after the premium.
If the price sinks to $35, why pay $50? You let the call expire and lose your $3 premium.

A put option, also $3, lets you sell a share at $50 within 30 days, if you choose.
When the price sinks to $35, you buy at $35, sell at $50, and make $12 after the premium.
On the last day, the put profits only below $47, and the call only above $53.
At $65 you use your call, so a seller without the share must buy it at $65.
You pay only $50, so the seller loses $12 even after keeping your $3. At $80, they'd lose $27.


## Let's involve the Fed.

Text


## The obvious link: insurance.

Insurance behaves similarly to an option put.

| Insurance | Put option |
|---|---|
| You pay a premium | You pay a premium |
| Protects your car | Protects your stock |
| Deductible: the loss you cover yourself | Gap between the stock price and the strike price |
| Riskier drivers pay more | More volatile stocks cost more |
| Policy ends on a set date | Option expires on a set date |
| No accident, no payout | Stock ends at or above the strike, no payout |
| Insurer takes on the risk | Option seller takes on the risk |

Options can actually be used to insure your portfolio. If you buy a put on a stock you already own, it locks in a minimum selling price. If the stock crashes, the put makes up for the loss. This is called a protective put.

A remarkable example is Mark Cuban's Yahoo put in 1999. He sold his company, Broadcast.com, to Yahoo and was paid in Yahoo stock worth about $1.4 billion, but wasn't allowed to sell it yet. He bought insurance: put options with a strike price of ~$85. However far Yahoo fell, he could still sell his shares for $85 each.

That much protection is expensive, so to pay for it, he sold call options with a strike price of $205. The money he collected covered the cost of the puts, but it meant giving up any gains above $205. Using both contracts together is called a collar ~ a floor below and a ceiling above.

Yahoo climbed to ~$237 in Jan 2000, above his ceiling. Then the dot-com bubble burst, and by the end of the year the stock was under $30. 

His floor was still $85. Across 14.6 million shares, that floor was worth about $1.2 billion.
