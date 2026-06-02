Summary:
	- Fama claims the stock market to be effecient. Effecient meaning all information is already priced into the stock and therefore is no way to generate risk adjusted profits over the market (buy and hold). there are 2 main market models that describe how price moves mathematically: fair game in which every participant has access to the same information that is priced in, and random walk in which price movement is based on information from news reportings. Since the timing of news and the information found in the news releasings are random the price movement based on it are also random. Fair game is more reputable as it has less implications. There are 3 forms of what information is priced into stocks: weak form only prices in past price data, semi-strong prices in all publicly available info, and strong form prices in all public and private info. Strong form isn't really believed to be accurate. In order to test EMH using a strategy for trading you have to account for "fair returns", these are returns accounting for risk. If you took on excess risk compared to the market your returns don't nullify EMH as your profits are a result of the excess risk you took on rather than an edge. The joint hypothesis problem is when even if you found a strategy produces risk-adjusted gains over the market, there is no way to prove your model for calculating risk is accurate and therefore wouldn't disprove EMH.

Terms:
	- Fair Game Model: 
		- Every participant in a market has access to available information and therefore no one can consistently earn excess risk adjusted returns trading on that information
	- Random Walk Model:
		- Stronger model than fair game. Since prices are moved by information found within news and the timing of news and the information available in the news is random and can't be predicted, price movement is also random and therefore each price movement is independent of any other price movement. You can have a fair game without a random walk
	- Joint Hypothesis Problem
		- any test of EMH simultaneously tests your asset pricing model. If a strategy appears to produce excess returns you can't determine whether the market is inefficient or your risk model is wrong. Since no perfect risk model exists this escape hatch is always available, making EMH technically unfalsifiable in a strict sense.
	- Residual Analysis
		- a method for isolating the portion of a stock's price movement caused by company specific information rather than general market movement. Used to test how quickly and accurately new information gets absorbed into prices. Drift in residuals before an announcement suggests information leakage. Drift after suggests the market was slow to process public information — a violation of semi-strong efficiency.
	- Drift
		- a gradual directional trend in residuals rather than a sharp jump and then flatness. Post announcement drift is one of the most documented anomalies in finance and is directly relevant to whether technical analysis can exploit windows of incomplete price adjustment.
	- Sharpe Ratio
		- measures return earned per unit of risk taken. Excess return above the risk free rate divided by volatility of returns. Limitation: volatility doesn't capture all risk. Strategies with low volatility can still blow up catastrophically. Sortino ratio is an alternative that only penalizes downside volatility.
	- Limits to Arbitrage
		- even when a mispricing exists and is identified, structural barriers may prevent enough capital from correcting it quickly. Relevant to assumption layer one and two.

Logic Chain:
	1. If markets are competitive and participants act on available information, then prices will adjust to reflect the information quickly
	2. If prices fully reflect all available information, then no participant can consistently earn returns above what their risk level justifies
	3. If no participant can consistently earn excess risk adjusted returns, then the market is efficient
	4. If the market is efficient, then price changes should behave like a fair game or random walk since any predictable pattern would already be exploited and priced away

Assumption Layer (what has to be true for that logic step to hold?):
	1. Participants would need to act rationally on information they have, that information is widely accessible, and transaction costs aren't prohibitive. There are enough participants analyzing the data and acting on it for the market to move.
	2. The participants with the available information make up enough of the market to influence the price to fully reflect the information
	3. You'd need an accurate way to calculate "risk-adjusted"
	4. An efficient market means price movements are independent of eachother, expected returns don't vary in predictable ways

Objections Section:
	- 2008 financial crisis, markets weren't efficient and that was exploited by Burry along with other firms. It was also inefficient not because of retail investors but because of institutional firms which attacks the common rebuttal from EMH defenders that retail investors are irrational but institutional traders can make up for that
	- Warren Buffets value stock buy and hold strategy has consistently beat of the market over a very long time, this mainly attacks the semi-strong form as he trades (or at least used to) on publicly available information. This is separate from the branch of his company that invests in companies and helps run them. This part of his company just buys and holds high cap stocks and doesn't get involved with them. He is making decisions based on public information that and hasn't exploded yet so his risk must not be too high
	- The medallion fund has beat the market consistently and substantially over a long time period. The way the fund operates is a black box but this still challenge strong form regardless. It would also attack random walk as they seem to be able to predict the "random, unpredictable" price movements.
		- Possibly takes on more risk but is consistent with gains and almost no draw downs
	- News being random and unpredictable is a requirement of random walk, even though this theory is already basically disproven and not much time should be spent on it. With enough data and large enough models is anything unpredictable?
	- A lot of his supporting evidence consists of simple trading algorithms not showing any statistical edge over the market. This just doesn't seem to really prove anything. as testing simple rules doesn't rule out that sophisticated pattern recognition could find exploitable structure.
	- 2 people can view the same available information and have completely different outlooks on that information, thus act upon that information differently and therefore affect the market differently
		- although maybe the claim is that enough participants negate this
	- EMH assumes information gets processed correctly and therefore the market moves correctly. But someone could look at all available information
	- Even if someone identifies a misprinting that doesn't mean he has the means to take action on it or even if he does take action on it, he might not have the capital that would affect the market in a way to would force it to correct. This is the limites of arbitrage.
	- A big thing EMH supporters will rally behind is that even though retail traders have shown to be irrational, they say insRecall
	- In this paper Lo and MacKinlay challenge the random walk model of price behavior in the stock market. They do so by looking for autocorrelation in different time samples of equal weight and value weighted portfolios. They find strong autocorrelation in equal weighted portfolios on small cap stocks and lesser so for large caps. They believe this distinction is because small cap stocks are traded less and therefore price movements lag. This autocorrelation does not seem to be present in individual stocks, they attribute this to individual stocks having too much company specific noise. The way they find this autocorrelation is using a variance ratio test which tests if the variance of returns of stocks scale linearly, if not then random walk cannot fully describe price movements. For value weights portfolios both correlation coefficients go down. For their samples they choose weekly price data over daily as there's too much noise in the daily movement of prices. As a result of this autocorrelation they conclude the random walk model does not fully represent how stock prices actually move, but this doesn't mean the markets are inefficient. They also say the pattern of rejections mean the stationary mean reverting model isn't accurate either. They attribute the autocorrelation to time varying expected returns rather than exploitable inefficiency

