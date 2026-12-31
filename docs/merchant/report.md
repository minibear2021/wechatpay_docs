# 微信支付文档更新报告 - 直连商户

**文档类型**: 直连商户 (merchant)
**生成时间**: 20261231_072955
**文档总数**: 594
**数据来源**: https://pay.weixin.qq.com/doc/v3/merchant/llms.txt

## 变更概览

- 新增: 2 个页面
- 删除: 0 个页面
- 修改: 60 个页面
- 成功拉取: 62 个页面
- 拉取失败: 0 个页面
- llms.txt 变更: 是

## llms.txt 变更

```diff
--- llms_old.txt
+++ llms.txt
@@ -1,4 +1,4 @@
->更新时间：2026.12.28
+>更新时间：2026.12.31
 
 # 微信支付商户平台文档中心
 
@@ -672,6 +672,10 @@
 - [图片请求接口](https://pay.weixin.qq.com/doc/v3/merchant/4012467251.md)
 ## 证书密钥概览
 - [证书密钥概览](https://pay.weixin.qq.com/doc/v3/merchant/4024350132.md)
+## 业务IP白名单配置指引
+- [业务IP白名单配置指引](https://pay.weixin.qq.com/doc/v3/merchant/4071998680.md)
+## 商户安全加固指引
+- [商户安全加固指引](https://pay.weixin.qq.com/doc/v3/merchant/4072060005.md)
 ## 商户API证书
 - [产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4057921652.md)
 - [常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4058384702.md)
```

## 新增页面

### 业务IP白名单配置指引
- ID: `4071998680`
- 路径: 业务IP白名单配置指引
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4071998680.md
- 更新时间: 2026-12-30 08:34:15
- 本地文件: `pages/4071998680.md`

### 商户安全加固指引
- ID: `4072060005`
- 路径: 商户安全加固指引
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4072060005.md
- 更新时间: 2026-12-31 03:29:52
- 本地文件: `pages/4072060005.md`

## 修改页面

### 退款申请
- ID: `4012791862`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791862.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4012791862.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012791863`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791863.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4012791863.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4012791864`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791864.md
- 更新时间变更: 2024-12-30 07:50:09 -> 2026-12-30 02:34:14
- 本地文件: `pages/4012791864.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 退款申请
- ID: `4013070371`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013070371.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4013070371.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013070374`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013070374.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4013070374.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013070379`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013070379.md
- 更新时间变更: 2024-12-30 07:50:09 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013070379.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 退款申请
- ID: `4012810597`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012810597.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4012810597.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（按商户退款单号）
- ID: `4012810601`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012810601.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4012810601.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4012810603`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012810603.md
- 更新时间变更: 2024-12-30 07:50:09 -> 2026-12-30 02:34:14
- 本地文件: `pages/4012810603.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 退款申请
- ID: `4012791883`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791883.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4012791883.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012791884`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791884.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4012791884.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4012791885`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791885.md
- 更新时间变更: 2024-12-30 07:50:09 -> 2026-12-30 02:34:14
- 本地文件: `pages/4012791885.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 退款申请
- ID: `4012791903`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791903.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4012791903.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012791904`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791904.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4012791904.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4012791905`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791905.md
- 更新时间变更: 2024-12-30 07:50:09 -> 2026-12-30 02:34:14
- 本地文件: `pages/4012791905.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### JSAPI合单下单
- ID: `4012556926`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556926.md
- 更新时间变更: 2026-12-25 07:19:17 -> 2026-12-30 03:27:03
- 本地文件: `pages/4012556926.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 用户在商户前端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266069.md)的预支付交易会话标识(prepay_id)。
 
@@ -36,7 +36,7 @@
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
-| sub_orders | array[ReqSubOrderCompatible] | true | 【商品单信息】商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单参与方的商户号，必须与 `combine_appid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
 | sub_orders.attach | string(128) | true | 【商户数据包】商户在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的商户自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421222.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421231.md)均会将此字段返回给商户，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
```

### 查询合单订单
- ID: `4013421222`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421222.md
- 更新时间变更: 2026-12-25 08:48:06 -> 2026-12-29 02:49:47
- 本地文件: `pages/4013421222.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.29
 
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
```

### 关闭合单订单
- ID: `4013421225`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421225.md
- 更新时间变更: 2025-01-14 02:27:08 -> 2026-12-30 03:43:59
- 本地文件: `pages/4013421225.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.30
+
 未支付状态的订单，合单发起方商户可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -37,8 +39,8 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine\_appid。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息】商品单列表。 |
+| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine_appid。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表。 |
 | sub_orders.mchid | string | true | 【商品单商户号】合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 ## 应答参数
@@ -50,24 +52,24 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 退款申请
- ID: `4013421249`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421249.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4013421249.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013421261`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421261.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4013421261.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013421269`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421269.md
- 更新时间变更: 2025-01-09 03:19:49 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013421269.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### App合单下单
- ID: `4012556944`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556944.md
- 更新时间变更: 2026-12-25 07:19:17 -> 2026-12-30 03:29:04
- 本地文件: `pages/4012556944.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 用户在商户APP端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266043.md)的预支付交易会话标识(prepay_id)。
 
@@ -36,7 +36,7 @@
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
-| sub_orders | array[ReqSubOrderCompatible] | true | 【商品单信息】商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单参与方的商户号，必须与 `combine_appid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
 | sub_orders.attach | string(128) | true | 【商户数据包】商户在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的商户自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4012557006.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012158598.md)均会将此字段返回给商户，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
```

### 查询合单订单
- ID: `4012557006`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012557006.md
- 更新时间变更: 2026-12-25 08:48:06 -> 2026-12-29 02:49:47
- 本地文件: `pages/4012557006.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.29
 
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
```

### 关闭合单订单
- ID: `4012577452`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012577452.md
- 更新时间变更: 2025-01-14 02:27:08 -> 2026-12-30 03:43:59
- 本地文件: `pages/4012577452.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.30
+
 未支付状态的订单，合单发起方商户可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -37,8 +39,8 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine\_appid。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息】商品单列表。 |
+| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine_appid。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表。 |
 | sub_orders.mchid | string | true | 【商品单商户号】合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 ## 应答参数
@@ -50,24 +52,24 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 退款申请
- ID: `4012556524`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556524.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4012556524.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012556587`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556587.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4012556587.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013420988`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013420988.md
- 更新时间变更: 2025-01-08 02:59:38 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013420988.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### H5合单下单
- ID: `4012556961`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556961.md
- 更新时间变更: 2025-01-14 02:40:23 -> 2026-12-30 03:28:42
- 本地文件: `pages/4012556961.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,6 @@
-用户在商户H5页面选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266131.md)的H5支付链接（h5\_url）。
+>更新时间：2026.12.30
+
+用户在商户H5页面选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266131.md)的H5支付链接（h5_url）。
 
 注意
 
@@ -29,7 +31,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户公众账号ID】合单发起方的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处可以填写这三种类型中的任意一种APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md)。 |
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
@@ -40,51 +42,51 @@
 | scene_info.h5_info.app_url | string(128) | false | 【网站URL】 网站URL |
 | scene_info.h5_info.bundle_id | string(128) | false | 【iOS平台BundleID】 iOS平台BundleID |
 | scene_info.h5_info.package_name | string(128) | false | 【Android平台PackageName】 Android平台PackageName |
-| sub_orders | array[ReqSubOrder] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单参与方的商户号，必须与 `combine_appid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
 | sub_orders.attach | string(128) | true | 【商户数据包】商户在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的商户自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421126.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421143.md)均会将此字段返回给商户，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。商品单商户号为境外商户时，标价金额必需超过商户结算币种的最小单位金额，例如商户结算币种为美元，则标价金额必须大于1美分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】标价金额的币种，符合ISO 4217标准的三位字母代码，境内商户固定传入：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[H5合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013421104.md#2%E3%80%81H5%E5%90%88%E5%8D%95%E6%94%AF%E4%BB%98%E6%A8%A1%E5%BC%8F%E4%BB%8B%E7%BB%8D)-6、账单示意图)，商户需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入基本账户的不可用余额。商户可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/merchant/4012524936.md)，将收款资金分配给其他商户或用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/merchant/4012526374.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入基本账户的可用余额。</li></ul> |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421130.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421143.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421130.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421143.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| h5_url | string(512) | true | 【支付跳转链接】 h5\_url为拉起微信支付收银台的中间页面，商户的H5页面内可通过访问该URL来拉起微信客户端，完成支付，h5\_url的有效期为5分钟。超过有效期则需要重新请求下单接口以获取新的h5\_url。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect\_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/merchant/4012266131.md#%E6%94%AF%E4%BB%98%E5%90%8E%E8%BF%94%E5%9B%9E%E6%8C%87%E5%AE%9A%E9%A1%B5%E9%9D%A2%EF%BC%9A)，禁止再拼接其他任何参数。 |
+| h5_url | string(512) | true | 【支付跳转链接】 h5_url为拉起微信支付收银台的中间页面，商户的H5页面内可通过访问该URL来拉起微信客户端，完成支付，h5_url的有效期为5分钟。超过有效期则需要重新请求下单接口以获取新的h5_url。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/merchant/4012266131.md#%E6%94%AF%E4%BB%98%E5%90%8E%E8%BF%94%E5%9B%9E%E6%8C%87%E5%AE%9A%E9%A1%B5%E9%9D%A2%EF%BC%9A)，禁止再拼接其他任何参数。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md) |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[快速开始-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015764448.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -100,7 +102,7 @@
 
 ```
 {
-  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&package=1405458241"
+  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&ct=1788231340&sign=BgAAP1RRtoycVrdicuetcdu3EN4hEqHwyM6poqvnXCWbqps&package=1405458241"
 }
 
 ```
```

### 查询合单订单
- ID: `4013421126`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421126.md
- 更新时间变更: 2026-12-25 08:48:06 -> 2026-12-29 02:49:47
- 本地文件: `pages/4013421126.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.29
 
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
```

### 关闭合单订单
- ID: `4013421130`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421130.md
- 更新时间变更: 2025-01-14 02:27:08 -> 2026-12-30 03:43:59
- 本地文件: `pages/4013421130.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.30
+
 未支付状态的订单，合单发起方商户可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -37,8 +39,8 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine\_appid。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息】商品单列表。 |
+| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine_appid。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表。 |
 | sub_orders.mchid | string | true | 【商品单商户号】合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 ## 应答参数
@@ -50,24 +52,24 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 退款申请
- ID: `4013421148`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421148.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4013421148.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013421156`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421156.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4013421156.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013421164`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421164.md
- 更新时间变更: 2025-01-09 03:20:08 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013421164.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### Native合单下单
- ID: `4012556982`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556982.md
- 更新时间变更: 2025-01-14 02:40:50 -> 2026-12-30 03:43:59
- 本地文件: `pages/4012556982.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 用户在商户前端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266088.md)的二维码链接 `code_url`。
 
 注意
@@ -29,55 +31,55 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户公众账号ID】合单发起方的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处可以填写这三种类型中的任意一种APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md)。 |
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
-| sub_orders | array[ReqSubOrder] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单参与方的商户号，必须与 `combine_appid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
 | sub_orders.attach | string(128) | true | 【商户数据包】商户在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的商户自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421316.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421336.md)均会将此字段返回给商户，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。商品单商户号为境外商户时，标价金额必需超过商户结算币种的最小单位金额，例如商户结算币种为美元，则标价金额必须大于1美分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】标价金额的币种，符合ISO 4217标准的三位字母代码，境内商户固定传入：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[Native合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012077545.md#2%E3%80%81Native%E5%90%88%E5%8D%95%E6%94%AF%E4%BB%98%E6%A8%A1%E5%BC%8F%E4%BB%8B%E7%BB%8D)-6、账单示意图)，商户需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入基本账户的不可用余额。商户可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/merchant/4012524936.md)，将收款资金分配给其他商户或用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/merchant/4012526374.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入基本账户的可用余额。</li></ul> |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421330.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421336.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421330.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421336.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| code_url | string(512) | true | 【二维码链接】 二维码链接 [Native调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266088.md) 时需要使用的参数。code\_url有效期为2小时，失效后需要重新请求该接口以获取新的code\_url。<br>注意：code\_url并非固定值，使用时按照URL格式转成二维码即可。 |
+| code_url | string(512) | true | 【二维码链接】 二维码链接 [Native调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266088.md) 时需要使用的参数。code_url有效期为2小时，失效后需要重新请求该接口以获取新的code_url。<br>注意：code_url并非固定值，使用时按照URL格式转成二维码即可。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md) |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[快速开始-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015764779.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015764779.md) |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 查询合单订单
- ID: `4013421316`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421316.md
- 更新时间变更: 2026-12-25 08:48:06 -> 2026-12-29 02:49:47
- 本地文件: `pages/4013421316.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.29
 
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
```

### 关闭合单订单
- ID: `4013421330`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421330.md
- 更新时间变更: 2025-01-14 02:27:08 -> 2026-12-30 03:43:59
- 本地文件: `pages/4013421330.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.30
+
 未支付状态的订单，合单发起方商户可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -37,8 +39,8 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine\_appid。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息】商品单列表。 |
+| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine_appid。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表。 |
 | sub_orders.mchid | string | true | 【商品单商户号】合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 ## 应答参数
@@ -50,24 +52,24 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 退款申请
- ID: `4013421340`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421340.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4013421340.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（按商户退款单号）
- ID: `4013421346`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421346.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4013421346.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013421352`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421352.md
- 更新时间变更: 2025-01-09 03:19:32 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013421352.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 小程序合单下单
- ID: `4012556931`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556931.md
- 更新时间变更: 2026-12-25 07:19:17 -> 2026-12-30 03:27:40
- 本地文件: `pages/4012556931.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 用户在商户小程序选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266109.md)的预支付交易会话标识(prepay_id)。
 
@@ -36,7 +36,7 @@
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
-| sub_orders | array[ReqSubOrderCompatible] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持2-10笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单参与方的商户号，必须与 `combine_appid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
 | sub_orders.attach | string(128) | true | 【商户数据包】商户在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的商户自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421401.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421407.md)均会将此字段返回给商户，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
```

### 查询合单订单
- ID: `4013421401`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421401.md
- 更新时间变更: 2026-12-25 08:48:06 -> 2026-12-29 02:49:47
- 本地文件: `pages/4013421401.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.29
 
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
```

### 关闭合单订单
- ID: `4013421404`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421404.md
- 更新时间变更: 2025-01-14 02:27:08 -> 2026-12-30 03:43:59
- 本地文件: `pages/4013421404.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.30
+
 未支付状态的订单，合单发起方商户可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -37,8 +39,8 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine\_appid。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息】商品单列表。 |
+| combine_appid | string(32) | true | 【合单商户公众账号ID】合单下单时传入的combine_appid。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表。 |
 | sub_orders.mchid | string | true | 【商品单商户号】合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 ## 应答参数
@@ -50,24 +52,24 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 退款申请
- ID: `4013421410`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421410.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4013421410.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013421421`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421421.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4013421421.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013421429`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421429.md
- 更新时间变更: 2025-01-09 03:27:24 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013421429.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 医保自费混合收款下单
- ID: `4016781466`
- 路径: 医保支付 > API列表 > 医保自费混合订单
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4016781466.md
- 更新时间变更: 2025-12-04 08:22:16 -> 2026-12-30 07:57:04
- 本地文件: `pages/4016781466.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 商户调用该接口向微信医保后台下单
 
 
@@ -25,21 +27,21 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。</li><li>`wechat_pay_cash_fee` 一定为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
+| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
 | order_type | string | true | 【订单类型】 订单类型<br>可选取值<br><ul><li>`UNKNOWN_ORDER_TYPE`:  未知类型，会被拦截</li><li>`REG_PAY`:  挂号支付</li><li>`DIAG_PAY`:  诊间支付</li><li>`COVID_EXAM_PAY`:  新冠检测费用（核酸）</li><li>`IN_HOSP_PAY`:  住院费支付</li><li>`PHARMACY_PAY`:  药店支付</li><li>`INSURANCE_PAY`:  保险费支付</li><li>`INT_REG_PAY`:  互联网医院挂号支付</li><li>`INT_RE_DIAG_PAY`:  互联网医院复诊支付</li><li>`INT_RX_PAY`:  互联网医院处方支付</li><li>`COVID_ANTIGEN_PAY`:  新冠抗原检测</li><li>`MED_PAY`:  药费支付</li></ul> |
 | appid | string(32) | true | 【医疗机构的公众号ID】 医疗机构的公众号ID |
-| openid | string(128) | true | 【用户在appid下的唯一标识】 用户在appid下的唯一标识 |
+| openid | string(128) | true | 【用户在appid下的唯一标识】 用户在appid下的唯一标识。获取方式详见 [参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md)。 |
 | payer | object | true | 【支付人身份信息】 支付人身份信息 |
 | payer.name | string(512) | true | 【真实姓名】 需要使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
-| payer.id_digest | string(512) | true | 【个人身份ID摘要】 目前只支持身份证MD5摘要，摘要为数字和小写字母组合，并使用使用微信支付公钥进行加密。<br>身份证中如果有字母需要转成大写再做MD5，15位身份证号需要转为18位，计算出的MD5需要转换为数字和小写字母组合，然后使用微信支付平台证书中的公钥进行加密。<br>例如：<br>44030019000101123x<br>按照规则计算后为<br>09eb26e839ff3a2e3980352ae45ef09e<br>再使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
-| payer.card_type | string | true | 【证件类型】 目前只支持身份证<br>可选取值<br><ul><li>`UNKNOWN_USER_CARD_TYPE`:  未知证件类型</li><li>`ID_CARD`:  身份证</li><li>`HOUSEHOLD_REGISTRATION`:  户口本</li><li>`FOREIGNER_PASSPORT`:  外国人护照</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_TW`:  台湾居民来往大陆通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_MO`:  澳门居民往来内地通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_HK`:  香港居民往来内地通行证</li><li>`FOREIGN_PERMANENT_RESIDENT`:  外国人永久居留证</li></ul> |
+| payer.id_digest | string(512) | true | 【个人身份ID摘要】 证件号码MD5摘要，摘要为数字和小写字母组合，并使用微信支付公钥加密。证件号码中如有字母，需要转成大写后再计算MD5；居民身份证为15位时需先转换为18位。<br>例如居民身份证：<br>44030019000101123x<br>按照规则计算后为<br>09eb26e839ff3a2e3980352ae45ef09e<br>再使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
+| payer.card_type | string | true | 【证件类型】 证件类型。支持居民身份证、澳门居民往来内地通行证、台湾居民来往大陆通行证、香港居民往来内地通行证、外国人永久居留证、外国人护照、户口本、港澳居民居住证、台湾居民居住证。<br>可选取值<br><ul><li>`UNKNOWN_USER_CARD_TYPE`:  未知证件类型</li><li>`ID_CARD`:  居民身份证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_MO`:  澳门居民往来内地通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_TW`:  台湾居民来往大陆通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_HK`:  香港居民往来内地通行证</li><li>`FOREIGN_PERMANENT_RESIDENT`:  外国人永久居留证</li><li>`FOREIGNER_PASSPORT`:  外国人护照</li><li>`HOUSEHOLD_REGISTRATION`:  户口本</li><li>`RESIDENCE_PERMIT_FOR_HK_MO`:  港澳居民居住证</li><li>`RESIDENCE_PERMIT_FOR_TW`:  台湾居民居住证</li></ul> |
 | pay_for_relatives | boolean | false | 【是否代亲属支付】 不传默认替本人支付<br><ul><li>代亲属支付：true</li><li>本人支付：false</li></ul> |
-| relative | object | false | 【亲属身份信息】 pay\_for\_relatives为true时，该字段必填。 |
+| relative | object | false | 【亲属身份信息】 pay_for_relatives为true时，该字段必填。 |
 | relative.name | string(512) | true | 【真实姓名】 需要使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
