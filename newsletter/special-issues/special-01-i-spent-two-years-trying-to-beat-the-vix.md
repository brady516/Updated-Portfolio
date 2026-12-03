---
title: "I Spent Two Years Trying to Beat the VIX. The VIX Didn't Notice."
issue: special-01
access: free   # whole issue free and unpaywalled; it's the trust piece and the referral magnet
date: 2026-12-16   # release alongside the WONDEROUS INSANITY episode on the same story
---

# I Spent Two Years Trying to Beat the VIX. The VIX Didn't Notice.

*A special issue. Free, unpaywalled, and about the one call I've graded hardest: my own.*

## Intro

Every week this newsletter grades somebody else's call against what actually happened. That's the deal. It only works if the scorecard has no exemptions, so this issue grades the author.

For about two years I built an instrument I called the Entropy Gauge. The thesis was simple and, I was sure, important: disorder in the market can be measured, and a good enough measure of it would flag risk before Wall Street's favorite fear index did.

I pre-registered the test. I wrote down the rules, the metrics, and the bar before I ran a single number, specifically so I couldn't talk my way around the answer afterward.

The VIX won. On the test I'd written down in advance, it wasn't close. I retired the gauge the same day.

This is the autopsy, including the part where I was briefly a genius.

## Signal vs. Noise

> **The Noise:** "Our proprietary model, calibrated on two centuries of market history, flags risk months before the VIX."

That isn't a quote from a hedge fund pitch deck. It's a fair paraphrase of me, in the spring of this year.

I want to be precise about what made it noise, because it wasn't the ambition and it wasn't the math. It was the order of operations. I wrote the claim before I had run the test that could kill it. I'd fit an instrument to 200-plus years of data, admired how well it described the past, and let that admiration stand in for evidence about the future.

That's the most common sentence in finance wearing a lab coat. Every strategy looks brilliant on the data it was built on. A model trained on two centuries of history has two centuries of opportunities to memorize what already happened, and memorizing is not the same as knowing.

> **The Signal:** a claim about the future is worth exactly as much as the test it survived. If it hasn't been tested on data it never saw, against the toughest available benchmark, under rules written in advance, it's a story. Mine was a story.

## The Number

**0.905.**

That's the p-value from the frozen, pre-registered test. It asked one question: does adding my gauge to a standard volatility forecast make the 10-day forecast better, on data the model never saw?

A p-value that high means there was no evidence it helped. Worse, on average the forecast *with* my gauge lost slightly more than the forecast without it. Two years of work, and the frozen result says the model subtracted.

What would change its meaning: a failed test is limited by its data. "No evidence it helps" is not the same as "proven useless at everything." That's true, and I'll come back to why it's also the most dangerous sentence a failed model's owner can say.

*Results from my own pre-registered backtests, 2026. Historical and hypothetical; not a forecast and not a trading record.*

## The build

The idea arrived years earlier, at a wirehouse desk, as a hunch: markets get disorderly before they get dangerous, and disorder is measurable. Physicists have a word for it. I borrowed the word.

The hunch sat for a while. Then the tools showed up, and I poured all of them at it.

The gauge I eventually built scraped Reddit for sentiment and ran it through a language model trained on financial text. It pulled macro data from the Federal Reserve's public database. It fed an ensemble of machine-learning models every scrap of market history I could reasonably afford, including a free S&P 500 dataset that reaches back to the early 1800s. Out came a reading, a regime label, and a comparison against the VIX, updated live.

I also wrote a book arguing the thesis. I was not, it's fair to say, hedging.

## The win

Then came the afternoon that nearly ruined me, in the slow and pleasant way.

The market was on a hollow rally: up big, on no news I could find. The gauge ticked up with it, reading disorder underneath the green. I sold an index put anyway and closed it the next morning, up 6.8% on the capital at risk.

I'd cracked it. I'd seen what nobody else saw.

The sentence in my head that evening was not elegant. It was, more or less: *holy shit, I just beat the market.*

Here's what I didn't see. The gauge was flashing disorder, and I sold insurance against a fall. The instrument I credited hadn't even pointed the way I traded. I was right for one night, on a bet my own model argued against, and I gave the model the credit because the outcome was good.

