# Options Pricing & Greeks Dashboard

A Python notebook that prices real stock options using Wall Street math — fetches live data, applies the Black-Scholes formula, simulates thousands of price paths with Monte Carlo, and renders an interactive dashboard where you can drag sliders and watch the numbers update in real time.

Built across 5 phases, each adding a new layer on top of the last.

---

## What even is an option?

An option gives you the **right (not obligation)** to buy or sell a stock at a fixed price (the **strike**) before a certain date (the **expiry**).

- **Call option** → right to *buy* (you profit if the stock goes up)
- **Put option** → right to *sell* (you profit if the stock goes down)

The puzzle this notebook solves: **what is that right worth today?**

---

## The 5 Phases at a glance

| Phase | What it builds |
|-------|----------------|
| 1 | Fetches live price history + real options chain from Yahoo Finance |
| 2 | Black-Scholes formula + all 5 Greeks (the analytical engine) |
| 3 | Monte Carlo simulation — 50,000 random future paths |
| 4 | Implied Volatility surface — inverts BS to find what vol the market "implies" |
| 5 | Interactive ipywidgets dashboard — drag sliders, watch prices update |

---

## Phase 1 — Live Data Pipeline

**What it does in plain English:**

1. Downloads 1 year of daily closing prices for a stock (default: `AAPL`)
2. Grabs the live options chain — all the calls and puts trading right now, with their market prices and open interest
3. Computes **historical volatility**: how much has the stock actually moved day-to-day? This becomes our best guess for future uncertainty.

**How volatility is computed:**

> "Volatility" = the annualised standard deviation of daily log-returns.
>
> Log-return = ln(today's price / yesterday's price). We use logs (not simple %) because they're symmetric and normally distributed — which is exactly what the maths later assumes.

**Key outputs:**
- `price_df` — full price history with rolling 30-day vol column
- `options_data` — live calls & puts with strikes, market prices, open interest
- `pricing_inputs` — one clean bundle with spot price, vol, rate, expiry — fed into every later phase

---

## Phase 2 — Black-Scholes Pricer + The 5 Greeks

### The Black-Scholes formula

Black-Scholes (1973) gives a **closed-form** answer to: *"given a stock that moves randomly with known volatility, what is a European option worth today?"*

The formula boils down to:

```
d1 = [ ln(S/K) + (r + σ²/2)·T ] / (σ·√T)
d2 = d1 - σ·√T

Call price = S·N(d1) - K·e^(-rT)·N(d2)
Put price  = K·e^(-rT)·N(-d2) - S·N(-d1)
```

Where:
- `S` = current stock price
- `K` = strike price
- `T` = time to expiry (in years)
- `r` = risk-free interest rate
- `σ` (sigma) = volatility (annualised)
- `N(x)` = cumulative normal distribution (the "area under the bell curve up to x")

The notebook verifies correctness with **put-call parity** — a no-arbitrage identity that says `Call − Put = S − K·e^(-rT)`. If that doesn't hold, something is wrong.

### The 5 Greeks

Greeks measure *sensitivity* — how much does the option price move when one input changes by a tiny amount?

| Greek | What it measures | Simple English |
|-------|-----------------|----------------|
| **Delta** (Δ) | ∂Price / ∂Spot | If the stock moves $1, how much does my option move? |
| **Gamma** (Γ) | ∂²Price / ∂Spot² | How fast is Delta itself changing? |
| **Theta** (Θ) | −∂Price / ∂Time | How much does my option lose value *per day* just sitting there? |
| **Vega** (ν) | ∂Price / ∂Vol | If volatility rises 1%, how much does my option gain? |
| **Rho** (ρ) | ∂Price / ∂Rate | If interest rates rise 1%, how much does my option change? |

All Greeks here are computed **analytically** — exact formulas derived from calculus, not numerical estimates. This is faster and more precise.

**Example output at the ATM (at-the-money) strike:**

```
Greek       Call       Put
Delta      0.627     -0.373   ← call moves more than put when near the money
Gamma      0.102      0.102   ← same for calls & puts at same strike
Theta     -0.728     -0.686   ← option loses ~$0.73/day from time decay
Vega       0.058      0.058   ← option gains $0.06 per 1% vol move
Rho        0.005     -0.004   ← tiny for short-dated options
```

The notebook then prices **every strike in the live chain** and compares BS model prices vs actual market mid-prices, computing the pricing error.

---

## Phase 3 — Monte Carlo Simulation

### Why Monte Carlo?

Black-Scholes has a clean formula for vanilla (European) options. But for *exotic* options (Asian, barrier, lookback...) there's no closed form — you simulate.

### How it works

Stock prices under the "risk-neutral" measure follow **Geometric Brownian Motion (GBM)**:

> Each day, the stock drifts up slightly (the risk-free rate) plus a random shock proportional to volatility.

```
S(t+dt) = S(t) · exp( (r − σ²/2)·dt + σ·√dt·Z )
```

where `Z ~ Normal(0,1)` is a fresh random number each step.

The notebook:
1. Generates 10,000–50,000 independent random paths to expiry
2. Computes the option payoff at the end of each path (`max(S_T − K, 0)` for a call)
3. Averages the payoffs and discounts back to today with `e^(-rT)`

**Result:** MC price matches BS price within ~0.5% at 50K paths — confirming the simulation is correct.

### Convergence analysis

