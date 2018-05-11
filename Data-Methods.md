**[Offical Documentation](https://docs.exchange.coinjar.com/data-api/)**

### Product Ticker
- [`getProductTicker(id: string): Promise<Product>`](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/ticker)

### Recent Trages
- [`getTrades(id: string, qs?: TradeQueryString): Promise<Trade[]>`](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/trades)

### Current Orderbook
- [`getOrderbook(id: string, qs?: OrderbookQueryString): Promise<Orderbook>`](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/order-book)

### Candle Chart
- [`getCandles(id: string, qs: CandlesQueryString): Promise<[string, string, string, string][]>`](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/candles)

### Market Stats
- [`getMarketStats(id: string, qs?: MarketStatsQueryString): Promise<MarketStats>`](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/market-stats)
