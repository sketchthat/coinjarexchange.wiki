**[Offical Documentation](https://docs.exchange.coinjar.com/trading-api/)**

[`getAccounts(): Promise<Account[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account-collection/list-all-accounts)

[`getAccountsExternal(): Promise<AccountExternal[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account-collection/list-all-external-accounts)

[`getAccount(accountNumber: string): Promise<Account>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account/fetch-an-account)

[`getAccountLines(accountNumber: string, qs?: AccountLineQueryString): Promise<AccountLine[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/accounts/account/get-account-lines)

[`getFees(qs?: FeeQueryString): Promise<Fee[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/fee-charges/fee-charge-collection/list-fee-charges)

[`getFills(qs?: FillQueryString): Promise<Fill[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/fills/fill-collection/list-fills)

[`getFill(tid: string): Promise<Fill>`](https://docs.exchange.coinjar.com/trading-api/#/reference/fills/fill/fetch-fill)

[`getOrders(qs?: OrderQueryString): Promise<Order[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order-collection/list-orders)

[`getOrdersAll(qs?: OrderQueryString): Promise<Order[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order-collection/list-all-orders)

[`postOrderCreate(data: OrderCreate): Promise<Order>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order-collection/create-an-order)

[`getOrder(oid: number): Promise<Order>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order/fetch-order)

[`deleteCancelOrder(oid: number): Promise<Order>`](https://docs.exchange.coinjar.com/trading-api/#/reference/orders/order/cancel-order)

[`getProducts(): Promise<Products[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/products/product-collection/list-all-products)

[`getProduct(id: string): Promise<Products>`](https://docs.exchange.coinjar.com/trading-api/#/reference/products/product/show-product)

[`getTokens(): Promise<Token[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/tokens/token-collection/list-api-tokens)

[`postTokenGenerate(data: TokenGenerate): Promise<Token>`](https://docs.exchange.coinjar.com/trading-api/#/reference/tokens/token-collection/generate-a-new-api-token)

[`deleteTokenRevoke(id: string): Promise<Token>`](https://docs.exchange.coinjar.com/trading-api/#/reference/tokens/token/revoke-an-api-token)

[`getTransfers(qs?: TransferQueryString): Promise<Transfer[]>`](https://docs.exchange.coinjar.com/trading-api/#/reference/transfers/transfer-collection/list-all-transfers)

[`postTransfersCreate(data: TransferCreate): Promise<Transfer>`](https://docs.exchange.coinjar.com/trading-api/#/reference/transfers/transfer-collection/create-a-deposit-transfer)

[`getUser(): Promise<User>`](https://docs.exchange.coinjar.com/trading-api/#/reference/users/user/show-current-user-info)

[`patchUpdateUser(data: UserUpdate): Promise<User>`](https://docs.exchange.coinjar.com/trading-api/#/reference/users/user/update-current-user)