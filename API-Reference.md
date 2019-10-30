# 接入说明

接口请求基础地址： 
```
https://api.fubt.co/v1 
```
<details> 
<summary> 请求说明：</summary>

- **POST** 请求都是需要进行签名认证的，有关签名认证请仔细阅读**签名认证**。

- 发送请求时请求头中 **Host** 必须为 **域名xxx**

- **POST** 请求头中 **Content-Type** 必须为 **application/json;charset=UTF-8**。

- **POST** 请求参数必须为 **json**，其他参数服务器不会接收。

- 所有请求中，参数accessKey为必须，如果不传此值，服务直接返回错误，**如果请求方式为GET，此值需要url进行编码, POST 则不需要**。

- 所有需要签名验证的方法都需要传入timestamp参数,用于时间判断，单位为毫秒。超过当前时间5秒会拒绝链接。

- 所有请求参数请按照 API 说明进行参数封装。

- 将封装好参数的 API 请求通过 POST 或 GET 的方式提交到服务器。

- 网站处理请求，并返回相应的 JSON 格式结果。

- 请求出现的错误信息，请参考 **错误代码**。

- 请使用 **https** 请求。

- 限制频率（行情接口1秒1次，交易接口1秒30次）。

- **请求示例中的接口调用方法，请将Code中demo下的 apiUtils-1.0-SNAPSHOT.jar 下载，进行使用**。
</details>

<details>
<summary> 响应参数说明：</summary>

