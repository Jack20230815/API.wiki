 **```symbol```** 规则：
基础币种+计价币种。如```BTC/USDT```，```symbol``` 为 **```btc_usdt```**；```ETH/BTC```， ```symbol``` 为 **```eth_btc```**。请知晓！
# 接口列表
| 所属模块 | 请求地址                     | http访问类型 | 描述                           | 是否需要验签 |
|------------|------------------------------|--------------|--------------------------------|--------------|
| 市场行情 | /market/kline                | GET          | 获得指定交易对的K线数据        | N            |
| 市场行情 | /market/tickers              | GET          | 获得全部交易对的信息           | N            |
| 市场行情 | /market/ticker               | GET          | 获得指定交易对的信息           | N            |
| 市场行情 | /market/trade                | GET          | 获得指定交易对的历史成交数据   | N            |
| 市场行情 | /market/depth                | GET          | 获得指定交易对深度数据         | N            |
| 市场行情 | /market/tradeInfo            | GET          | 获得全部交易对计价单位和小数位 | N            |
| 币币交易 | /order/batchCancel           | POST         | 按委单ID批量撤单               | Y            |
| 币币交易 | /order/batchCancelOpenOrders | POST         | 按条件批量撤单                 | Y            |
| 币币交易 | /order/matchResults          | GET          | 查询用户当前成交、历史成交     | Y            |
| 币币交易 | /order/openOrders            | GET          | 查询用户当前未成交订单         | Y            |
| 币币交易 | /order/cancelEntrust         | POST         | 按order-id撤销一个订单         | Y            |
| 币币交易 | /order/saveEntrust           | POST         | 下单                           | Y            |
| 币币交易 | /order/queryMyEntrust        | GET          | 查询我得委单                   | Y            |
| 币币交易 | /order/queryMyHisEntrust     | GET          | 查询我的历史订单               | Y            |
| 币币交易 | /order/queryMyEntrustOrder   | GET          | 委单成交明细                  | Y            |
| 冲提币   | /dw/addWithdraw              | POST         | 新增申请提币                  | Y            |
| 冲提币   | /dw/cancelWithdraw           | POST         | 撤销提币                      | Y            |
| 冲提币   | /dw/queryWithdrawRecording   | GET          | 查询用户充提记录              | Y            |
| 用户资产 | /personal/getUserFinanceList | GET          | 用户资产查询                  | N            |
| 币种信息 | /coin/enabled                | GET          | 获取币种信息列表              | N            |
