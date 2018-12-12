响应参数说明：

| 参数名称  |  类型  |                          说明                                      |
|----------|--------|-------------------------------------------------------------------|
|  status  | string |  返回状态码 （success，failure） success为请求成功，failure为请求失败 |
|  message | string |                       返回错误码                                   |
|  data    | Object | 具体接口返回数据                                                     |

 **```symbol```** 规则：
基础币种+计价币种。如```BTC/USDT```，```symbol``` 为 **```btc_usdt```**；```ETH/BTC```， ```symbol``` 为 **```eth_btc```**。请知晓！
# 接口列表
| 所属模块 | 请求地址                     | http访问类型 | 描述                           | 是否需要验签 |
|------------|------------------------------|--------------|--------------------------------|--------------|
| 市场行情 | [/market/kline](https://github.com/bizuyun/API/wiki/API-Reference#get-marketkline-%E8%8E%B7%E5%BE%97%E6%8C%87%E5%AE%9A%E4%BA%A4%E6%98%93%E5%AF%B9%E7%9A%84k%E7%BA%BF%E6%95%B0%E6%8D%AE) | GET          | 获得指定交易对的K线数据        | N            |
| 市场行情 | <a hraf="">/market/tickers</a>              | GET          | 获得全部交易对的信息           | N            |
| 市场行情 | <a hraf="">/market/ticker</a>               | GET          | 获得指定交易对的信息           | N            |
| 市场行情 | <a hraf="">/market/trade</a>                | GET          | 获得指定交易对的历史成交数据   | N            |
| 市场行情 | <a hraf="">/market/depth </a>               | GET          | 获得指定交易对深度数据         | N            |
| 市场行情 | <a hraf="">/market/tradeInfo</a>            | GET          | 获得全部交易对计价单位和小数位 | N            |
| 币币交易 | <a hraf="">/order/batchCancel</a>           | POST         | 按委单ID批量撤单               | Y            |
| 币币交易 | <a hraf="">/order/batchCancelOpenOrders</a> | POST         | 按条件批量撤单                 | Y            |
| 币币交易 | <a hraf="">/order/matchResults</a>          | GET          | 查询用户当前成交、历史成交     | Y            |
| 币币交易 | <a hraf="">/order/openOrders</a>            | GET          | 查询用户当前未成交订单         | Y            |
| 币币交易 | <a hraf="">/order/cancelEntrust</a>         | POST         | 按order-id撤销一个订单         | Y            |
| 币币交易 | <a hraf="">/order/saveEntrust</a>           | POST         | 下单                           | Y            |
| 币币交易 | <a hraf="">/order/queryMyEntrust</a>        | GET          | 查询我得委单                   | Y            |
| 币币交易 | <a hraf="">/order/queryMyHisEntrust</a>     | GET          | 查询我的历史订单               | Y            |
| 币币交易 | <a hraf="">/order/queryMyEntrustOrder</a>   | GET          | 委单成交明细                  | Y            |
| 冲提币   | <a hraf="">/dw/addWithdraw</a>             | POST         | 新增申请提币                  | Y            |
| 冲提币   | <a hraf="">/dw/cancelWithdraw</a>           | POST         | 撤销提币                      | Y            |
| 冲提币   | <a hraf="">/dw/queryWithdrawRecording</a>   | GET          | 查询用户充提记录              | Y            |
| 用户资产 | <a hraf="">/personal/getUserFinanceList</a> | GET          | 用户资产查询                  | N            |
| 币种信息 | <a hraf="">/coin/enabled</a>                | GET          | 获取币种信息列表              | N            |
## 市场行情
#### GET /market/kline 获得指定交易对的K线数据
* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|    symbol  | true     |   string  |      | 交易对标识(BTC_USDT,ETH_USDT...)                                 |
|  klineType | true     |   string  |      | 周期标识(min,min5,min15,min30,hour1,hour4,day,week)              |
|  klineStep | true     |   string  |      | 长度(step0=50,STEP1=100,STEP2=150,STEP3=200,STEP4=250,STEP5=300) |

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