-| relative.id_digest | string(512) | true | 【个人身份ID摘要】 目前只支持身份证MD5摘要，摘要为数字和小写字母组合，并使用使用微信支付公钥进行加密。<br>身份证中如果有字母需要转成大写再做MD5，15位身份证号需要转为18位，计算出的MD5需要转换为数字和小写字母组合，然后使用微信支付平台证书中的公钥进行加密。<br>例如：<br>44030019000101123x<br>按照规则计算后为<br>09eb26e839ff3a2e3980352ae45ef09e<br>再使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
-| relative.card_type | string | true | 【证件类型】 目前只支持身份证<br>可选取值<br><ul><li>`UNKNOWN_USER_CARD_TYPE`:  未知证件类型</li><li>`ID_CARD`:  身份证</li><li>`HOUSEHOLD_REGISTRATION`:  户口本</li><li>`FOREIGNER_PASSPORT`:  外国人护照</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_TW`:  台湾居民来往大陆通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_MO`:  澳门居民往来内地通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_HK`:  香港居民往来内地通行证</li><li>`FOREIGN_PERMANENT_RESIDENT`:  外国人永久居留证</li></ul> |
-| out_trade_no | string(64) | true | 【商户订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，商户需要调两次接口：<br><ol><li>商户向微信支付下单获取微信支付凭证，请求中会带上out\_trade\_no。</li><li>下单成功后，商户调用混合下单的接口（即该接口），请求中也会带上out\_trade\_no。</li></ol><br>需要注意：<br><ol><li>1和2请求中的out\_trade\_no应该一致，不要更改。</li></ol><br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要商户关掉自费单，再重新下单，新订单的out\_trade\_no会变化，但serial\_no不变。 |
-| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out\_trade\_no会变化，但serial\_no不变。 |
+| relative.id_digest | string(512) | true | 【个人身份ID摘要】 证件号码MD5摘要，摘要为数字和小写字母组合，并使用微信支付公钥加密。证件号码中如有字母，需要转成大写后再计算MD5；居民身份证为15位时需先转换为18位。<br>例如居民身份证：<br>44030019000101123x<br>按照规则计算后为<br>09eb26e839ff3a2e3980352ae45ef09e<br>再使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
+| relative.card_type | string | true | 【证件类型】 证件类型。支持居民身份证、澳门居民往来内地通行证、台湾居民来往大陆通行证、香港居民往来内地通行证、外国人永久居留证、外国人护照、户口本、港澳居民居住证、台湾居民居住证。<br>可选取值<br><ul><li>`UNKNOWN_USER_CARD_TYPE`:  未知证件类型</li><li>`ID_CARD`:  居民身份证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_MO`:  澳门居民往来内地通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_TW`:  台湾居民来往大陆通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_HK`:  香港居民往来内地通行证</li><li>`FOREIGN_PERMANENT_RESIDENT`:  外国人永久居留证</li><li>`FOREIGNER_PASSPORT`:  外国人护照</li><li>`HOUSEHOLD_REGISTRATION`:  户口本</li><li>`RESIDENCE_PERMIT_FOR_HK_MO`:  港澳居民居住证</li><li>`RESIDENCE_PERMIT_FOR_TW`:  台湾居民居住证</li></ul> |
+| out_trade_no | string(64) | true | 【商户订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，商户需要调两次接口：<br><ol><li>商户向微信支付下单获取微信支付凭证，请求中会带上out_trade_no。</li><li>下单成功后，商户调用混合下单的接口（即该接口），请求中也会带上out_trade_no。</li></ol><br>需要注意：<br><ol><li>1和2请求中的out_trade_no应该一致，不要更改。</li></ol><br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要商户关掉自费单，再重新下单，新订单的out_trade_no会变化，但serial_no不变。 |
+| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out_trade_no会变化，但serial_no不变。 |
 | pay_order_id | string(64) | false | 【医保局返回的支付单ID】 含医保下单时，医保局返回的支付单ID。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | pay_auth_no | string(40) | false | 【医保局返回的支付授权码】 含医保下单时，医保局返回的支付授权码。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | geo_location | string(40) | false | 【用户定位信息】 含医保下单时必填，用户定位信息，经纬度。格式：经度,纬度。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
@@ -47,12 +49,12 @@
 | med_inst_name | string(128) | true | 【医疗机构名称】 医疗机构名称 |
 | med_inst_no | string(32) | true | 【医疗机构编码】 医保局提供的医疗机构编码 |
 | med_ins_order_create_time | string(64) | false | 【医保下单时间】 医院向医保中台下单的时间，遵循rfc3339标准格式，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE。纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
-| total_fee | integer | true | 【使用该接口下单的总金额】 单位分，使用该接口下单的总金额。<br>订单总金额（total\_fee） = 医保统筹支付金额（med\_ins\_gov\_fee） + 医保个账支付金额（med\_ins\_self\_fee） + 医保其他支付金额（med\_ins\_other\_fee） + 需要微信支付的金额（wechat\_pay\_cash\_fee） + 现金减免金额（cash\_reduce\_detail） = 医保统筹支付金额（med\_ins\_gov\_fee） + 医保个账支付金额（med\_ins\_self\_fee） + 医保其他支付金额（med\_ins\_other\_fee） + 医保结算后需要自费金额（med\_ins\_cash\_fee） + 现金补充金额（cash\_add\_detail） |
+| total_fee | integer | true | 【使用该接口下单的总金额】 单位分，使用该接口下单的总金额。<br>订单总金额（total_fee） = 医保统筹支付金额（med_ins_gov_fee） + 医保个账支付金额（med_ins_self_fee） + 医保其他支付金额（med_ins_other_fee） + 需要微信支付的金额（wechat_pay_cash_fee） + 现金减免金额（cash_reduce_detail） = 医保统筹支付金额（med_ins_gov_fee） + 医保个账支付金额（med_ins_self_fee） + 医保其他支付金额（med_ins_other_fee） + 医保结算后需要自费金额（med_ins_cash_fee） + 现金补充金额（cash_add_detail） |
 | med_ins_gov_fee | integer | false | 【医保局结算后，医保统筹支付金额】 单位分，医保局结算后，医保统筹支付金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | med_ins_self_fee | integer | false | 【医保局结算后，医保个账支付金额】 单位分，医保局结算后，医保个账支付金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | med_ins_other_fee | integer | false | 【医保局结算后，医保其他支付金额】 单位分，医保局结算后，医保统筹、个账之外的其他津贴支付金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | med_ins_cash_fee | integer | false | 【医保局结算后，需要自费的金额】 单位分，医保局结算后，需要自费的金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
-| wechat_pay_cash_fee | integer | false | 【实际需要用户微信支付的金额】 单位分，实际需要用户微信支付的金额。<br>纯自费支付或医保自费混合支付时必填，纯医保支付时禁止填写。<br>实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）= 医保结算后需要自费的金额（med\_ins\_cash\_fee）+ 现金补充金额（cash\_add\_detail） - 现金减免金额（cash\_reduce\_detail） |
+| wechat_pay_cash_fee | integer | false | 【实际需要用户微信支付的金额】 单位分，实际需要用户微信支付的金额。<br>纯自费支付或医保自费混合支付时必填，纯医保支付时禁止填写。<br>实际需要用户微信支付的金额（wechat_pay_cash_fee）= 医保结算后需要自费的金额（med_ins_cash_fee）+ 现金补充金额（cash_add_detail） - 现金减免金额（cash_reduce_detail） |
 | cash_add_detail | array[object] | false | 【现金补充列表】 有运费等医保订单外加收的费用时必填。在接口说明示例中，该值为快递费20元。 |
 | cash_add_detail.cash_add_fee | integer | true | 【现金补充金额】 单位分，现金补充金额 |
 | cash_add_detail.cash_add_type | string | true | 【现金补充类型】 现金补充类型<br>可选取值<br><ul><li>`DEFAULT_ADD_TYPE`:  默认显示“机构加收费用”</li><li>`FREIGHT`:  运费</li><li>`OTHER_MEDICAL_EXPENSES`:  其他医疗费用</li></ul> |
@@ -78,13 +80,13 @@
 | med_ins_pay_status | string | true | 【混合订单中医保部分的支付状态】 混合订单中医保部分的支付状态<br>可选取值<br><ul><li>`UNKNOWN_MED_INS_PAY_STATUS`:  未知类型，需报错</li><li>`MED_INS_PAY_CREATED`:  等待支付</li><li>`MED_INS_PAY_SUCCESS`:  支付成功</li><li>`MED_INS_PAY_REFUND`:  已退款</li><li>`MED_INS_PAY_FAIL`:  支付失败</li><li>`NO_MED_INS_PAY`:  订单不含医保部分</li></ul> |
 | paid_time | string(64) | false | 【订单支付时间】 遵循rfc3339标准格式，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE |
 | passthrough_response_content | string(2048) | false | 【支付完成后医保局返回内容】 支付完成后医保局返回内容（透传给医疗机构） |
-| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。</li><li>`wechat_pay_cash_fee` 一定为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
+| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
 | order_type | string | true | 【订单类型】 订单类型<br>可选取值<br><ul><li>`UNKNOWN_ORDER_TYPE`:  未知类型，会被拦截</li><li>`REG_PAY`:  挂号支付</li><li>`DIAG_PAY`:  诊间支付</li><li>`COVID_EXAM_PAY`:  新冠检测费用（核酸）</li><li>`IN_HOSP_PAY`:  住院费支付</li><li>`PHARMACY_PAY`:  药店支付</li><li>`INSURANCE_PAY`:  保险费支付</li><li>`INT_REG_PAY`:  互联网医院挂号支付</li><li>`INT_RE_DIAG_PAY`:  互联网医院复诊支付</li><li>`INT_RX_PAY`:  互联网医院处方支付</li><li>`COVID_ANTIGEN_PAY`:  新冠抗原检测</li><li>`MED_PAY`:  药费支付</li></ul> |
 | appid | string(32) | true | 【医疗机构的公众号ID】 医疗机构的公众号ID |
 | openid | string(128) | true | 【用户在appid下的唯一标识】 用户在appid下的唯一标识 |
 | pay_for_relatives | boolean | false | 【是否代亲属支付】 不传默认替本人支付<br><ul><li>代亲属支付：true</li><li>本人支付：false</li></ul> |
-| out_trade_no | string(64) | true | 【商户订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，商户需要调两次接口：<br><ol><li>商户向微信支付下单获取微信支付凭证，请求中会带上out\_trade\_no。</li><li>下单成功后，商户调用混合下单的接口（即该接口），请求中也会带上out\_trade\_no。</li></ol><br>需要注意：<br><ol><li>1和2请求中的out\_trade\_no应该一致，不要更改。</li></ol><br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要商户关掉自费单，再重新下单，新订单的out\_trade\_no会变化，但serial\_no不变。 |
-| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out\_trade\_no会变化，但serial\_no不变。 |
+| out_trade_no | string(64) | true | 【商户订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，商户需要调两次接口：<br><ol><li>商户向微信支付下单获取微信支付凭证，请求中会带上out_trade_no。</li><li>下单成功后，商户调用混合下单的接口（即该接口），请求中也会带上out_trade_no。</li></ol><br>需要注意：<br><ol><li>1和2请求中的out_trade_no应该一致，不要更改。</li></ol><br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要商户关掉自费单，再重新下单，新订单的out_trade_no会变化，但serial_no不变。 |
+| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out_trade_no会变化，但serial_no不变。 |
 | pay_order_id | string(64) | false | 【医保局返回的支付单ID】 含医保下单时，医保局返回的支付单ID。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | pay_auth_no | string(40) | false | 【医保局返回的支付授权码】 含医保下单时，医保局返回的支付授权码。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | geo_location | string(40) | false | 【用户定位信息】 含医保下单时必填，用户定位信息，经纬度。格式：经度,纬度。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
@@ -92,12 +94,12 @@
 | med_inst_name | string(128) | true | 【医疗机构名称】 医疗机构名称 |
 | med_inst_no | string(32) | true | 【医疗机构编码】 医保局提供的医疗机构编码 |
 | med_ins_order_create_time | string(64) | false | 【医保下单时间】 医保下单必填，遵循rfc3339标准格式，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
-| total_fee | integer | true | 【使用该接口下单的总金额】 单位分，使用该接口下单的总金额。<br>订单总金额（total\_fee） = 医保统筹支付金额（med\_ins\_gov\_fee）+ 医保个账支付金额（med\_ins\_self\_fee）+ 医保其他支付金额（med\_ins\_other\_fee） + 需要微信支付的金额（wechat\_pay\_cash\_fee）+ 现金减免金额（cash\_reduce\_detail） |
+| total_fee | integer | true | 【使用该接口下单的总金额】 单位分，使用该接口下单的总金额。<br>订单总金额（total_fee） = 医保统筹支付金额（med_ins_gov_fee）+ 医保个账支付金额（med_ins_self_fee）+ 医保其他支付金额（med_ins_other_fee） + 需要微信支付的金额（wechat_pay_cash_fee）+ 现金减免金额（cash_reduce_detail） |
 | med_ins_gov_fee | integer | false | 【医保局结算后，医保统筹支付金额】 单位分，医保局结算后，医保统筹支付金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | med_ins_self_fee | integer | false | 【医保局结算后，医保个账支付金额】 单位分，医保局结算后，医保个账支付金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | med_ins_other_fee | integer | false | 【医保局结算后，医保其他支付金额】 单位分，医保局结算后，医保统筹、个账之外的其他津贴支付金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | med_ins_cash_fee | integer | false | 【医保局结算后，需要自费的金额】 单位分，医保局结算后，需要自费的金额，结算后金额为0也需要填写。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
-| wechat_pay_cash_fee | integer | false | 【实际需要用户微信支付的金额】 单位分，实际需要用户微信支付的金额。<br>纯自费支付或医保自费混合支付时必填，纯医保支付时禁止填写。<br>实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）= 医保结算后需要自费的金额（med\_ins\_cash\_fee）+ 现金补充金额（cash\_add\_detail） - 现金减免金额（cash\_reduce\_detail） |
+| wechat_pay_cash_fee | integer | false | 【实际需要用户微信支付的金额】 单位分，实际需要用户微信支付的金额。<br>纯自费支付或医保自费混合支付时必填，纯医保支付时禁止填写。<br>实际需要用户微信支付的金额（wechat_pay_cash_fee）= 医保结算后需要自费的金额（med_ins_cash_fee）+ 现金补充金额（cash_add_detail） - 现金减免金额（cash_reduce_detail） |
 | cash_add_detail | array[object] | false | 【现金补充列表】 有运费等医保订单外加收的费用时必填。在接口说明示例中，该值为快递费20元。 |
 | cash_add_detail.cash_add_fee | integer | true | 【现金补充金额】 单位分，现金补充金额 |
 | cash_add_detail.cash_add_type | string | true | 【现金补充类型】 现金补充类型<br>可选取值<br><ul><li>`DEFAULT_ADD_TYPE`:  默认显示“机构加收费用”</li><li>`FREIGHT`:  运费</li><li>`OTHER_MEDICAL_EXPENSES`:  其他医疗费用</li></ul> |
@@ -111,48 +113,70 @@
 | attach | string(128) | false | 【附加数据】 查询与通知中返回，医疗机构可用于自定义业务逻辑 |
 | channel_no | string(32) | false | 【渠道号】 由腾讯工程师分配的渠道号，给医疗机构使用，标记医保支付渠道信息。 |
 | med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】<br><ul><li>true：到医保局测试环境下医保单</li><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。医疗机构在联调阶段：<br><ol><li>医疗机构可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使医疗机构在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
