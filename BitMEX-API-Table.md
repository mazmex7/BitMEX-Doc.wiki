BitMEX の API テーブルです。  
公式のドキュメントはこちら。 [BitMEX API Explorer](https://www.bitmex.com/api/explorer/){:target="_blank"}

## Announcement
Public Announcements

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /announcement |  |  |
| GET | /announcement/urgent  |  |  |

## APIKey
Persistent API Keys for Developers

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /apiKey |  |  |
| POST | /apiKey  |  |  |
| DELETE | /apiKey  |  |  |
| POST | /apiKey/disable |  |  |
| POST | /apiKey/enable |  |  |

## Chat
Trollbox Data

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /chat |  |  |
| POST | /chat |  |  |
| GET | /chat/channels |  |  |
| GET | /chat/connected |  |  |

## Execution
Raw Order and Balance Data

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /execution |  |  |
| GET | /execution/tradeHistory |  |  |

## Funding
Swap Funding History

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /funding |  |  |

## Instrument
Tradeable Contracts, Indices, and History

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /instrument |  |  |
| GET | /instrument/active |  |  |
| GET | /instrument/activeAndIndices |  |  |
| GET | /instrument/activeIntervals |  |  |
| GET | /instrument/compositeIndex |  |  |
| GET | /instrument/indices |  |  |

## Insurance
Insurance Fund Data

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /insurance |  |  |

## Leaderboard
Information on Top Users

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /leaderboard |  |  |
| GET | /leaderboard/name |  |  |

## Liquidation
Active Liquidations

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /liquidation |  |  |

## Notification
Account Notifications

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /notification |  |  |

## Order
Placement, Cancellation, Amending, and History

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /order |  |  |
| PUT | /order |  |  |
| POST | /order |  |  |
| DELETE | /order |  |  |
| DELETE | /order/all |  |  |
| PUT | /order/bulk |  |  |
| POST | /order/bulk |  |  |
| POST | /order/cancelAllAfter |  |  |
| POST | /order/closePosition |  |  |

## OrderBook
Level 2 Book Data

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /orderBook/L2 |  |  |

## Position
Summary of Open and Closed Positions

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /position |  |  |
| POST | /position/isolate |  |  |
| POST | /position/leverage |  |  |
| POST | /position/riskLimit |  |  |
| POST | /position/transferMargin |  |  |

## Quote
Best Bid/Offer Snapshots & Historical Bins

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /quote|  |  |
| GET | /quote/bucketed |  |  |

## Schema
Dynamic Schemata for Developers

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /schema |  |  |
| GET | /schema/websocketHelp |  |  |

## Settlement
Historical Settlement Data

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /settlement |  |  |

## Stats
Exchange Statistics

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /stats |  |  |
| GET | /stats/history |  |  |
| GET | /stats/historyUSD |  |  |

## Trade
Individual & Bucketed Trades

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /trade |  |  |
| GET | /trade/bucketed |  |  |

## User
Account Operations

| メソッド | パス | 公式ライブラリ | CCXT |
|:---|:---|:---|:---:|
| GET | /user |  |  |
| PUT | /user |  |  |
| GET | /user/affiliateStatus |  |  |
| POST | /user/cancelWithdrawal |  |  |
| GET | /user/checkReferralCode |  |  |
| GET | /user/commission |  |  |
| POST | /user/confirmEmail |  |  |
| POST | /user/confirmEnableTFA |  |  |
| POST | /user/confirmWithdrawal |  |  |
| GET | /user/depositAddress |  |  |
| POST | /user/disableTFA |  |  |
| POST | /user/logout |  |  |
| POST | /user/logoutAll |  |  |
| GET | /user/margin |  |  |
| GET | /user/minWithdrawalFee |  |  |
| POST | /user/preferences |  |  |
| POST | /user/requestEnableTFA |  |  |
| POST | /user/requestWithdrawal |  |  |
| GET | /user/wallet |  |  |
| GET | /user/walletHistory |  |  |
| GET | /user/walletSummary |  |  |
