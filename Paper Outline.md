These establish what EMH claims and the first serious cracks in it.

1. [x] Fama 1970 — _Efficient Capital Markets: A Review_ — you're done
2. [ ]  Lo and MacKinlay 1988 — _Stock Prices Do Not Follow Random Walks_ — you're reading this next
3. [ ] Fama 1991 — _Efficient Capital Markets: II_ — Fama's own update and partial retreat, more intellectually honest than 1970
4. [ ] Shiller 1981 — _Do Stock Prices Move Too Much to Be Justified by Subsequent Changes in Dividends?_ — first major empirical challenge, excessive volatility relative to fundamentals

---

**Phase 2 — The Anomalies (evidence that patterns exist)**

These are the papers that found things that shouldn't exist if markets are fully efficient.

5. Jegadeesh and Titman 1993 — _Returns to Buying Winners and Selling Losers_ — documents that buying past winners and selling past losers generates significant positive returns over 3 to 12 month holding periods, which directly challenges weak form efficiency since it's based entirely on past price data [Bauer College of Business](https://www.bauer.uh.edu/rsusmel/phd/jegadeesh-titman93.pdf)
6. McLean and Pontiff 2016 — _Does Academic Research Destroy Stock Return Predictability?_ — shows anomalies weaken after publication, which is itself evidence for efficiency

---

**Phase 3 — Why the Market Can Stay Wrong (behavioral and structural)**

These explain the mechanism behind why mispricings persist even when identified.

7. Kahneman and Tversky 1979 — _Prospect Theory: An Analysis of Decision Under Risk_ — the foundational behavioral economics paper. Presents a critique of expected utility theory and develops prospect theory, showing people underweight probable outcomes compared to certain ones and make systematically irrational decisions [The Econometric Society](https://www.econometricsociety.org/publications/econometrica/1979/03/01/prospect-theory-analysis-decision-under-risk)
8. Shleifer and Vishny 1997 — _The Limits of Arbitrage_ — argues that textbook arbitrage requires no capital and no risk, but in reality almost all arbitrage requires capital and is typically risky, which is the formal theoretical grounding for the limits of arbitrage objection you already have in your notes [Wiley Online Library](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1540-6261.1997.tb03807.x)

---

**Phase 4 — Technical Analysis Specifically**

These are the papers that directly test whether technical analysis works, which is your actual research question.

9. Brock, Lakonishok, and LeBaron 1992 — _Simple Technical Trading Rules and the Stochastic Properties of Stock Returns_ — the most cited paper testing whether technical rules actually produce excess returns
10. Lo, Mamaysky, and Wang 2000 — _Foundations of Technical Analysis_ — applies statistical pattern recognition to technical chart patterns, more rigorous than most TA research

---

**Phase 5 — ML Methodology (read last, once you know the gap)**

Only after you've completed phases 1 through 4 and identified what prior work hasn't tested.

11. Fischer and Krauss 2018 — _Deep Learning with LSTM Networks for Financial Market Predictions_ — one of the most referenced LSTM papers in cross-sectional stock selection, finding 51.4% accuracy between 1992 and 2015 [Nature](https://www.nature.com/articles/s41598-023-50783-0)
12. Byun, Na, and Song 2025 — _Learning Stock Price Signals from Candlestick Charts via Vision Transformer_ — applies ViT to predict future stock return direction from candlestick chart images, finding it captures price-volume interactions with strong portfolio performance [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5224805)
13. The second ViT paper from ScienceDirect 2026 — constructs pricing factors from ViT and CNN on chart images, tests against 161 established risk factors