Terms
	- positive serial correlation 
		- means a positive return this period makes a positive return next period more likely. Negative serial correlation means a positive return this period makes a negative return next period more likely.
	- Stationary Mean Reverting Model
		- A model of price behavior where prices fluctuate around a stable long run average and are consistently pulled back toward it when they deviate. The further price moves from the mean, the stronger the corrective force back toward it. Predicts negative autocorrelation in returns — meaning a period of above average returns is likely followed by below average returns. Rejected by Lo and MacKinlay alongside random walk, as their variance ratio results were above one rather than below, indicating positive autocorrelation rather than mean reversion.

Logic Chain (this is the logic chain they used to figure out what the paper is testing, not the findings of the paper):
	1. If random walk is true, then each price change is independent of the last and contains no information about future price changes
	2. If price changes are independent, then the variance of returns must scale linearly across time horizons
	3. If variance scales linearly, then the variance ratio will equal one regardless of the time horizon measured
	4. If the variance ratio is significantly different from one, then price changes are not independent and autocorrelation exists in returns
	5. If autocorrelation exists, then past prices contain information about future prices and random walk cannot fully describe stock price movements

Assumption layer (what has to be true for the test to be accurate):
	- The portfolios they choose are fully representative
	- The variance ratio is sensitive enough to detect autocorrelation if it exists
	- The time series they sampled doesn't poison the results
	- The equal weighted and value weighted portfolio constructions are meaningful distinctions.
	- Their alternative explanation of time varying expected returns is actually distinguishable from exploitable inefficiency in principle even if not in practice.

Relation to our research question
	- If random walk were true the answer to our question would be no. Them disproving it at least gets rid of this rejection of our idea. Although most didn't agree with this model in the first place.titutional traders will correct that since they control more of the market. But these institutions are just made up of 'better educated' retail traders. There's nothing that confirms institutional traders are more rational than any other human being

Open Questions:
	- How can you separate "the market" movements from residuals. since the stock you are looking at also is in the market.
	- Whether unpredictability is epistemic or ontologica
	- What causes post announcement drift? How prevalent is it and can it be exploited
	- Could a large enough model predict the future in a way you could trade on?
	- Does the stock market act as that model predicting future events and pricing them in?
	- If the saying "markets can stay irrational longer than you can stay solvent" basically equivalent to "markets can stay inefficient longer than you can stay solvent"?
	- There was a video i watched that showed when enough individual, motivated participants are in a prediction market, the average of their predictions is borderline perfectly accurate and therefore the betting odds are perfectly even. Does this relate to the stock market? Even if it did, there is a time before all the individual participants cast there vote, basically they show that the prediction market is efficient after everyone has already voted but what about the time before that?
	- Do instituitional traders use technical analysis alongside their other methods
	- I have a theory I've been thinking about for awhile. If the market is so efficient because big institutions have access to all this information and models to trade on, maybe it actually reverses the skill required to make money in the markets. It's hard for me to describe but in the past very few had access to this info so if you did you could make a lot of money. But now every big firm has that access so that's basically priced in. But maybe the fact it's priced in opens up the possibility for simpler price actual trading. It's essentially asking whether the arms race among institutions creates exploitable second-order patterns.

Relation to research question
	- If this paper were true then the answer to my research question would be a resounding no. At every level, weak, semi-strong, strong. And for either random walk or fair game model. Technical analysis concerns itself with past price movements, and its derivatives, to predict future price movements. This is saying since everyone has access to that same past price movements, any edge is already priced into the market, therefore you can't make a profit with it.
	- however the objections around limits to arbitrage, behavioral irrationality, and the simple algorithm critique suggest the question isn't fully closed

Notes:
	- this theory heavily relies on the idea that the participants in the market are rational and react to news rationally. which doesn't sound like humans at all. maybe if institutional traders made a vast majority of the market moves, which is plausible. but retail traders do not fit that description
	- Maybe the market is only efficient enough that most participants can't exploit it, but that would still mean the market is not efficient
	- EMH assumed Frictionless arbitrage in a lot of areas, which is what limits of arbitrage attacks

I have been a trader in the markets before, albeit for a short time. But I did see real patterns (in my opinion), and even traded on some of them. This is obviously anecdotal but I still feel it's important to write down as it's one of the main reasons I'm interested in this question. Particularly one trade I took was a stock trading in a perfect up channel and I bought when it hit the bottom of the channel, then perfectly sold as it hit to top. And even after I sold price movement continued to follow my analysis and bounced off the resistance.