It wasn't the only time I leaned on it, either. In the 2000–2023 backtest the gauge came alive in 2008, 2020 and 2022, and those are the stretches where it shaped my decisions: when the market was already visibly falling apart. Lighting up during a crash everyone can see isn't a forecast. It's a weather report.

*A single historical trade, held overnight. One trade is not a track record, and selling puts carries real risk: if the market had fallen hard instead, the loss could have been many times the gain.*

Hold that thought. We'll come back for it.

## The first test passed

Here's the part that should have worried me more than it did.

An early round of testing came back four for six. On the surface, the gauge beat the VIX at predicting forward volatility at all three horizons I checked, plus a 21-day drawdown measure. It missed on two shorter drawdown windows. Four out of six against the most famous risk gauge in finance felt like vindication.

It was an in-sample result. The gauge was being graded on data that looked a lot like the data it was built on, using a scoring method that almost always flatters a model when you add one more input. Adding a variable to a regression and watching the fit improve is not discovery. It's arithmetic.

So I did the thing I'd been telling readers to do. I wrote the harder test down first.

## The second test failed, everywhere

The pre-registration locked in four things before I saw a result:

1. **The baseline.** Not the VIX alone, which would have been a strawman, but the VIX plus a standard model built from recent realized volatility. If the gauge was useful, it had to add something the market's own recent behavior didn't already tell you.
2. **The scoring rule.** A loss function built for volatility forecasts, so big misses during calm stretches couldn't hide behind small misses during chaos.
3. **The statistical test.** One designed to compare forecasts out of sample, on data the model hadn't been tuned on.
4. **The verdict rules.** What counts as a pass, what counts as a fail, and a promise that secondary results couldn't rescue a failed primary one.

Then I ran it, and the scorecard looked like this:

| Test | What it asked | Result |
|---|---|---|
| Forecast improvement, 10 days (frozen, pre-registered) | Does adding the gauge beat the baseline out of sample? | One-sided p = 0.905. Average loss slightly worse with the gauge. A fail under the rule written in advance. |
| Signal-to-noise vs. the baseline (frozen) | Single-asset and five-asset versions | −0.10 and −0.06. Slightly worse than not using it. |
| Forecast improvement, 1, 5, and 22 days (earlier exploratory run) | Same question, older harness | Hurt at 1 and 5 days. A marginal improvement at 22 days, too small to move explained variance and never confirmed by the frozen test. |
| Explained variance | How much more of future volatility does the gauge explain? | 0.001 or less, at every horizon. A rounding error. |
| Stress detection, 1 month | How well does it separate stress from calm? | Gauge 0.742, VIX 0.825. VIX ahead; the gap isn't statistically significant on roughly 46 independent stress events. |
| Stress detection, 3 and 6 months | Same question, longer horizons | Gauge 0.557 and 0.538, barely better than a coin flip. VIX 0.680 and 0.649, significantly better at both. |

*Scores from my own backtests, 2000–2025 data, run in 2026. Stress-detection figures are AUC: 0.5 is a coin flip, 1.0 is perfect. All results historical and hypothetical.*

Read across the rows and they tell one story. On stress detection, the VIX ranked higher at every horizon, near and far. On forecasting, the only flicker in the gauge's favor came from an exploratory run, and it didn't survive the test I'd locked in advance. That row stays in the table on purpose. Leaving it out would have made a cleaner chart and a dishonest one.

And that 6.8%? I was never right about the market. I was on the right side of one trade, for one night, for reasons that had nothing to do with the instrument I credited.

## Why the VIX wins

The VIX looks like a statistic. It isn't one.

It's derived from what people are actually paying for S&P 500 options right now: a 30-day, forward-looking estimate of volatility, set by traders putting real money behind their view of risk. Some of the best-funded, best-informed participants in finance are in that market every day. If anything they know changes their view, it shows up in what they're willing to pay, quickly.

My gauge was computing disorder from public data: prices, posts, macro series. Every one of those traders had already seen that data, acted on it, and priced it in before my model finished reading it.

