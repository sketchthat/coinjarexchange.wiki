# Data Methods

### [Offical Documentation](https://docs.exchange.coinjar.com/data-api/)

- [getProductTicker(id: string): Promise<Product>](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/ticker)
- [getTrades(id: string, qs?: TradeQueryString): Promise<Trade[]>](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/trades)
- [getOrderbook(id: string, qs?: OrderbookQueryString): Promise<Orderbook>](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/order-book)
- [getCandles(id: string, qs: CandlesQueryString): Promise<[string, string, string, string][]>](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/candles)
- [getMarketStats(id: string, qs?: MarketStatsQueryString): Promise<MarketStats>](https://docs.exchange.coinjar.com/data-api/#/reference/products/product/market-stats)
