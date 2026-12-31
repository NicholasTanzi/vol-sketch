# VolSketch — Interactive Options Pricing Sandbox

An interactive, browser-based derivatives sandbox where you draw a stock's price path and watch **annualized realized volatility**, **Black-Scholes-Merton option prices**, **the Greeks**, and **expiration P&L** update in real time.

**[Live Demo →](https://NicholasTanzi.github.io/vol-sketch/)**

---

## Why I Built This
Options pricing formulas can feel abstract on paper. VolSketch turns volatility into something tactile: draw a smooth trend versus a jagged, whipsawing path and immediately see why option premiums expand—even if the stock finishes at the exact same price.

## Key Features
- **Interactive Drawing Canvas:** Click and drag (desktop or touch) to sketch a custom stock path across **1 Month (21 trading days)** or **3 Months (63 trading days)**. Linear interpolation fills fast strokes smoothly with no gaps.
- **One-Click Market Regimes:** Test `Calm Drift`, `Choppy Sideways`, `Crash & Rebound`, and `Flat ($100)` presets instantly.
- **Real-Time Black-Scholes Pricing:** Computes European **Call** and **Put** fair values broken down into **Intrinsic Value** and **Time Value**, using a self-contained error-function (`erf`) normal CDF approximation in pure JavaScript.
- **Live Greeks Dashboard:** Updates **Delta (Δ)**, **Gamma (Γ)**, **Theta (Θ)**, and **Vega (ν)** as you adjust the drawn path, **Strike ($K$)**, **Days to Expiration ($T$)**, or **Risk-Free Rate ($r$)**.
- **Expiration P&L Diagram:** Dynamic **Chart.js** payoff curve showing profit/loss across expiration spot prices, zero line, and exact **break-even price**.
- **Zero-Volatility Guardrail:** Handles completely flat paths ($\sigma = 0$) gracefully by collapsing to exact discounted intrinsic value rather than dividing by zero.

## Quantitative Methodology

1. **Daily Log Returns:**
   The drawn price path $P_0, P_1, \dots, P_n$ is converted into daily continuously compounded returns:
   $$r_t = \ln\left(\frac{P_t}{P_{t-1}}\right)$$

2. **Annualized Realized Volatility:**
   Assuming 252 trading days per year:
   $$\sigma = \text{std}(r_t) \times \sqrt{252}$$

3. **Black-Scholes-Merton Formula (European, $q = 0$):**
   The ending drawn price is used as Spot ($S$) and $\sigma$ is substituted directly into the Black-Scholes equation for Calls and Puts:
   $$C = S \cdot N(d_1) - K e^{-rT} \cdot N(d_2)$$
   $$P = K e^{-rT} \cdot N(-d_2) - S \cdot N(-d_1)$$

> **Note on Volatility:** In live markets, Black-Scholes is driven by forward-looking **implied volatility** (reflecting market expectations, skew, and tail risk). This sandbox uses backward-looking **realized volatility** from the drawn path as an educational proxy.

## Tech Stack
- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Visualization:** HTML5 `<canvas>` (drawing surface) + [Chart.js](https://www.chartjs.org/) (expiration payoff curve)
- **Hosting:** GitHub Pages (zero backend, zero API keys, zero build step)

## Local Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/NicholasTanzi/vol-sketch.git](https://github.com/NicholasTanzi/vol-sketch.git)