-| med_ins_fail_reason | string(2048) | false | 【医保支付失败原因】 仅在医保支付状态为MED\_INS\_PAY\_FAIL时返回，描述医保支付失败的原因。 |
+| med_ins_fail_reason | string(2048) | false | 【医保支付失败原因】 仅在医保支付状态为MED_INS_PAY_FAIL时返回，描述医保支付失败的原因。 |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | ALREADY\_EXISTS | 订单已存在，请更换从业机构订单号重新下单。 | 请更换从业机构订单号重新下单 |
-| 400 | INVALID\_REQUEST | 医保局结算校验失败，请确认医保相关的字段是否正确。 | 请确认医保相关的字段是否正确 |
-| 400 | INVALID\_REQUEST | 缺少必要字段，请根据混合支付类型补充必要的字段。自费下单需包含wechat\_pay\_cash\_fee、prepay\_id；医保下单需包含pay\_order\_id、pay\_auth\_no、geo\_location、med\_ins\_order\_create\_time、med\_ins\_gov\_fee、med\_ins\_self\_fee、med\_ins\_other\_fee、med\_ins\_cash\_fee；自费医保混合下单，需包含前面的所有字段。 | 请根据混合支付类型填写必要的字段 |
-| 400 | INVALID\_REQUEST | 亲属关系不存在，请传入有效亲属关系后重试 | 请传入有效亲属关系 |
-| 400 | INVALID\_REQUEST | 微信号未绑定医保电子凭证，请绑定后重试 | 请绑定医保电子凭证 |
-| 400 | INVALID\_REQUEST | 入参用户姓名和医保电子凭证绑卡姓名不匹配，请检查后重试 | 请检查用户姓名和sub\_openid |
-| 400 | INVALID\_REQUEST | 入参个人身份ID摘要和医保电子凭证绑卡身份ID摘要不匹配，请检查后重试 | 请检查用户身份ID摘要和sub\_openid |
-| 400 | INVALID\_REQUEST | 医保局业务错误：未找到对应授权信息，无法查询订单信息 | 请检查用户授权信息，或联系医保局定位处理 |
-| 400 | INVALID\_REQUEST | 医保局业务错误：传入用户信息与原订单不匹配，请先进行确认 | 请检查用户授权信息，或联系医保局定位处理 |
-| 400 | INVALID\_REQUEST | 医保局业务错误：使用渠道与授权渠道不一致，请调用方确认 | 请检查用户授权信息，或联系医保局定位处理 |
-| 400 | INVALID\_REQUEST | 医保局业务错误：亲属信息为空 | 请检查亲属信息，或联系医保局定位处理 |
-| 400 | PARAM\_ERROR | 无效的证件类型。请检查支付人或亲属的证件类型，目前只支持身份证。 | 证件类型请选择身份证 |
-| 400 | PARAM\_ERROR | 该订单属于代亲属支付，但缺少亲属信息，请填充亲属信息。 | 请补充亲属信息 |
-| 400 | PARAM\_ERROR | 医保下单时间解析失败，请确认时间格式是否正确。 | 请确认医保下单时间的格式是否正确 |
-| 400 | PARAM\_ERROR | 请确认AppID与OpenID是否正确，并确保OpenID是从对应的AppID下获取的。 | 请确认AppID和OpenID是否正确 |
-| 400 | PARAM\_ERROR | 请确认OpenID是否正确 | 请确认OpenID是否正确 |
-| 400 | PARAM\_ERROR | 请确认AppID是否正确 | 请确认AppID是否正确 |
-| 400 | PARAM\_ERROR | 请确认商户号是否正确 | 请确认商户号是否正确 |
-| 400 | PARAM\_ERROR | 医保结算后需自费的金额计算失败，请检查下单时 med\_ins\_cash\_fee + cash\_add\_detail 是否等于 wechat\_pay\_cash\_fee + cash\_reduce\_detail。 | 请检查填写的金额是否正确 |
-| 403 | REQUEST\_BLOCKED | 暂不支持当前商户下单，请先完成商户接入流程 | 请先完成商户接入流程 |
-| 403 | RULE\_LIMIT | 商户与子商户不是受理关系，请确认商户号是否填写正确。 | 请确认商户号是否填写正确 |
-| 403 | RULE\_LIMIT | 纯自费支付单，请检查请求字段是否满足规则：wechat\_pay\_cash\_fee不为0，prepay\_id不为空，不能包含pay\_order\_id、pay\_auth\_no、geo\_location、med\_ins\_order\_create\_time、med\_ins\_gov\_fee、med\_ins\_self\_fee、med\_ins\_other\_fee、med\_ins\_cash\_fee字段。 | 请检查请求字段是否满足规则 |
-| 403 | RULE\_LIMIT | 纯医保支付单，请检查请求字段是否满足规则：pay\_order\_id、pay\_auth\_no、geo\_location、med\_ins\_order\_create\_time、med\_ins\_gov\_fee、med\_ins\_self\_fee、med\_ins\_other\_fee、med\_ins\_cash\_fee不能为空，不能包含wechat\_pay\_cash\_fee和prepay\_id字段。 | 请检查请求字段是否满足规则 |
-| 403 | RULE\_LIMIT | 混合支付单，请检查请求字段是否满足规则：wechat\_pay\_cash\_fee不为0，prepay\_id不为空，pay\_order\_id、pay\_auth\_no、geo\_location、med\_ins\_order\_create\_time、med\_ins\_gov\_fee、med\_ins\_self\_fee、med\_ins\_other\_fee、med\_ins\_cash\_fee不为空。 | 请检查请求字段是否满足规则 |
-| 403 | RULE\_LIMIT | 自费金额校验不通过，请检查请求字段是否满足规则：医保结算后需要自费的金额（med\_ins\_cash\_fee） = 实际需要用户微信支付的金额（wechat\_pay\_cash\_fee） - 现金补充金额（cash\_add\_detail） + 现金减免金额（cash\_reduce\_detail） | 请检查请求字段是否满足规则 |
-| 403 | RULE\_LIMIT | 订单总金额校验不通过，请检查请求字段是否满足规则：订单总金额（total\_fee） = 医保统筹支付金额（med\_ins\_gov\_fee）+ 医保个账支付金额（med\_ins\_self\_fee）+ 医保其他支付金额（med\_ins\_other\_fee） + 需要微信支付的金额（wechat\_pay\_cash\_fee）+ 现金减免金额（cash\_reduce\_detail） | 请检查请求字段是否满足规则 |
-| 403 | RULE\_LIMIT | 实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）和医保下单的金额（med\_ins\_gov\_fee + med\_ins\_self\_fee + med\_ins\_other\_fee + med\_ins\_cash\_fee）都为0，无法下单。 | 不支持该下单场景 |
-| 403 | RULE\_LIMIT | 纯医保单金额校验不通过，请确认：医保下单的金额（med\_ins\_gov\_fee + med\_ins\_self\_fee + med\_ins\_other\_fee + med\_ins\_cash\_fee），实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）等于0。 | 请确认金额是否正确 |
-| 403 | RULE\_LIMIT | 纯自费单金额校验不通过，请确认：医保下单的金额（med\_ins\_gov\_fee + med\_ins\_self\_fee + med\_ins\_other\_fee + med\_ins\_cash\_fee）为0，实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）大于0。 | 请确认金额是否正确 |
-| 403 | RULE\_LIMIT | 自费下单金额与医保下单金额校验不通过，请确认：实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）和医保下单的金额（med\_ins\_gov\_fee + med\_ins\_self\_fee + med\_ins\_other\_fee + med\_ins\_cash\_fee）都要大于0。 | 请确认金额是否正确 |
-| 403 | RULE\_LIMIT | 请求次数超过限制，请稍后重试。 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | ALREADY_EXISTS | 订单已存在，请更换从业机构订单号重新下单。 | 请更换从业机构订单号重新下单 |
+| 400 | INVALID_REQUEST | 医保下单校验失败，请确认医保相关的字段是否正确。 | 请核对医保相关字段后重试 |
+| 400 | INVALID_REQUEST | 缺少必要字段，请根据混合支付类型补充必要的字段。自费下单需包含wechat_pay_cash_fee、prepay_id；医保下单需包含pay_order_id、pay_auth_no、geo_location、med_ins_order_create_time、med_ins_gov_fee、med_ins_self_fee、med_ins_other_fee、med_ins_cash_fee；自费医保混合下单，需包含前面的所有字段。 | 请根据混合支付类型填写必要的字段 |
+| 400 | INVALID_REQUEST | 亲属关系不存在，请传入有效亲属关系后重试 | 请传入有效亲属关系 |
+| 400 | INVALID_REQUEST | 微信号未绑定医保电子凭证，请绑定后重试 | 请绑定医保电子凭证 |
+| 400 | INVALID_REQUEST | 入参用户姓名和医保电子凭证绑卡姓名不匹配，请检查后重试 | 请检查用户姓名和sub_openid |
+| 400 | INVALID_REQUEST | 入参个人身份ID摘要和医保电子凭证绑卡身份ID摘要不匹配，请检查后重试 | 请检查用户身份ID摘要和sub_openid |
+| 400 | INVALID_REQUEST | 入参证件类型和医保电子凭证绑卡证件类型不匹配，请检查后重试 | 请检查证件类型和sub_openid后重试 |
+| 400 | INVALID_REQUEST | 医保中台返回：未找到对应授权信息，无法查询订单信息 | 请检查用户授权信息，或联系医保局定位处理 |
+| 400 | INVALID_REQUEST | 医保中台返回：传入用户信息与原订单不匹配，请先进行确认 | 请检查用户授权信息，或联系医保局定位处理 |
+| 400 | INVALID_REQUEST | 医保中台返回：使用渠道与授权渠道不一致，请调用方确认 | 请检查用户授权信息，或联系医保局定位处理 |
+| 400 | INVALID_REQUEST | 亲属信息为空，请传入亲属的信息后重试 | 请检查亲属信息，或联系医保局定位处理 |
+| 400 | INVALID_REQUEST | 医保中台返回：219请求处理中，请勿频繁操作，请稍后重试或联系医保中台定位处理 | 请稍后重试；如持续失败，请联系医保中台定位处理。 |
+| 400 | INVALID_REQUEST | 医保中台返回：037当前登录用户为空，请稍后重试或联系医保中台定位处理 | 请稍后重试；如持续失败，请联系医保中台定位处理。 |
+| 400 | INVALID_REQUEST | 医保返回错误：用户身份信息为空，请核对真实姓名（name）/个人身份 ID 摘要（id_digest） | 请核对 name、id_digest 等身份字段后重试。 |
+| 400 | INVALID_REQUEST | 医保中台返回错误：不支持该城市，请核对城市 ID（city_id） | 请核对 city_id 后重试。 |
+| 400 | INVALID_REQUEST | 医保接口调用超时，请稍后重试 | 请稍后重试。 |
+| 400 | INVALID_REQUEST | 医保接口调用失败，请稍后重试 | 请稍后重试。 |
+| 400 | INVALID_REQUEST | 医保中台返回：使用渠道与授权渠道不一致，请调用方确认 | 请确认使用渠道与授权渠道是否一致；如确认无误仍失败，请联系医保中台定位处理 |
+| 400 | INVALID_REQUEST | 下单请求支付人姓名（payer.name）异常 | 请检查 payer.name 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求支付人身份 ID 摘要（payer.id_digest）异常 | 请检查 payer.id_digest 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求支付人证件类型（payer.card_type）异常 | 请检查 payer.card_type 后重试 |
+| 400 | INVALID_REQUEST | 下单请求亲属姓名（relative.name）异常 | 亲属支付时，请检查 relative.name 后重试 |
+| 400 | INVALID_REQUEST | 下单请求亲属身份 ID 摘要（relative.id_digest）异常 | 亲属支付时，请检查 relative.id_digest 后重试 |
+| 400 | INVALID_REQUEST | 下单请求亲属证件类型（relative.card_type）异常 | 亲属支付时，请检查 relative.card_type 后重试 |
+| 400 | INVALID_REQUEST | 暂不支持当前支付人或亲属的证件类型 | 请改用支持的证件类型后重试 |
+| 400 | PARAM_ERROR | 无效的证件类型。请检查支付人或亲属的证件类型，目前只支持身份证。 | 证件类型请选择身份证 |
+| 400 | PARAM_ERROR | 该订单属于代亲属支付，但缺少亲属信息，请填充亲属信息。 | 请补充亲属信息 |
+| 400 | PARAM_ERROR | 医保下单时间解析失败，请确认时间格式是否正确。 | 请确认医保下单时间的格式是否正确 |
+| 400 | PARAM_ERROR | 请确认AppID与OpenID是否正确，并确保OpenID是从对应的AppID下获取的。 | 请确认AppID和OpenID是否正确 |
+| 400 | PARAM_ERROR | 请确认OpenID是否正确 | 请确认OpenID是否正确 |
+| 400 | PARAM_ERROR | 请确认AppID是否正确 | 请确认AppID是否正确 |
+| 400 | PARAM_ERROR | 请确认商户号是否正确 | 请确认商户号是否正确 |
+| 400 | PARAM_ERROR | 医保结算后需自费的金额计算失败，请检查下单时 med_ins_cash_fee + cash_add_detail 是否等于 wechat_pay_cash_fee + cash_reduce_detail。 | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 订单总金额与医保预结算结果不一致，请核对 med_ins_gov_fee、med_ins_self_fee、med_ins_other_fee、med_ins_cash_fee | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 下单请求总金额与请求内医保金额明细合计不一致，请核对 med_ins_total_fee 与 med_ins_gov_fee、med_ins_self_fee、med_ins_other_fee、med_ins_cash_fee 之和 | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 医保支付总金额与医保预结算结果不一致，请核对 med_ins_gov_fee、med_ins_self_fee 和 med_ins_other_fee | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 下单请求自费金额与医保预结算结果不一致，请核对 med_ins_cash_fee | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 下单请求医保个账支付金额与医保预结算结果不一致，请核对 med_ins_self_fee | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 下单请求医保统筹支付金额与医保预结算结果不一致，请核对 med_ins_gov_fee | 请检查填写的金额是否正确 |
+| 400 | PARAM_ERROR | 下单请求医保其他支付金额与医保预结算结果不一致，请核对 med_ins_other_fee | 请检查填写的金额是否正确 |
+| 403 | REQUEST_BLOCKED | 暂不支持当前商户下单，请先完成商户接入流程 | 请先完成商户接入流程 |
+| 403 | RULE_LIMIT | 商户与子商户不是受理关系，请确认商户号是否填写正确。 | 请确认商户号是否填写正确 |
+| 403 | RULE_LIMIT | 纯自费支付单，请检查请求字段是否满足规则：wechat_pay_cash_fee不为0，prepay_id不为空，不能包含pay_order_id、pay_auth_no、geo_location、med_ins_order_create_time、med_ins_gov_fee、med_ins_self_fee、med_ins_other_fee、med_ins_cash_fee字段。 | 请检查请求字段是否满足规则 |
+| 403 | RULE_LIMIT | 纯医保支付单，请检查请求字段是否满足规则：pay_order_id、pay_auth_no、geo_location、med_ins_order_create_time、med_ins_gov_fee、med_ins_self_fee、med_ins_other_fee、med_ins_cash_fee不能为空，不能包含wechat_pay_cash_fee和prepay_id字段。 | 请检查请求字段是否满足规则 |
+| 403 | RULE_LIMIT | 混合支付单，请检查请求字段是否满足规则：wechat_pay_cash_fee不为0，prepay_id不为空，pay_order_id、pay_auth_no、geo_location、med_ins_order_create_time、med_ins_gov_fee、med_ins_self_fee、med_ins_other_fee、med_ins_cash_fee不为空。 | 请检查请求字段是否满足规则 |
+| 403 | RULE_LIMIT | 自费金额校验不通过，请检查请求字段是否满足规则：医保结算后需要自费的金额（med_ins_cash_fee） = 实际需要用户微信支付的金额（wechat_pay_cash_fee） - 现金补充金额（cash_add_detail） + 现金减免金额（cash_reduce_detail） | 请检查请求字段是否满足规则 |
+| 403 | RULE_LIMIT | 订单总金额校验不通过，请检查请求字段是否满足规则：订单总金额（total_fee） = 医保统筹支付金额（med_ins_gov_fee）+ 医保个账支付金额（med_ins_self_fee）+ 医保其他支付金额（med_ins_other_fee） + 需要微信支付的金额（wechat_pay_cash_fee）+ 现金减免金额（cash_reduce_detail） | 请检查请求字段是否满足规则 |
+| 403 | RULE_LIMIT | 实际需要用户微信支付的金额（wechat_pay_cash_fee）和医保下单的金额（med_ins_gov_fee + med_ins_self_fee + med_ins_other_fee + med_ins_cash_fee）都为0，无法下单。 | 不支持该下单场景 |
+| 403 | RULE_LIMIT | 纯医保单金额校验不通过，请确认：医保下单的金额（med_ins_gov_fee + med_ins_self_fee + med_ins_other_fee + med_ins_cash_fee），实际需要用户微信支付的金额（wechat_pay_cash_fee）等于0。 | 请确认金额是否正确 |
+| 403 | RULE_LIMIT | 纯自费单金额校验不通过，请确认：医保下单的金额（med_ins_gov_fee + med_ins_self_fee + med_ins_other_fee + med_ins_cash_fee）为0，实际需要用户微信支付的金额（wechat_pay_cash_fee）大于0。 | 请确认金额是否正确 |
+| 403 | RULE_LIMIT | 自费下单金额与医保下单金额校验不通过，请确认：实际需要用户微信支付的金额（wechat_pay_cash_fee）和医保下单的金额（med_ins_gov_fee + med_ins_self_fee + med_ins_other_fee + med_ins_cash_fee）都要大于0。 | 请确认金额是否正确 |
+| 403 | RULE_LIMIT | 请求次数超过限制，请稍后重试。 | 请稍后重试 |
 
 请求示例
 
```

### 申请退款
- ID: `4013071036`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013071036.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4013071036.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013071041`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4013071041.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 发起异常退款
- ID: `4013071193`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md
- 更新时间变更: 2024-12-30 07:50:09 -> 2026-12-30 02:34:14
- 本地文件: `pages/4013071193.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/merchant/4013071196.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
 注意：
@@ -51,7 +53,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 退款渠道<br><ul><li>`ORIGINAL`:  原路退款</li><li>`BALANCE`:  退回到余额</li><li>`OTHER_BALANCE`:  原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`:  原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 取当前退款单的退款入账方，有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】 退款单的退款处理状态。<br><ul><li>`SUCCESS`:  退款成功</li><li>`CLOSED`:  退款关闭</li><li>`PROCESSING`:  退款处理中</li><li>`ABNORMAL`:  退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过该接口处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -88,20 +90,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012365347.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -121,7 +123,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -147,7 +149,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 申请退款
- ID: `4071039135`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4071039135.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4071039135.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询退款
- ID: `4071039243`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4071039243.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4071039243.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 创建支付分订单
- ID: `4012587900`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587900.md
- 更新时间变更: 2026-12-25 02:24:12 -> 2026-12-30 02:58:47
- 本地文件: `pages/4012587900.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 当用户申请使用服务时，商户可通过此接口申请创建微信支付分订单，创单成功后，订单状态state为CREATED已创建。
 
```

