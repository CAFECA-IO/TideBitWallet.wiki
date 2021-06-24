[未完成]
1. popup: loading, success, error, confirm 0.5d
2. TransactionScreen 1d
3. MnemonicScreen 1d

# Control function
## initial
1. get wallet config
```
const wallet = {
    mode: "development",
    version: "v 0.1.0 (1)",
    fiat: "USD",
}
```
2. initialize viewController
```
viewController.initialize(wallet);
```
3. loading Landing Page
```
viewController.route("landing");
```
## ready (userBalanceInFiat, assets)
   *  Update User
        * @params { String } userBalanceInFiat ex: 50.0
        * @params { List of AssetModel } assets
```
const _assets = assets.map((asset) => new Asset(asset));
const user = {
  userBalanceInFiat,
  _assets
}
viewController.updateUser(user);
viewController.route("assets");
```
## update
   *  OnUpdateCurrency
```
viewController.updateAssets(
      user.assets,
      user.userBalanceInFiat,
      wallet.fiat
    );
```
   *  OnUpdateAccount
```
const asset = createTestAsset() ||  createTestAsset(user.assets[1].id) 
const userBalanceInFiat = user.userBalanceInFiat

viewController.updateAsset(
      asset, userBalanceInFiat
    );
```
   *  OnUpdateTransactions
```
const bills = getAssetDetail(user.assets[3].id)?.map((obj) => new Bill(obj));
const asset = user.assets[3]
viewController.updateBills(
      asset, bills
    );
```
   *  OnUpdateTransaction
```
const bill = bills[0];
const asset = user.assets[3]

viewController.updateBill(
      asset, bill
    );
```
ex.
```
const updateBill = (bill = user.assets[3].bills[0]) => {
        bill.confirmations += 1;
        viewController.updateBill(user.assets[3], bills[0]);
        if (bill.confirmations > 6) {
          clearInterval(interval);
        }
      };
const interval = setInterval(updateBill, 2000);
```
## route
#### Landing Page
```
viewController.route("landing");
```
#### Assets Page
```
viewController.route("assets");
```
#### Setting Page
```
viewController.route("setting");
```
#### Asset Page
```
viewController.route("asset", asset);
```
#### Bill Page
```
viewController.route("bill", bill);
```
#### Address Page
```
viewController.route("address");
```

# Model
## Account
Search Key: account.id
```json
{
    "accountID": ""
    "totalValue": {
      "amount": 1024,
      "unit": "USD"
    },
    "assets": [
      {
        "id": e0642b1b64b8b0214e758dd0be63242839e63db7,
        "name": "Bitcoin",
        "symbol": "BTC",
        "network": "mainnet",
        "decimals": 8,
        "publish": true,
        "image": "https://www.tidebit.one/icons/btc.png",
        "balance": 0,
        "value": {
          "amount": 2048,
          "unit": "USD"
        }
      }
    ]
}
```

## Asset
Search Key: asset.id
```json
[
     {
        "id": "e0642b1b64b8b0214e758dd0be63242839e63db7",
        "name": "Ethereum",
        "symbol": "ETH",
        "network": "ropsten",
        "decimals": 18,
        "publish": false,
        "image": "https://www.tidebit.one/icons/eth.png",
        "balance": 2,
        "value": {
          "amount": 2048,
          "unit": "USD"
        }
      }
]
```
## Bill
Search Key: bill.id
```json
{
      id: randomHex(32),
      txid: "0xa51396e2d31bef6825b25d7078a912e3d9ecaab6bdce949e2ed5193bb7c73044",
      amount: 0.1,
      fee: 0.000021,
      message: "",
      timestamp: 1625993323880,
      direction: "receive",
      from: "0xd885833741f554a0e64ffd1141887d65e0dded01",
      to: "0xe0642b1b64b8b0214e758dd0be63242839e63db7",
      confirmations: 1,
    },
```