| 参数名称  |  类型  |                          说明                                      |
|----------|--------|-------------------------------------------------------------------|
|  status  | string |  返回状态码 （success，failure） success为请求成功，failure为请求失败 |
|  message | string |                       返回错误码(参考错误代码）                                  |
|  data    | Object | 具体接口返回数据                                                     |

 **```symbol```** 规则：
基础币种+计价币种。如```BTC/USDT```，```symbol``` 为 **```btcusdt```**；```ETH/BTC```， ```symbol``` 为 **```ethbtc```**。请知晓！

**以下所有有关请求参数、响应示例中涉及的数据都是测试用的，仅供参考！**
</details>

# 接口列表

## 基础

<details>
<summary>  GET  /coin/enabled 币种信息 </summary>

* 是否需要验签：N

* 请求参数

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|-----------|---------|------------|------|------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |

* 响应参数: 

```
data:[币种名称]
```

* 请求示例

```
  String method = "/coin/enabled";
  String param = "accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);

```

* 响应示例
```
{
    "status": "success",
    "message": null,
    "data": [
        "fbt",
        "btc",
        "fuc",
        "eth",
        "usdt"
    ]
}
```
</details>


<details>
<summary>  GET  /coin/exchange 汇率折算 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| shortName| true     | string   |  CNY   | USD:美元  KRW:韩元  JPY:日元  VND:越南盾  |  
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |

* 响应参数：
"BTC":"68191.28" 表示BTC的价格为68191.28

* 请求示例
```
  String method = "/coin/exchange";
  String param = "shortName=" + shortName + "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
    "status": "success",
    "message": null,
    "data": {
        "BTC":"68191.28",
        "ETH":"1453.42",
        "FBT":"1",
        "USDT":"6.9905"
    }
}

```
</details>


<details>
<summary>  GET  /cms/bulletin 公告列表 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
| language| true     | string   |     | 语言类型 中文简体：zh_cn 英文：en_US  |  
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|pageNum   |  true    |    string  |        |    当前页数                     |
|pageSize   |  true    |    string  |        |    当前页条数                     |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|------------|----------|------------|
| pageNum     |  number  | 当前页 |
| pageSize     |  number  | 当前页面条数 |
| total     |  number  | 总条数 |
| pages     |  number  | 总页数 |
| id         |  number  | 主键|
| title     |  string  | 标题 |
| keyword    |  string | 关键字 |
| showClientId  |  number |  |
| isRoll |  string |  |
| newsTypeId     |  number  |  |
| content       |  string  | 内容 |
| createTime  |  String  | 创建时间 |
| updateTime      |  string    | 修改时间 |
| creator       |  string  |  |
| modifier     |  string  |  |
| version  |  number  |  |
| language |  string    | 语言 |
| templateId |  number    |  |

* 请求示例
```
  String method = "/cms/bulletin";
  String param = "accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY) + "&language=" + request.getLanguage() +"&pageNum=" + request.getPageNum() + "&pageSize=" + request.getPageSize();
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
	"meta": {
		"success": true,
		"code": 200,
		"i18n_code": "common_success",
		"message": "common_success",
		"params": null
	},
	"data": {
		"pageNum": 1,
		"pageSize": 1,
		"total": 306,
		"pages": 306,
		"list": [{
			"id": 359035201650696192,
			"title": "FUBT即将上线DSC",
			"keyword": null,
			"showClientId": 3,
			"isRoll": "false",
			"newsTypeId": 282921896020807680,
			"content": "<p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;;\">尊敬的</span>FUBT用户：</span></p><p style=\"text-indent:28px\"><span style=\"font-family: 微软雅黑; font-size: 14px;\">FUBT即将上线DSC达世现金。</span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">项目简介：</span></p><p style=\"text-indent:28px\"><span style=\"font-family: 微软雅黑; font-size: 14px;\">DSC达世现金是新一代以保护隐私为要旨的去中心化加密数字货币。它支持防篡改的即时交易，又有能为达世现金网络提供服务奖励制的点对点网络。总量恒定，每年挖矿产量递减8%，极具稀缺，全球任何地方、任何个人，即时发送，一秒完成支付，像信用卡一样方便快捷！转账手续费极低，任何一笔转账手续费不到1美分；无网支付使其拥有更广阔的发展版图；匿名支付、混币技术等实现完美的隐私保护。全节点奖励机制从本源上避免了传统模式算力攻击等，使其网络更安全！任何个人都可加入主节点，每个主节点独立存在，主节点越多，去中心化程度越高，网络更强大。</span></p><p style=\"text-indent:28px\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">&nbsp;</span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\"><span style=\"font-size: 12px; font-family: 微软雅黑;\">发行量：</span>&nbsp;368,000,000 </span></p><p><span style=\"font-family: 微软雅黑; font-size: 14px;\">流通量：5,200,000</span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">官网：</span><a href=\"http://dashcash.io/\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">http://dashcash.io/</span></a></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">白皮书：</span><a href=\"http://dashcash.io/DashCash-white-paper-Zh.pdf\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">http://dashcash.io/DashCash-white-paper-Zh.pdf</span></a></p><p><span style=\"font-family: 微软雅黑; font-size: 14px;\">区块浏览器：&nbsp;</span><a href=\"http://dashcash.cc/\" style=\"text-decoration: underline; font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">http://dashcash.cc/</span></a></p><p><br/></p><p style=\"text-align:right\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">FUBT团队</span></p><p style=\"text-align:right\"><span style=\"font-family: 微软雅黑; font-size: 14px;\">2019年9月18日</span></p><p style=\"text-align:right\"><span style=\"font-family: 微软雅黑; font-size: 14px;\"><br/></span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">风险提示：</span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">数字资产是一种创新产品，价格波动较大，请您理性判断自己的风险承担能力，审慎做出决策。</span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">&nbsp;</span></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">Twitter：</span><a href=\"https://twitter.com/FuHongkong\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">https://twitter.com/FuHongkong</span></a></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">Telegram：</span><a href=\"https://t.me/FuBT_English\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">https://t.me/FuBT_English</span></a></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">Facebook：</span><a href=\"https://www.facebook.com/HKFUBT/\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">https://www.facebook.com/HKFUBT/</span></a></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">Reddit：</span><a href=\"https://www.reddit.com/user/FUBTGlobal\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">https://www.reddit.com/user/FUBTGlobal</span></a></p><p><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px;\">APP下载：</span><a href=\"#/guideOfDownload\" style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212); text-decoration: none;\"><span style=\"font-family: 微软雅黑, &quot;Microsoft YaHei&quot;; font-size: 14px; color: rgb(84, 141, 212);\">https://www.fubt.com/#/guideOfDownload</span></a></p><p style=\"margin: 0px; padding: 0px;\"><br/></p>",
			"createTime": "2019-09-18T09:57:43.000+0000",
			"updateTime": "2019-09-18T09:57:43.000+0000",
			"creator": "FUBT Team",
			"modifier": "FUBT Team",
			"version": 1,
			"language": "zh_CN",
			"templateId": 359035201650696192
		}]
	}
}

```
</details>


## 行情

<details>
<summary> GET  /market/tradeInfo 所有交易对计价单位和小数位 </summary>

* 是否需要验签：N

* 请求参数

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|-----------|---------|------------|------|------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|-----------|----------|------------|
| symbol         | string | 交易对名称 |
| baseCurrency   | string | 基础币种 |
| quoteCurrency  | string | 计价币种 |
| pricePrecision | number | 价格小数位 |
| countPrescision| number | 数量小数位 |

* 请求示例
```
  String method = "/market/tradeInfo";
  String param = "accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
    "status": "success",
    "message": null,
    "data": [
        {
            "symbol": "usdt_fbt",
            "baseCurrency": "usdt",
            "quoteCurrency": "fbt",
            "pricePrecision": 4,
            "countPrescision": 2
        },
        {
            "symbol": "btc_fbt",
            "baseCurrency": "btc",
            "quoteCurrency": "fbt",
            "pricePrecision": 2,
            "countPrescision": 4
        },
        {
            "symbol": "btc_usdt",
            "baseCurrency": "btc",
            "quoteCurrency": "usdt",
            "pricePrecision": 2,
            "countPrescision": 6
        }
    ]
}
```
</details>


<details>
<summary> GET  /market/tickers 所有交易对的信息 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|-----------|---------|------------|------|------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |

* 响应数据

|  参数名称   |    类型  |                  描述                                           |
|------------|----------|----------------------------------------------------------------|
| tradeName  | string   |  交易对名称 |
| buy        | number   |  买一价格   |
| sell       | number   |  卖一价格   |
| high       | number   |  最高价     |
| low        | number   |  最低价     |
| last       | number   |  最新价     |
| open       | number   |  开盘价     |
| chg        | number   |  涨跌       |
| vol24hour  | number   | 24小时成交量 |


* 请求示例
```
  String method = "/market/tickers";
  String param = "accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
  
```
* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": [{
		"tradeName": "fucfbt",
		"buy": 1.9000,
		"sell": 2.0000,
		"high": 1.0000,
		"low": 1.0000,
		"last": 1.0000,
		"open": 1.0000,
		"chg": 0,
		"vol24hour":0
	},{
		"tradeName": "btcusdt",
		"buy": 10096.310000000000000000,
		"sell": 10099.010000000000000000,
		"high": 10571.49,
		"low": 9908.81,
		"last": 10099.03,
		"open": 10099.03,
		"chg": 0,
		"vol24hour": 0 
	}]
}
```
</details>


<details>
<summary> GET  /market/ticker 指定交易对的信息 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|-----------|---------|------------|------|------------------------------------|
|  symbol   | true     |   string  |        |    交易对名称(BTCUSDT,ETHUSDT)     |
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |

* 响应数据：

|  参数名称  |    类型    |  描述      |
|-----------|----------|------------|
| tradeName | string   |  交易对名称 |
| buy       | number   |  买一价格   |
| sell      | number   |  卖一价格   |
| high      | number   |  最高价     |
| low       | number   |  最低价     |
| last      | number   |  最新价     |
| open      | number   |  开盘价     |
| chg       | number   |  涨跌       |
| vol24hour | number   | 24小时成交量 |

* 请求示例
```
  String method = "/market/ticker";
  String param = "symbol=" + symbol + "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": {
		"tradeName": "btcusdt",
		"buy": 10096.310000000000000000,
		"sell": 10099.010000000000000000,
		"high": 10571.49,
		"low": 9908.81,
		"last": 10099.03,
		"open": 10099.03,
		"chg": 0,
		"vol24hour": 0
	}
}
```
</details>


<details>
<summary> GET  /market/depth 指定交易对深度数据 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|    symbol  | true     |   string  |      | 交易对标识(BTCUSDT,ETHUSDT...)                                 |
|  step      | true     |   string  |      | 深度档数(STEP0=0-99,STEP1=0-19,STEP2=20-39,STEP3=40-59,STEP4=60-79,STEP5=80-99) |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|-----------|----------|------------|
| buy       |array[object] | 买-深度数据集合 |
| price     | number    |    价格    |
| amount    | number    |    数量    | 
| sell      | array[object] | 卖深度数据集合 |
| price     | number    | 价格       |
| amount    | number    | 数量       |

* 请求示例
```
  String method = "/market/depth";
  String param = "symbol=" + symbol + "&step=" + step + "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
    "status": "success",
	"message": null,
        "data": {
        "buy": [
          {
            "price": 10093.81,
            "amount": 0.002000
          }, {
            "price": 10093.37,
            "amount": 0.200000
          }, {
            "price": 10093.33,
            "amount": 0.000900
          },...],
        "sell": [
          {
            "price": 10099.01,
            "amount": 0.008959
          }, {
            "price": 10099.03,
            "amount": 0.014887
          },...]
     }
}
```
</details>


<details>
<summary> GET  /market/trade 指定交易对的历史成交数据 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                |
|------------|----------|----------|--------|-------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  symbol   | true     |   string  |        |    交易对名称(BTCUSDT,ETHUSDT)     |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|-----------|----------|------------|
|  price    | number    | 成交价格   |
|  amount   | number    | 成交数量   |
|  direction| string    | 成交方向(BUY,SELL) |
|  time     | number    | 时间戳 |

* 请求示例
```
  String method = "/market/trade";
  String param = "symbol=" + symbol + "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": [{
		"price": 10099.03,
		"amount": 0.005050,
		"direction": "BUY",
		"time": 1566522602821
	},{
		"price": 10096.84,
		"amount": 0.002790,
		"direction": "BUY",
		"time": 1566522599486
	},...]
}
```
</details>


<details>
<summary> GET  /market/kline 指定交易对的K线数据 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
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

* 请求示例
```
  String method = "/market/kline";
  String param = "symbol=" + klineRequest.getSymbol() + "&klineType=" + klineRequest.getKlineType() + "&klineStep=" + klineRequest.getKlineStep()+ "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": [
		[10099.03, 10099.03, 10099.03, 10099.03, 0.00, 1566866460000],
		[10099.03, 10099.03, 10099.03, 10099.03, 0.00, 1566866520000],
		[10099.03, 10099.03, 10099.03, 10099.03, 0.00, 1566869400000],
		...
	]
}
```
</details>


## 交易

<details>
<summary>  GET  /personal/getUserFinanceList 用户资产查询 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| selectType | true     | string   | all    | all：查询用户所有资产 noall：查询用户非0资产  |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|------------|----------|------------|
| coinName   | string   | 币种名称  |
| total     | string   | 可用余额 |
| frozen    | string   | 冻结余额 |
| financing | string   | 理财余额 |

* 请求示例
```
  String method = "/personal/getUserFinanceList";
  String param = "selectType=" + selectType + "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": [{
		"coinName": "FUC",
		"total": "94892.6882000001",
		"frozen": "0.0000000000",
		"financing": "0.0000000000"
	}, {
		"coinName": "FBT",
		"total": "109466.6865583190",
		"frozen": "28.5879000000",
		"financing": "0.0000000000"
	}]
}
```
</details>


<details>
<summary>  POST  /order/saveEntrust 下单 </summary>

* 是否需要验签：Y

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  secretKey| true     |   string  |        |    API管理中申请的SECRET_KEY     |
| count      | true      | number  |        |   委托数量 |
| matchType  | true      | string  |        | LIMIT:限价单 MARKET:市价单 |
| payPwd     | true      | string  |        | 交易密码 |
| price      | false     | number  |        | 委托价格（市价单可为空） |
| source     | false     | string  |        | 来源 API |
| symbol     | true      | string  |        | 交易对symbol |
| type       | true      | string  |        | BUY:买单 SELL：卖单 |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|------------|-----------|------------|
| data  |  number   | 委单ID |

* 请求示例
```
  JSONObject jsonObject = new JSONObject();
  String method = "/order/saveEntrust";
  jsonObject.put("count", entrustRequest.getCount());
  jsonObject.put("matchType", entrustRequest.getMatchType());
  jsonObject.put("payPwd", entrustRequest.getPayPwd());
  if (null != entrustRequest.getPrice() && !"".equals(entrustRequest.getPrice())) {
    jsonObject.put("price", entrustRequest.getPrice());
  }
  jsonObject.put("symbol", entrustRequest.getSymbol());
  jsonObject.put("type", entrustRequest.getType());
  jsonObject.put("timestamp", System.currentTimeMillis() + "");
  jsonObject.put("accessKey", ConstantKey.ACCESS_KEY);
  String json = BzuApiUtil.getJsonPost(jsonObject, method, ConstantKey.SECRET_KEY);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": 125110007104
}
```
</details>


<details>
<summary>  POST  /order/cancelEntrust 根据委单id撤销一个订单 </summary>

* 是否需要验签：Y

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  secretKey| true     |   string  |        |    API管理中申请的SECRET_KEY     |
| id         |   true   |  string  |        | 委单ID |

* 响应参数： status ：success 为成功，其他为失败

* 请求示例
```
  JSONObject jsonObject = new JSONObject();
  String method = "/order/cancelEntrust";
  jsonObject.put("id", id);
  jsonObject.put("timestamp", System.currentTimeMillis() + "");
  jsonObject.put("accessKey", ConstantKey.ACCESS_KEY.trim());
  String json = BzuApiUtil.getJsonPost(jsonObject, method, ConstantKey.SECRET_KEY);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": null
}
```
</details>


<details>
<summary>  POST  /order/batchCancel 按委单ID批量撤单 </summary>

* 是否需要验签：Y

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  secretKey| true     |   string  |        |    API管理中申请的SECRET_KEY     |
| ids       | true      | List<String> |   | 单次不超过50个委单id    |

* 响应参数： status ：success 为成功，其他为失败

* 请求示例
```
  JSONObject jsonObject = new JSONObject();
  String method = "/order/batchCancel";
  jsonObject.put("ids", ids);
  jsonObject.put("timestamp", System.currentTimeMillis() + "");
  jsonObject.put("accessKey", ConstantKey.ACCESS_KEY.trim());
  String json = BzuApiUtil.getJsonPost(jsonObject, method, ConstantKey.SECRET_KEY);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": null
}
```
</details>


<details>
<summary> POST  /order/batchCancelOpenOrders 按条件批量撤单 </summary>

* 是否需要验签：Y

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  secretKey| true     |   string  |        |    API管理中申请的SECRET_KEY     |
| symbol    | false    | string    |        |交易对symbol                      |
| type      | false    | string    |        |BUY:买单 SELL：卖单     |

* 响应参数： status ：success 为成功，其他为失败

* 请求示例
```
  JSONObject jsonObject = new JSONObject();
  String method = "/order/batchCancelOpenOrders";
  if (null != batchCancelRequest.getSymbol() && !"".equals(batchCancelRequest.getSymbol())) {
    jsonObject.put("symbol", batchCancelRequest.getSymbol());
  }
  if (null != batchCancelRequest.getType() && !"".equals(batchCancelRequest.getType())) {
    jsonObject.put("type", batchCancelRequest.getType());
  }
  jsonObject.put("timestamp", System.currentTimeMillis() + "");
  jsonObject.put("accessKey", ConstantKey.ACCESS_KEY.trim());
  String json = BzuApiUtil.getJsonPost(jsonObject, method, ConstantKey.SECRET_KEY);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": null
}
```
</details>


<details>
<summary>  GET  /order/queryOrderById 根据ID查询委单 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| orderId    | true     | number   |        | 委单ID |

* 响应参数：

|  参数名称  | 是否必须 |    类型    |  描述      |
|------------|----------|----------|------------|
| id         | true     | string   | 委单ID |
| userId     | true     | Long    | 用户ID |
| tradeId    | true     | Long    | 交易对ID |
| buyCoinId  | true     | Long    | 买方币种ID |
| sellCoinId | true     | Long    | 卖方币种ID|
| status     | true     | string   | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销）|
| type       | true     | string   | 委单类型（BUY:买单 SELL：卖单）|
| matchType  | true     | BigDecimal  | LIMIT:限价单 MARKET:市价单|
| price      | true     | BigDecimal    | 委单价格 |
| count      | true     | BigDecimal    | 委单数量 |
| amount     | true     | BigDecimal    | 委单金额 |
| leftCount  | true     | BigDecimal    | 剩余数量 |
| completeCount | true  | BigDecimal    | 成交数量 |
| completePrice | true  | BigDecimal    | 成交均价 |
| completeAmount | true | BigDecimal    | 成交金额 |
| source     | true     | string    | 来源 |
| createTime | true     | string    | 创建时间 |
| fees       | true     | BigDecimal    | 手续费 |
| version    | true     | number    | 版本号 |
| symbol     | true     | string    | 交易对symbol |

* 请求示例
```
  String method = "/order/queryOrderById";
  String param = "orderId=" + orderId + "&accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY);
  String returnJson = BzuApiUtil.sendGet(method, param);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": {
		"id": "3494858571886",
		"userId": 33175215197,
		"tradeId": 3289139055,
		"buyCoinId": 49272581,
		"sellCoinId": 4927246,
		"status": "NO-TRADE",
		"type": "BUY",
		"matchType": "LIMIT",
		"price": 0.8500000000,
		"count": 1.0000000000,
		"amount": 0.8500000000,
		"leftCount": 1.0000000000,
		"completeCount": 0.1000000000,
		"completePrice": 0.1000000000,
		"completeAmount": 100.0000000000,
		"createTime": "2019-08-23T01:32:01.231+0000",
		"symbol": "fucfbt",
		"fees": 0.100000000,
		"version": 1
	}
}
```
</details>


<details>
<summary> GET  /order/openOrders 用户当前未成交订单查询 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| symbol | false | string  |    | 交易对symbol |
| type   | false | string  |    | BUY:买单 SELL：卖单 |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|------------|----------|------------|
| id         |  string  | 委单ID |
| userId     |  Long | 用户ID |
| tradeId    |  Long   | 交易对ID |
| buyCoinId  |  Long   | 买方币种ID |
| sellCoinId |  Long   | 卖方币种ID |
| status     |  string  | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type       |  string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType  |  BigDecimal    | LIMIT:限价单 MARKET:市价单 |
| price      |  BigDecimal  | 委单单价 |
| count      |  BigDecimal  | 委单数量 |
| amount     |  BigDecimal  | 委单总价 |
| leftCount  |  BigDecimal  | 剩余数量 |
| completeCount |  BigDecimal  | 完成数量 |
| completePrice |  BigDecimal  | 已成交均价 |
| completeAmount|  BigDecimal    | 成交总额 |
| source     |  string  | 来源  |
| createTime |  string  | 创建时间 |
| fees       |  BigDecimal  | 手续费 |
| version    |  number| 版本 |
| symbol     |  string  | 交易对symbol |

* 请求示例
```
  String method = "/order/openOrders";
  StringBuffer stringBuffer = new StringBuffer();
  stringBuffer.append("accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY.trim()));
  if (null != symbol && !"".equals(symbol)) {
    stringBuffer.append("&symbol=" + symbol);
  }
  if (null != type && !"".equals(type)) {
    stringBuffer.append("&type=" + type);
  }
  String returnJson = BzuApiUtil.sendGet(method, stringBuffer.toString());
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": [{
		"id": "7541238",
		"userId": 8742316,
		"tradeId": 9852347,
		"buyCoinId": 2564897,
		"sellCoinId": 3546987,
		"status": "NO-TRADE",
		"type": "BUY",
		"matchType": "LIMIT",
		"price": 0.8500000000,
		"count": 1.0000000000,
		"amount": 0.8500000000,
		"leftCount": 1.0000000000,
		"completeCount": 0.0000000000,
		"completePrice": 0.0000000000,
		"completeAmount": 0.0000000000,
		"createTime": "2019-08-23T01:32:01.231+0000,
		"symbol": "fucfbt",
		"fees": 0.0000000000,
		"version": 1
	}]
}
```
</details>


<details>
<summary>  GET  /order/queryMyEntrust 我的委单查询 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| symbol     | false    | string   |        | 交易对symbol |
| matchType  | false    | string   |        | LIMIT:限价单 MARKET:市价单 |
| type       | false    | string   |        |BUY:买单 SELL：卖单 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|------------|----------|------------|
| pageNum     |  number  | 当前页 |
| pageSize     |  number  | 当前页面条数 |
| total     |  number  | 总条数 |
| pages     |  number  | 总页数 |
| id         |  string  | 委单ID |
| userId     |  Long  | 用户ID |
| tradeId    |  Long | 交易对ID |
| buyCoinId  |  Long | 买方币种ID |
| sellCoinId |  Long | 卖方币种ID |
| status     |  string  | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type       |  string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType  |  String  | LIMIT:限价单 MARKET:市价单 |
| price      |  BigDecimal    | 委单单价 |
| count       |  BigDecimal  | 委单数量 |
| amount     |  BigDecimal  | 委单总价 |
| leftCount  |  BigDecimal  | 剩余数量 |
| completeCount |  BigDecimal    | 完成数量 |
| completePrice |  BigDecimal    | 已成交均价 |
| completeAmount|  BigDecimal  | 成交总额 |
| createTime |  string  | 创建时间 |
| fees       |  BigDecimal  | 手续费   |
| version    |  number  | 版本 |
| symbol     |  string  | 交易对symbol |

* 请求示例
```
  StringBuffer stringBuffer = new StringBuffer();
  String method = "/order/queryMyEntrust";
  stringBuffer.append("accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY.trim()));
  if (myEntrustRequest.getType() != null && !"".equals(myEntrustRequest.getType())) {
    stringBuffer.append("&type=" + myEntrustRequest.getType());
  }
  if (myEntrustRequest.getSymbol() != null && !"".equals(myEntrustRequest.getSymbol())) {
    stringBuffer.append("&symbol=" + myEntrustRequest.getSymbol());
  }
  if (myEntrustRequest.getMatchType() != null && !"".equals(myEntrustRequest.getMatchType())) {
    stringBuffer.append("&type=" + myEntrustRequest.getType());
  }
  if (myEntrustRequest.getStartTime() != null && !"".equals(myEntrustRequest.getStartTime())) {
    stringBuffer.append("&startTime=" + myEntrustRequest.getStartTime());
  }
  if (myEntrustRequest.getEndTime() != null && !"".equals(myEntrustRequest.getEndTime())) {
    stringBuffer.append("&endTime=" + myEntrustRequest.getEndTime());
  }
  if (myEntrustRequest.getCurrentPage() != null && !"".equals(myEntrustRequest.getCurrentPage())) {
    stringBuffer.append("&currentPage=" + myEntrustRequest.getCurrentPage());
  }
  if (myEntrustRequest.getPageSize() != null && !"".equals(myEntrustRequest.getPageSize())) {
    stringBuffer.append("&pageSize=" + myEntrustRequest.getPageSize());
  }
  String returnJson = BzuApiUtil.sendGet(method, stringBuffer.toString());
```

* 响应json:
```
{
	"status": "success",
	"message": null,
	"data": {
		"pageNum": 1,
		"pageSize": 10,
		"total": 1,
		"pages": 1,
		"list": [{
			"id": "8745269",
			"userId": 3654187,
			"tradeId": 1235894,
			"buyCoinId": 7432568,
			"sellCoinId": 6985413,
			"status": "NO-TRADE",
			"type": "BUY",
			"matchType": "LIMIT",
			"price": 0.8500000000,
			"count": 1.0000000000,
			"amount": 0.8500000000,
			"leftCount": 1.0000000000,
			"completeCount": 0.0000000000,
			"completePrice": 0.0000000000,
			"completeAmount": 0.0000000000,
			"createTime": "2019-08-23T01:32:01.231+0000",
			"symbol": "fucfbt",
			"fees": 0.0000000000,
			"version": 1
		}]
```
</details>


<details>
<summary>  GET  /order/queryMyHisEntrust 我的历史订单查询 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| symbol     | false    | string   |        | 交易对symbol |
| matchType  | false    | string   |        | LIMIT:限价单 MARKET:市价单 |
| type       | false    | string   |        |BUY:买单 SELL：卖单 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| status     | false    | string   |        | COMPLE-TRADE:完全成交 WITHDRAWN:已撤销 | 
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称  |    类型    |  描述      |
|------------|----------|------------|
| pageNum     |  number  | 当前页 |
| pageSize     |  number  | 当前页面条数 |
| total     |  number  | 总条数 |
| pages     |  number  | 总页数 |
| id         |  string  | 委单ID |
| userId     |  Long  | 用户ID |
| tradeId    |  Long  | 交易对ID |
| buyCoinId  |  Long  | 买方币种ID |
| sellCoinId |  Long  | 卖方币种ID |
| status    |  string  | 状态（NO-TRADE:未成交 SOME-TRADE:部分成交 COMPLE-TRADE:完全成交 WITHDRAWN:已撤销） |
| type       |  string  | 委单类型（BUY:买单 SELL：卖单） |
| matchType  |  BigDecimal  | LIMIT:限价单 MARKET:市价单 |
| price      |  BigDecimal  | 委单单价 |
| count      |  BigDecimal  | 委单数量 |
| amount     |  BigDecimal  | 委单总价 |
| leftCount  |  BigDecimal  | 剩余数量 |
| completeCount |  BigDecimal  | 完成数量 |
| completePrice |  BigDecimal  | 已成交均价 |
| completeAmount|  string  | 成交总额 |
| createTime  |  string  | 创建时间 |
| fees       |  BigDecimal  | 手续费   |
| version    |  number  | 版本 |
| symbol     |  string  | 交易对symbol |

* 请求示例
```
  StringBuffer stringBuffer = new StringBuffer();
  String method = "/order/queryMyHisEntrust";
  stringBuffer.append("accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY.trim()));
  if (myHisEntrustRequest.getType() != null && !"".equals(myHisEntrustRequest.getType())) {
    stringBuffer.append("&type=" + myHisEntrustRequest.getType());
  }
  if (myHisEntrustRequest.getSymbol() != null && !"".equals(myHisEntrustRequest.getSymbol())) {
    stringBuffer.append("&symbol=" + myHisEntrustRequest.getSymbol());
  }
  if (myHisEntrustRequest.getMatchType() != null && !"".equals(myHisEntrustRequest.getMatchType())) {
    stringBuffer.append("&type=" + myHisEntrustRequest.getType());
  }
  if (myHisEntrustRequest.getStartTime() != null && !"".equals(myHisEntrustRequest.getStartTime())) {
    stringBuffer.append("&startTime=" + myHisEntrustRequest.getStartTime());
  }
  if (myHisEntrustRequest.getEndTime() != null && !"".equals(myHisEntrustRequest.getEndTime())) {
    stringBuffer.append("&endTime=" + myHisEntrustRequest.getEndTime());
  }
  if (myHisEntrustRequest.getCurrentPage() != null && !"".equals(myHisEntrustRequest.getCurrentPage())) {
    stringBuffer.append("&currentPage=" + myHisEntrustRequest.getCurrentPage());
  }
  if (myHisEntrustRequest.getPageSize() != null && !"".equals(myHisEntrustRequest.getPageSize())) {
    stringBuffer.append("&pageSize=" + myHisEntrustRequest.getPageSize());
  }
  if (myHisEntrustRequest.getStatus() != null && !"".equals(myHisEntrustRequest.getStatus())) {
    stringBuffer.append("&status=" + myHisEntrustRequest.getStatus());
  }
  String returnJson = BzuApiUtil.sendGet(method, stringBuffer.toString());
```

* 响应json:
```
{
	"status": "success",
	"message": null,
	"data": {
		"pageNum": 1,
		"pageSize": 10,
		"total": 2,
		"pages": 1,
		"list": [{
			"id": "32615874",
			"userId": 2589631,
			"tradeId": 7532694,
			"buyCoinId": 1238564,
			"sellCoinId": 7452369,
			"status": "COMPLE-TRADE",
			"type": "BUY",
			"matchType": "MARKET",
			"price": 2.0,
			"count": 0.5,
			"amount": 1.0,
			"leftCount": 0.0,
			"completeCount": 0.5,
			"completePrice": 2.0,
			"completeAmount": 1.0,
			"createTime": "2019-08-27T01:49:54.491+0000",
			"symbol": "fucfbt",
			"fees": 0.0,
			"version": 51
		}, {
			"id": "5690731",
			"userId": 9876565,
			"tradeId": 2332111,
			"buyCoinId": 1235432,
			"sellCoinId": 1211290,
			"status": "WITHDRAWN",
			"type": "SELL",
			"matchType": "LIMIT",
			"price": 2.0,
			"count": 1.0,
			"amount": 2.0,
			"leftCount": 1.0,
			"completeCount": 0.0,
			"completePrice": 0.0,
			"completeAmount": 0.0,
			"createTime": "2019-08-12T09:01:11.092+0000",
			"symbol": "fucfbt",
			"fees": 0.0,
			"version": 2
		}]
	}
}
```
</details>


<details>
<summary>  GET  /order/queryMyEntrustOrder 成交明细 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| symbol     | false    | string   |        | 交易对symbol |
| matchType  | false    | string   |        | LIMIT:限价单 MARKET:市价单 |
| type       | false    | string   |        |BUY:买单 SELL：卖单 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称   |    类型    |  描述      |
|------------|----------|------------|
| pageNum     |  number  | 当前页 |
| pageSize     |  number  | 当前页面条数 |
| total     |  number  | 总条数 |
| pages     |  number  | 总页数 |
| id         | Long   | 成交明细ID  |
| entrustId  | string   | 委单ID  |
| type        | string   | 委单类型（BUY:买单 SELL：卖单） |
| tradeId    | Long   | 交易对ID |
| buyCoinId  | Long   | 买方币种ID |
| sellCoinId | Long   | 卖方币种ID |
| symbol     | string   | 交易对symbol |
| matchType  | string   | LIMIT:限价单 MARKET:市价单 |
| price      | BigDecimal   | 成交单价 |
| count      | BigDecimal   | 成交数量 |
| amount     | BigDecimal   | 成交总额 |
| fees       | BigDecimal   | 手续费   |
| createTime | string   | 成交时间  |

* 请求示例
```
          StringBuffer stringBuffer = new StringBuffer();
          String method = "/order/queryMyEntrustOrder";
          stringBuffer.append("accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY.trim()));
          if (myEntrustRequest.getType() != null && !"".equals(myEntrustRequest.getType())) {
              stringBuffer.append("&type=" + myEntrustRequest.getType());
          }
          if (myEntrustRequest.getSymbol() != null && !"".equals(myEntrustRequest.getSymbol())) {
              stringBuffer.append("&symbol=" + myEntrustRequest.getSymbol());
          }
          if (myEntrustRequest.getMatchType() != null && !"".equals(myEntrustRequest.getMatchType())) {
              stringBuffer.append("&type=" + myEntrustRequest.getType());
          }
          if (myEntrustRequest.getStartTime() != null && !"".equals(myEntrustRequest.getStartTime())) {
              stringBuffer.append("&startTime=" + myEntrustRequest.getStartTime());
          }
          if (myEntrustRequest.getEndTime() != null && !"".equals(myEntrustRequest.getEndTime())) {
              stringBuffer.append("&endTime=" + myEntrustRequest.getEndTime());
          }
          if (myEntrustRequest.getCurrentPage() != null && !"".equals(myEntrustRequest.getCurrentPage())) {
              stringBuffer.append("&currentPage=" + myEntrustRequest.getCurrentPage());
          }
          if (myEntrustRequest.getPageSize() != null && !"".equals(myEntrustRequest.getPageSize())) {
              stringBuffer.append("&pageSize=" + myEntrustRequest.getPageSize());
          }
          String returnJson = BzuApiUtil.sendGet(method, stringBuffer.toString());
```

* 响应json:
```
{
	"status": "success",
	"message": null,
	"data": {
		"pageNum": 1,
		"pageSize": 10,
		"total": 135,
		"pages": 14,
		"list": [{
			"id": 2111333,
			"entrustId": "2134566",
			"type": "BUY",
			"tradeId": 6553977,
			"buyCoinId": 6544367,
			"sellCoinId": 4327866,
			"symbol": "fucfbt",
			"matchType": "MARKET",
			"price": 2.0,
			"count": 0.01,
			"amount": 0.02,
			"fees": 0.0,
			"createTime": "2019-08-27T01:50:17.594+0000"
		}, {
			"id": 2344443,
			"entrustId": "6754321",
			"type": "BUY",
			"tradeId": 2345686,
			"buyCoinId": 1236754,
			"sellCoinId": 7865431,
			"symbol": "fucfbt",
			"matchType": "MARKET",
			"price": 2.0,
			"count": 0.01,
			"amount": 0.02,
			"fees": 0.0,
			"createTime": "2019-08-27T01:50:17.237+0000"
		},{
			"id": 2322111,
			"entrustId": "1222221",
			"type": "BUY",
			"tradeId": 1223564,
			"buyCoinId": 2316754,
			"sellCoinId": 1234397,
			"symbol": "fucfbt",
			"matchType": "MARKET",
			"price": 2.0,
			"count": 0.01,
			"amount": 0.02,
			"fees": 0.0,
			"createTime": "2019-08-27T01:50:15.624+0000"
		},...]
	}
}
```
</details>


## 冲提

<details>
<summary>  POST  /dw/addWithdraw 新增申请提币 </summary>

* 是否需要验签：Y

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  secretKey| true     |   string  |        |    API管理中申请的SECRET_KEY     |
| coinName   | true   |string   |        | 币种名称（btc...） |
| withdrawAddress | true   |string   |        | 提币地址   |
| payCode| true   |string   |        | 交易密码   |
| amount     | true   |string   |        | 提币数量|    
| networkFees| true   |string   |        | 手续费 |
| remark      | false   |string   |        | 提币标签 |

* 响应参数： status ：success 为成功，其他为失败

* 请求示例
```
          JSONObject jsonObject = new JSONObject();
          String method = "/dw/addWithdraw";
          jsonObject.put("coinName", withdrawRequest.getCoinName());
          jsonObject.put("withdrawAddress", withdrawRequest.getWithdrawAddress());
          jsonObject.put("payCode", withdrawRequest.getPayCode());
          jsonObject.put("amount", withdrawRequest.getAmount());
          jsonObject.put("networkFees", withdrawRequest.getNetworkFees());
          jsonObject.put("remark", withdrawRequest.getRemark());
          jsonObject.put("timestamp", System.currentTimeMillis() + "");
          jsonObject.put("accessKey", ConstantKey.ACCESS_KEY.trim());
          String json = BzuApiUtil.getJsonPost(jsonObject, method, ConstantKey.SECRET_KEY);

```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": null
}
```
</details>


<details>
<summary>  POST  /dw/cancelWithdraw 撤销提币 </summary>

* 是否需要验签：Y

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
|  secretKey| true     |   string  |        |    API管理中申请的SECRET_KEY     |
| id         | true     | number   |        | 用户提币ID |

* 响应参数： status ：success 为成功，其他为失败

* 请求示例
```
  JSONObject jsonObject = new JSONObject();
  String method = "/dw/cancelWithdraw";
  jsonObject.put("id",id);
  jsonObject.put("timestamp", System.currentTimeMillis() + "");
  jsonObject.put("accessKey",ACCESS_KEY.trim());
  String json = BzuApiUtil.getJsonPost(jsonObject, method, ConstantKey.SECRET_KEY);
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": null
}
```
</details>


<details>
<summary>  GET  /dw/queryWithdrawRecording 用户充提记录查询 </summary>

* 是否需要验签：N

* 请求参数：

|  参数名称  | 是否必须 |    类型    | 默认值 |                  描述                                           |
|------------|----------|----------|--------|----------------------------------------------------------------|
|  accessKey| true     |   string  |        |    API管理中申请的ACCESS_KEY     |
| coinName   | false    | string   |        | 交易对symbol |
| type       | false    | string   |        | 交易类型 RECHARGE:充值 WITHDRAW:提现 |
| startTime  | false    | string   |        | 查询开始日期, 日期格式yyyy-MM-dd HH:mm:ss |
| endTime    | false    | string   |        | 查询结束日期, 日期格式yyyy-MM-dd HH:mm:ss |
| currentPage| false    | number   |   1    | 当前页数 |
| pageSize   | false    | number   |   10   | 每页显示多少条 |

* 响应参数：

|  参数名称 |    类型    |  描述      |
|-----------|----------|------------|
| id         | string   | 充提记录ID |
| userId   | string   | 用户ID    |
| coinId   | string   | 币种ID    |
| type     | string   | 交易类型 RECHARGE:充值 WITHDRAW:提现 |
| status   | string   | 状态 WAIT-WITHDRAW:等待提现 LOCK:锁定 WITHDRAW-SUCCESS:提现成功 CANCEL:取消 RECHARGING:确认中 RECHARGE-SUCCESS:充值成功 AUDITED:已审核 |
| amount    | string   | 数量 |
| networkFees| string   | 手续费 |
| withdrawAddress | string  | 提币地址 |
| rechargeAddress | string  | 充值地址 |
| source     | string   | 来源 |
| hash       | string   | 交易哈希 |
| successCount | string   | 成功确认数 |
| confirmationCount | string |  确认数 |
| createTime | string   | 创建时间 |
| updateTime | string   | 最后修改时间 |
| coinName   | string   |  币种名称  |

* 请求示例
```
          StringBuffer stringBuffer = new StringBuffer();
          String method = "/dw/queryWithdrawRecording";
          stringBuffer.append("accessKey=" + URLEncoder.encode(ConstantKey.ACCESS_KEY.trim()));
          if (request.getType() != null && !"".equals(request.getType())) {
              stringBuffer.append("&type=" + request.getType());
          }
          if (request.getCoinName() != null && !"".equals(request.getCoinName())) {
              stringBuffer.append("&coinName=" + request.getCoinName());
          }
          if (request.getStartTime() != null && !"".equals(request.getStartTime())) {
              stringBuffer.append("&startTime=" + request.getStartTime());
          }
          if (request.getEndTime() != null && !"".equals(request.getEndTime())) {
              stringBuffer.append("&endTime=" + request.getEndTime());
          }
          if (request.getCurrentPage() != null && !"".equals(request.getCurrentPage())) {
              stringBuffer.append("&currentPage=" + request.getCurrentPage());
          }
          if (request.getPageSize() != null && !"".equals(request.getPageSize())) {
              stringBuffer.append("&pageSize=" + request.getPageSize());
          }
          String returnJson = BzuApiUtil.sendGet(method, stringBuffer.toString());
```

* 响应示例
```
{
	"status": "success",
	"message": null,
	"data": {
		"pageNum": 1,
		"pageSize": 10,
		"total": 9,
		"pages": 1,
		"list": [{
			"id": 1100233,
			"userId": 1123333,
			"coinId": 3333222,
			"type": "WITHDRAW",
			"status": "WITHDRAW-SUCCESS",
			"amount": "200.0000000000",
			"networkFees": "1.0000000000",
			"withdrawAddress": "1KvRTHtH8Ftxus8aVetyyrreSaaaaa",
			"rechargeAddress": null,
			"source": "web",
			"hash": null,
			"successCount": null,
			"confirmationCount": null,
			"createTime": "2019-07-26 16:47:40",
			"updateTime": "2019-07-26 16:48:16",
			"coinName": "USDT"
		},{
			"id": 1211111,
			"userId": 1222222,
			"coinId": 3333322,
			"type": "RECHARGE",
			"status": "RECHARGE-SUCCESS",
			"amount": "80.0000000000",
			"networkFees": null,
			"withdrawAddress": null,
			"rechargeAddress": "1KvRTHtH8Ftxus8aVetyyrreSaaaaasRAaa",
			"source": "web",
			"hash": null,
			"successCount": null,
			"confirmationCount": null,
			"createTime": "2019-07-16 11:19:53",
			"updateTime": "2019-07-16 11:19:53",
			"coinName": "FUC"
		},...]
	}
}
```
</details>