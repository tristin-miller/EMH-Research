Recall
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

Open Questions
	- Just because portfolio level autocorrelation exists, does that mean we can use it to trade individual stocks?
	- This paper is older, does the time period chosen still hold up most major computer trading shift?
	- 

Relation to our research question
	- In this paper they find autocorrelation in stock portfolios. This means past stock price data contains information about future price movement in a predictable way when in a portfolio of similiar cap stocks. This relates to technical analysis as we use past stock price data to predict future price data. This is a hint to that being feasible.

https://www.jstor.org/stable/2962126?searchText=lo%20and%20mackinlay%201988&searchUri=%2Faction%2FdoBasicSearch%3FQuery%3Dlo%2Band%2Bmackinlay%2B1988%26so%3Drel&ab_segments=0%2Fbasic_search_gsv2%2Fcontrol&refreqid=fastly-default%3A736e4db787b2ba3be85a3947da445a2d