### 申请退款
- ID: `4012587971`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587971.md
- 更新时间变更: 2024-12-18 07:43:20 -> 2026-12-30 04:14:11
- 本地文件: `pages/4012587971.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 当交易发生之后一年内(按支付成功时间+365天计算)，由于用户或者商户原因需要退款时，商户可以通过申请退款接口将支付款退全额或部分还给用户。
 
 注意：
@@ -37,18 +39,18 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付分扣款单的唯一标识，非0元结单且支付分渠道扣款成功后[支付成功回调](https://pay.weixin.qq.com/doc/v3/merchant/4012587960.md)和[查询支付分订单](https://pay.weixin.qq.com/doc/v3/merchant/4012587902.md)返回的收款信息明细collection.details中包含该字段。 |
-| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母\_-&#124;@ ，同一退款单号多次请求只退一笔。 |
+| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母_-&#124;@ ，同一退款单号多次请求只退一笔。 |
 | reason | string(80) | false | 【退款原因】若商户传入了退款原因，该字段将显示在用户接收到的退款消息通知中。<br>注意：若订单部分退款且退款金额≤1元，则不会在退款消息中体现退款原因。 |
-| notify_url | string(256) | false | 【退款结果回调url】商户异步接收退款结果通知的回调地址，通知url必须为外网可访问的url，不能携带参数，如果申请退款参数中传了notify\_url，则商户平台上配置的退款回调地址将不会生效，优先回调当前传的这个地址。需按照[notify-url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md)规范填写。 |
+| notify_url | string(256) | false | 【退款结果回调url】商户异步接收退款结果通知的回调地址，通知url必须为外网可访问的url，不能携带参数，如果申请退款参数中传了notify_url，则商户平台上配置的退款回调地址将不会生效，优先回调当前传的这个地址。需按照[notify-url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md)规范填写。 |
 | funds_account | string | false | 【退款资金来源】若传递此参数则使用对应的资金账户退款，否则默认使用未结算资金退款（仅对老资金流商户适用）<br>可选取值：<br><ul><li>AVAILABLE: 仅对老资金流商户适用，指定从可用余额账户出资</li></ul> |
 | amount | object | true | 【金额信息】订单金额信息 |
 | amount.refund | integer | true | 【退款金额】申请退款时传的退款金额，整型，单位为分。 |
 | amount.from | array[object] | false | 【退款出资账户及金额】申请退款时传的出资账户类型及出资金额。 |
-| amount.account | string | true | 【出资账户类型】退款出资的账户类型。<br>可选取值：<br><ul><li>AVAILABLE: 商户基本账户可用余额；</li><li>UNAVAILABLE: 商户基本账户分账冻结的不可用余额；</li></ul> |
-| amount.amount | integer | true | 【出资金额】对应账户出资金额，单位为分 |
+| amount.from.account | string | true | 【出资账户类型】退款出资的账户类型。<br>可选取值：<br><ul><li>AVAILABLE: 商户基本账户可用余额；</li><li>UNAVAILABLE: 商户基本账户分账冻结的不可用余额；</li></ul> |
+| amount.from.amount | integer | true | 【出资金额】对应账户出资金额，单位为分 |
 | amount.total | integer | true | 【原订单金额】原支付交易的订单总金额，单位为分，只能为整数。 |
 | amount.currency | string(16) | true | 【退款币种】固定传CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】指定商品退款需要传此参数，其他场景无需传递 |
+| goods_detail | array[object] | false | 【退款商品】指定商品退款需要传此参数，其他场景无需传递 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】商品编码，由半角的大小写字母、数字、中划线、下划线中的一种或几种组成。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】微信支付定义的统一商品编号（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】商品的实际名称 |
@@ -62,21 +64,21 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | refund_id | string(32) | true | 【微信支付退款号】微信侧返回的退款单唯一标识，由数字组成，50或52开头。 |
-| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母\_-&#124;@ ，同一退款单号多次请求只退一笔。 |
+| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母_-&#124;@ ，同一退款单号多次请求只退一笔。 |
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付分扣款单的唯一标识，非0元结单且支付分渠道扣款成功后[支付成功回调](https://pay.weixin.qq.com/doc/v3/merchant/4012587960.md)和[查询支付分订单](https://pay.weixin.qq.com/doc/v3/merchant/4012587902.md)返回的收款信息明细collection.details中包含该字段。 |
 | out_trade_no | string(32) | true | 【商户订单号】支付分轮询扣款时生成的商户订单号。 |
-| channel | string | true | 【退款渠道】本单资金实际的退款渠道。<br>可选取值：<br><ul><li>ORIGINAL: 原路退款</li><li>BALANCE: 退回到余额</li><li>OTHER\_BALANCE: 原账户异常退到其他余额账户</li><li>OTHER\_BANKCARD: 原银行卡异常退到其他银行卡</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】<br>退款单入账方。<br>取值有以下几种情况<br>退回银行卡：{银行名称}{卡类型}{卡尾号}<br>退回支付用户零钱：支付用户零钱<br>退还商户：商户基本账户商户结算银行账户<br>退回支付用户零钱通：支付用户零钱通<br>退回支付用户银行电子账户：支付用户银行电子账户<br>退回支付用户零花钱：支付用户零花钱<br>退回用户经营账户：用户经营账户<br>退回支付用户来华零钱包：支付用户来华零钱包<br>退回企业支付商户：企业支付商户<br>退回支付用户小金罐：支付用户小金罐<br>退回支付用户分付：支付用户分付<br>退回微银通：{银行名称}微银通 |
+| channel | string | true | 【退款渠道】本单资金实际的退款渠道。<br>可选取值：<br><ul><li>ORIGINAL: 原路退款</li><li>BALANCE: 退回到余额</li><li>OTHER_BALANCE: 原账户异常退到其他余额账户</li><li>OTHER_BANKCARD: 原银行卡异常退到其他银行卡</li></ul> |
+| user_received_account | string(64) | true | 【退款入账账户】<br>退款单入账方。<br>取值有以下几种情况<br>退回银行卡：{银行名称}{卡类型}<br>退回支付用户零钱：支付用户零钱<br>退还商户：商户基本账户商户结算银行账户<br>退回支付用户零钱通：支付用户零钱通<br>退回支付用户银行电子账户：支付用户银行电子账户<br>退回支付用户零花钱：支付用户零花钱<br>退回用户经营账户：用户经营账户<br>退回支付用户来华零钱包：支付用户来华零钱包<br>退回企业支付商户：企业支付商户<br>退回支付用户小金罐：支付用户小金罐<br>退回支付用户分付：支付用户分付<br>退回微银通：{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】退款成功时间，退款状态status为SUCCESS（退款成功）时，返回该字段。遵循rfc3339标准格式，格式为YYYY-MM-DDTHH:mm:ss+TIMEZONE，YYYY-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】退款受理时间，遵循rfc3339标准格式，格式为YYYY-MM-DDTHH:mm:ss+TIMEZONE，YYYY-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单状态。<br>可选取值：<br><ul><li>SUCCESS: 退款成功</li><li>CLOSED: 退款关闭</li><li>PROCESSING: 退款处理中</li><li>ABNORMAL: 退款异常，需商户平台手动处理，参考交易退款方法介绍。</li></ul> |
-| funds_account | string | false | 【资金账户】退款所使用资金对应的资金账户类型<br>可选取值：<br><ul><li>UNSETTLED: 未结算资金</li><li>AVAILABLE: 可用余额</li><li>UNAVAILABLE: 不可用余额</li><li>OPERATION: 运营户</li><li>BASIC: 基本账户（含可用余额和不可用余额）</li><li>ECNY\_BASIC: 数字人民币基本账户</li></ul> |
+| funds_account | string | false | 【资金账户】退款所使用资金对应的资金账户类型<br>可选取值：<br><ul><li>UNSETTLED: 未结算资金</li><li>AVAILABLE: 可用余额</li><li>UNAVAILABLE: 不可用余额</li><li>OPERATION: 运营户</li><li>BASIC: 基本账户（含可用余额和不可用余额）</li><li>ECNY_BASIC: 数字人民币基本账户</li></ul> |
 | amount | object | true | 【金额信息】金额详细信息 |
 | amount.total | integer | true | 【订单金额】订单总金额，单位为分 |
 | amount.refund | integer | true | 【退款金额】申请退款时传的退款金额，整型，单位为分。 |
 | amount.from | array[object] | false | 【退款出资账户及金额】申请退款时传的出资账户类型及出资金额。 |
-| amount.account | string | true | 【出资账户类型】退款出资的账户类型。<br>可选取值：<br><ul><li>AVAILABLE: 商户基本账户可用余额；</li><li>UNAVAILABLE: 商户基本账户分账冻结的不可用余额；</li></ul><br>注：多条from中的account不能重复。 |
-| amount.amount | integer | true | 【出资金额】对应账户出资金额，单位为分<br>注：多条from中的amount之和需等于申请退款金额 |
+| amount.from.account | string | true | 【出资账户类型】退款出资的账户类型。<br>可选取值：<br><ul><li>AVAILABLE: 商户基本账户可用余额；</li><li>UNAVAILABLE: 商户基本账户分账冻结的不可用余额；</li></ul><br>注：多条from中的account不能重复。 |
+| amount.from.amount | integer | true | 【出资金额】对应账户出资金额，单位为分<br>注：多条from中的amount之和需等于申请退款金额 |
 | amount.payer_total | integer | true | 【用户支付金额】用户现金支付金额，整型，单位为分，例如10元订单用户使用了2元代金券，则该金额为用户实际支付的8元。 |
 | amount.payer_refund | integer | true | 【用户退款金额】指用户实际收到的现金退款金额，数据类型为整型，单位为分。例如在一个10元的订单中，用户使用了2元的代金券，若商户申请退款5元，则用户将收到4元的现金退款(即该字段所示金额)和1元的代金券退款。<br>注：部分退款用户无法继续使用代金券，只有在订单全额退款且代金券未过期的情况下，用户才能继续使用代金券。<br>详情参考 [含优惠退款说明](https://docs.qq.com/doc/DT2NWT3h1ZUpKbXph) |
 | amount.settlement_refund | integer | true | 【应结退款金额】去掉免充值代金券退款金额后的退款金额，整型，单位为分，例如10元订单用户使用了2元代金券(一张免充值1元 + 一张预充值1元)，商户申请退款5元，则该金额为 退款金额5元 - 0.5元免充值代金券退款金额 = 4.5元。 |
@@ -91,35 +93,36 @@
 | promotion_detail.amount | integer | true | 【优惠券面额】代金券优惠的金额 |
 | promotion_detail.refund_amount | integer | true | 【优惠退款金额】优惠退款金额<=退款金额，退款金额-代金券或立减优惠退款金额为用户支付的现金，说明详见代金券或立减优惠，单位为分 |
 | promotion_detail.goods_detail | array[object] | false | 【商品列表】单品列表 |
-| promotion_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】微信支付定义的统一商品编号（没有可不传） |
-| promotion_detail.goods_name | string(256) | false | 【商品名称】商品的实际名称 |
-| promotion_detail.unit_price | integer | true | 【商品单价】商品价格 |
-| promotion_detail.refund_amount | integer | true | 【商品退款金额】商品退款金额，单位为分 |
-| promotion_detail.refund_quantity | integer | true | 【商品退货数量】对应商品的退货数量 |
+| promotion_detail.goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】商品编码，由半角的大小写字母、数字、中划线、下划线中的一种或几种组成。 |
+| promotion_detail.goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】微信支付定义的统一商品编号（没有可不传） |
+| promotion_detail.goods_detail.goods_name | string(256) | false | 【商品名称】商品的实际名称 |
+| promotion_detail.goods_detail.unit_price | integer | true | 【商品单价】商品价格 |
+| promotion_detail.goods_detail.refund_amount | integer | true | 【商品退款金额】商品退款金额，单位为分 |
+| promotion_detail.goods_detail.refund_quantity | integer | true | 【商品退货数量】对应商品的退货数量 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表退款申请失败，商户可根据具体的错误提示做相应的处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 403 | NO\_AUTH | 没有退款权限 | 此状态代表退款申请失败，请检查是否有该笔订单的退款权限 |
-| 403 | NOT\_ENOUGH | 余额不足 | 此状态代表退款申请失败，商户可根据具体的错误提示做相应的处理。 |
-| 403 | USER\_ACCOUNT\_ABNORMAL | 退款请求失败 | 此状态代表退款申请失败，商户可自行处理退款。 |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查MCHID是否正确 |
-| 404 | RESOURCE\_NOT\_EXISTS | 订单号不存在 | 请检查你的订单号是否正确且是否已支付，未支付的订单不能发起退款 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表退款申请失败，商户可根据具体的错误提示做相应的处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 403 | NO_AUTH | 没有退款权限 | 此状态代表退款申请失败，请检查是否有该笔订单的退款权限 |
+| 403 | NOT_ENOUGH | 余额不足 | 此状态代表退款申请失败，商户可根据具体的错误提示做相应的处理。 |
+| 403 | USER_ACCOUNT_ABNORMAL | 退款请求失败 | 此状态代表退款申请失败，商户可自行处理退款。 |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查MCHID是否正确 |
+| 404 | RESOURCE_NOT_EXISTS | 订单号不存在 | 请检查你的订单号是否正确且是否已支付，未支付的订单不能发起退款 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -139,7 +142,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
@@ -165,7 +168,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询退款
- ID: `4012587973`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587973.md
- 更新时间变更: 2026-12-25 02:48:56 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012587973.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，通过调用该接口查询退款状态。退款有一定延时，建议查询退款状态在提交退款申请后1分钟发起，一般来说零钱支付的退款5分钟内到账，银行卡支付的退款1-3个工作日到账。
 
@@ -132,7 +132,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 退款申请
- ID: `4012557131`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012557131.md
- 更新时间变更: 2026-12-23 10:26:43 -> 2026-12-30 03:29:38
- 本地文件: `pages/4012557131.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或商户方面导致需进行订单退款，商户可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4013071001.md)。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】  符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】 请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】 订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】 订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】 订单下单时传入的商品名称。 |
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012557161`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012557161.md
- 更新时间变更: 2026-12-25 02:08:49 -> 2026-12-30 02:32:08
- 本地文件: `pages/4012557161.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -137,7 +137,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "GLOBAL",
-      "type" : "COUPON",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询代金券消息通知地址
- ID: `4012464070`
- 路径: 代金券 > API列表 > 消息通知地址
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012464070.md
- 更新时间变更: 2026-12-28 06:44:16 -> 2026-12-28 03:19:42
- 本地文件: `pages/4012464070.md`

```diff
无正文差异，可能仅更新时间发生变化。
```

### 设置代金券消息通知地址
- ID: `4012464198`
- 路径: 代金券 > API列表 > 消息通知地址
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012464198.md
- 更新时间变更: 2026-12-28 06:25:07 -> 2026-12-28 03:19:11
- 本地文件: `pages/4012464198.md`

```diff
无正文差异，可能仅更新时间发生变化。
```

### 建立合作关系
- ID: `4012380498`
- 路径: 委托营销 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012380498.md
- 更新时间变更: 2026-12-28 07:40:22 -> 2026-12-28 02:50:07
- 本地文件: `pages/4012380498.md`

```diff
无正文差异，可能仅更新时间发生变化。
```

### 下载平台证书
- ID: `4012551764`
- 路径: 平台证书 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012551764.md
- 更新时间变更: 2024-09-13 06:16:54 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012551764.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.30
+
 提示
 
 如果自行实现验证平台签名逻辑的话，需要注意以下事项:
@@ -52,7 +54,7 @@
 | data.effective_time | integer | false | 【证书启用时间】 启用证书的时间，时间格式为RFC3339。每个平台证书的启用时间是固定的。 |
 | data.expire_time | integer | false | 【证书弃用时间】 弃用证书的时间，时间格式为RFC3339。更换平台证书前，会提前24小时修改老证书的弃用时间，接口返回新老两个平台证书。更换完成后，接口会返回最新的平台证书。 |
 | data.encrypt_certificate | object | true | 【证书信息】 证书内容 |
-| data.encrypt_certificate.algorithm | string(32) | true | 【加密证书的算法】 对开启结果数据进行加密的加密算法，目前只支持AEAD\_AES\_256\_GCM。 |
+| data.encrypt_certificate.algorithm | string(32) | true | 【加密证书的算法】 对开启结果数据进行加密的加密算法，目前只支持AEAD_AES_256_GCM。 |
 | data.encrypt_certificate.nonce | string(16) | true | 【加密证书的随机串】 对应到加密算法中的IV。 |
 | data.encrypt_certificate.associated_data | string(16) | false | 【加密证书的附加数据】 加密证书的附加数据，固定为“certificate"。 |
 | data.encrypt_certificate.ciphertext | string(1048576) | true | 【加密后的证书内容】 使用API KEY和上述参数，可以解密出平台证书的明文。证书明文为PEM格式。（注意：更换证书时会出现PEM格式中的证书失效时间与接口返回的证书弃用时间不一致的情况） |
