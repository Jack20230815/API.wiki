# 接口请求基础地址
```
https://api.fubt.co
```

响应参数说明：

| 参数名称  |  类型  |                          说明                                      |
|----------|--------|-------------------------------------------------------------------|
|  status  | string |  返回状态码 （success，failure） success为请求成功，failure为请求失败 |
|  message | string |                       返回错误码(参考错误代码）                                  |
|  data    | Object | 具体接口返回数据                                                     |

 **```symbol```** 规则：
基础币种+计价币种。如```BTC/USDT```，```symbol``` 为 **```btcusdt```**；```ETH/BTC```， ```symbol``` 为 **```ethbtc```**。请知晓！
# 接口列表
| 所属模块 | 请求地址                     | http访问类型 | 描述                           | 是否需要验签 |
|------------|------------------------------|--------------|--------------------------------|--------------|
| 市场行情 | [/market/kline](#get-marketkline-获得指定交易对的k线数据) | GET| 获得指定交易对的K线数据| N |
| 市场行情 | [/market/tickers](#get-markettickers-获得全部交易对的信息)| GET| 获得全部交易对的信息| N|
| 市场行情 | [/market/ticker](#get--marketticker-获得指定交易对的信息)| GET| 获得指定交易对的信息 | N  |
| 市场行情 | [/market/trade](#get-markettrade-获得指定交易对的历史成交数据)| GET | 获得指定交易对的历史成交数据 | N |
| 市场行情 | [/market/depth](#get--marketdepth-获得指定交易对深度数据)| GET| 获得指定交易对深度数据 | N |
| 市场行情 | [/market/tradeInfo](#get--markettradeinfo-获得全部交易对计价单位和小数位)| GET| 获得全部交易对计价单位和小数位 | N |
| 币币交易 | [/order/batchCancel](#post-orderbatchcancel-按委单id批量撤单)| POST | 按委单ID批量撤单| Y |
| 币币交易 | [/order/batchCancelOpenOrders](#post-orderbatchcancelopenorders-按条件批量撤单) | POST | 按条件批量撤单 | Y  |
| 币币交易 | [/order/matchResults **(已废弃)**](#get-ordermatchresults-查询用户当前成交历史成交)| GET  | 查询用户当前成交、历史成交 | N  |
| 币币交易 | [/order/openOrders](#get-orderopenorders-查询用户当前未成交订单)  | GET | 查询用户当前未成交订单 | N |
| 币币交易 | [/order/cancelEntrust](#post-ordercancelentrust-按order-id撤销一个订单)| POST | 按order-id撤销一个订单| Y  |
| 币币交易 | [/order/saveEntrust](#post-ordersaveentrust-下单) | POST | 下单| Y |
| 币币交易 | [/order/queryMyEntrust](#get-orderquerymyentrust-查询我的委单)| GET| 查询我得委单 | N |
| 币币交易 | [/order/queryMyHisEntrust](#get-orderquerymyhisentrust-查询我的历史订单)| GET  | 查询我的历史订单 | N |
| 币币交易 | [/order/queryMyEntrustOrder](#get--orderquerymyentrustorder-成交明细)| GET | 委单成交明细 | N |
| 币币交易 | [/order/ /queryOrderById](#get-orderqueryorderbyid-根据ID查询委单)| GET | 根据ID查询委单 | N |
| 冲提币   | [/dw/addWithdraw ](#post-dwaddwithdraw-新增申请提币)| POST | 新增申请提币 | Y  |
| 冲提币   | [/dw/cancelWithdraw ](#post-dwcancelwithdraw-撤销提币) | POST | 撤销提币   | Y |
| 冲提币   | [/dw/queryWithdrawRecording](#get-dwquerywithdrawrecording-查询用户充提记录) | GET | 查询用户充提记录 | N   |
| 用户资产 | [/personal/getUserFinanceList](#get-personalgetuserfinancelist-用户资产查询) | GET | 用户资产查询  | N  |
| 币种信息 | [/coin/enabled](#get-coinenabled-获取币种信息列表) | GET | 获取币种信息列表  | N |
| 汇率折算 | [/coin/exchange](#get-coinexchange-获取所查货币的最新汇率) | GET | 获取所查货币的最新汇率  | N |
## 市场行情
#### GET /market/kline 获得指定交易对的K线数据
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|    symbol  | true     |   string  |      | 交易对标识(BTCUSDT,ETHUSDT...)                                 |
|  klineType | true     |   string  |      | 周期标识(min,min5,min15,min30,hour1,hour4,day,week)              |
|  klineStep | true     |   string  |      | 长度 (step0 50条, STEP1 100条, STEP2 150条, STEP3 200条, STEP4 250条, STEP5 300条)|



* 响应参数：
```
data: [
    [
      最高价,开盘价,最低价,收盘价,成交量,时间戳
    ]
```
#### GET /market/tickers 获得全部交易对的信息
* 无必填请求参数
* 响应参数

|  参数名称  | 是否必须 |    类型    |                  描述                                           |
|------------|----------|----------|----------------------------------------------------------------|
| tradeName  | true     | string   |  交易对名称 |
| buy        | true     | number   |  买一价格   |
| sell       | true     | number   |  卖一价格   |
| high       | true     | number   |  最高价     |
| low        | true     | number   |  最低价     |
| last       | true     | number   |  最新价     |
| open       | true     | number   |  开盘价     |
| chg        | true     | number   |  涨跌       |
| vol24hour  | true     | number   | 24小时成交量 |

* 响应json:
```
data: [
    {
      "tradeName": "交易对名称",
      "buy": 买一价格,
      "sell": 卖一价格,
      "high": 最高价,
      "low": 最低价,
      "last": 最新价,
      "open": 开盘价,
      "chg": 涨跌,
      "vol24hour": 24小时成交量
    }]
```
#### GET  /market/ticker 获得指定交易对的信息
* 请求数据：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|-----------|---------|------------|------|------------------------------------|
|  symbol   | true     |   string  |        |    交易对名称(BTCUSDT,ETHUSDT)     |


* 响应数据：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| tradeName  | true     | string   |  交易对名称 |
| buy        | true     | number   |  买一价格   |
| sell       | true     | number   |  卖一价格   |
| high       | true     | number   |  最高价     |
| low        | true     | number   |  最低价     |
| last       | true     | number   |  最新价     |
| open       | true     | number   |  开盘价     |
| chg        | true     | number   |  涨跌       |
| vol24hour  | true     | number   | 24小时成交量 |

* 响应json:
```
data: [
    {
      "tradeName": "交易对名称",
      "buy": 买一价格,
      "sell": 卖一价格,
      "high": 最高价,
      "low": 最低价,
      "last": 最新价,
      "open": 开盘价,
      "chg": 涨跌,
      "vol24hour": 24小时成交量
    }]
```
#### GET /market/trade 获得指定交易对的历史成交数据

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|------------|----------|----------|--------|-------------------------------------|
|  symbol   | true     |   string  |        |    交易对名称(BTCUSDT,ETHUSDT)     |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
|  price    | true     | number    | 成交价格   |
|  amount   | true     | number    | 成交数量   |
|  direction| true     | string    | 成交方向(BUY,SELL) |
|  time     | true     | number    | 时间戳 |

* 响应json:
```
"data": [
    {
      "price": 成交价格,
      "amount": 成交数量,
      "direction": 成交方向,
      "time": 时间戳
    }]
```
#### GET  /market/depth 获得指定交易对深度数据
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|    symbol  | true     |   string  |      | 交易对标识(BTCUSDT,ETHUSDT...)                                 |
|  step      | true     |   string  |      | 深度档数(STEP0=0-99,STEP1=0-19,STEP2=20-39,STEP3=40-59,STEP4=60-79,STEP5=80-99) |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| buy       |  true    |array[object] | 买-深度数据集合 |
| price     |  true    | number    |    价格    |
| amount    |  true    | number    |    数量    | 
| sell      |  true    | array[object] | 卖深度数据集合 |
| price     |  true    | number    | 价格       |
| amount    |  true    | number    | 数量       |

* 响应json:
```
"data": {
    "buy": [
      {
        "price": 价格,
        "amount": 数量
      }
    ],
    "sell": [
      {
        "price": 价格,
        "amount": 数量
      }
    ]
```
#### GET  /market/tradeInfo 获得全部交易对计价单位和小数位
* 无请求参数
* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| symbol         | true | string | 交易对名称 |
| baseCurrency   | true | string | 基础币种 |
| quoteCurrency  | true | string | 计价币种 |
| pricePrecision | true | number | 价格小数位 |
| countPrescision | true| number | 数量小数位 |

* 响应json:

```
"data": [
    {
      "symbol": "交易对名称(btcusdt)",
      "baseCurrency": "基础币种(btc)",
      "quoteCurrency": "计价币种(usdt)",
      "pricePrecision": 价格小数位,
      "countPrescision": 数量小数位
    }
  ]
```
# 币币交易
####  POST /order/batchCancel 按委单ID批量撤单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| ids       | true      | array[number] |   | 单次不超过50个委单id    |

* 响应参数： status ：success 为成功，其他为失败
* 响应json：
```
status: success
```
#### POST /order/batchCancelOpenOrders 按条件批量撤单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| symbol | false | string | 交易对symbol |
| type   | false | string | BUY:买单 SELL：卖单 |

* 响应参数： status ：success 为成功，其他为失败
* 响应json：
```
status: success
```

#### GET /order/matchResults 查询用户当前成交、历史成交
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| symbol     |   false  | string | 交易对symbol   |
| type       | false    | string | BUY:买单 SELL：卖单 |
| startTime |  false    | string | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime   | false    | string | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss | 

* 响应数据：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id        | true  | string | 委单ID |
| userId    | true   | string  | 用户ID |
| tradeId  | true | string | 交易对ID |
| buyCoinId | true | string | 买方币种ID |
| sellCoinId | true  | string | 卖方币种ID |
| status | true | string |  状态 （NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type | true | string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType | true | string | LIMIT:限价单 MARKET:市价单 |
| price | true | string | 委托单价 |
| count | true | string | 委托数量 |
| amount | true | string | 委托总额 |
| leftCount | true | string | 剩余数量 |
| completeCount | true | string | 已完成数量 |
| source | true | string | 来源 |
| createTime | true | string | 创建时间 |
| fees   | true | string | 手续费 |  
| version | true | string | 版本号（乐观锁标识） |
| symbol  | true | string | 交易对symbol  |
| completePrice |  true | string | 已完成均价 |
| completeAmount | true | string | 已完成总额 |

* 响应json：
```
"data":  [{
	"id": 委单ID,
	"userId": 用户ID,
	"tradeId": 交易对ID,
	"buyCoinId": 买方币种ID,
	"sellCoinId": 卖方币种ID,
	"status": 状态,
	"type": 委单交易类型,
	"matchType": 委单类型,
	"price": 委托单价,
	"count": 委托数量,
	"amount": 委托总额,
	"leftCount": 剩余数量,
	"completeCount": 已完成数量,
	"source": 来源,
	"createTime": 创建时间,
        "fees": 手续费,
	"version": 版本号,
	"symbol": "btcfbt",
	"typeName": "买单",
	"completePrice": 已完成均价,
	"completeAmount": 已完成总额
	}]
```
#### GET /order/openOrders 查询用户当前未成交订单 
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| symbol | false | string  | 交易对symbol |
| type   | false | string  | BUY:买单 SELL：卖单 |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     |  string  | 委单ID |
| userId     | true     |  string  | 用户ID |
| tradeId    | true     |  string  | 交易对ID |
| buyCoinId  | true     |  string  | 买方币种ID |
| sellCoinId | true     |  string  | 卖方币种ID |
| status     | true     |  string  | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type       | true     |  string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType  | true     |  string  | LIMIT:限价单 MARKET:市价单 |
| price      | true     |  string  | 委单单价 |
| count      | true     |  string  | 委单数量 |
| amount     | true     |  string  | 委单总价 |
| leftCount  | true     |  string  | 剩余数量 |
| completeCount |  true |  string  | 完成数量 |
| completePrice |  true |  string  | 已成交均价 |
| completeAmount|  true |  string  | 成交总额 |
| source     | true     |  string  | 来源  |
| createTime | true     |  string  | 创建时间 |
| fees       | true     |  string  | 手续费 |
| version    | true     |  string  | 版本 |
| symbol     | true     |  string  | 交易对symbol |

* 响应json:
```
data:  [{
	"id": 委单ID,
	"userId": 用户ID,
	"tradeId": 交易对ID,
	"buyCoinId": 买方币种ID,
	"sellCoinId": 卖方币种ID,
	"status": 状态,
	"type": 交易类型,
	"matchType": 委单类型,
	"price": 委单单价,
	"count": 委单数量,
	"amount": 委单总价,
	"leftCount": 剩余数量,
	"completeCount": 完成数量,
	"source": 来源,
	"createTime": 创建时间,
        "fees": 手续费,
	"version": 版本,
	"completePrice": 已成交均价,
	"completeAmount": 成交总额,
        "symbol":交易对symbol
}]
```
####  POST /order/cancelEntrust 按order-id撤销一个订单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| id         |   true   |  string  |        | 委单ID |

* 响应参数： status ：success 为成功，其他为失败
* 响应json：
```
status: success
```

#### POST /order/saveEntrust 下单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| count      | true      | number  |        |   委托数量 |
| matchType  | true      | string  |        | LIMIT:限价单 MARKET:市价单 |
| payPwd     | true      | string  |        | 交易密码 |
| price      | false     | number  |        | 委托价格（市价单可为空） |
| source     | false     | string  |        | 来源 API |
| symbol     | true      | string  |        | 交易对symbol |
| type       | true      | string  |        | BUY:买单 SELL：卖单 |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|---------|-----------|------------|
| data  | true    |  number   | 委单ID |

* 响应json:
```
data:  委单ID
```

#### GET /order/queryMyEntrust 查询我的委单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| symbol     | false    | string   |        | 交易对symbol |
| matchType  | false    | string   |        | LIMIT:限价单 MARKET:市价单 |
| type       | false    | string   |        |BUY:买单 SELL：卖单 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     |  string  | 委单ID |
| userId     | true     |  string  | 用户ID |
| tradeId    | true     |  string  | 交易对ID |
| buyCoinId  | true     |  string  | 买方币种ID |
| sellCoinId | true     |  string  | 卖方币种ID |
| status     | true     |  string  | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type       | true     |  string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType  | true     |  string  | LIMIT:限价单 MARKET:市价单 |
| price      | true     |  string  | 委单单价 |
| count      | true     |  string  | 委单数量 |
| amount     | true     |  string  | 委单总价 |
| leftCount  | true     |  string  | 剩余数量 |
| completeCount |  true |  string  | 完成数量 |
| completePrice |  true |  string  | 已成交均价 |
| completeAmount|  true |  string  | 成交总额 |
| source     | true     |  string  | 来源  |
| createTime | true     |  string  | 创建时间 |
| fees       | true     |  string  | 手续费   |
| version    | true     |  string  | 版本 |
| symbol     | true     |  string  | 交易对symbol |

* 响应json:
```
data:  {
       "pageNum": 当前页,
	"pageSize": 当前页面条数,
	"total": 总条数,
	"pages": 总页数,
        "list":[{
	        "id": 委单ID,
	        "userId": 用户ID,
	       "tradeId": 交易对ID,
       	       "buyCoinId": 买方币种ID,
	       "sellCoinId": 卖方币种ID,
	       "status": 状态,
	       "type": 交易类型,
	       "matchType": 委单类型,
       	       "price": 委单单价,
	       "count": 委单数量,
	       "amount": 委单总价,
	       "leftCount": 剩余数量,
	       "completeCount": 完成数量,
	       "source": 来源,
	       "createTime": 创建时间,
               "fees": 手续费,
	       "version": 版本,
	       "completePrice": 已成交均价,
	       "completeAmount": 成交总额,
               "symbol":交易对symbol
              }]
}
```
#### GET /order/queryMyHisEntrust 查询我的历史订单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| symbol     | false    | string   |        | 交易对symbol |
| matchType  | false    | string   |        | LIMIT:限价单 MARKET:市价单 |
| type       | false    | string   |        |BUY:买单 SELL：卖单 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| status     | false    | string   |        | COMPLE-TRADE:完全成交 WITHDRAWN:已撤销 | 
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     |  string  | 委单ID |
| userId     | true     |  string  | 用户ID |
| tradeId    | true     |  string  | 交易对ID |
| buyCoinId  | true     |  string  | 买方币种ID |
| sellCoinId | true     |  string  | 卖方币种ID |
| status     | true     |  string  | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type       | true     |  string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType  | true     |  string  | LIMIT:限价单 MARKET:市价单 |
| price      | true     |  string  | 委单单价 |
| count      | true     |  string  | 委单数量 |
| amount     | true     |  string  | 委单总价 |
| leftCount  | true     |  string  | 剩余数量 |
| completeCount |  true |  string  | 完成数量 |
| completePrice |  true |  string  | 已成交均价 |
| completeAmount|  true |  string  | 成交总额 |
| source     | true     |  string  | 来源  |
| createTime | true     |  string  | 创建时间 |
| fees       | true     |  string  | 手续费   |
| version    | true     |  string  | 版本 |
| symbol     | true     |  string  | 交易对symbol |

* 响应json:
```
data:  {
       "pageNum": 当前页,
	"pageSize": 当前页面条数,
	"total": 总条数,
	"pages": 总页数,
        "list":[{
	        "id": 委单ID,
	        "userId": 用户ID,
	        "tradeId": 交易对ID,
	        "buyCoinId": 买方币种ID,
	        "sellCoinId": 卖方币种ID,
	        "status": 状态,
	        "type": 交易类型,
	        "matchType": 委单类型,
	        "price": 委单单价,
	        "count": 委单数量,
	        "amount": 委单总价,
	        "leftCount": 剩余数量,
	        "completeCount": 完成数量,
	        "source": 来源,
	        "createTime": 创建时间,
                "fees": 手续费,
	        "version": 版本,
	        "completePrice": 已成交均价,
	        "completeAmount": 成交总额,
                "symbol":交易对symbol
              }]
}
```
#### GET  /order/queryMyEntrustOrder 成交明细 
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| symbol     | false    | string   |        | 交易对symbol |
| matchType  | false    | string   |        | LIMIT:限价单 MARKET:市价单 |
| type       | false    | string   |        |BUY:买单 SELL：卖单 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     | string   | 成交明细ID  |
| entrustId  | true     | string   | 委单ID  |
| type       | true     | string   | 委单类型（BUY:买单 SELL：卖单） |
| tradeId    | true     | string   | 交易对ID |
| buyCoinId  | true     | string   | 买方币种ID |
| sellCoinId | true     | string   | 卖方币种ID |
| symbol     | true     | string   | 交易对symbol |
| matchType  | true     | string   | LIMIT:限价单 MARKET:市价单 |
| price      | true     | string   | 成交单价 |
| count      | true     | string   | 成交数量 |
| amount     | true     | string   | 成交总额 |
| fees       | true     | string   | 手续费   |
| createTime | true     | string   | 成交时间  |

* 响应json:
```
data:  {
       "pageNum": 当前页,
	"pageSize": 当前页面条数,
	"total": 总条数,
	"pages": 总页数,
        "list":[{
               "entrustId":委单ID,
               "type" :交易类型,
               "tradeId" : 交易对ID,
               "buyCoinId" :买方币种ID,
               "sellCoinId" : 卖方币种ID,
               "symbol" : 交易对symbol,
               "matchType" : 委单类型 LIMIT:限价单 MARKET:市价单
               "price" :成交单价,
               "count" : 成交数量,
               "amount" :成交总额,
               "fees" :手续费
               }]
}
```
#### GET /order/queryOrderById 根据ID查询委单
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| orderId    | true     | number   |        | 委单ID |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     | string   | 委单ID |
| userId     | true     | string   | 用户ID |
| tradeId    | true     | string   | 交易对ID |
| buyCoinId  | true     | string   | 买方币种ID |
| sellCoinId | true     | string   | 卖方币种ID|
| status     | true     | string   | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销）|
| type       | true     | string   | 委单类型（BUY:买单 SELL：卖单）|
| matchType  | true     | string    | LIMIT:限价单 MARKET:市价单|
| price      | true     | string    | 委单价格 |
| count      | true     | string    | 委单数量 |
| amount     | true     | string    | 委单金额 |
| leftCount  | true     | string    | 剩余数量 |
| completeCount | true  | string    | 成交数量 |
| completePrice | true  | string    | 成交均价 |
| completeAmount | true | string    | 成交金额 |
| source     | true     | string    | 来源 |
| createTime | true     | string    | 创建数量 |
| fees       | true     | string    | 手续费 |
| version    | true     | string    | 版本号 |
| symbol     | true     | string    | 交易对symbol |


#### POST /dw/addWithdraw 新增申请提币
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| coinName   | true     | string   |        | 币种名称（btc...） |
| withdrawAddress |true | string   |        | 提币地址   |
| amount     | true     | string   |        | 提币数量|    
| networkFees| true     | string   |        | 手续费 |
| remark     | false    | string   |        | 提币标签 |

* 响应参数： status ：success 为成功，其他为失败
* 响应json：
```
status: success
```
#### POST /dw/cancelWithdraw 撤销提币
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| id         | true     | number   |        | 用户提币ID |
* 响应参数： status ：success 为成功，其他为失败
* 响应json：
```
status: success
```
#### GET /dw/queryWithdrawRecording 查询用户充提记录
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| coinName   | false    | string   |        | 交易对symbol |
| type       | false    | string   |        | 交易类型 RECHARGE:充值 WITHDRAW:提现 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     | string   | 充提记录ID |
| userId     | true     | string   | 用户ID    |
| coinId     | true     | string   | 币种ID    |
| type       | true     | string   | 交易类型 RECHARGE:充值 WITHDRAW:提现 |
| status     | true     | string   | 状态 WAIT-WITHDRAW:等待提现 LOCK:锁定 WITHDRAW-SUCCESS:提现成功 CANCEL:取消 RECHARGING:确认中 RECHARGE-SUCCESS:充值成功 AUDITED:已审核 |
| amount     | true     | string   | 数量 |
| networkFees| true     | string   | 手续费 |
| withdrawAddress | true | string  | 提币地址 |
| rechargeAddress | true | string  | 充值地址 |
| source     | true     | string   | 来源 |
| hash       | true     | string   | 交易哈希 |
| successCount | true   | string   | 成功确认数 |
| confirmationCount | true | string |  确认数 |
| createTime | true     | string   | 创建时间 |
| updateTime | true     | string   | 最后修改时间 |
| coinName   | true     | string   |  币种名称  |

* 响应json：
```
data:{
    "id": 充提记录ID,
    "userId": 用户ID,
    "coinId": 币种ID,
    "type": 交易类型 RECHARGE:充值 WITHDRAW:提现,
    "status":状态 WAIT-WITHDRAW:等待提现 LOCK:锁定 WITHDRAW-SUCCESS:提现成功 CANCEL:取消 RECHARGING:确认中 RECHARGE-SUCCESS:充值成功 AUDITED:已审核,
    "amount": 数量,
    "networkFees": 手续费,
    "withdrawAddress": 提币地址,
    "rechargeAddress": 充值地址,
    "source": 来源,
    "hash": 交易哈希,
    "successCount": 成功确认数,
    "confirmationCount": 确认数,
    "createTime": 创建时间,
    "updateTime": 最后修改时间,
    "coinName": 币种名称,
}
```

#### GET /personal/getUserFinanceList 用户资产查询
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| selectType | true     | string   | all    | all：查询用户所有资产 noall：查询用户非0资产  |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| coinName   | true     | string   | 币种名称  |
| total      | true     | string   | 可用余额 |
| frozen     | true     | string   | 冻结余额 |
| financing  | true     | string   | 理财余额 |

* 响应json：
```
data:{
    "coinName": 币种名称,
    "total": 可用余额,
    "frozen": 冻结余额,
    "financing": 理财余额

}
```

#### GET /coin/enabled 获取币种信息列表
* 无请求参数
* 响应参数: 
```
data:[大写币种名称]
```

#### GET /coin/exchange 汇率折算
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| shortName| true     | string   |  CNY   | USD:美元  KRW:韩元  JPY:日元  VND:越南盾  |  

* 响应参数：
"BTC":"68191.28" 表示BTC的价格为68191.28
* 响应json：
```
data:{
    "BTC":"68191.28",
    "ETH":"1453.42",
    "FBT":"1",
    "USDT":"6.9905"

}
```