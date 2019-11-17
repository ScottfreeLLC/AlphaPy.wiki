## State of Market Data Feeds 2019-11-17

In the search for free market data, we must adapt. In the past couple of years, we have seen Google and Yahoo drop free quotes, but other data providers have emerged. This Wiki page describes the alternatives for both daily and intraday data.

***

**Yahoo**

You can still get free daily data for Yahoo through the pandas-datareader package (see below).

`import pandas_datareader.data as web`<br>
`df = web.DataReader('AAPL', 'yahoo', '2019-05-01', '2019-11-17')`

For intraday data (with restrictions), here's an example:

[https://query1.finance.yahoo.com/v8/finance/chart/aapl?range=10d&interval=15m](https://query1.finance.yahoo.com/v8/finance/chart/aapl?range=10d&interval=15m)

***

**IEX**

The Investors Exchange (IEX) is a comprehensive source of market data, with a free tier and other paid tiers based on message rate. The first step is to sign up for an API key:

[IEX Cloud](https://iexcloud.io/docs/api/) 

[API Tokens](https://iexcloud.io/console/tokens)

For AlphaPy, we currently use the [iexfinance](https://github.com/addisonlynch/iexfinance) Python package to get both daily and intraday data. There are several other Python packages that access the IEX Cloud API as well.

The IEX trading symbols for stocks are here:

[IEX Trading Symbols](https://iextrading.com/trading/eligible-symbols/)

More Information:

Forex: [Forex](https://intercom.help/iexcloud/en/articles/3406720-foreign-exchange-market-fx-or-forex-data-on-iex-cloud)

Crypto: [Crypto](https://intercom.help/iexcloud/en/articles/3377978-cryptocurrency-data-on-iex-cloud)

Options: [Options](https://iexcloud.io/docs/api/#options)

***

**Quandl**

AlphaPy accesses the Quandl WIKI stock feed for daily data through the pandas-datareader API; however, free Quandl WIKI quotes were discontinued on March 27th, 2018.

[Quandl WIKI Data](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#quandl) 

Although we do not currently support direct access to Quandl, you can find more information about the Quandl API and get a free API key here:

[Quandl Data API](https://www.quandl.com/tools/api)

There are subscription data sources for intraday data (e.g., AlgoSeek).

***

**pandas-datareader**

This package supports a number of free (rate-limited) and paid providers, such as Tiingo and Data Vantage. For all remote data sources, click on the following link:

[Remote Data Access](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html)

Some of these providers have intraday APIs.

***

**Google**

     Google Finance APIs for daily and intraday data are no longer accessible.

***

**Recommendations**

1. Yahoo or IEX for Daily Data
2. IEX for Intraday Data
3. Historical Data can be dropped into the **data** directory.

IEX also has foreign exchange and cryptocurrency data, which we plan to add. If you would like support for other APIs such as Quandl, please let us know.