MC error shrinks as `1/√N` — doubling the paths cuts error by ~30%, not 50%. The notebook plots this explicitly (log-log chart of paths vs error) so you can see the convergence law visually.

---

## Phase 4 — Implied Volatility Surface

### What is implied volatility (IV)?

Black-Scholes assumes volatility is *constant*. But you can flip the question:

> "Given the *market* option price, what volatility would make BS output that price?"

That reverse-engineered value is the **implied volatility** — the market's forward-looking uncertainty estimate baked into each strike.

### How it's extracted

The notebook uses **Brent's root-finding method** — a hybrid of bisection + secant method that converges in ~10 iterations:

```
Find σ such that:  bs_price(S, K, T, r, σ) − market_price = 0
```

### The volatility smile

If Black-Scholes were perfect, IV would be the same for every strike. It isn't.

In reality:
- **OTM puts** (crash insurance) trade at *higher* IV than ATM options
- **OTM calls** (lottery tickets) also trade at elevated IV
- The result is a **smile** or **skew** shape when you plot IV vs strike

This is the market telling you: *"crashes happen more often than a normal distribution predicts."*

### 3D IV surface

The notebook collects IVs across **6 different expiry dates** and hundreds of strikes, then fits a smooth **RBF (Radial Basis Function) thin-plate-spline** interpolation to fill in the gaps. The output is an interactive 3D surface plot:

- X axis: moneyness (strike / spot)
- Y axis: time to expiry
- Z axis: implied volatility %

---

## Phase 5 — Interactive Dashboard

An `ipywidgets` dashboard with live sliders for:
- Spot price
- Strike price
- Time to expiry
- Volatility
- Risk-free rate
- Call / Put toggle

Drag any slider and the display instantly updates with:
- Black-Scholes price
- Monte Carlo price + 95% confidence interval
- All 5 Greeks

---

## How to run it

### 1. Install dependencies

```bash
pip install yfinance pandas numpy scipy plotly ipywidgets
```

### 2. Open the notebook

```bash
jupyter notebook fin_project.ipynb
```

Or open in VS Code with the Jupyter extension.

### 3. Change the ticker (optional)

In **Cell 3**, adjust any of the config constants:

```python
TICKER         = "AAPL"    # any Yahoo Finance ticker
HIST_PERIOD    = "1y"      # history window for vol calculation
VOL_WINDOW     = 30        # rolling window in trading days
DIVIDEND_YIELD = 0.005     # continuous dividend yield
RISK_FREE_RATE = 0.043     # risk-free rate (e.g. US 3-month T-bill)
```

NSE stocks: append `.NS` → `RELIANCE.NS`, `TCS.NS`, `INFY.NS`, `HDFCBANK.NS`

> **Note:** `ipywidgets` (needed for Phase 5) is not in the notebook's Cell 1 install command. Run `pip install ipywidgets` separately if the dashboard errors.

### 4. Run all cells top to bottom

Each phase builds on the previous one. Run in order.

---

## Project structure

```
fin_project.ipynb   ← single notebook, 5 phases, 28 cells
```

### Key functions

| Function | What it does |
|----------|-------------|
| `fetch_price_history(ticker)` | Downloads OHLCV data from Yahoo Finance |
| `compute_historical_vol(df)` | Rolling 30-day annualised vol from log-returns |
| `fetch_options_chain(ticker)` | Pulls live calls/puts with market prices |
| `bs_price(S, K, T, r, σ, type)` | Black-Scholes closed-form price |
| `bs_greeks(S, K, T, r, σ, type)` | All 5 Greeks analytically |
| `price_chain(chain, ...)` | Prices every strike in a chain with BS + Greeks |
| `simulate_gbm_paths(S0, T, ...)` | Generates N × steps GBM paths |
| `mc_price(S0, K, T, ...)` | Monte Carlo price + 95% CI |
| `mc_convergence_study(...)` | Runs MC at increasing path counts to show convergence |
| `implied_volatility(mkt_price, ...)` | Brent root-find to extract IV from market price |
| `build_iv_surface(ticker, ...)` | Collects IVs across all expiries |

---

## What the numbers mean

When the notebook finishes, you'll see something like:

```
Strikes priced      : 70  (38 calls + 32 puts)
Expiries covered    : 6
IV surface points   : 255
MC paths            : 50,000+
Greeks computed     : 5  (analytical)
Pricing error       : $0.11 MAE on calls
MC vs BS error      : <0.5% at 50K paths
```

---

## The assumptions Black-Scholes makes (and why they matter)

BS is built on a few simplifying assumptions. Knowing where they break is as important as knowing the formula:

| Assumption | Reality |
|-----------|---------|
| Constant volatility | Vol changes all the time — hence the IV smile |
| Log-normal returns | Real stocks have fat tails and jump discontinuously |
| Continuous trading, no transaction costs | Markets have bid-ask spreads and trading halts |
| European exercise only | American options can be exercised early |
| No dividends | Dividends affect call pricing significantly |

These gaps are why more complex models exist (Heston, SABR, Variance Gamma) — and why the vol surface from Phase 4 looks the way it does.

---

## Possible next steps

- **American options** via binomial tree (handles early exercise)
- **Heston stochastic vol model** — BS with time-varying vol
- **Exotic options** (Asian, barrier) — MC prices these natively
- **Streamlit app** — turn the dashboard into a web app
- **Greeks P&L attribution** — delta hedge a position and track the slippage