I wasn't measuring the information. I was measuring the wake it left after the informed money had already gone by.

That's the real lesson, and it's bigger than my model. When you try to out-forecast a market price, you're not competing against a number. You're competing against everyone whose money set it. I picked the single most efficient risk arena in public markets to prove I was smarter than it, and it didn't notice I'd entered.

## The trapdoor I didn't take

Remember "no evidence it helps isn't proof it's useless"? Here's why that sentence is dangerous.

It's true, and it's also exactly how failed models survive. The gauge failed at forecasting volatility, so you say it was really built to detect crashes. It fails at that, so it was really a regime classifier. Then a fragility indicator. Each new job is untested, so each one keeps the dream alive a little longer, and the model never has to die.

I know because I took the first step through that door. After an earlier negative result I argued, reasonably, that the gauge was built for slow, rare crises and had been tested on the wrong clock. That reframe was honest, and I pre-registered the harder version anyway. When that failed too, the only honest move left was to stop moving the goalposts.

A negative result is only worth something if you don't relocate it. So I didn't. Retired, same day.

## The parts bin

Two years didn't evaporate. They got disassembled.

- **The trading layer came out.** The gauge doesn't get a vote on any position. It isn't a quiet input somewhere either. It's off.
- **The governance went to work.** The pre-registration discipline (rules written first, a version ledger so I can't quietly swap methods, a requirement to publish failures alongside wins) didn't need the gauge to be right. It now runs inside an operating system I'm building for small businesses, where "write the rule before you see the result" turns out to be extremely useful for things far less glamorous than beating the VIX.
- **The question survived.** Entropy was the terrain. What actually decided the contest was who knew what, and when. That's a better question than the one I started with, and you'll be hearing more about it.

The most expensive research I've ever done produced one finding and one habit. The finding is that the market's own price is a brutally hard benchmark. The habit is that I now write down how I'll know I'm wrong before I let myself believe I'm right.

## What to ask anyone showing you a backtest

You'll see a lot of beautiful charts this year. Before you're impressed by any of them, including mine, ask:

1. **Was the test written down before the results came in?** If the rules arrived after the chart, the chart is a sales tool.
2. **What was the baseline?** Beating "doing nothing" is easy. Beating the market's own pricing of risk is the test that matters.
3. **Is this in-sample or out-of-sample?** If the model was graded on data it was built from, you're looking at a description of the past.
4. **What happened to the versions that failed?** Every shop has a drawer of dead models. Ask to see it. The answer tells you how the surviving ones were chosen.
5. **What would prove it wrong?** If nobody can answer, nobody has tried.

I'd add a sixth, for anyone who's ever built something they loved: **would you publish the result if it went the other way?**

I did. This is it.

**P.S.** The paid desk of North de Noise opens in January and does this every week: finds the incentive behind the noise, and keeps the scorecard, mine included. Founding membership is $790 a year, locked for as long as you stay, capped at 25 seats, and closes December 31. After that it's $1,250. If this is the kind of thing you'd pay to keep reading, **[become a founding member →](https://buy.stripe.com/eVq14nevW5fhcvI0Qjc7u08)** If not, it stays free. That's the point of it.

---

**Disclosures**

*North de Noise is published for educational and informational purposes only. It is not individualized investment, tax, or legal advice, and nothing in it is a recommendation or solicitation to buy or sell any security.*

*The author, Brady Gallagher, MBA, is a former financial advisor (FINRA CRD 6510444, verifiable on BrokerCheck). He is not currently registered with any broker-dealer or investment adviser and does not act as an advisor to any reader. Reading or subscribing creates no client relationship.*

*Past performance is historical and does not guarantee future results. All investing involves risk, including the loss of principal. Opinions are the author's own as of the publication date and may change without notice. Data comes from sources believed reliable, but its accuracy is not guaranteed.*

*The author may hold positions in securities discussed and will disclose any such position inline where relevant. Consider your own circumstances, and consult a qualified professional before making any financial decision.*

**The only thing we'll guarantee: someone, somewhere, will say "this time is different."**