@@ -76,8 +78,8 @@
   "data": [
       {
           "serial_no": "5157F09EFDC096DE15EBE81A47057A7232F1B8E1",
-          "effective_time ": "2018-06-08T10:34:56+08:00",
-          "expire_time ": "2018-12-08T10:34:56+08:00",
+          "effective_time": "2018-06-08T10:34:56+08:00",
+          "expire_time": "2018-12-08T10:34:56+08:00",
           "encrypt_certificate": {
               "algorithm": "AEAD_AES_256_GCM",
               "nonce": "61f9c719728a",
@@ -87,8 +89,8 @@
       },
       {
           "serial_no": "50062CE505775F070CAB06E697F1BBD1AD4F4D87",
-          "effective_time ": "2018-12-07T10:34:56+08:00",
-          "expire_time ": "2020-12-07T10:34:56+08:00",
+          "effective_time": "2018-12-07T10:34:56+08:00",
+          "expire_time": "2020-12-07T10:34:56+08:00",
           "encrypt_certificate": {
               "algorithm":"AEAD_AES_256_GCM",
               "nonce":"35f9c719727b",
```

## 附录：所有页面清单

<details>
<summary>点击查看全部 594 个页面</summary>

| 序号 | 标题（链接） | ID | 更新时间 | 完整路径 |
|------|-------------|----|----------|----------|
| 1 | [微信支付接入Skill](pages/4019638116.md) | `4019638116` | 2026-12-24 08:30:35 | Skills |
| 2 | [Go](pages/4015119334.md) | `4015119334` | 2025-05-29 03:20:46 | 示例代码 |
| 3 | [Java](pages/4014931831.md) | `4014931831` | 2025-05-28 02:22:00 | 示例代码 |
| 4 | [付款码支付（V2）](pages/4012647301.md) | `4012647301` | 2025-04-25 07:32:13 | 付款码支付（V2） |
| 5 | [刷脸支付](pages/4012647399.md) | `4012647399` | 2024-10-08 06:20:39 | 刷脸支付 |
| 6 | [产品介绍](pages/4012062524.md) | `4012062524` | 2025-07-15 03:13:07 | JSAPI支付 |
| 7 | [开发接入准备](pages/4015423216.md) | `4015423216` | 2026-10-22 10:23:33 | JSAPI支付 |
| 8 | [开发指引](pages/4012791870.md) | `4012791870` | 2026-11-02 03:09:39 | JSAPI支付 |
| 9 | [接入易错点](pages/4054250943.md) | `4054250943` | 2026-11-05 08:13:46 | JSAPI支付 |
| 10 | [常见问题](pages/4012791869.md) | `4012791869` | 2026-08-05 06:10:48 | JSAPI支付 |
| 11 | [JSAPI下单](pages/4012791856.md) | `4012791856` | 2026-10-11 07:41:55 | JSAPI支付 > API列表 |
| 12 | [JSAPI调起支付](pages/4012791857.md) | `4012791857` | 2025-02-26 09:52:40 | JSAPI支付 > API列表 |
| 13 | [微信支付订单号查询订单](pages/4012791858.md) | `4012791858` | 2024-12-27 04:05:55 | JSAPI支付 > API列表 |
| 14 | [商户订单号查询订单](pages/4012791859.md) | `4012791859` | 2024-12-27 04:16:21 | JSAPI支付 > API列表 |
| 15 | [关闭订单](pages/4012791860.md) | `4012791860` | 2024-12-11 07:29:28 | JSAPI支付 > API列表 |
| 16 | [支付成功回调通知](pages/4012791861.md) | `4012791861` | 2024-12-27 04:11:52 | JSAPI支付 > API列表 |
| 17 | [退款申请](pages/4012791862.md) | `4012791862` | 2026-12-30 03:29:38 | JSAPI支付 > API列表 |
| 18 | [查询单笔退款（通过商户退款单号）](pages/4012791863.md) | `4012791863` | 2026-12-30 02:32:08 | JSAPI支付 > API列表 |
| 19 | [发起异常退款](pages/4012791864.md) | `4012791864` | 2026-12-30 02:34:14 | JSAPI支付 > API列表 |
| 20 | [退款结果回调通知](pages/4012791865.md) | `4012791865` | 2025-01-02 08:01:31 | JSAPI支付 > API列表 |
| 21 | [申请交易账单](pages/4012791866.md) | `4012791866` | 2025-01-10 01:36:34 | JSAPI支付 > API列表 |
| 22 | [申请资金账单](pages/4012791867.md) | `4012791867` | 2025-01-09 03:34:15 | JSAPI支付 > API列表 |
| 23 | [下载账单](pages/4012791868.md) | `4012791868` | 2024-12-11 07:32:33 | JSAPI支付 > API列表 |
| 24 | [管理商户号绑定的APPID账号](pages/4013287010.md) | `4013287010` | 2025-06-27 07:01:07 | JSAPI支付 > 附录 |
| 25 | [配置JSAPI支付授权目录](pages/4013287088.md) | `4013287088` | 2025-07-15 01:34:39 | JSAPI支付 > 附录 |
| 26 | [申请JSAPI支付权限指引](pages/4012791854.md) | `4012791854` | 2025-06-27 09:19:31 | JSAPI支付 > 附录 |
| 27 | [各主体可申请的基础支付权限列表](pages/4015420731.md) | `4015420731` | 2025-06-27 06:54:59 | JSAPI支付 > 附录 |
| 28 | [开发集成接入用例](pages/4061594148.md) | `4061594148` | 2026-12-01 08:47:17 | JSAPI支付 > 附录 |
| 29 | [产品介绍](pages/4013070158.md) | `4013070158` | 2025-11-18 07:10:06 | APP支付 |
| 30 | [开发接入准备](pages/4015478291.md) | `4015478291` | 2026-10-22 10:23:37 | APP支付 |
| 31 | [开发指引](pages/4013070176.md) | `4013070176` | 2026-06-09 07:58:00 | APP支付 |
| 32 | [接入易错点](pages/4055251379.md) | `4055251379` | 2026-11-05 08:14:11 | APP支付 |
| 33 | [常见问题](pages/4013070182.md) | `4013070182` | 2026-01-16 03:47:27 | APP支付 |
| 34 | [APP下单](pages/4013070347.md) | `4013070347` | 2025-03-31 06:15:03 | APP支付 > API列表 |
| 35 | [APP调起支付](pages/4013070351.md) | `4013070351` | 2025-02-19 03:53:32 | APP支付 > API列表 |
| 36 | [微信支付订单号查询订单](pages/4013070354.md) | `4013070354` | 2024-12-27 04:05:55 | APP支付 > API列表 |
| 37 | [商户订单号查询订单](pages/4013070356.md) | `4013070356` | 2024-12-27 04:16:21 | APP支付 > API列表 |
| 38 | [关闭订单](pages/4013070360.md) | `4013070360` | 2024-11-25 10:03:33 | APP支付 > API列表 |
| 39 | [支付成功回调通知](pages/4013070368.md) | `4013070368` | 2024-12-27 04:11:30 | APP支付 > API列表 |
| 40 | [退款申请](pages/4013070371.md) | `4013070371` | 2026-12-30 03:29:38 | APP支付 > API列表 |
| 41 | [查询单笔退款（通过商户退款单号）](pages/4013070374.md) | `4013070374` | 2026-12-30 02:32:08 | APP支付 > API列表 |
| 42 | [发起异常退款](pages/4013070379.md) | `4013070379` | 2026-12-30 02:34:14 | APP支付 > API列表 |
| 43 | [退款结果通知](pages/4013070388.md) | `4013070388` | 2025-01-02 08:01:31 | APP支付 > API列表 |
| 44 | [申请交易账单](pages/4013070395.md) | `4013070395` | 2025-01-10 01:36:34 | APP支付 > API列表 |
| 45 | [申请资金账单](pages/4013070400.md) | `4013070400` | 2025-01-09 03:34:15 | APP支付 > API列表 |
| 46 | [下载账单](pages/4013070401.md) | `4013070401` | 2024-11-25 10:03:12 | APP支付 > API列表 |
| 47 | [申请APP支付权限指引](pages/4013070174.md) | `4013070174` | 2025-07-03 08:51:42 | APP支付 > 附录 |
| 48 | [OpenSDK接入指南](pages/4013289321.md) | `4013289321` | 2025-07-03 08:51:42 | APP支付 > 附录 |
| 49 | [管理商户号绑定的APPID账号](pages/4013289251.md) | `4013289251` | 2025-07-03 09:06:29 | APP支付 > 附录 |
| 50 | [各主体可申请的基础支付权限列表](pages/4015477838.md) | `4015477838` | 2025-07-03 08:51:42 | APP支付 > 附录 |
| 51 | [开发集成接入用例](pages/4061593820.md) | `4061593820` | 2026-12-01 08:47:17 | APP支付 > 附录 |
| 52 | [产品介绍](pages/4012791832.md) | `4012791832` | 2025-07-17 08:07:32 | H5支付 |
| 53 | [开发接入准备](pages/4015614193.md) | `4015614193` | 2026-10-22 10:23:30 | H5支付 |
| 54 | [开发指引](pages/4012791831.md) | `4012791831` | 2026-06-09 09:47:23 | H5支付 |
| 55 | [接入易错点](pages/4054257691.md) | `4054257691` | 2026-10-30 13:17:26 | H5支付 |
| 56 | [常见问题](pages/4012791845.md) | `4012791845` | 2026-09-01 07:43:28 | H5支付 |
| 57 | [H5下单](pages/4012791834.md) | `4012791834` | 2025-03-31 06:15:01 | H5支付 > API列表 |
| 58 | [H5调起支付](pages/4012791835.md) | `4012791835` | 2024-12-11 07:24:11 | H5支付 > API列表 |
| 59 | [微信支付订单号查询订单](pages/4012791837.md) | `4012791837` | 2024-12-27 04:05:55 | H5支付 > API列表 |
| 60 | [商户订单号查询订单](pages/4012791838.md) | `4012791838` | 2024-12-27 04:16:21 | H5支付 > API列表 |
| 61 | [关闭订单](pages/4012791839.md) | `4012791839` | 2024-12-11 07:07:35 | H5支付 > API列表 |
| 62 | [支付成功回调通知](pages/4012791836.md) | `4012791836` | 2024-12-27 04:11:52 | H5支付 > API列表 |
| 63 | [退款申请](pages/4012810597.md) | `4012810597` | 2026-12-30 03:29:38 | H5支付 > API列表 |
| 64 | [查询单笔退款（按商户退款单号）](pages/4012810601.md) | `4012810601` | 2026-12-30 02:32:08 | H5支付 > API列表 |
| 65 | [发起异常退款](pages/4012810603.md) | `4012810603` | 2026-12-30 02:34:14 | H5支付 > API列表 |
| 66 | [退款结果回调通知](pages/4012810605.md) | `4012810605` | 2025-01-02 08:01:31 | H5支付 > API列表 |
| 67 | [申请交易账单](pages/4012810606.md) | `4012810606` | 2025-01-10 01:36:34 | H5支付 > API列表 |
| 68 | [申请资金账单](pages/4012810609.md) | `4012810609` | 2025-01-09 03:34:15 | H5支付 > API列表 |
| 69 | [下载账单](pages/4012810615.md) | `4012810615` | 2024-12-11 07:12:32 | H5支付 > API列表 |
| 70 | [管理商户号绑定的APPID账号](pages/4013287174.md) | `4013287174` | 2025-07-17 04:03:46 | H5支付 > 附录 |
| 71 | [配置H5支付域名](pages/4013287193.md) | `4013287193` | 2026-09-18 02:15:53 | H5支付 > 附录 |
| 72 | [H5收银台适老化字体规范](pages/4013317672.md) | `4013317672` | 2024-12-18 07:41:18 | H5支付 > 附录 |
| 73 | [各主体可申请的基础支付权限列表](pages/4015616699.md) | `4015616699` | 2025-07-17 07:54:58 | H5支付 > 附录 |
| 74 | [申请H5支付权限指引](pages/4012791841.md) | `4012791841` | 2025-07-17 08:07:32 | H5支付 > 附录 |
| 75 | [获取用户ip指引](pages/4018677409.md) | `4018677409` | 2026-03-13 07:56:04 | H5支付 > 附录 |
| 76 | [开发集成接入用例](pages/4061594146.md) | `4061594146` | 2026-12-01 08:47:17 | H5支付 > 附录 |
| 77 | [产品介绍](pages/4012791874.md) | `4012791874` | 2025-07-17 08:07:28 | Native支付 |
| 78 | [开发接入准备](pages/4015614538.md) | `4015614538` | 2026-10-22 10:23:28 | Native支付 |
| 79 | [开发指引](pages/4012791891.md) | `4012791891` | 2026-06-09 09:47:19 | Native支付 |
| 80 | [接入易错点](pages/4054257695.md) | `4054257695` | 2026-10-30 13:17:00 | Native支付 |
| 81 | [常见问题](pages/4012791890.md) | `4012791890` | 2026-05-19 07:39:26 | Native支付 |
| 82 | [Native下单](pages/4012791877.md) | `4012791877` | 2025-03-31 06:14:58 | Native支付 > API列表 |
| 83 | [Native调起支付](pages/4012791878.md) | `4012791878` | 2025-03-21 07:40:26 | Native支付 > API列表 |
| 84 | [微信支付订单号查询订单](pages/4012791879.md) | `4012791879` | 2024-12-27 04:05:55 | Native支付 > API列表 |
| 85 | [商户订单号查询订单](pages/4012791880.md) | `4012791880` | 2024-12-27 04:16:21 | Native支付 > API列表 |
| 86 | [关闭订单](pages/4012791881.md) | `4012791881` | 2024-12-11 02:38:00 | Native支付 > API列表 |
| 87 | [支付成功回调通知](pages/4012791882.md) | `4012791882` | 2024-12-27 04:11:52 | Native支付 > API列表 |
| 88 | [退款申请](pages/4012791883.md) | `4012791883` | 2026-12-30 03:29:38 | Native支付 > API列表 |
| 89 | [查询单笔退款（通过商户退款单号）](pages/4012791884.md) | `4012791884` | 2026-12-30 02:32:08 | Native支付 > API列表 |
| 90 | [发起异常退款](pages/4012791885.md) | `4012791885` | 2026-12-30 02:34:14 | Native支付 > API列表 |
| 91 | [退款结果回调通知](pages/4012791886.md) | `4012791886` | 2025-01-02 08:01:31 | Native支付 > API列表 |
| 92 | [申请交易账单](pages/4012791887.md) | `4012791887` | 2025-01-10 01:36:34 | Native支付 > API列表 |
| 93 | [申请资金账单](pages/4012791888.md) | `4012791888` | 2025-01-09 03:34:15 | Native支付 > API列表 |
| 94 | [下载账单](pages/4012791889.md) | `4012791889` | 2024-12-11 02:41:45 | Native支付 > API列表 |
| 95 | [管理商户号绑定的APPID账号](pages/4013287246.md) | `4013287246` | 2025-07-17 04:03:25 | Native支付 > 附录 |
| 96 | [各主体可申请的基础支付权限列表](pages/4015616698.md) | `4015616698` | 2025-07-17 07:54:27 | Native支付 > 附录 |
| 97 | [申请Native支付权限指引](pages/4012791875.md) | `4012791875` | 2025-07-17 08:07:28 | Native支付 > 附录 |
| 98 | [开发集成接入用例](pages/4061594150.md) | `4061594150` | 2026-12-01 08:47:17 | Native支付 > 附录 |
| 99 | [产品介绍](pages/4012791894.md) | `4012791894` | 2025-07-15 03:13:41 | 小程序支付 |
| 100 | [开发接入准备](pages/4015459512.md) | `4015459512` | 2026-10-16 07:09:29 | 小程序支付 |
| 101 | [开发指引](pages/4012791911.md) | `4012791911` | 2026-06-09 09:47:15 | 小程序支付 |
| 102 | [接入易错点](pages/4054257696.md) | `4054257696` | 2026-11-05 08:10:46 | 小程序支付 |
| 103 | [常见问题](pages/4012791910.md) | `4012791910` | 2026-08-05 09:20:37 | 小程序支付 |
| 104 | [JSAPI/小程序下单](pages/4012791897.md) | `4012791897` | 2025-03-31 06:15:06 | 小程序支付 > API列表 |
| 105 | [小程序调起支付](pages/4012791898.md) | `4012791898` | 2025-02-26 09:51:05 | 小程序支付 > API列表 |
| 106 | [微信支付订单号查询订单](pages/4012791899.md) | `4012791899` | 2024-12-27 04:05:55 | 小程序支付 > API列表 |
| 107 | [商户订单号查询订单](pages/4012791900.md) | `4012791900` | 2024-12-27 04:16:21 | 小程序支付 > API列表 |
| 108 | [关闭订单](pages/4012791901.md) | `4012791901` | 2024-12-11 03:13:31 | 小程序支付 > API列表 |
| 109 | [支付成功回调通知](pages/4012791902.md) | `4012791902` | 2024-12-27 04:11:52 | 小程序支付 > API列表 |
| 110 | [退款申请](pages/4012791903.md) | `4012791903` | 2026-12-30 03:29:38 | 小程序支付 > API列表 |
| 111 | [查询单笔退款（通过商户退款单号）](pages/4012791904.md) | `4012791904` | 2026-12-30 02:32:08 | 小程序支付 > API列表 |
| 112 | [发起异常退款](pages/4012791905.md) | `4012791905` | 2026-12-30 02:34:14 | 小程序支付 > API列表 |
| 113 | [退款结果回调通知](pages/4012791906.md) | `4012791906` | 2025-01-02 08:01:31 | 小程序支付 > API列表 |
| 114 | [申请交易账单](pages/4012791907.md) | `4012791907` | 2025-01-10 01:36:34 | 小程序支付 > API列表 |
| 115 | [申请资金账单](pages/4012791908.md) | `4012791908` | 2025-01-09 03:34:15 | 小程序支付 > API列表 |
| 116 | [下载账单](pages/4012791909.md) | `4012791909` | 2024-12-11 03:16:49 | 小程序支付 > API列表 |
| 117 | [管理商户号绑定的APPID账号](pages/4013287504.md) | `4013287504` | 2025-07-02 06:14:13 | 小程序支付 > 附录 |
| 118 | [申请JSAPI支付权限指引(小程序支付场景)](pages/4012791895.md) | `4012791895` | 2025-07-02 09:14:57 | 小程序支付 > 附录 |
| 119 | [各主体可申请的基础支付权限列表](pages/4015459054.md) | `4015459054` | 2025-07-02 06:14:13 | 小程序支付 > 附录 |
| 120 | [开发集成接入用例](pages/4061594155.md) | `4061594155` | 2026-12-01 08:47:17 | 小程序支付 > 附录 |
| 121 | [产品介绍](pages/4012077221.md) | `4012077221` | 2025-08-06 01:36:46 | JSAPI合单支付 |
| 122 | [开发接入准备](pages/4015764634.md) | `4015764634` | 2026-10-19 06:20:57 | JSAPI合单支付 |
| 123 | [开发指引](pages/4012078634.md) | `4012078634` | 2026-06-09 09:47:13 | JSAPI合单支付 |
| 124 | [接入易错点](pages/4055251388.md) | `4055251388` | 2026-11-05 02:54:19 | JSAPI合单支付 |
| 125 | [常见问题](pages/4013421298.md) | `4013421298` | 2026-05-21 08:24:21 | JSAPI合单支付 |
| 126 | [JSAPI合单下单](pages/4012556926.md) | `4012556926` | 2026-12-30 03:27:03 | JSAPI合单支付 > API列表 |
| 127 | [JSAPI调起支付](pages/4012266069.md) | `4012266069` | 2025-02-19 03:55:33 | JSAPI合单支付 > API列表 |
| 128 | [查询合单订单](pages/4013421222.md) | `4013421222` | 2026-12-29 02:49:47 | JSAPI合单支付 > API列表 |
| 129 | [关闭合单订单](pages/4013421225.md) | `4013421225` | 2026-12-30 03:43:59 | JSAPI合单支付 > API列表 |
| 130 | [合单订单支付成功回调通知](pages/4013421231.md) | `4013421231` | 2025-01-14 02:40:06 | JSAPI合单支付 > API列表 |
| 131 | [退款申请](pages/4013421249.md) | `4013421249` | 2026-12-30 03:29:38 | JSAPI合单支付 > API列表 |
| 132 | [查询单笔退款（通过商户退款单号）](pages/4013421261.md) | `4013421261` | 2026-12-30 02:32:08 | JSAPI合单支付 > API列表 |
| 133 | [发起异常退款](pages/4013421269.md) | `4013421269` | 2026-12-30 02:34:14 | JSAPI合单支付 > API列表 |
| 134 | [退款结果回调通知](pages/4013421273.md) | `4013421273` | 2025-01-09 03:19:48 | JSAPI合单支付 > API列表 |
| 135 | [申请交易账单](pages/4013421277.md) | `4013421277` | 2025-01-09 03:19:47 | JSAPI合单支付 > API列表 |
| 136 | [申请资金账单](pages/4013421284.md) | `4013421284` | 2025-01-09 03:19:45 | JSAPI合单支付 > API列表 |
| 137 | [下载账单](pages/4013421294.md) | `4013421294` | 2025-01-09 03:19:44 | JSAPI合单支付 > API列表 |
| 138 | [管理商户号绑定的APPID账号](pages/4013426141.md) | `4013426141` | 2025-07-31 09:23:37 | JSAPI合单支付 > 附录 |
| 139 | [开发集成接入用例](pages/4061594147.md) | `4061594147` | 2026-12-01 08:47:17 | JSAPI合单支付 > 附录 |
| 140 | [产品介绍](pages/4012077215.md) | `4012077215` | 2025-08-06 01:36:50 | APP合单支付 |
| 141 | [开发接入准备](pages/4013420660.md) | `4013420660` | 2026-10-19 06:20:45 | APP合单支付 |
| 142 | [开发指引](pages/4012077667.md) | `4012077667` | 2026-06-09 09:47:09 | APP合单支付 |
| 143 | [接入易错点](pages/4054257689.md) | `4054257689` | 2026-10-30 14:07:10 | APP合单支付 |
| 144 | [常见问题](pages/4013420906.md) | `4013420906` | 2026-05-20 08:33:17 | APP合单支付 |
| 145 | [App合单下单](pages/4012556944.md) | `4012556944` | 2026-12-30 03:29:04 | APP合单支付 > API列表 |
| 146 | [App调起支付](pages/4012266043.md) | `4012266043` | 2025-02-19 03:54:39 | APP合单支付 > API列表 |
| 147 | [查询合单订单](pages/4012557006.md) | `4012557006` | 2026-12-29 02:49:47 | APP合单支付 > API列表 |
| 148 | [关闭合单订单](pages/4012577452.md) | `4012577452` | 2026-12-30 03:43:59 | APP合单支付 > API列表 |
| 149 | [合单订单支付成功回调通知](pages/4012158598.md) | `4012158598` | 2025-01-14 02:40:06 | APP合单支付 > API列表 |
| 150 | [退款申请](pages/4012556524.md) | `4012556524` | 2026-12-30 03:29:38 | APP合单支付 > API列表 |
| 151 | [查询单笔退款（通过商户退款单号）](pages/4012556587.md) | `4012556587` | 2026-12-30 02:32:08 | APP合单支付 > API列表 |
| 152 | [发起异常退款](pages/4013420988.md) | `4013420988` | 2026-12-30 02:34:14 | APP合单支付 > API列表 |
| 153 | [退款结果回调通知](pages/4012085921.md) | `4012085921` | 2025-01-08 03:00:22 | APP合单支付 > API列表 |
| 154 | [申请交易账单](pages/4012556692.md) | `4012556692` | 2025-01-10 01:36:34 | APP合单支付 > API列表 |
| 155 | [申请资金账单](pages/4012556748.md) | `4012556748` | 2025-01-09 03:34:15 | APP合单支付 > API列表 |
| 156 | [下载账单](pages/4012085923.md) | `4012085923` | 2024-12-18 07:42:23 | APP合单支付 > API列表 |
| 157 | [开发集成接入用例](pages/4061594142.md) | `4061594142` | 2026-12-01 08:47:17 | APP合单支付 > 附录 |
| 158 | [产品介绍](pages/4013421104.md) | `4013421104` | 2025-08-06 01:36:48 | H5合单支付 |
| 159 | [开发接入准备](pages/4015764448.md) | `4015764448` | 2026-10-19 06:20:31 | H5合单支付 |
| 160 | [开发指引](pages/4012078230.md) | `4012078230` | 2026-06-09 09:47:00 | H5合单支付 |
| 161 | [接入易错点](pages/4054257692.md) | `4054257692` | 2026-10-30 13:13:32 | H5合单支付 |
| 162 | [常见问题](pages/4013421196.md) | `4013421196` | 2025-08-06 01:36:48 | H5合单支付 |
| 163 | [H5合单下单](pages/4012556961.md) | `4012556961` | 2026-12-30 03:28:42 | H5合单支付 > API列表 |
| 164 | [H5调起支付](pages/4012266131.md) | `4012266131` | 2025-01-09 03:20:15 | H5合单支付 > API列表 |
| 165 | [查询合单订单](pages/4013421126.md) | `4013421126` | 2026-12-29 02:49:47 | H5合单支付 > API列表 |
| 166 | [关闭合单订单](pages/4013421130.md) | `4013421130` | 2026-12-30 03:43:59 | H5合单支付 > API列表 |
| 167 | [合单订单支付成功回调通知](pages/4013421143.md) | `4013421143` | 2025-01-14 02:40:06 | H5合单支付 > API列表 |
| 168 | [退款申请](pages/4013421148.md) | `4013421148` | 2026-12-30 03:29:38 | H5合单支付 > API列表 |
| 169 | [查询单笔退款（通过商户退款单号）](pages/4013421156.md) | `4013421156` | 2026-12-30 02:32:08 | H5合单支付 > API列表 |
| 170 | [发起异常退款](pages/4013421164.md) | `4013421164` | 2026-12-30 02:34:14 | H5合单支付 > API列表 |
| 171 | [退款结果回调通知](pages/4013421172.md) | `4013421172` | 2025-01-09 03:20:06 | H5合单支付 > API列表 |
| 172 | [申请交易账单](pages/4013421176.md) | `4013421176` | 2025-01-09 03:20:05 | H5合单支付 > API列表 |
| 173 | [申请资金账单](pages/4013421185.md) | `4013421185` | 2025-01-09 03:20:04 | H5合单支付 > API列表 |
| 174 | [下载账单](pages/4013421189.md) | `4013421189` | 2025-01-09 03:20:03 | H5合单支付 > API列表 |
| 175 | [开发集成接入用例](pages/4061594145.md) | `4061594145` | 2026-12-01 08:47:17 | H5合单支付 > 附录 |
| 176 | [产品介绍](pages/4012077545.md) | `4012077545` | 2025-08-06 01:36:44 | Native合单支付 |
| 177 | [开发接入准备](pages/4015764779.md) | `4015764779` | 2026-10-19 06:20:28 | Native合单支付 |
| 178 | [开发指引](pages/4012078926.md) | `4012078926` | 2026-06-09 09:46:57 | Native合单支付 |
| 179 | [常见问题](pages/4013421369.md) | `4013421369` | 2026-05-20 09:55:27 | Native合单支付 |
| 180 | [Native合单下单](pages/4012556982.md) | `4012556982` | 2026-12-30 03:43:59 | Native合单支付 > API列表 |
| 181 | [Native调起支付](pages/4012266088.md) | `4012266088` | 2025-03-21 07:38:03 | Native合单支付 > API列表 |
| 182 | [查询合单订单](pages/4013421316.md) | `4013421316` | 2026-12-29 02:49:47 | Native合单支付 > API列表 |
| 183 | [关闭合单订单](pages/4013421330.md) | `4013421330` | 2026-12-30 03:43:59 | Native合单支付 > API列表 |
| 184 | [合单订单支付成功回调通知](pages/4013421336.md) | `4013421336` | 2025-01-14 02:40:06 | Native合单支付 > API列表 |
| 185 | [退款申请](pages/4013421340.md) | `4013421340` | 2026-12-30 03:29:38 | Native合单支付 > API列表 |
| 186 | [查询单笔退款（按商户退款单号）](pages/4013421346.md) | `4013421346` | 2026-12-30 02:32:08 | Native合单支付 > API列表 |
| 187 | [发起异常退款](pages/4013421352.md) | `4013421352` | 2026-12-30 02:34:14 | Native合单支付 > API列表 |
| 188 | [退款结果回调通知](pages/4013421356.md) | `4013421356` | 2025-01-09 03:19:31 | Native合单支付 > API列表 |
| 189 | [申请交易账单](pages/4013421361.md) | `4013421361` | 2025-01-09 03:19:29 | Native合单支付 > API列表 |
| 190 | [申请资金账单](pages/4013421365.md) | `4013421365` | 2025-01-09 03:19:28 | Native合单支付 > API列表 |
| 191 | [下载账单](pages/4013421368.md) | `4013421368` | 2025-01-09 03:19:37 | Native合单支付 > API列表 |
| 192 | [开发集成接入用例](pages/4061594149.md) | `4061594149` | 2026-12-01 08:47:17 | Native合单支付 > 附录 |
| 193 | [产品介绍](pages/4012077589.md) | `4012077589` | 2025-08-06 01:36:42 | 小程序合单支付 |
| 194 | [开发接入准备](pages/4015765029.md) | `4015765029` | 2026-10-19 06:19:58 | 小程序合单支付 |
| 195 | [开发指引](pages/4012079115.md) | `4012079115` | 2026-06-09 09:46:54 | 小程序合单支付 |
| 196 | [接入易错点](pages/4054257697.md) | `4054257697` | 2026-10-30 13:11:16 | 小程序合单支付 |
| 197 | [常见问题](pages/4013421468.md) | `4013421468` | 2026-05-20 09:57:11 | 小程序合单支付 |
| 198 | [小程序合单下单](pages/4012556931.md) | `4012556931` | 2026-12-30 03:27:40 | 小程序合单支付 > API列表 |
| 199 | [小程序调起支付](pages/4012266109.md) | `4012266109` | 2025-01-09 03:27:32 | 小程序合单支付 > API列表 |
| 200 | [查询合单订单](pages/4013421401.md) | `4013421401` | 2026-12-29 02:49:47 | 小程序合单支付 > API列表 |
| 201 | [关闭合单订单](pages/4013421404.md) | `4013421404` | 2026-12-30 03:43:59 | 小程序合单支付 > API列表 |
| 202 | [合单订单支付成功回调通知](pages/4013421407.md) | `4013421407` | 2025-01-14 02:40:06 | 小程序合单支付 > API列表 |
| 203 | [退款申请](pages/4013421410.md) | `4013421410` | 2026-12-30 03:29:38 | 小程序合单支付 > API列表 |
| 204 | [查询单笔退款（通过商户退款单号）](pages/4013421421.md) | `4013421421` | 2026-12-30 02:32:08 | 小程序合单支付 > API列表 |
| 205 | [发起异常退款](pages/4013421429.md) | `4013421429` | 2026-12-30 02:34:14 | 小程序合单支付 > API列表 |
| 206 | [退款结果回调通知](pages/4013421448.md) | `4013421448` | 2025-01-09 03:27:22 | 小程序合单支付 > API列表 |
| 207 | [申请交易账单](pages/4013421450.md) | `4013421450` | 2025-01-09 03:19:26 | 小程序合单支付 > API列表 |
| 208 | [申请资金账单](pages/4013421456.md) | `4013421456` | 2025-01-09 03:19:25 | 小程序合单支付 > API列表 |
| 209 | [下载账单](pages/4013421461.md) | `4013421461` | 2025-01-09 03:19:23 | 小程序合单支付 > API列表 |
| 210 | [开发集成接入用例](pages/4061594154.md) | `4061594154` | 2026-12-01 08:47:17 | 小程序合单支付 > 附录 |
| 211 | [产品介绍](pages/4035576700.md) | `4035576700` | 2026-08-27 07:42:28 | AI支付 |
| 212 | [开发接入准备](pages/4035576711.md) | `4035576711` | 2026-08-27 07:42:28 | AI支付 |
| 213 | [开发指引](pages/4035576716.md) | `4035576716` | 2026-09-01 02:01:16 | AI支付 |
| 214 | [常见问题](pages/4035576771.md) | `4035576771` | 2026-08-27 08:56:16 | AI支付 |
| 215 | [x402预下单](pages/4035576740.md) | `4035576740` | 2026-09-01 07:29:51 | AI支付 > API列表 |
| 216 | [产品介绍](pages/4016824672.md) | `4016824672` | 2026-06-08 09:46:23 | 医保支付 |
| 217 | [开发接入准备](pages/4016824684.md) | `4016824684` | 2026-06-11 09:17:26 | 医保支付 |
| 218 | [开发指引](pages/4016824681.md) | `4016824681` | 2026-10-22 06:50:36 | 医保支付 |
| 219 | [接入易错点](pages/4054257698.md) | `4054257698` | 2026-10-30 13:12:43 | 医保支付 |
| 220 | [医保自费混合收款下单](pages/4016781466.md) | `4016781466` | 2026-12-30 07:57:04 | 医保支付 > API列表 > 医保自费混合订单 |
| 221 | [使用医保自费混合订单号查看下单结果](pages/4016781479.md) | `4016781479` | 2025-12-04 08:22:16 | 医保支付 > API列表 > 医保自费混合订单 |
| 222 | [使用商户订单号查看下单结果](pages/4016781490.md) | `4016781490` | 2025-12-04 08:22:16 | 医保支付 > API列表 > 医保自费混合订单 |
| 223 | [小程序调起医保自费混合支付](pages/4016781545.md) | `4016781545` | 2025-12-04 08:23:06 | 医保支付 > API列表 > 医保自费混合订单 |
| 224 | [JSAPI调起医保自费混合支付](pages/4016781549.md) | `4016781549` | 2025-12-04 08:23:19 | 医保支付 > API列表 > 医保自费混合订单 |
| 225 | [医保混合收款成功通知](pages/4016781554.md) | `4016781554` | 2025-12-04 08:23:33 | 医保支付 > API列表 > 医保自费混合订单 |
| 226 | [医保退款通知](pages/4016781561.md) | `4016781561` | 2025-12-04 08:17:01 | 医保支付 > API列表 > 医保退款 |
| 227 | [报错排查指引](pages/4020401138.md) | `4020401138` | 2026-05-14 09:21:09 | 医保支付 > 常见问题 |
| 228 | [业务&接口规则类问题](pages/4017415831.md) | `4017415831` | 2026-05-14 09:21:10 | 医保支付 > 常见问题 |
| 229 | [申请医保支付权限](pages/4016824675.md) | `4016824675` | 2026-10-26 03:09:52 | 医保支付 > 附录 |
| 230 | [接入医保亲情付指引](pages/4016975471.md) | `4016975471` | 2026-05-20 03:23:51 | 医保支付 > 附录 |
| 231 | [UI规范与页面说明](pages/4021595091.md) | `4021595091` | 2026-06-08 09:46:28 | 医保支付 > 附录 |
| 232 | [测试及环境切换](pages/4021773498.md) | `4021773498` | 2026-06-11 08:58:20 | 医保支付 > 附录 |
| 233 | [开发集成接入用例](pages/4061594153.md) | `4061594153` | 2026-12-01 08:47:17 | 医保支付 > 附录 |
| 234 | [产品介绍](pages/4026275563.md) | `4026275563` | 2026-07-22 08:07:27 | 医保一码付 |
| 235 | [开发接入准备](pages/4026276029.md) | `4026276029` | 2026-07-22 08:13:57 | 医保一码付 |
| 236 | [开发指引](pages/4026276043.md) | `4026276043` | 2026-07-29 07:41:30 | 医保一码付 |
| 237 | [接入易错点](pages/4054257621.md) | `4054257621` | 2026-10-30 13:10:06 | 医保一码付 |
| 238 | [签约入口说明](pages/4026379305.md) | `4026379305` | 2026-07-29 07:26:20 | 医保一码付 > 附录 |
| 239 | [申请一码付权限](pages/4026292912.md) | `4026292912` | 2026-07-22 08:48:05 | 医保一码付 > 附录 |
| 240 | [测试信息准备和验收注意事项](pages/4026303367.md) | `4026303367` | 2026-07-22 08:47:51 | 医保一码付 > 附录 |
| 241 | [产品介绍](pages/4013071001.md) | `4013071001` | 2025-06-27 09:49:14 | 订单退款 |
| 242 | [开发指引](pages/4013071031.md) | `4013071031` | 2026-11-27 06:42:44 | 订单退款 |
| 243 | [接入易错点](pages/4054257701.md) | `4054257701` | 2026-10-30 13:09:40 | 订单退款 |
| 244 | [常见问题](pages/4013071200.md) | `4013071200` | 2026-08-05 09:21:08 | 订单退款 |
| 245 | [业务示例代码](pages/4015217336.md) | `4015217336` | 2026-10-23 03:48:00 | 订单退款 |
| 246 | [申请退款](pages/4013071036.md) | `4013071036` | 2026-12-30 03:29:38 | 订单退款 > API列表 |
| 247 | [查询单笔退款（通过商户退款单号）](pages/4013071041.md) | `4013071041` | 2026-12-30 02:32:08 | 订单退款 > API列表 |
| 248 | [发起异常退款](pages/4013071193.md) | `4013071193` | 2026-12-30 02:34:14 | 订单退款 > API列表 |
| 249 | [退款结果通知](pages/4013071196.md) | `4013071196` | 2025-01-02 08:01:31 | 订单退款 > API列表 |
| 250 | [微信支付退款最佳实践](pages/4014959631.md) | `4014959631` | 2026-06-10 07:28:35 | 订单退款 > 附录 |
| 251 | [开发集成接入用例](pages/4061594156.md) | `4061594156` | 2026-12-01 08:47:17 | 订单退款 > 附录 |
| 252 | [产品介绍](pages/4013071215.md) | `4013071215` | 2025-04-24 04:25:36 | 下载账单 |
| 253 | [开发指引](pages/4013071218.md) | `4013071218` | 2026-10-13 13:03:31 | 下载账单 |
| 254 | [业务示例代码](pages/4015945131.md) | `4015945131` | 2025-12-03 04:00:41 | 下载账单 |
| 255 | [接入易错点](pages/4054257699.md) | `4054257699` | 2026-10-30 14:14:41 | 下载账单 |
| 256 | [常见问题](pages/4013071254.md) | `4013071254` | 2026-05-19 07:37:47 | 下载账单 |
| 257 | [申请交易账单](pages/4013071227.md) | `4013071227` | 2025-01-10 01:36:34 | 下载账单 > API列表 |
| 258 | [申请资金账单](pages/4013071235.md) | `4013071235` | 2025-01-09 03:34:15 | 下载账单 > API列表 |
| 259 | [下载账单](pages/4013071238.md) | `4013071238` | 2024-11-25 10:02:55 | 下载账单 > API列表 |
| 260 | [交易账单详细说明](pages/4013071246.md) | `4013071246` | 2026-01-16 03:52:29 | 下载账单 > 附录 |
| 261 | [资金账单详细说明](pages/4013071249.md) | `4013071249` | 2024-11-25 10:03:56 | 下载账单 > 附录 |
| 262 | [下载账单操作指引](pages/4013071252.md) | `4013071252` | 2024-11-25 10:03:53 | 下载账单 > 附录 |
| 263 | [开发集成接入用例](pages/4061594151.md) | `4061594151` | 2026-12-01 08:47:17 | 下载账单 > 附录 |
| 264 | [产品介绍](pages/4012067962.md) | `4012067962` | 2025-05-13 02:17:45 | 分账 |
| 265 | [开发接入准备](pages/4012067989.md) | `4012067989` | 2026-05-19 08:32:51 | 分账 |
| 266 | [开发指引](pages/4012068033.md) | `4012068033` | 2026-06-09 07:58:27 | 分账 |
| 267 | [接入易错点](pages/4054257702.md) | `4054257702` | 2026-10-30 13:07:26 | 分账 |
| 268 | [常见问题](pages/4014547102.md) | `4014547102` | 2026-08-05 06:11:11 | 分账 |
| 269 | [请求分账](pages/4012524936.md) | `4012524936` | 2025-09-29 01:57:06 | 分账 > API列表 |
| 270 | [查询分账结果](pages/4012525210.md) | `4012525210` | 2025-09-29 02:00:15 | 分账 > API列表 |
| 271 | [请求分账回退](pages/4012525287.md) | `4012525287` | 2025-09-29 04:02:15 | 分账 > API列表 |
| 272 | [查询分账回退结果](pages/4012526279.md) | `4012526279` | 2025-09-29 03:55:30 | 分账 > API列表 |
| 273 | [解冻剩余资金](pages/4012526374.md) | `4012526374` | 2025-09-29 03:55:05 | 分账 > API列表 |
| 274 | [查询剩余待分金额](pages/4012457939.md) | `4012457939` | 2025-09-29 03:54:33 | 分账 > API列表 |
| 275 | [添加分账接收方](pages/4012528995.md) | `4012528995` | 2025-09-29 03:53:57 | 分账 > API列表 |
| 276 | [删除分账接收方](pages/4012529590.md) | `4012529590` | 2025-09-29 03:52:35 | 分账 > API列表 |
| 277 | [分账动态通知](pages/4012289679.md) | `4012289679` | 2025-02-19 03:56:03 | 分账 > API列表 |
| 278 | [申请分账账单](pages/4012529628.md) | `4012529628` | 2025-09-29 03:52:05 | 分账 > API列表 |
| 279 | [下载账单](pages/4012289690.md) | `4012289690` | 2024-12-18 03:02:33 | 分账 > API列表 |
| 280 | [分账失败处理指引](pages/4015505684.md) | `4015505684` | 2025-07-04 03:41:52 | 分账 > 附录 |
| 281 | [产品介绍](pages/4070001454.md) | `4070001454` | 2026-12-08 09:48:21 | 高速手机+免密支付 |
| 282 | [开发接入准备](pages/4070001464.md) | `4070001464` | 2026-12-16 09:40:43 | 高速手机+免密支付 |
| 283 | [开发指引](pages/4070001490.md) | `4070001490` | 2026-12-17 08:03:39 | 高速手机+免密支付 |
| 284 | [预签约](pages/4070039012.md) | `4070039012` | 2026-12-17 03:14:49 | 高速手机+免密支付 > API列表 |
| 285 | [通过签约协议号查询签约信息](pages/4070039016.md) | `4070039016` | 2026-12-17 02:27:43 | 高速手机+免密支付 > API列表 |
| 286 | [通过商户签约号查询签约信息](pages/4070039034.md) | `4070039034` | 2026-12-17 02:27:43 | 高速手机+免密支付 > API列表 |
| 287 | [解约](pages/4070039052.md) | `4070039052` | 2026-12-14 13:02:05 | 高速手机+免密支付 > API列表 |
| 288 | [签解约通知](pages/4070042543.md) | `4070042543` | 2026-12-17 10:07:35 | 高速手机+免密支付 > API列表 |
| 289 | [创建代扣订单](pages/4070039068.md) | `4070039068` | 2026-12-16 11:56:53 | 高速手机+免密支付 > API列表 |
| 290 | [支付结果通知](pages/4070042569.md) | `4070042569` | 2026-12-17 08:05:22 | 高速手机+免密支付 > API列表 |
| 291 | [查询订单详情](pages/4070042584.md) | `4070042584` | 2026-12-16 11:56:54 | 高速手机+免密支付 > API列表 |
| 292 | [拉起签约小程序](pages/4071038582.md) | `4071038582` | 2026-12-10 02:26:46 | 高速手机+免密支付 > API列表 |
| 293 | [申请退款](pages/4071039135.md) | `4071039135` | 2026-12-30 03:29:38 | 高速手机+免密支付 > API列表 |
| 294 | [查询退款](pages/4071039243.md) | `4071039243` | 2026-12-30 02:32:08 | 高速手机+免密支付 > API列表 |
| 295 | [退款回调](pages/4071039297.md) | `4071039297` | 2026-12-10 02:26:46 | 高速手机+免密支付 > API列表 |
| 296 | [产品介绍](pages/4012711988.md) | `4012711988` | 2026-08-07 02:45:50 | 商家转账 |
| 297 | [开发接入准备](pages/4013740645.md) | `4013740645` | 2026-06-01 03:29:49 | 商家转账 |
| 298 | [开发指引](pages/4012715211.md) | `4012715211` | 2026-10-20 02:32:12 | 商家转账 |
| 299 | [业务示例代码](pages/4018940876.md) | `4018940876` | 2026-04-23 09:22:55 | 商家转账 |
| 300 | [接入易错点](pages/4054257704.md) | `4054257704` | 2026-10-30 13:06:54 | 商家转账 |
| 301 | [常见问题](pages/4013778940.md) | `4013778940` | 2026-08-05 06:11:24 | 商家转账 |
| 302 | [发起转账](pages/4012716434.md) | `4012716434` | 2026-12-25 02:39:21 | 商家转账 > API列表 > 发起转账 |
| 303 | [JSAPI调起用户确认收款](pages/4012716430.md) | `4012716430` | 2025-03-07 08:37:28 | 商家转账 > API列表 > 发起转账 |
| 304 | [撤销转账](pages/4012716458.md) | `4012716458` | 2025-03-18 03:21:03 | 商家转账 > API列表 > 发起转账 |
| 305 | [商户单号查询转账单](pages/4012716437.md) | `4012716437` | 2025-03-21 02:52:25 | 商家转账 > API列表 > 发起转账 |
| 306 | [微信单号查询转账单](pages/4012716457.md) | `4012716457` | 2025-03-21 02:52:21 | 商家转账 > API列表 > 发起转账 |
| 307 | [商家转账回调通知](pages/4012712115.md) | `4012712115` | 2025-03-07 10:05:02 | 商家转账 > API列表 > 发起转账 |
| 308 | [APP调起用户确认收款-Android](pages/4012719576.md) | `4012719576` | 2025-03-07 08:37:15 | 商家转账 > API列表 > 发起转账 > APP调起用户确认收款 |
| 309 | [APP调起用户确认收款-iOS](pages/4012719578.md) | `4012719578` | 2025-03-07 08:37:06 | 商家转账 > API列表 > 发起转账 > APP调起用户确认收款 |
| 310 | [APP调起用户确认收款-鸿蒙](pages/4019670774.md) | `4019670774` | 2026-04-14 08:28:51 | 商家转账 > API列表 > 发起转账 > APP调起用户确认收款 |
| 311 | [商户单号申请电子回单](pages/4012716452.md) | `4012716452` | 2025-03-21 02:51:55 | 商家转账 > API列表 > 获取电子回单 |
| 312 | [商户单号查询电子回单](pages/4012716436.md) | `4012716436` | 2025-03-21 02:52:17 | 商家转账 > API列表 > 获取电子回单 |
| 313 | [微信单号申请电子回单](pages/4012716456.md) | `4012716456` | 2025-03-21 02:50:21 | 商家转账 > API列表 > 获取电子回单 |
| 314 | [微信单号查询电子回单](pages/4012716455.md) | `4012716455` | 2025-03-21 02:47:21 | 商家转账 > API列表 > 获取电子回单 |
| 315 | [下载电子回单](pages/4013866774.md) | `4013866774` | 2025-03-10 07:43:13 | 商家转账 > API列表 > 获取电子回单 |
| 316 | [发起转账并完成免确认收款授权](pages/4014399293.md) | `4014399293` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 317 | [发起免确认收款授权](pages/4015901167.md) | `4015901167` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 318 | [JSAPI调起免确认收款授权](pages/4015930512.md) | `4015930512` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 319 | [商户单号查询授权结果](pages/4014399423.md) | `4014399423` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 320 | [用户授权后转账](pages/4014399371.md) | `4014399371` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 321 | [免确认收款授权结果通知](pages/4014512908.md) | `4014512908` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 322 | [商户单号查询转账单](pages/4024814206.md) | `4024814206` | 2026-11-06 03:54:44 | 商家转账 > API列表 > 用户授权免确认模式 |
| 323 | [微信单号查询转账单](pages/4024819515.md) | `4024819515` | 2026-11-06 03:55:56 | 商家转账 > API列表 > 用户授权免确认模式 |
| 324 | [解除免确认收款授权](pages/4015653811.md) | `4015653811` | 2026-05-08 02:09:53 | 商家转账 > API列表 > 用户授权免确认模式 |
| 325 | [Android](pages/4020320167.md) | `4020320167` | 2026-05-08 02:23:41 | 商家转账 > API列表 > 用户授权免确认模式 > APP调起用户免确认收款授权 |
| 326 | [iOS](pages/4020320150.md) | `4020320150` | 2026-05-08 02:10:18 | 商家转账 > API列表 > 用户授权免确认模式 > APP调起用户免确认收款授权 |
| 327 | [鸿蒙](pages/4020320137.md) | `4020320137` | 2026-05-08 02:10:04 | 商家转账 > API列表 > 用户授权免确认模式 > APP调起用户免确认收款授权 |
| 328 | [充值](pages/4013747269.md) | `4013747269` | 2025-04-15 02:42:45 | 商家转账 > 附录 |
| 329 | [设置接口安全IP](pages/4013751010.md) | `4013751010` | 2026-01-15 08:16:29 | 商家转账 > 附录 |
| 330 | [设置转账额度](pages/4013747667.md) | `4013747667` | 2026-05-08 02:58:10 | 商家转账 > 附录 |
| 331 | [获取账单和电子回单](pages/4013748430.md) | `4013748430` | 2025-02-26 11:48:22 | 商家转账 > 附录 |
| 332 | [订单失败原因说明](pages/4013774966.md) | `4013774966` | 2025-04-15 02:42:41 | 商家转账 > 附录 |
| 333 | [商家转账到零钱升级说明](pages/4015273741.md) | `4015273741` | 2026-08-12 08:16:31 | 商家转账 > 附录 |
| 334 | [现金营销](pages/4013774588.md) | `4013774588` | 2025-07-15 01:38:23 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 335 | [企业赔付](pages/4013774589.md) | `4013774589` | 2025-07-15 01:38:18 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 336 | [佣金报酬](pages/4013774590.md) | `4013774590` | 2025-07-15 01:38:22 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 337 | [采购货款](pages/4013774591.md) | `4013774591` | 2025-07-15 01:38:16 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 338 | [二手回收](pages/4013774592.md) | `4013774592` | 2025-07-15 01:38:21 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 339 | [公益补助](pages/4013774593.md) | `4013774593` | 2025-07-15 01:38:19 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 340 | [行政补贴](pages/4013774594.md) | `4013774594` | 2025-07-15 01:38:14 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 341 | [保险理赔](pages/4013774595.md) | `4013774595` | 2026-02-05 07:23:07 | 商家转账 > 附录 > 转账场景报备信息字段传参说明 |
| 342 | [产品介绍](pages/4012587050.md) | `4012587050` | 2024-12-09 09:50:51 | 微信支付分 |
| 343 | [开发接入准备](pages/4012587112.md) | `4012587112` | 2026-10-19 07:05:46 | 微信支付分 |
| 344 | [开发指引](pages/4012587166.md) | `4012587166` | 2026-10-19 07:07:24 | 微信支付分 |
| 345 | [接入易错点](pages/4054257620.md) | `4054257620` | 2026-10-30 13:08:16 | 微信支付分 |
| 346 | [常见问题](pages/4012587200.md) | `4012587200` | 2026-05-09 08:57:58 | 微信支付分 |
| 347 | [创建支付分订单](pages/4012587900.md) | `4012587900` | 2026-12-30 02:58:47 | 微信支付分 > API列表 |
| 348 | [查询支付分订单](pages/4012587902.md) | `4012587902` | 2026-12-25 07:16:55 | 微信支付分 > API列表 |
| 349 | [取消支付分订单](pages/4012587905.md) | `4012587905` | 2025-02-13 11:37:12 | 微信支付分 > API列表 |
| 350 | [JSAPI调起支付分确认订单页](pages/4012587945.md) | `4012587945` | 2024-11-21 08:08:28 | 微信支付分 > API列表 |
| 351 | [确认订单回调通知](pages/4012587953.md) | `4012587953` | 2024-12-10 09:27:47 | 微信支付分 > API列表 |
| 352 | [完结支付分订单](pages/4012587955.md) | `4012587955` | 2026-12-25 02:28:03 | 微信支付分 > API列表 |
| 353 | [修改订单金额](pages/4012587957.md) | `4012587957` | 2026-12-25 07:18:34 | 微信支付分 > API列表 |
| 354 | [支付成功回调通知](pages/4012587960.md) | `4012587960` | 2025-09-15 08:16:57 | 微信支付分 > API列表 |
| 355 | [同步订单状态](pages/4012587962.md) | `4012587962` | 2026-12-25 07:17:59 | 微信支付分 > API列表 |
| 356 | [申请退款](pages/4012587971.md) | `4012587971` | 2026-12-30 04:14:11 | 微信支付分 > API列表 |
| 357 | [查询退款](pages/4012587973.md) | `4012587973` | 2026-12-30 03:49:11 | 微信支付分 > API列表 |
| 358 | [退款结果通知](pages/4012587976.md) | `4012587976` | 2024-12-10 09:27:50 | 微信支付分 > API列表 |
| 359 | [JSAPI调起支付分订单详情页](pages/4012587983.md) | `4012587983` | 2024-11-14 08:11:51 | 微信支付分 > API列表 |
| 360 | [Android](pages/4012587909.md) | `4012587909` | 2024-11-14 08:12:02 | 微信支付分 > API列表 > APP调起支付分确认订单页 |
| 361 | [iOS](pages/4012596359.md) | `4012596359` | 2024-11-14 08:12:00 | 微信支付分 > API列表 > APP调起支付分确认订单页 |
| 362 | [鸿蒙](pages/4015271805.md) | `4015271805` | 2025-06-18 07:09:37 | 微信支付分 > API列表 > APP调起支付分确认订单页 |
| 363 | [wx.openBusinessView](pages/4012587949.md) | `4012587949` | 2025-03-05 03:45:12 | 微信支付分 > API列表 > 小程序调起支付分确认订单页 |
| 364 | [wx.navigateToMiniProgram（停止新增）](pages/4012596395.md) | `4012596395` | 2025-03-05 03:45:33 | 微信支付分 > API列表 > 小程序调起支付分确认订单页 |
| 365 | [Android](pages/4012587980.md) | `4012587980` | 2024-11-14 08:11:56 | 微信支付分 > API列表 > APP调起支付分订单详情页 |
| 366 | [iOS](pages/4012596423.md) | `4012596423` | 2024-11-14 08:11:55 | 微信支付分 > API列表 > APP调起支付分订单详情页 |
| 367 | [鸿蒙](pages/4015271812.md) | `4015271812` | 2025-06-18 07:09:34 | 微信支付分 > API列表 > APP调起支付分订单详情页 |
| 368 | [wx.openBusinessView](pages/4012587984.md) | `4012587984` | 2024-11-14 08:11:54 | 微信支付分 > API列表 > 小程序调起支付分订单详情页 |
| 369 | [wx.navigateToMiniProgram（停止新增）](pages/4012596449.md) | `4012596449` | 2024-11-14 08:11:53 | 微信支付分 > API列表 > 小程序调起支付分订单详情页 |
| 370 | [支付分合作品牌线上应用规范](pages/4012587220.md) | `4012587220` | 2025-03-21 07:48:14 | 微信支付分 > 附录 |
| 371 | [支付分权限申请邮件模板](pages/4012587233.md) | `4012587233` | 2024-09-25 02:00:56 | 微信支付分 > 附录 |
| 372 | [测试微信号配置指引](pages/4012587248.md) | `4012587248` | 2024-10-10 07:51:05 | 微信支付分 > 附录 |
| 373 | [微信支付分权限类问题排查指南](pages/4018398339.md) | `4018398339` | 2026-03-09 09:24:11 | 微信支付分 > 附录 |
| 374 | [开发集成接入用例](pages/4061594157.md) | `4061594157` | 2026-12-01 08:47:17 | 微信支付分 > 附录 |
| 375 | [二轮电动车充电桩](pages/4012587259.md) | `4012587259` | 2024-12-09 09:50:39 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 376 | [充电宝](pages/4012587281.md) | `4012587281` | 2024-12-09 09:50:36 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 377 | [共享单车](pages/4012587294.md) | `4012587294` | 2024-12-09 09:50:33 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 378 | [快递行业](pages/4012587304.md) | `4012587304` | 2024-12-09 09:50:31 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 379 | [智慧零售(无人设备)](pages/4012587317.md) | `4012587317` | 2026-08-20 10:20:23 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 380 | [汽车充电桩](pages/4012587347.md) | `4012587347` | 2024-12-09 10:14:12 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 381 | [汽车租赁](pages/4012587354.md) | `4012587354` | 2024-12-09 09:50:24 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 382 | [酒店行业](pages/4012587370.md) | `4012587370` | 2024-12-09 09:50:22 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 383 | [产品介绍](pages/4012077223.md) | `4012077223` | 2026-06-12 09:46:26 | 微信支付分停车服务 |
| 384 | [开发接入准备](pages/4012077356.md) | `4012077356` | 2026-06-12 09:46:10 | 微信支付分停车服务 |
| 385 | [开发指引](pages/4012077649.md) | `4012077649` | 2026-10-19 08:12:24 | 微信支付分停车服务 |
| 386 | [接入易错点](pages/4054257703.md) | `4054257703` | 2026-10-30 13:06:28 | 微信支付分停车服务 |
| 387 | [常见问题](pages/4016183517.md) | `4016183517` | 2025-12-12 02:17:07 | 微信支付分停车服务 |
| 388 | [创建停车入场](pages/4012533937.md) | `4012533937` | 2025-02-21 08:25:25 | 微信支付分停车服务 > API列表 > 停车入场 |
| 389 | [停车入场状态变更通知](pages/4012284177.md) | `4012284177` | 2025-02-20 06:14:47 | 微信支付分停车服务 > API列表 > 停车入场 |
| 390 | [查询车牌服务开通信息](pages/4012534043.md) | `4012534043` | 2025-02-21 08:24:47 | 微信支付分停车服务 > API列表 > 服务 |
| 391 | [小程序调起支付分停车服务开通页](pages/4012284186.md) | `4012284186` | 2025-01-14 03:08:49 | 微信支付分停车服务 > API列表 > 服务 |
| 392 | [H5调起微信支付分停车服务开通页](pages/4012284235.md) | `4012284235` | 2024-09-19 07:11:40 | 微信支付分停车服务 > API列表 > 服务 |
| 393 | [App拉起微信支付分停车服务开通页](pages/4012284257.md) | `4012284257` | 2024-09-19 07:11:40 | 微信支付分停车服务 > API列表 > 服务 |
| 394 | [查询订单](pages/4012534308.md) | `4012534308` | 2025-02-21 08:27:22 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 395 | [扣费受理](pages/4012534352.md) | `4012534352` | 2025-03-11 03:04:13 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 396 | [订单支付结果通知](pages/4012284311.md) | `4012284311` | 2025-02-19 03:53:52 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 397 | [微信垫资还款](pages/4012284369.md) | `4012284369` | 2024-08-14 07:16:13 | 微信支付分停车服务 > API列表 > 还款 |
| 398 | [退款申请](pages/4012557131.md) | `4012557131` | 2026-12-30 03:29:38 | 微信支付分停车服务 > API列表 > 退款 |
| 399 | [退款结果通知](pages/4012083103.md) | `4012083103` | 2025-02-19 03:54:15 | 微信支付分停车服务 > API列表 > 退款 |
| 400 | [查询单笔退款（通过商户退款单号）](pages/4012557161.md) | `4012557161` | 2026-12-30 02:32:08 | 微信支付分停车服务 > API列表 > 退款 |
| 401 | [开发集成接入用例](pages/4061594158.md) | `4061594158` | 2026-12-01 08:47:17 | 微信支付分停车服务 > 附录 |
| 402 | [现金红包（V2）](pages/4012647471.md) | `4012647471` | 2025-04-25 08:11:06 | 现金红包（V2） |
| 403 | [产品介绍](pages/4012084079.md) | `4012084079` | 2025-10-14 07:17:46 | 代金券 |
| 404 | [开发接入准备](pages/4012084133.md) | `4012084133` | 2026-05-19 08:07:01 | 代金券 |
| 405 | [开发指引](pages/4012084207.md) | `4012084207` | 2026-10-26 06:34:10 | 代金券 |
| 406 | [接入易错点](pages/4055251396.md) | `4055251396` | 2026-11-03 01:37:02 | 代金券 |
| 407 | [常见问题](pages/4015880636.md) | `4015880636` | 2025-10-14 06:41:01 | 代金券 |
| 408 | [业务示例代码](pages/4015894256.md) | `4015894256` | 2026-05-19 08:07:01 | 代金券 |
| 409 | [核销事件回调通知](pages/4012285250.md) | `4012285250` | 2025-02-19 03:51:54 | 代金券 > API列表 |
| 410 | [图片上传（营销专用）](pages/4012557233.md) | `4012557233` | 2024-09-14 09:09:45 | 代金券 > API列表 |
| 411 | [创建代金券批次](pages/4012534633.md) | `4012534633` | 2024-10-31 03:59:23 | 代金券 > API列表 > 批次 |
| 412 | [激活代金券批次](pages/4012460137.md) | `4012460137` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 413 | [暂停代金券批次](pages/4012460305.md) | `4012460305` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 414 | [重启代金券批次](pages/4012460411.md) | `4012460411` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 415 | [条件查询批次列表](pages/4012460489.md) | `4012460489` | 2025-03-25 08:44:54 | 代金券 > API列表 > 批次 |
| 416 | [查询批次详情](pages/4012460564.md) | `4012460564` | 2025-03-25 08:44:53 | 代金券 > API列表 > 批次 |
| 417 | [查询代金券可用商户](pages/4012463358.md) | `4012463358` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 418 | [查询代金券可用单品](pages/4012463442.md) | `4012463442` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 419 | [下载批次退款明细](pages/4012463523.md) | `4012463523` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 420 | [下载批次核销明细](pages/4012463585.md) | `4012463585` | 2024-09-19 11:44:13 | 代金券 > API列表 > 批次 |
| 421 | [根据商户号查用户的券](pages/4012534690.md) | `4012534690` | 2024-09-19 13:18:56 | 代金券 > API列表 > 券 |
| 422 | [发放指定批次的代金券](pages/4012463767.md) | `4012463767` | 2024-09-19 13:18:56 | 代金券 > API列表 > 券 |
| 423 | [查询代金券详情](pages/4012486942.md) | `4012486942` | 2024-09-19 13:18:56 | 代金券 > API列表 > 券 |
| 424 | [查询代金券消息通知地址](pages/4012464070.md) | `4012464070` | 2026-12-28 03:19:42 | 代金券 > API列表 > 消息通知地址 |
| 425 | [设置代金券消息通知地址](pages/4012464198.md) | `4012464198` | 2026-12-28 03:19:11 | 代金券 > API列表 > 消息通知地址 |
| 426 | [产品介绍](pages/4012063104.md) | `4012063104` | 2024-07-23 07:30:20 | 委托营销 |
| 427 | [开发接入准备](pages/4012063130.md) | `4012063130` | 2026-05-19 08:10:42 | 委托营销 |
| 428 | [开发指引](pages/4012063233.md) | `4012063233` | 2026-10-19 08:26:15 | 委托营销 |
| 429 | [建立合作关系](pages/4012380498.md) | `4012380498` | 2026-12-28 02:50:07 | 委托营销 > API列表 |
| 430 | [查询合作关系列表](pages/4012380536.md) | `4012380536` | 2024-09-02 03:15:51 | 委托营销 > API列表 |
| 431 | [产品介绍](pages/4012064295.md) | `4012064295` | 2025-11-11 11:19:33 | 支付有礼 |
| 432 | [开发接入准备](pages/4012064330.md) | `4012064330` | 2026-05-19 08:10:58 | 支付有礼 |
| 433 | [开发指引](pages/4012064366.md) | `4012064366` | 2026-06-09 07:59:01 | 支付有礼 |
| 434 | [图片上传（营销专用）](pages/4012557248.md) | `4012557248` | 2024-09-20 02:59:58 | 支付有礼 > API列表 |
| 435 | [创建全场满额送活动](pages/4012487898.md) | `4012487898` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 436 | [获取活动详情接口](pages/4012487971.md) | `4012487971` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 437 | [获取活动发券商户号](pages/4012466149.md) | `4012466149` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 438 | [获取活动指定商品列表](pages/4012466448.md) | `4012466448` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 439 | [终止活动](pages/4012466523.md) | `4012466523` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 440 | [新增活动发券商户号](pages/4012466671.md) | `4012466671` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 441 | [获取支付有礼活动列表](pages/4012489126.md) | `4012489126` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 442 | [删除活动发券商户号](pages/4012466787.md) | `4012466787` | 2024-09-02 08:05:47 | 支付有礼 > API列表 > 支付有礼活动 |
| 443 | [产品介绍](pages/4012064617.md) | `4012064617` | 2025-03-21 10:25:03 | 小程序发券插件 |
| 444 | [开发接入准备](pages/4012064734.md) | `4012064734` | 2026-05-19 08:11:14 | 小程序发券插件 |
| 445 | [接入易错点](pages/4054257707.md) | `4054257707` | 2026-10-30 13:02:00 | 小程序发券插件 |
| 446 | [小程序发券插件](pages/4012285674.md) | `4012285674` | 2025-02-19 02:33:35 | 小程序发券插件 > API列表 |
| 447 | [产品介绍](pages/4012067873.md) | `4012067873` | 2025-03-21 07:44:35 | H5发券 |
| 448 | [开发接入准备](pages/4012067883.md) | `4012067883` | 2026-05-19 08:11:29 | H5发券 |
| 449 | [H5发券](pages/4012285783.md) | `4012285783` | 2025-03-21 07:38:14 | H5发券 > API列表 |
| 450 | [产品介绍](pages/4012068030.md) | `4012068030` | 2025-03-21 07:44:27 | 智慧商圈 |
| 451 | [开发接入准备](pages/4012068068.md) | `4012068068` | 2026-07-06 03:47:46 | 智慧商圈 |
| 452 | [开发指引](pages/4012068086.md) | `4012068086` | 2026-06-09 07:59:00 | 智慧商圈 |
| 453 | [接入易错点](pages/4054257708.md) | `4054257708` | 2026-10-30 13:02:45 | 智慧商圈 |
| 454 | [常见问题](pages/4016111728.md) | `4016111728` | 2026-08-07 08:09:07 | 智慧商圈 |
| 455 | [商圈会员积分服务授权结果通知](pages/4012285836.md) | `4012285836` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 456 | [商圈会员场内支付结果通知](pages/4012285856.md) | `4012285856` | 2026-12-01 03:38:04 | 智慧商圈 > API列表 |
| 457 | [商圈会员积分同步](pages/4012534698.md) | `4012534698` | 2024-09-20 09:22:16 | 智慧商圈 > API列表 |
| 458 | [商圈会员场内退款结果通知](pages/4012285869.md) | `4012285869` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 459 | [商圈会员积分服务授权查询](pages/4012534848.md) | `4012534848` | 2024-09-20 09:22:16 | 智慧商圈 > API列表 |
| 460 | [商圈会员待积分状态查询](pages/4012534994.md) | `4012534994` | 2024-11-27 07:20:28 | 智慧商圈 > API列表 |
| 461 | [商圈会员停车状态同步](pages/4012535502.md) | `4012535502` | 2024-11-27 07:19:43 | 智慧商圈 > API列表 |
| 462 | [开发集成接入用例](pages/4061594159.md) | `4061594159` | 2026-12-01 08:47:17 | 智慧商圈 > 附录 |
| 463 | [产品介绍](pages/4012061135.md) | `4012061135` | 2026-10-22 12:18:29 | 支付即服务 |
| 464 | [开发接入准备](pages/4012061536.md) | `4012061536` | 2026-05-19 08:12:18 | 支付即服务 |
| 465 | [开发指引](pages/4012062997.md) | `4012062997` | 2026-06-09 07:58:58 | 支付即服务 |
| 466 | [常见问题](pages/4016913581.md) | `4016913581` | 2025-12-19 02:14:30 | 支付即服务 |
| 467 | [服务人员查询](pages/4012535123.md) | `4012535123` | 2025-01-08 09:32:31 | 支付即服务 > API列表 |
| 468 | [服务人员注册](pages/4012535138.md) | `4012535138` | 2025-01-09 03:10:17 | 支付即服务 > API列表 |
| 469 | [服务人员更新](pages/4012535160.md) | `4012535160` | 2025-01-09 03:10:19 | 支付即服务 > API列表 |
| 470 | [服务人员分配](pages/4012535161.md) | `4012535161` | 2024-09-20 11:27:00 | 支付即服务 > API列表 |
| 471 | [服务人员称谓申请指引](pages/4012064662.md) | `4012064662` | 2024-07-22 09:19:24 | 支付即服务 > 附录 |
| 472 | [免开发版本操作指引](pages/4012064678.md) | `4012064678` | 2024-09-20 11:37:23 | 支付即服务 > 附录 |
| 473 | [个人微信服务人员注册](pages/4012064695.md) | `4012064695` | 2024-08-01 08:27:41 | 支付即服务 > 附录 |
| 474 | [清关报关（V2）](pages/4012647500.md) | `4012647500` | 2025-04-25 07:53:32 | 清关报关（V2） |
| 475 | [产品介绍](pages/4012068466.md) | `4012068466` | 2025-08-25 10:00:06 | 消费者投诉2.0 |
| 476 | [开发接入准备](pages/4012068478.md) | `4012068478` | 2026-05-19 08:33:15 | 消费者投诉2.0 |
| 477 | [开发指引](pages/4012068499.md) | `4012068499` | 2026-10-20 03:51:02 | 消费者投诉2.0 |
| 478 | [业务示例代码](pages/4015821404.md) | `4015821404` | 2026-10-21 08:12:12 | 消费者投诉2.0 |
| 479 | [接入易错点](pages/4054257710.md) | `4054257710` | 2026-10-30 14:13:47 | 消费者投诉2.0 |
| 480 | [常见问题](pages/4016111664.md) | `4016111664` | 2026-11-05 09:31:22 | 消费者投诉2.0 |
| 481 | [查询投诉单列表](pages/4012533431.md) | `4012533431` | 2025-08-28 02:44:02 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 482 | [查询投诉单详情](pages/4012533436.md) | `4012533436` | 2025-08-28 02:43:38 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 483 | [查询投诉单协商历史](pages/4012533439.md) | `4012533439` | 2025-08-28 02:43:34 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 484 | [投诉通知回调](pages/4012289719.md) | `4012289719` | 2025-02-19 03:56:03 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 485 | [创建投诉通知回调地址](pages/4012458679.md) | `4012458679` | 2025-08-28 02:43:18 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 486 | [查询投诉通知回调地址](pages/4012459014.md) | `4012459014` | 2025-08-28 02:43:16 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 487 | [更新投诉通知回调地址](pages/4012459282.md) | `4012459282` | 2025-08-28 02:43:14 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 488 | [删除投诉通知回调地址](pages/4012460452.md) | `4012460452` | 2025-08-28 02:43:11 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 489 | [回复用户](pages/4012467254.md) | `4012467254` | 2025-09-01 02:26:38 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 490 | [反馈处理完成](pages/4012467255.md) | `4012467255` | 2025-09-01 02:25:34 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 491 | [更新退款审批结果](pages/4012467256.md) | `4012467256` | 2025-09-01 02:23:44 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 492 | [回复需要即时服务的投诉单](pages/4017151596.md) | `4017151596` | 2026-01-22 08:02:05 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 493 | [图片上传接口](pages/4012467250.md) | `4012467250` | 2025-09-01 02:11:47 | 消费者投诉2.0 > API列表 > 商户反馈图片 |
| 494 | [图片请求接口](pages/4012467251.md) | `4012467251` | 2025-09-02 02:42:21 | 消费者投诉2.0 > API列表 > 商户反馈图片 |
| 495 | [证书密钥概览](pages/4024350132.md) | `4024350132` | 2026-07-21 04:03:41 | 证书密钥概览 |
| 496 | [业务IP白名单配置指引](pages/4071998680.md) | `4071998680` | 2026-12-30 08:34:15 | 业务IP白名单配置指引 |
| 497 | [商户安全加固指引](pages/4072060005.md) | `4072060005` | 2026-12-31 03:29:52 | 商户安全加固指引 |
| 498 | [产品介绍](pages/4057921652.md) | `4057921652` | 2026-11-09 10:05:02 | 商户API证书 |
| 499 | [常见问题](pages/4058384702.md) | `4058384702` | 2026-11-10 03:02:53 | 商户API证书 |
| 500 | [产品介绍](pages/4012153196.md) | `4012153196` | 2026-05-20 02:34:36 | 微信支付公钥 |
| 501 | [接入易错点](pages/4054257713.md) | `4054257713` | 2026-10-30 12:57:39 | 微信支付公钥 |
| 502 | [常见问题](pages/4013038816.md) | `4013038816` | 2025-03-04 07:15:22 | 微信支付公钥 |
| 503 | [商户签名验签／加解密测试](pages/4014551946.md) | `4014551946` | 2025-05-30 07:01:56 | 微信支付公钥 > API列表 |
| 504 | [回调接口](pages/4015164042.md) | `4015164042` | 2026-04-10 08:15:52 | 微信支付公钥 > API列表 |
| 505 | [如何从平台证书切换成微信支付公钥](pages/4012154180.md) | `4012154180` | 2024-12-12 02:59:29 | 微信支付公钥 > 附录 |
| 506 | [如何从微信支付公钥切换成平台证书](pages/4015419357.md) | `4015419357` | 2026-03-17 09:45:41 | 微信支付公钥 > 附录 |
| 507 | [产品介绍](pages/4012068814.md) | `4012068814` | 2026-05-20 03:19:57 | 平台证书 |
| 508 | [接入易错点](pages/4054257711.md) | `4054257711` | 2026-11-05 08:09:38 | 平台证书 |
| 509 | [常见问题](pages/4012069411.md) | `4012069411` | 2024-11-29 09:45:35 | 平台证书 |
| 510 | [下载平台证书](pages/4012551764.md) | `4012551764` | 2026-12-30 03:49:11 | 平台证书 > API列表 |
| 511 | [平台证书更换操作指引](pages/4012068829.md) | `4012068829` | 2024-12-04 06:35:09 | 平台证书 > 附录 |
| 512 | [产品介绍](pages/4057926232.md) | `4057926232` | 2026-11-09 10:06:23 | APIv3密钥 |
| 513 | [APIv3概述](pages/4012081606.md) | `4012081606` | 2024-11-21 08:19:57 | Optional > 开发须知 |
| 514 | [总述-APIv3如何签名和验签](pages/4012365342.md) | `4012365342` | 2024-11-21 10:51:22 | Optional > 开发须知 |
| 515 | [基本规则](pages/4012081709.md) | `4012081709` | 2024-07-25 02:05:20 | Optional > 开发须知 > 接口规则说明 |
| 516 | [HTTP状态码](pages/4012081717.md) | `4012081717` | 2024-07-25 02:05:20 | Optional > 开发须知 > 接口规则说明 |
| 517 | [开发必要参数说明](pages/4013070756.md) | `4013070756` | 2026-10-13 03:44:45 | Optional > 开发须知 > 开发参数申请和配置 |
| 518 | [mchid与appid申请](pages/4012071573.md) | `4012071573` | 2025-10-28 02:58:17 | Optional > 开发须知 > 开发参数申请和配置 |
| 519 | [管理商户号绑定的APPID账号](pages/4016328613.md) | `4016328613` | 2025-10-28 02:58:17 | Optional > 开发须知 > 开发参数申请和配置 |
| 520 | [管理经营场景](pages/4017312501.md) | `4017312501` | 2026-12-25 02:10:06 | Optional > 开发须知 > 开发参数申请和配置 |
| 521 | [配置APIv3密钥](pages/4012072195.md) | `4012072195` | 2025-10-28 02:58:17 | Optional > 开发须知 > 开发参数申请和配置 |
| 522 | [配置技术负责人账号指引](pages/4015423618.md) | `4015423618` | 2025-08-07 07:33:12 | Optional > 开发须知 > 开发参数申请和配置 |
| 523 | [员工权限管理](pages/4013071427.md) | `4013071427` | 2025-09-19 01:36:09 | Optional > 开发须知 > 开发参数申请和配置 |
| 524 | [申请商户API证书](pages/4012072428.md) | `4012072428` | 2025-10-28 02:59:06 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 525 | [如何更换商户API证书？](pages/4013053057.md) | `4013053057` | 2024-11-19 10:01:05 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 526 | [请求参数里带Path参数（路径参数），如何计算签名](pages/4012365334.md) | `4012365334` | 2025-02-18 08:09:32 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 527 | [请求参数里带Body参数(包体参数），如何计算签名](pages/4012365336.md) | `4012365336` | 2025-02-18 09:53:43 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 528 | [请求参数里有Query（查询参数），如何计算签名](pages/4012365337.md) | `4012365337` | 2025-02-18 09:53:41 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 529 | [图片上传接口，如何计算签名](pages/4012365335.md) | `4012365335` | 2025-03-25 03:03:49 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 530 | [APP调起支付签名](pages/4012365340.md) | `4012365340` | 2025-03-26 09:28:08 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 531 | [JSAPI调起支付签名](pages/4012365339.md) | `4012365339` | 2025-03-26 09:28:07 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 532 | [小程序调起支付签名](pages/4012365341.md) | `4012365341` | 2025-03-26 09:28:05 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 533 | [如何使用微信支付公钥验签](pages/4013053249.md) | `4013053249` | 2024-11-20 06:55:05 | Optional > 开发须知 > 如何验签 |
| 534 | [如何使用平台证书验签名](pages/4013053420.md) | `4013053420` | 2024-11-29 09:43:48 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 535 | [如何使用签名/验签工具](pages/4012365352.md) | `4012365352` | 2024-12-27 04:05:13 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 536 | [如何使用微信支付公钥加密敏感字段](pages/4013053257.md) | `4013053257` | 2025-03-19 08:49:11 | Optional > 开发须知 > 如何加解密敏感字段 |
| 537 | [如何使用平台证书加密敏感字段](pages/4013053264.md) | `4013053264` | 2025-03-19 08:49:03 | Optional > 开发须知 > 如何加解密敏感字段 |
| 538 | [如何使用API证书解密敏感字段](pages/4013053265.md) | `4013053265` | 2024-11-19 09:06:37 | Optional > 开发须知 > 如何加解密敏感字段 |
| 539 | [如何解密回调报文和平台证书](pages/4012071382.md) | `4012071382` | 2024-11-29 08:23:04 | Optional > 开发须知 > 如何解密微信支付回调报文 |
| 540 | [报错：HTTP header缺少微信支付平台证书序列号(Wechatpay-Serial)](pages/4012365346.md) | `4012365346` | 2024-11-19 09:07:14 | Optional > 开发须知 > 常见问题 |
| 541 | [报错：“Http头Authorization值格式错误，请参考《微信支付商户REST API签名规则》”或者“Authorization不合法”](pages/4012365344.md) | `4012365344` | 2026-01-23 03:32:09 | Optional > 开发须知 > 常见问题 |
| 542 | [报错：商户证书序列号有误。请使用签名私钥匹配的证书序列号](pages/4012365345.md) | `4012365345` | 2024-12-12 03:12:16 | Optional > 开发须知 > 常见问题 |
| 543 | [报错：状态码401或者“错误的签名，验签失败”或者“签名错误，请检查后再试”](pages/4012365347.md) | `4012365347` | 2024-12-12 03:12:14 | Optional > 开发须知 > 常见问题 |
| 544 | [调起支付报错：支付验证签名失败](pages/4012365348.md) | `4012365348` | 2025-03-26 09:28:04 | Optional > 开发须知 > 常见问题 |
| 545 | [使用Java加载密钥时，抛出异常InvalidKeyException: Illegal key size](pages/4013053271.md) | `4013053271` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 546 | [使用Java解密时，抛出异常AEADBadTagException: Tag mismatch](pages/4013053274.md) | `4013053274` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 547 | [请求返回{"code":"PARAM_ERROR","message":"平台证书序列号Wechatpay-Serial错误"}](pages/4013053279.md) | `4013053279` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 548 | [为什么微信支付的回调缺少签名的几个HTTP头？](pages/4013053283.md) | `4013053283` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 549 | [如何在程序中加载商户API证书私钥](pages/4013053290.md) | `4013053290` | 2025-12-25 06:37:14 | Optional > 开发须知 > 常见问题 |
| 550 | [为什么请求返回401 Unauthorized？](pages/4012072670.md) | `4012072670` | 2024-11-25 08:53:00 | Optional > 开发须知 > 常见问题 |
| 551 | [验证微信支付响应的签名报错：签名验证失败](pages/4016241880.md) | `4016241880` | 2025-10-14 06:40:19 | Optional > 开发须知 > 常见问题 |
| 552 | [调用接口报错：“平台私钥解密失败”](pages/4016913151.md) | `4016913151` | 2025-12-19 02:59:35 | Optional > 开发须知 > 常见问题 |
| 553 | [跨城冗灾升级指引](pages/4012075113.md) | `4012075113` | 2025-03-21 07:37:49 | Optional > 最佳实践 |
| 554 | [支付回调和查单实现指引](pages/4012075249.md) | `4012075249` | 2024-12-18 07:43:24 | Optional > 最佳实践 |
| 555 | [专线商户Notify升级指引](pages/4012075393.md) | `4012075393` | 2024-07-25 03:02:50 | Optional > 最佳实践 |
| 556 | [回调通知注意事项](pages/4012075420.md) | `4012075420` | 2024-07-25 03:03:09 | Optional > 最佳实践 |
| 557 | [最佳安全实践](pages/4012073699.md) | `4012073699` | 2024-11-27 09:15:00 | Optional > 最佳实践 > API安全最佳实践 |
| 558 | [安全漏洞checklist](pages/4012578686.md) | `4012578686` | 2024-11-27 09:14:55 | Optional > 最佳实践 > API安全最佳实践 |
| 559 | [系统漏洞检测及修复](pages/4012575013.md) | `4012575013` | 2025-03-21 07:40:38 | Optional > 最佳实践 > API安全最佳实践 |
| 560 | [Web漏洞检测及修复](pages/4012575097.md) | `4012575097` | 2025-03-21 08:53:52 | Optional > 最佳实践 > API安全最佳实践 |
| 561 | [最新安全漏洞及修复](pages/4012575124.md) | `4012575124` | 2024-11-27 09:14:37 | Optional > 最佳实践 > API安全最佳实践 |
| 562 | [密钥泄漏修复指引](pages/4012073693.md) | `4012073693` | 2024-12-24 01:54:34 | Optional > 最佳实践 > API安全最佳实践 |
| 563 | [国家商用密码简介](pages/4012075987.md) | `4012075987` | 2024-07-25 03:08:24 | Optional > 国家商用密码接入指南 |
| 564 | [获取国家商用密码证书和密钥](pages/4012076002.md) | `4012076002` | 2024-07-25 03:08:45 | Optional > 国家商用密码接入指南 |
| 565 | [APIv3接口使用国家商用密码指引](pages/4012076194.md) | `4012076194` | 2024-07-25 03:09:16 | Optional > 国家商用密码接入指南 |
| 566 | [开户银行全称对照表](pages/4012076270.md) | `4012076270` | 2024-07-25 03:13:45 | Optional > 对照表 |
| 567 | [开户银行对照表](pages/4012076294.md) | `4012076294` | 2025-02-19 07:30:19 | Optional > 对照表 |
| 568 | [银行类型对照表](pages/4012076355.md) | `4012076355` | 2024-07-25 03:20:22 | Optional > 对照表 |
| 569 | [省市区编号对照表](pages/4012076371.md) | `4012076371` | 2024-07-25 03:20:53 | Optional > 对照表 |
| 570 | [优惠费率活动对照表](pages/4012076387.md) | `4012076387` | 2024-12-26 08:48:22 | Optional > 对照表 |
| 571 | [跨境电商二级商户费率对照表](pages/4012076403.md) | `4012076403` | 2024-07-25 03:21:53 | Optional > 对照表 |
| 572 | [商户行业编码](pages/4012076423.md) | `4012076423` | 2024-07-25 03:22:26 | Optional > 对照表 |
| 573 | [特殊行业ID对照表](pages/4012076444.md) | `4012076444` | 2024-07-25 03:22:48 | Optional > 对照表 |
| 574 | [接入模式](pages/4012068443.md) | `4012068443` | 2026-06-01 06:16:12 | Optional > 名词表 |
| 575 | [支付产品](pages/4012068590.md) | `4012068590` | 2024-07-25 02:21:10 | Optional > 名词表 |
| 576 | [业务平台](pages/4012068615.md) | `4012068615` | 2024-07-25 02:22:14 | Optional > 名词表 |
| 577 | [业务系统](pages/4012068672.md) | `4012068672` | 2024-07-25 02:22:32 | Optional > 名词表 |
| 578 | [参数说明](pages/4012068676.md) | `4012068676` | 2026-10-12 13:11:22 | Optional > 名词表 |
| 579 | [常见问题](pages/4016179629.md) | `4016179629` | 2026-08-05 06:14:22 | Optional > 名词表 |
| 580 | [交易投诉运营规范](pages/4012587539.md) | `4012587539` | 2024-09-23 06:56:32 | Optional > 服务运营规范 |
| 581 | [微信支付链路界面与交互规范](pages/4020527461.md) | `4020527461` | 2026-05-19 02:15:33 | Optional > 服务运营规范 |
| 582 | [验签工具](pages/4012076525.md) | `4012076525` | 2025-01-03 07:02:48 | Optional > 开发工具 |
| 583 | [平台证书下载工具](pages/4012076524.md) | `4012076524` | 2024-11-27 09:13:57 | Optional > 开发工具 |
| 584 | [Postman调试工具](pages/4012076519.md) | `4012076519` | 2024-11-29 09:45:15 | Optional > 开发工具 |
| 585 | [产品介绍](pages/4012076542.md) | `4012076542` | 2025-03-21 07:39:41 | Optional > 网络云排查 |
| 586 | [网络问题排查指南](pages/4012076543.md) | `4012076543` | 2025-03-21 07:39:03 | Optional > 网络云排查 |
| 587 | [常见问题](pages/4012076544.md) | `4012076544` | 2024-07-25 03:40:39 | Optional > 网络云排查 |
| 588 | [产品介绍](pages/4012076556.md) | `4012076556` | 2024-07-25 03:42:19 | Optional > 安全医生 |
| 589 | [诊断链接绑定指引](pages/4012076558.md) | `4012076558` | 2024-07-25 03:42:41 | Optional > 安全医生 |
| 590 | [安全联系人设置指引](pages/4012076563.md) | `4012076563` | 2024-07-25 03:43:12 | Optional > 安全医生 |
| 591 | [SDK概述](pages/4012076498.md) | `4012076498` | 2026-04-24 09:15:35 | Optional > SDK |
| 592 | [使用 Java SDK](pages/4012076506.md) | `4012076506` | 2025-05-29 03:32:15 | Optional > SDK |
| 593 | [使用 PHP SDK](pages/4012076511.md) | `4012076511` | 2025-05-29 03:32:09 | Optional > SDK |
| 594 | [使用 Go SDK](pages/4012076515.md) | `4012076515` | 2025-05-29 03:37:00 | Optional > SDK |

</details>