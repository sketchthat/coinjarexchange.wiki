**[Offical Documentation](https://docs.exchange.coinjar.com/trading-api/)**

### Exchange Accounts
- [`getAccounts(): Promise<Account[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account-collection/list-all-accounts)

### App Accounts
- [`getAccountsExternal(): Promise<AccountExternal[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account-collection/list-all-external-accounts)

### Single Account
- [`getAccount(accountNumber: string): Promise<Account>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account/fetch-an-account)

### Account Lines
- [`getAccountLines(accountNumber: string, qs?: AccountLineQueryString): Promise<AccountLine[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account/get-account-lines)

### Fees
- [`getFees(qs?: FeeQueryString): Promise<FeeResponse>`](https://docs.exchange.coinjar.com/trading-api/#/reference/fee-charges/fee-charge-collection/list-fee-charges)

### List of Fills
- [`getFills(qs?: FillQueryString): Promise<FillResponse>`](https://docs.exchange.coinjar.com/trading-api/#/reference/fills/fill-collection/list-fills)

### Single Fill
- [`getFill(tid: string): Promise<Fill>`](https://docs.exchange.coinjar.com/trading-api/#/reference/fills/fill/fetch-fill)

### Open Orders
- [`getOrders(qs?: OrderQueryString): Promise<OrderResponse>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order-collection/list-orders)

### All Orders
- [`getOrdersAll(qs?: OrderQueryString): Promise<OrderResponse>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order-collection/list-all-orders)

### Create Order
- [`postOrderCreate(data: OrderCreate): Promise<Order>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order-collection/create-an-order)

### Get Order
- [`getOrder(oid: number): Promise<Order>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order/fetch-order)

### Cancel Order
- [`deleteCancelOrder(oid: number): Promise<Order>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order/cancel-order)

### Get Products
- [`getProducts(): Promise<Products[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/products/product-collection/list-all-products)

### Get Product
- [`getProduct(id: string): Promise<Products>`](https://docs.exchange.coinjar.com/trading-api/#/reference/products/product/show-product)

### Get Tokens
- [`getTokens(): Promise<Token[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/tokens/token-collection/list-api-tokens)

### Generate Token
- [`postTokenGenerate(data: TokenGenerate): Promise<Token>`](https://docs.exchange.coinjar.com/trading-api/#/reference/tokens/token-collection/generate-a-new-api-token)

### Delete Token
- [`deleteTokenRevoke(id: string): Promise<Token>`](https://docs.exchange.coinjar.com/trading-api/#/reference/tokens/token/revoke-an-api-token)

### Get Transfers
- [`getTransfers(qs?: TransferQueryString): Promise<TransferResponse>`](https://docs.exchange.coinjar.com/trading-api/#/reference/transfers/transfer-collection/list-all-transfers)

### Create Transfer
- [`postTransfersCreate(data: TransferCreate): Promise<Transfer>`](https://docs.exchange.coinjar.com/trading-api/#/reference/transfers/transfer-collection/create-a-deposit-transfer)

### Get User
- [`getUser(): Promise<User>`](https://docs.exchange.coinjar.com/trading-api/#/reference/users/user/show-current-user-info)

### Update User
- [`patchUpdateUser(data: UserUpdate): Promise<User>`](https://docs.exchange.coinjar.com/trading-api/#/reference/users/user/update-current-user)