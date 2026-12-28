# Hi, I'm Iker

I'm a computer engineering student at the Universidad de La Rioja, in Spain, studying mathematics alongside it, and I'm aiming at quantitative finance. Before this I did a vocational degree in application development, so I came to maths and systems from the practical side and I'm filling in the theory as I go.

Most of what's here started with "how does this actually work?" and ended with me writing it from scratch and checking it against something trustworthy.

**Try it in the browser**

<p>
  <a href="https://ikerabad.github.io/wasm-pricer/"><img src="assets/wasm-pricer.gif" width="49%" alt="An option price surface that bends as the volatility changes"></a>
  <a href="https://ikerabad.github.io/orderbook/"><img src="assets/orderbook.gif" width="49%" alt="Orders arriving at a limit order book and trading"></a>
  <a href="https://ikerabad.github.io/opt-solver/"><img src="assets/opt-solver.gif" width="49%" alt="The simplex method and an interior-point method reaching the same corner"></a>
  <a href="https://ikerabad.github.io/risk-lab/"><img src="assets/risk-lab.gif" width="49%" alt="Days in 2020 and 2022 when a portfolio lost more than its VaR"></a>
</p>

- [wasm-pricer](https://ikerabad.github.io/wasm-pricer/): move the sliders and watch the price and the Greeks update. The maths is Rust compiled to WebAssembly and runs in your browser.
- [orderbook](https://ikerabad.github.io/orderbook/): send orders to my C++ matching engine, watch them wait in the queue and see who they trade with.
- [sat-solver](https://ikerabad.github.io/sat-solver/): paste a formula and my C++ solver, compiled to WebAssembly, decides whether it can be satisfied. It checks the model or writes a proof.
- [opt-solver](https://ikerabad.github.io/opt-solver/): drag the constraints of a problem and watch the simplex method go around the edge while the interior point cuts through the middle.
- [risk-lab](https://ikerabad.github.io/risk-lab/): change a portfolio and see on which days its loss went past the risk each model had predicted.
- [options-pricer docs](https://ikerabad.github.io/options-pricer/options_pricer.html): the API reference for the pricing library, generated from the source.

**Systems**
- [orderbook](https://github.com/IkerAbad/orderbook): a limit order book and matching engine in C++23 with price-time priority.
- [db-engine](https://github.com/IkerAbad/db-engine): a small SQL engine in C++23 with a B+tree, a write-ahead log and crash recovery.
- [sat-solver](https://github.com/IkerAbad/sat-solver): a CDCL SAT solver in C++23 with DRAT proofs.

**Maths and numerics**
- [numlib](https://github.com/IkerAbad/numlib): linear algebra from scratch in pure Python, compared against LAPACK.
- [opt-solver](https://github.com/IkerAbad/opt-solver): simplex, interior point and convex QP, compared against HiGHS.
- [crypto-lab](https://github.com/IkerAbad/crypto-lab): elliptic-curve cryptography from scratch, run against the official test vectors.

**Markets**
- [options-pricer](https://github.com/IkerAbad/options-pricer) and its browser version, [wasm-pricer](https://ikerabad.github.io/wasm-pricer/): Black-Scholes, Greeks, Monte Carlo and volatility surfaces.
- [backtest-engine](https://github.com/IkerAbad/backtest-engine): event-driven backtesting in Rust with Python strategies, built around catching look-ahead bias.
- [risk-lab](https://github.com/IkerAbad/risk-lab), [market-sim](https://github.com/IkerAbad/market-sim) and [execution-simulator](https://github.com/IkerAbad/execution-simulator): VaR and CVaR, a toy agent-based market, and the cost of trading large orders.

There is also a medieval real-time strategy game in C++, [realms-rts](https://github.com/IkerAbad/realms-rts), and the coursework from my vocational years is grouped by topic: [dam-acceso-datos](https://github.com/IkerAbad/dam-acceso-datos), [dam-android](https://github.com/IkerAbad/dam-android), [dam-psp](https://github.com/IkerAbad/dam-psp), [dam-wpf](https://github.com/IkerAbad/dam-wpf), [dam-fundamentos](https://github.com/IkerAbad/dam-fundamentos), [changeorg](https://github.com/IkerAbad/changeorg), [angular-ejercicios](https://github.com/IkerAbad/angular-ejercicios) and [unity-juegos](https://github.com/IkerAbad/unity-juegos).

Away from the keyboard I'm teaching myself piano properly after years of getting by on slow reading and muscle memory, learning German, and working up to the Iliad.

You can write to me in Spanish or English. An issue on any repo is the easiest way to reach me.
