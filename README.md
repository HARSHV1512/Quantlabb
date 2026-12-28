<!-- QuantLab by Harshvardhan Singh -->

![QuantLab](logo.svg)

**Test a trading rule on years of Indian stock prices, compare about 1,000 mutual funds, and see what they really earned and risked.**

QuantLab by **Harshvardhan Singh**.

**Live site: [quantlab-harshvardhan.vercel.app](https://quantlab-harshvardhan.vercel.app)** (free account, with an email or Google)

> Made for learning, with paper money only. Not investment advice.

![A company chart with the days on which the rule bought and sold](screenshots/company.png)

## What it does

| Page | What you can do there |
|---|---|
| **Companies** | Pick any of about 5,400 companies and funds on NSE and BSE. See candles, where the rule bought and sold, and the profit or loss of every trade |
| **Funds** | See which of 53 kinds of mutual funds did well in any period since 2013, compare the funds of one kind, see when a rule would have bought and sold a fund, or find funds by your own rules |
| **Plan builder** | Split some money between kinds of funds, such as 40% index and 30% mid cap, and see what it would have become |
| **Strategy lab** | Run a moving average rule on all NIFTY 50 stocks together, with taxes, fees and slippage |
| **Rule report** | Compare six rules that were chosen before looking at any result |
| **Portfolios** | Compare two to four companies, and see whether they fall together |
| **Settings** | Choose your own rule, money and costs, and try them on one past year |
| **Users** | Only for the admin: who uses the app, what they tried, and which pages each person gets |

**The first page**, with a picture for every part of the app:

![A search box, real candles and six pictures that open the parts of QuantLab](screenshots/home.png)

**Funds**, from all kinds to one fund. Red lost money, yellow earned a little, green earned more:

![Kinds of funds as red, yellow and green boxes](screenshots/funds.png)

| The funds of one kind | One fund |
|---|---|
| ![Small cap funds next to a Nifty 50 fund](screenshots/fund-kind.png) | ![One fund, with marks where the rule bought and sold](screenshots/fund.png) |

**Plan builder**, with an example split over five years:

![A split between four kinds of funds and what it became](screenshots/plan.png)

| Strategy lab | Risk |
|---|---|
| ![Strategy lab](screenshots/strategy-lab.png) | ![Risk numbers and the VaR check](screenshots/risk.png) |

| Rule report | One portfolio |
|---|---|
| ![Rule report](screenshots/rule-report.png) | ![Three companies compared](screenshots/portfolio.png) |

![The log in page](screenshots/login.png)

The towers on the log in page are real data: each one is a month of the NIFTY 50 stocks.

A short tour shows every new user what each page does. It works on phones and tablets too:

<img src="screenshots/phone-company.png" alt="A company on a phone" width="280"> <img src="screenshots/phone-menu.png" alt="The menu on a phone" width="280">

## What I found

Six moving average rules on the NIFTY 50 stocks, 21 October 2015 to 30 December 2022, after costs:

| | Best rule (50/100) | 20/50 rule | Buy and hold |
|---|---|---|---|
| Return per year | 14.9% | 13.2% | 25.9% |
| Worst fall | -24.4% | -15.9% | -40.4% |
| Sharpe ratio | 0.71 | 0.66 | 0.98 |

- **No rule earned more than buying and holding.** All six fell less in the worst fall.
- **No rule earned more than a fair rival** that keeps the same average cash and never trades.
- **Starting seven months earlier changes the picture.** One stock that grew 78 times explains much of the gap, so I do not claim that any rule adds value.

I show this because a backtest that finds no edge is still a result, and hiding it would be dishonest.

## How the tests stay honest

- **No look-ahead.** The rule decides after the close and trades at the next day's open. It only ever receives past prices.
- **Separate periods.** Rules are built on 2015 to 2022 and compared on 2023 and 2024. The Strategy lab refuses everything later. The final test uses prices from January 2027, which nobody had seen.
- **A fair rival.** A rule that holds cash looks safer for free, so it is also compared with a mix that has the same average cash.
- **Every try is counted.** The more settings you try, the more likely the best one is luck, and the page says so.
- **The risk number is checked.** The loss on every later day is compared with the VaR of the evening before. It was exceeded on 4.7% of days, with 5% expected, but those days came together in the Covid crash.

## How it is built

```mermaid
flowchart LR
    U[Browser] --> W[React website]
    W --> A[FastAPI backend]
    A --> E[Backtest and risk engine]
    A --> D[(PostgreSQL)]
    A --> Y[Yahoo Finance prices]
    A --> F[AMFI fund prices]
    A --> G[Google login]
```

| Part | Made with |
|---|---|
| Website | React, TypeScript, Vite, Lightweight Charts, Recharts |
| Backend | Python, FastAPI, pandas |
| Database | PostgreSQL |
| Tests | 297 automated tests with pytest |

Some details I care about:

- **Own engine.** The backtest, costs and risk numbers are written from scratch, not taken from a backtesting library.
- **Accounts.** Passwords are stored as salted scrypt hashes, and sessions as hashes too. Recovery codes work without email.
- **Admin.** A page that is switched off for somebody disappears from their menu, and the backend refuses its data too. Being an admin can only be set from my own computer, never by signing up.
- **Bots.** Requests are limited by address, repeated requests are refused, and heavy calculations have a queue limit.
- **Made for small servers.** Prices and finished answers are kept in the database, so the app keeps working when the price source does not answer.

## Known limits

- **Survivorship bias.** Today's NIFTY 50 list is used for all past years, so companies that did badly and left are missing. Real results would probably have been worse.
- **Closed funds are missing.** They were often the weak ones, so the returns of a kind of fund look a little better than they were.
- **Yahoo's data has errors.** I corrected the ones I found. Smaller ones may remain.
- **The middle fund is known only afterwards.** The Plan builder uses the middle fund of each kind, which shows what was typical and not what somebody could have picked.
- **Costs are estimates.** They use December 2026 rates for every year and assume 0.05% slippage. Capital gains tax is not included.

## Next

The next version is in the works, and you will be able to ask it things. Until then, tell me what is confusing or wrong and I will work on it.

## The code

The code is private. For an interview or a review I am happy to walk you through it: contact me through [my GitHub profile](https://github.com/HARSHV1512).

© 2026 Harshvardhan Singh. All rights reserved. The name, logo, text and pictures here may not be reused without my permission.
