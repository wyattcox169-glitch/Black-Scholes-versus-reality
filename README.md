# Black-Scholes-versus-reality
This is a project where you can implement the closed-form price and Greeks, then compare them to real data from open sources. This will compute implied volatility and plot the volatility smile which shows where the model's assumptions fail.
**BEFORE**
Assumptions: 
1. Data will not be clean, will have to use data wrangling and CSV to find and possibly create or estimate certain values if necessary
2. For simplicity, I will be using one liquid stock: AAPL
3. I will be ignoring dividends
4. My data is a one-time snapshot from Yahoo Finance, which may have errors
5. I will be using mid prices calculated as the average of bid and ask, not last-traded prices
6. I will be computing time to expiration as days / 365
7. I will be using ____ options for the smile
Black Scholes Model Assumptions:
1. Volatility is constant over the life of the option
2. The stock follows geometric Brownian motion
3. The risk-free interest rate is constant
4. Continuous trading, with no transaction costs
5. The option is exercised only at expiry (European style)
6. The stock pays no dividends
Known Limitations:
1. US stock options are usually American style, so instead, I am treating them as European, which is an approximation
2. Dividends are ignored
3. My data is a one-time snapshot from Yahoo Finance, which may have errors

