[未完成]
1. MnemonicScreen 1d

## UI 需要TideWalletJS 提供的function
### 錢包資訊
* 拿app版本、錢包對應的法幣、模式(develop/production)
```
getWalletConfig()
```
### User資訊
* user對應法幣的總資產及user名下的資產清單
```
getUserDetail(id)
```
* 拿資產下的交易清單
```
getAssetDetails(asset.id)
```
* 拿資產的地址
```
getAddress(asset.id)
```
### 交易相關
#### 發送交易
* @params {String} to
* @params {String} amount
* @params {String} priority
* @params {String} gasPrice
* @params {String} gas
```
sendTransaction(to, amount, {priority, gasPrice, gas} = {})
```
### 拿fee per unit (size for BTC, gas for ETH)
算好的
```
fee = getTransactionFee({to, amount, message})
```

# Control function
## initial
1. get Version
* @params { String } version 
```
const wallet = getVersion()
```
2. update viewController
* @params { TideWallet } wallet
* @params { String } version
* @params { String } mode [Optional]
```
viewController.updateConfig(wallet, version, mode);
```
3. loading Landing Page
```
viewController.route("landing");
```
## ready 
*  Update User
* @params { String } userBalanceInFiat ex: 50.0
* @params { List of Asset} assets [參考Model of Asset]
```
const _assets = assets.map((asset) => new Asset(asset));
const user = {
  userBalanceInFiat,
  _assets
}
viewController.updateUser(user);
viewController.route("assets");
```
# TideWalletJS 可以用來控制畫面更新的介面
## update
*  OnUpdateCurrency
* @params { List of Asset } assets [參考Model of Asset]
* @params { String } userBalanceInFiat ex: 50.0
* @params { String } fiat [Optional]
```
viewController.updateAssets(
      user.assets,
      user.userBalanceInFiat,
      wallet.fiat 
    );
```
*  OnUpdateAccount
* @params { Asset } asset [參考Model of Asset]
* @params { String } userBalanceInFiat ex: 50.0
```
const asset = createTestAsset() ||  createTestAsset(user.assets[1].id) 
const userBalanceInFiat = user.userBalanceInFiat

viewController.updateAsset(
      asset, userBalanceInFiat
    );
```
   *  OnUpdateTransactions
* @params { List of Bill } bills [參考Model of Bill]
* @params { Asset } asset [參考Model of Asset]
```
const bills = getAssetDetail(user.assets[3].id)?.map((obj) => new Bill(obj));
const asset = user.assets[3]
viewController.updateBills(
      asset, bills
    );
```
   *  OnUpdateTransaction
* @params { Bill } bill [參考Model of Bill]
* @params { Asset } asset [參考Model of Asset]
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
* @params { Asset } asset [參考Model of Asset]
```
viewController.route("asset", asset);
```
#### Bill Page
* @params { Bill } bill [參考Model of Bill]
```
viewController.route("bill", bill);
```
#### Address Page
```
viewController.route("address");
```

# Model

## Fiat
* @params { String } name
* @params { String } currencyId
* @params { String } exchangeRate
```json
{
    "name": "USD",
    "currencyId": "5b1ea92e584bf50020130613)",
    "exchangeRate": "324.23",
}
```
## User
* @params { String } balance
* @params { List of Asset }  Asset
```json
{
    "balance": "52.29",
    "assets": [
                {
                   "accountcurrencyId": "eb765b46-ee12-4a6c-86b0-17bb84ab886e",
                   "accountType": "ETH",
                   "name": "Ethereum",
                   "symbol": "ETH",
                   "network": "ropsten",
                   "decimals": 18,
                   "publish": false,
                   "image": "https://www.tidebit.one/icons/eth.png",
                   "balance": "2",
                   "inFiat": "1024"
                 },
              ],
}
```
## Asset
Search Key: asset.id
* @params { String } accountcurrencyId
* @params { String } accountType // "ETH" || "BTC"
* @params { String } name
* @params { String } symbol
* @params { String } network
* @params { Integer } decimals
* @params { Boolean } publish
* @params { url } image
* @params { String } balance
* @params { String } inFiat
```json
{
  "accountcurrencyId": "eb765b46-ee12-4a6c-86b0-17bb84ab886e",
  "accountType": "ETH",
  "name": "Ethereum",
  "symbol": "ETH",
  "network": "ropsten",
  "decimals": 18,
  "publish": false,
  "image": "https://www.tidebit.one/icons/eth.png",
  "balance": "2",
  "inFiat": "1024"
  },
```
## Bill
Search Key: bill.id
* @params { HexString } id
* @params { HexString } txid
* @params { String } amount
* @params { String } fee
* @params { String } message
* @params { Integer } timestamp
* @params { String } direction
* @params { String } sourceAddresses
* @params { String } destinationAddresses
* @params { String } status
* @params { Integer } confirmations
```json
{
      "id": "e0642b1b64b8b0214e758dd0be632d9ecaab6bdc",
      "txid": "0xa51396e2d31bef6825b25d7078a912e3d9ecaab6bdce949e2ed5193bb7c73044",
      "amount": 0.1,
      "fee": 0.000021,
      "message": "",
      "timestamp": 1625993323880,
      "direction": "receive",
      "sourceAddresses": "0xd885833741f554a0e64ffd1141887d65e0dded01",
      "destinationAddresses": "0xe0642b1b64b8b0214e758dd0be63242839e63db7",
      "confirmations": 1,
      "statue": "pending", 
},
```