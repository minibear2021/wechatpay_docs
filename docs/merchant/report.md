# 微信支付文档更新报告 - 直连商户

**文档类型**: 直连商户 (merchant)
**生成时间**: 20261226_064946
**文档总数**: 592
**数据来源**: https://pay.weixin.qq.com/doc/v3/merchant/llms.txt

## 变更概览

- 新增: 0 个页面
- 删除: 0 个页面
- 修改: 28 个页面
- 成功拉取: 28 个页面
- 拉取失败: 0 个页面
- llms.txt 变更: 否

## 修改页面

### 查询单笔退款（通过商户退款单号）
- ID: `4012791863`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791863.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4012791863.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013070374`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013070374.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4013070374.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询单笔退款（按商户退款单号）
- ID: `4012810601`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012810601.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4012810601.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012791884`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791884.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4012791884.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012791904`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012791904.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4012791904.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### JSAPI合单下单
- ID: `4012556926`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556926.md
- 更新时间变更: 2025-01-14 02:41:58 -> 2026-12-25 07:19:17
- 本地文件: `pages/4012556926.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,6 @@
-用户在商户前端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266069.md)的预支付交易会话标识(prepay\_id)。
+>更新时间：2026.12.25
+
+用户在商户前端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266069.md)的预支付交易会话标识(prepay_id)。
 
 注意
 
@@ -29,7 +31,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户公众账号ID】合单发起方的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处请填写公众号类型的APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md)。 |
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
@@ -40,47 +42,47 @@
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。商品单商户号为境外商户时，标价金额必需超过商户结算币种的最小单位金额，例如商户结算币种为美元，则标价金额必须大于1美分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】标价金额的币种，符合ISO 4217标准的三位字母代码，境内商户固定传入：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[JSAPI合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012077221.md#2%E3%80%81JSAPI%E5%90%88%E5%8D%95%E6%94%AF%E4%BB%98%E6%A8%A1%E5%BC%8F%E4%BB%8B%E7%BB%8D)-6、账单示意图)，商户需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入基本账户的不可用余额。商户可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/merchant/4012524936.md)，将收款资金分配给其他商户或用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/merchant/4012526374.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入基本账户的可用余额。</li></ul> |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
 | combine_payer_info | object | true | 【合单支付者信息】 合单支付者信息。 |
-| combine_payer_info.openid | string(128) | false | 【用户标识】用户在合单商户号的 `combine_appid` 下的唯一标识。下单前需获取到用户的OpenID，详见[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md)。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421225.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421231.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
+| combine_payer_info.openid | string(128) | false | 【用户标识】用户在合单商户号的 `combine_appid` 下的唯一标识。下单前需获取到用户的OpenID，详见[OpenID获取](https://developers.weixin.qq.com/doc/service/guide/h5/auth.html#%E5%9B%9B%E3%80%81%E6%8D%A2%E5%8F%96%E7%94%A8%E6%88%B7%E6%8E%88%E6%9D%83-Token)。需要注意的是获取OpenID的appid须与下单及调起支付时所使用的 `combine_appid` 保持一致。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421225.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421231.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [JSAPI调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266069.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay\_id。 |
+| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [JSAPI调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266069.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay_id。 |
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
-| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[快速开始-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015764634.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015764634.md) |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 查询合单订单
- ID: `4013421222`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421222.md
- 更新时间变更: 2025-01-14 02:39:42 -> 2026-12-25 08:48:06
- 本地文件: `pages/4013421222.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.25
+
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
 注意：
@@ -47,22 +49,22 @@
 | sub_orders.success_time | string | false | 【支付完成时间】<br>1、定义：用户完成订单支付的时间。该参数在订单支付成功后返回。<br>2、格式：遵循 [rfc3339](https://datatracker.ietf.org/doc/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | sub_orders.amount | object | false | 【商品单金额信息】 商品单收款金额信息，订单支付成功后返回。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
-| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` \- [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
+| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` - [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
 | sub_orders.amount.currency | string | true | 【标价币种】合单下单时传入的标价币种。 |
 | sub_orders.amount.payer_currency | string | false | 【用户支付币种】用户实际支付的币种，符合ISO 4217标准的三位字母代码。例如：CNY，代表人民币。 |
 | sub_orders.amount.settlement_rate | integer | false | 【结算汇率】结算汇率，即标价币种和结算币种的汇率，例如，美元（USD）与人民币（CNY）之间的汇率为6.5，则汇率值为650000000（汇率值是汇率乘以10的8次方），标价币种和商品单商户号结算币种不一致时才返回。 |
 | sub_orders.transaction_id | string | false | 【商品单微信支付订单号】 微信支付侧为每个商品单分配的唯一标识，订单支付成功后返回。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】商户下单时传入的商品单商户订单号。 |
 | sub_orders.promotion_detail | array[object] | false | 【优惠功能】 [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md) 信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
-| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon\_id。 |
-| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock\_name。 |
+| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon_id。 |
+| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock_name。 |
 | sub_orders.promotion_detail.scope | string(32) | false | 【优惠范围】优惠活动中代金券的适用范围，分为两种类型：<br>1、GLOBAL：全场代金券-以订单整体可优惠的金额为优惠门槛的代金券；<br>2、SINGLE：单品优惠-以订单中具体某个单品的总金额为优惠门槛的代金券 |
 | sub_orders.promotion_detail.type | string | false | 【优惠类型】代金券资金类型，优惠活动中代金券的结算资金类型，分为两种类型：<br>1、CASH：预充值-带有结算资金的代金券，会随订单结算给订单收款商户；<br>2、NOCASH：免充值-不带有结算资金的代金券，无资金结算给订单收款商户。 |
 | sub_orders.promotion_detail.amount | integer | true | 【优惠券面额】代金券优惠的金额。 |
 | sub_orders.promotion_detail.stock_id | string(32) | false | 【活动ID】单张代金券所对应的批次号 |
-| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | sub_orders.promotion_detail.currency | string | false | 【优惠币种】 代金券金额所对应的货币种类：固定返回：CNY，代表人民币。 |
 | sub_orders.promotion_detail.goods_detail | array[object] | false | 【单品列表】 单品列表。scope为SINGLE（单品优惠）时返回该参数。 |
 | sub_orders.promotion_detail.goods_detail.goods_id | string(32) | true | 【商品编码】 商品编码。 |
@@ -79,23 +81,23 @@
 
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
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -123,9 +125,6 @@
   "sub_orders" : [
     {
       "mchid" : "1900000109",
-      "sub_mchid" : "1230000109",
-      "sub_appid" : "wxd678efh567hg6999",
-      "sub_openid" : "oUpF8uMuAJO_M2pxb1Q9zNjWeS6o",
       "out_trade_no" : "20150806125346",
       "transaction_id" : "1009660380201506130728806387",
       "trade_type" : "JSAPI",
@@ -166,5 +165,4 @@
     }
   ]
 }
-
 ```
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013421261`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421261.md
- 更新时间变更: 2025-01-09 03:19:50 -> 2026-12-25 02:08:49
- 本地文件: `pages/4013421261.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### App合单下单
- ID: `4012556944`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556944.md
- 更新时间变更: 2025-01-14 02:41:38 -> 2026-12-25 07:19:17
- 本地文件: `pages/4012556944.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,6 @@
-用户在商户APP端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266043.md)的预支付交易会话标识(prepay\_id)。
+>更新时间：2026.12.25
+
+用户在商户APP端选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266043.md)的预支付交易会话标识(prepay_id)。
 
 注意
 
@@ -29,7 +31,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户应用ID】合单发起方的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处请填写移动应用类型的APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md)。 |
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
@@ -40,45 +42,45 @@
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。商品单商户号为境外商户时，标价金额必需超过商户结算币种的最小单位金额，例如商户结算币种为美元，则标价金额必须大于1美分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】标价金额的币种，符合ISO 4217标准的三位字母代码，境内商户固定传入：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[APP合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012077215.md#2%E3%80%81APP%E5%90%88%E5%8D%95%E6%94%AF%E4%BB%98%E6%A8%A1%E5%BC%8F%E4%BB%8B%E7%BB%8D)-6、账单示意图)，商户需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入基本账户的不可用余额。商户可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/merchant/4012524936.md)，将收款资金分配给其他商户或用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/merchant/4012526374.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入基本账户的可用余额。</li></ul> |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4012577452.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | true | 【商户回调地址】商户接收 [合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012158598.md) 的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4012577452.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | true | 【商户回调地址】商户接收 [合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012158598.md) 的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [APP调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266043.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay\_id。 |
+| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [APP调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266043.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay_id。 |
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
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[快速开始-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4013420660.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#1%E3%80%81%E6%9F%A5%E8%AF%A2%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9A%E7%9A%84APPID%E8%B4%A6%E5%8F%B7) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4013420660.md) |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 查询合单订单
- ID: `4012557006`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012557006.md
- 更新时间变更: 2025-01-14 02:39:42 -> 2026-12-25 08:48:06
- 本地文件: `pages/4012557006.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.25
+
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
 注意：
@@ -47,22 +49,22 @@
 | sub_orders.success_time | string | false | 【支付完成时间】<br>1、定义：用户完成订单支付的时间。该参数在订单支付成功后返回。<br>2、格式：遵循 [rfc3339](https://datatracker.ietf.org/doc/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | sub_orders.amount | object | false | 【商品单金额信息】 商品单收款金额信息，订单支付成功后返回。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
-| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` \- [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
+| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` - [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
 | sub_orders.amount.currency | string | true | 【标价币种】合单下单时传入的标价币种。 |
 | sub_orders.amount.payer_currency | string | false | 【用户支付币种】用户实际支付的币种，符合ISO 4217标准的三位字母代码。例如：CNY，代表人民币。 |
 | sub_orders.amount.settlement_rate | integer | false | 【结算汇率】结算汇率，即标价币种和结算币种的汇率，例如，美元（USD）与人民币（CNY）之间的汇率为6.5，则汇率值为650000000（汇率值是汇率乘以10的8次方），标价币种和商品单商户号结算币种不一致时才返回。 |
 | sub_orders.transaction_id | string | false | 【商品单微信支付订单号】 微信支付侧为每个商品单分配的唯一标识，订单支付成功后返回。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】商户下单时传入的商品单商户订单号。 |
 | sub_orders.promotion_detail | array[object] | false | 【优惠功能】 [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md) 信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
-| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon\_id。 |
-| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock\_name。 |
+| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon_id。 |
+| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock_name。 |
 | sub_orders.promotion_detail.scope | string(32) | false | 【优惠范围】优惠活动中代金券的适用范围，分为两种类型：<br>1、GLOBAL：全场代金券-以订单整体可优惠的金额为优惠门槛的代金券；<br>2、SINGLE：单品优惠-以订单中具体某个单品的总金额为优惠门槛的代金券 |
 | sub_orders.promotion_detail.type | string | false | 【优惠类型】代金券资金类型，优惠活动中代金券的结算资金类型，分为两种类型：<br>1、CASH：预充值-带有结算资金的代金券，会随订单结算给订单收款商户；<br>2、NOCASH：免充值-不带有结算资金的代金券，无资金结算给订单收款商户。 |
 | sub_orders.promotion_detail.amount | integer | true | 【优惠券面额】代金券优惠的金额。 |
 | sub_orders.promotion_detail.stock_id | string(32) | false | 【活动ID】单张代金券所对应的批次号 |
-| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | sub_orders.promotion_detail.currency | string | false | 【优惠币种】 代金券金额所对应的货币种类：固定返回：CNY，代表人民币。 |
 | sub_orders.promotion_detail.goods_detail | array[object] | false | 【单品列表】 单品列表。scope为SINGLE（单品优惠）时返回该参数。 |
 | sub_orders.promotion_detail.goods_detail.goods_id | string(32) | true | 【商品编码】 商品编码。 |
@@ -79,23 +81,23 @@
 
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
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -123,9 +125,6 @@
   "sub_orders" : [
     {
       "mchid" : "1900000109",
-      "sub_mchid" : "1230000109",
-      "sub_appid" : "wxd678efh567hg6999",
-      "sub_openid" : "oUpF8uMuAJO_M2pxb1Q9zNjWeS6o",
       "out_trade_no" : "20150806125346",
       "transaction_id" : "1009660380201506130728806387",
       "trade_type" : "JSAPI",
@@ -166,5 +165,4 @@
     }
   ]
 }
-
 ```
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012556587`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556587.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4012556587.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询合单订单
- ID: `4013421126`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421126.md
- 更新时间变更: 2025-01-14 02:39:42 -> 2026-12-25 08:48:06
- 本地文件: `pages/4013421126.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.25
+
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
 注意：
@@ -47,22 +49,22 @@
 | sub_orders.success_time | string | false | 【支付完成时间】<br>1、定义：用户完成订单支付的时间。该参数在订单支付成功后返回。<br>2、格式：遵循 [rfc3339](https://datatracker.ietf.org/doc/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | sub_orders.amount | object | false | 【商品单金额信息】 商品单收款金额信息，订单支付成功后返回。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
-| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` \- [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
+| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` - [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
 | sub_orders.amount.currency | string | true | 【标价币种】合单下单时传入的标价币种。 |
 | sub_orders.amount.payer_currency | string | false | 【用户支付币种】用户实际支付的币种，符合ISO 4217标准的三位字母代码。例如：CNY，代表人民币。 |
 | sub_orders.amount.settlement_rate | integer | false | 【结算汇率】结算汇率，即标价币种和结算币种的汇率，例如，美元（USD）与人民币（CNY）之间的汇率为6.5，则汇率值为650000000（汇率值是汇率乘以10的8次方），标价币种和商品单商户号结算币种不一致时才返回。 |
 | sub_orders.transaction_id | string | false | 【商品单微信支付订单号】 微信支付侧为每个商品单分配的唯一标识，订单支付成功后返回。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】商户下单时传入的商品单商户订单号。 |
 | sub_orders.promotion_detail | array[object] | false | 【优惠功能】 [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md) 信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
-| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon\_id。 |
-| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock\_name。 |
+| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon_id。 |
+| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock_name。 |
 | sub_orders.promotion_detail.scope | string(32) | false | 【优惠范围】优惠活动中代金券的适用范围，分为两种类型：<br>1、GLOBAL：全场代金券-以订单整体可优惠的金额为优惠门槛的代金券；<br>2、SINGLE：单品优惠-以订单中具体某个单品的总金额为优惠门槛的代金券 |
 | sub_orders.promotion_detail.type | string | false | 【优惠类型】代金券资金类型，优惠活动中代金券的结算资金类型，分为两种类型：<br>1、CASH：预充值-带有结算资金的代金券，会随订单结算给订单收款商户；<br>2、NOCASH：免充值-不带有结算资金的代金券，无资金结算给订单收款商户。 |
 | sub_orders.promotion_detail.amount | integer | true | 【优惠券面额】代金券优惠的金额。 |
 | sub_orders.promotion_detail.stock_id | string(32) | false | 【活动ID】单张代金券所对应的批次号 |
-| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | sub_orders.promotion_detail.currency | string | false | 【优惠币种】 代金券金额所对应的货币种类：固定返回：CNY，代表人民币。 |
 | sub_orders.promotion_detail.goods_detail | array[object] | false | 【单品列表】 单品列表。scope为SINGLE（单品优惠）时返回该参数。 |
 | sub_orders.promotion_detail.goods_detail.goods_id | string(32) | true | 【商品编码】 商品编码。 |
@@ -79,23 +81,23 @@
 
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
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -123,9 +125,6 @@
   "sub_orders" : [
     {
       "mchid" : "1900000109",
-      "sub_mchid" : "1230000109",
-      "sub_appid" : "wxd678efh567hg6999",
-      "sub_openid" : "oUpF8uMuAJO_M2pxb1Q9zNjWeS6o",
       "out_trade_no" : "20150806125346",
       "transaction_id" : "1009660380201506130728806387",
       "trade_type" : "JSAPI",
@@ -166,5 +165,4 @@
     }
   ]
 }
-
 ```
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013421156`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421156.md
- 更新时间变更: 2025-01-09 03:20:09 -> 2026-12-25 02:08:49
- 本地文件: `pages/4013421156.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询合单订单
- ID: `4013421316`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421316.md
- 更新时间变更: 2025-01-14 02:39:42 -> 2026-12-25 08:48:06
- 本地文件: `pages/4013421316.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.25
+
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
 注意：
@@ -47,22 +49,22 @@
 | sub_orders.success_time | string | false | 【支付完成时间】<br>1、定义：用户完成订单支付的时间。该参数在订单支付成功后返回。<br>2、格式：遵循 [rfc3339](https://datatracker.ietf.org/doc/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | sub_orders.amount | object | false | 【商品单金额信息】 商品单收款金额信息，订单支付成功后返回。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
-| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` \- [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
+| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` - [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
 | sub_orders.amount.currency | string | true | 【标价币种】合单下单时传入的标价币种。 |
 | sub_orders.amount.payer_currency | string | false | 【用户支付币种】用户实际支付的币种，符合ISO 4217标准的三位字母代码。例如：CNY，代表人民币。 |
 | sub_orders.amount.settlement_rate | integer | false | 【结算汇率】结算汇率，即标价币种和结算币种的汇率，例如，美元（USD）与人民币（CNY）之间的汇率为6.5，则汇率值为650000000（汇率值是汇率乘以10的8次方），标价币种和商品单商户号结算币种不一致时才返回。 |
 | sub_orders.transaction_id | string | false | 【商品单微信支付订单号】 微信支付侧为每个商品单分配的唯一标识，订单支付成功后返回。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】商户下单时传入的商品单商户订单号。 |
 | sub_orders.promotion_detail | array[object] | false | 【优惠功能】 [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md) 信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
-| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon\_id。 |
-| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock\_name。 |
+| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon_id。 |
+| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock_name。 |
 | sub_orders.promotion_detail.scope | string(32) | false | 【优惠范围】优惠活动中代金券的适用范围，分为两种类型：<br>1、GLOBAL：全场代金券-以订单整体可优惠的金额为优惠门槛的代金券；<br>2、SINGLE：单品优惠-以订单中具体某个单品的总金额为优惠门槛的代金券 |
 | sub_orders.promotion_detail.type | string | false | 【优惠类型】代金券资金类型，优惠活动中代金券的结算资金类型，分为两种类型：<br>1、CASH：预充值-带有结算资金的代金券，会随订单结算给订单收款商户；<br>2、NOCASH：免充值-不带有结算资金的代金券，无资金结算给订单收款商户。 |
 | sub_orders.promotion_detail.amount | integer | true | 【优惠券面额】代金券优惠的金额。 |
 | sub_orders.promotion_detail.stock_id | string(32) | false | 【活动ID】单张代金券所对应的批次号 |
-| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | sub_orders.promotion_detail.currency | string | false | 【优惠币种】 代金券金额所对应的货币种类：固定返回：CNY，代表人民币。 |
 | sub_orders.promotion_detail.goods_detail | array[object] | false | 【单品列表】 单品列表。scope为SINGLE（单品优惠）时返回该参数。 |
 | sub_orders.promotion_detail.goods_detail.goods_id | string(32) | true | 【商品编码】 商品编码。 |
@@ -79,23 +81,23 @@
 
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
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -123,9 +125,6 @@
   "sub_orders" : [
     {
       "mchid" : "1900000109",
-      "sub_mchid" : "1230000109",
-      "sub_appid" : "wxd678efh567hg6999",
-      "sub_openid" : "oUpF8uMuAJO_M2pxb1Q9zNjWeS6o",
       "out_trade_no" : "20150806125346",
       "transaction_id" : "1009660380201506130728806387",
       "trade_type" : "JSAPI",
@@ -166,5 +165,4 @@
     }
   ]
 }
-
 ```
```

### 查询单笔退款（按商户退款单号）
- ID: `4013421346`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421346.md
- 更新时间变更: 2025-01-09 03:19:33 -> 2026-12-25 02:08:49
- 本地文件: `pages/4013421346.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 小程序合单下单
- ID: `4012556931`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012556931.md
- 更新时间变更: 2025-01-14 02:41:58 -> 2026-12-25 07:19:17
- 本地文件: `pages/4012556931.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,6 @@
-用户在商户小程序选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266109.md)的预支付交易会话标识(prepay\_id)。
+>更新时间：2026.12.25
+
+用户在商户小程序选择微信支付后，商户需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266109.md)的预支付交易会话标识(prepay_id)。
 
 注意
 
@@ -29,7 +31,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户公众账号ID】合单发起方的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处请填写小程序类型的APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID账号操作指南](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md#2%E3%80%81%E5%95%86%E6%88%B7%E5%8F%B7%E7%BB%91%E5%AE%9AAPPID%E8%B4%A6%E5%8F%B7%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md)。 |
 | scene_info | object | false | 【场景信息】场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
@@ -40,47 +42,47 @@
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。商品单商户号为境外商户时，标价金额必需超过商户结算币种的最小单位金额，例如商户结算币种为美元，则标价金额必须大于1美分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】标价金额的币种，符合ISO 4217标准的三位字母代码，境内商户固定传入：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 合单发起方商户系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单商户号下唯一。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[小程序合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012077589.md#2%E3%80%81%E5%B0%8F%E7%A8%8B%E5%BA%8F%E5%90%88%E5%8D%95%E6%94%AF%E4%BB%98%E6%A8%A1%E5%BC%8F%E4%BB%8B%E7%BB%8D)-5、账单示意图)，商户需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入基本账户的不可用余额。商户可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/merchant/4012524936.md)，将收款资金分配给其他商户或用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/merchant/4012526374.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入基本账户的可用余额。</li></ul> |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
 | combine_payer_info | object | true | 【合单支付者信息】 合单支付者信息。 |
-| combine_payer_info.openid | string(128) | false | 【用户标识】用户在合单商户号的 `combine_appid` 下的唯一标识。下单前需获取到用户的OpenID，详见[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md)。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421404.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421407.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
+| combine_payer_info.openid | string(128) | false | 【用户标识】用户在合单商户号的 `combine_appid` 下的唯一标识。下单前需获取到用户的OpenID，详见[OpenID获取](https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html)。需要注意的是获取OpenID的appid 须与下单及调起支付时所使用的 `combine_appid` 保持一致。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/merchant/4013421404.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | true | 【商户回调地址】商户接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4013421407.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [小程序调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266109.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay\_id。 |
+| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [小程序调起支付](https://pay.weixin.qq.com/doc/v3/merchant/4012266109.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay_id。 |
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
-| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[快速开始-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015765029.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/merchant/4013426141.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考：[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备-步骤3](https://pay.weixin.qq.com/doc/v3/merchant/4015765029.md) |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/merchant/4012068676.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 查询合单订单
- ID: `4013421401`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421401.md
- 更新时间变更: 2025-01-14 02:39:42 -> 2026-12-25 08:48:06
- 本地文件: `pages/4013421401.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.25
+
 合单支付下单成功后，合单发起方可调用该接口查询合单订单的交易状态。
 
 注意：
@@ -47,22 +49,22 @@
 | sub_orders.success_time | string | false | 【支付完成时间】<br>1、定义：用户完成订单支付的时间。该参数在订单支付成功后返回。<br>2、格式：遵循 [rfc3339](https://datatracker.ietf.org/doc/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | sub_orders.amount | object | false | 【商品单金额信息】 商品单收款金额信息，订单支付成功后返回。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
-| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` \- [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
+| sub_orders.amount.payer_amount | integer | true | 【用户支付金额】用户实际支付金额，整型，单位为分；<br>用户支付金额 = 标价金额 `total_amount` - [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md)金额 `promotion_detail.amount`。 |
 | sub_orders.amount.currency | string | true | 【标价币种】合单下单时传入的标价币种。 |
 | sub_orders.amount.payer_currency | string | false | 【用户支付币种】用户实际支付的币种，符合ISO 4217标准的三位字母代码。例如：CNY，代表人民币。 |
 | sub_orders.amount.settlement_rate | integer | false | 【结算汇率】结算汇率，即标价币种和结算币种的汇率，例如，美元（USD）与人民币（CNY）之间的汇率为6.5，则汇率值为650000000（汇率值是汇率乘以10的8次方），标价币种和商品单商户号结算币种不一致时才返回。 |
 | sub_orders.transaction_id | string | false | 【商品单微信支付订单号】 微信支付侧为每个商品单分配的唯一标识，订单支付成功后返回。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】商户下单时传入的商品单商户订单号。 |
 | sub_orders.promotion_detail | array[object] | false | 【优惠功能】 [代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012084079.md) 信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
-| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon\_id。 |
-| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock\_name。 |
+| sub_orders.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，微信为代金券分配的唯一标识，创券商户调用[发放指定批次的代金券](https://pay.weixin.qq.com/doc/v3/merchant/4012463767.md)时返回的代金券ID coupon_id。 |
+| sub_orders.promotion_detail.name | string(64) | false | 【优惠名称】优惠名称，创券商户[创建代金券批次](https://pay.weixin.qq.com/doc/v3/merchant/4012534633.md)时传入的批次名称stock_name。 |
 | sub_orders.promotion_detail.scope | string(32) | false | 【优惠范围】优惠活动中代金券的适用范围，分为两种类型：<br>1、GLOBAL：全场代金券-以订单整体可优惠的金额为优惠门槛的代金券；<br>2、SINGLE：单品优惠-以订单中具体某个单品的总金额为优惠门槛的代金券 |
 | sub_orders.promotion_detail.type | string | false | 【优惠类型】代金券资金类型，优惠活动中代金券的结算资金类型，分为两种类型：<br>1、CASH：预充值-带有结算资金的代金券，会随订单结算给订单收款商户；<br>2、NOCASH：免充值-不带有结算资金的代金券，无资金结算给订单收款商户。 |
 | sub_orders.promotion_detail.amount | integer | true | 【优惠券面额】代金券优惠的金额。 |
 | sub_orders.promotion_detail.stock_id | string(32) | false | 【活动ID】单张代金券所对应的批次号 |
-| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
-| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay\_contribute、merchant\_contribute 和 other\_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.wechatpay_contribute | integer | false | 【微信出资】 代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“微信出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
+| sub_orders.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | sub_orders.promotion_detail.currency | string | false | 【优惠币种】 代金券金额所对应的货币种类：固定返回：CNY，代表人民币。 |
 | sub_orders.promotion_detail.goods_detail | array[object] | false | 【单品列表】 单品列表。scope为SINGLE（单品优惠）时返回该参数。 |
 | sub_orders.promotion_detail.goods_detail.goods_id | string(32) | true | 【商品编码】 商品编码。 |
@@ -79,23 +81,23 @@
 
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
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：快速开始-步骤3 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -123,9 +125,6 @@
   "sub_orders" : [
     {
       "mchid" : "1900000109",
-      "sub_mchid" : "1230000109",
-      "sub_appid" : "wxd678efh567hg6999",
-      "sub_openid" : "oUpF8uMuAJO_M2pxb1Q9zNjWeS6o",
       "out_trade_no" : "20150806125346",
       "transaction_id" : "1009660380201506130728806387",
       "trade_type" : "JSAPI",
@@ -166,5 +165,4 @@
     }
   ]
 }
-
 ```
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013421421`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013421421.md
- 更新时间变更: 2025-01-09 03:27:25 -> 2026-12-25 02:08:49
- 本地文件: `pages/4013421421.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013071041`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4013071041.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4013071041.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

### 查询退款
- ID: `4071039243`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4071039243.md
- 更新时间变更: 2026-12-10 02:26:46 -> 2026-12-25 02:08:49
- 本地文件: `pages/4071039243.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.10
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
```

### 发起转账
- ID: `4012716434`
- 路径: 商家转账 > API列表 > 发起转账
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012716434.md
- 更新时间变更: 2025-03-21 02:52:14 -> 2026-12-25 02:39:21
- 本地文件: `pages/4012716434.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 商家转账用户确认模式下，商户可通过此接口申请创建转账单
 
 - 接口返回的HTTP状态码及错误码，仅代表本次请求的结果。当HTTP状态码是200时，可通过返回参数中的“单据状态”字段来判断当前转账单据状态。
 
-- 接口返回的HTTP状态码为200，且状态为WAIT\_USER\_CONFIRM时，可认为创建转账单成功，可引导用户确认收款。其余状态请参考[商家转账开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012715211.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)中的订单状态流转图进行处理。
+- 接口返回的HTTP状态码为200，且状态为WAIT_USER_CONFIRM时，可认为创建转账单成功，可引导用户确认收款。其余状态请参考[商家转账开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012715211.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)中的订单状态流转图进行处理。
 
 - 接口返回的HTTP状态码不为200时，请务必不要立即更换商户订单单号重试。可根据错误码列表中的描述和接口返回的信息进行处理，并通过[商户单号查询转账单](https://pay.weixin.qq.com/doc/v3/merchant/4012716437.md)或[微信单号查询转账单](https://pay.weixin.qq.com/doc/v3/merchant/4012716457.md)API接口查询订单结果。当查询原订单结果明确为“失败”时，再更换商户订单号进行重试。否则会有重复转账的资金风险。
 
@@ -43,7 +45,7 @@
 | user_name | string | false | 【收款用户姓名】 收款方真实姓名。若传入收款用户姓名，微信支付会校验收款用户与输入姓名是否一致。转账金额>=2,000元时，必须传入该值。<br>该字段需要加密传入，参考 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)(推荐)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
 | transfer_amount | integer | true | 【转账金额】 转账金额，单位为“分”。参考 [转账额度说明](https://pay.weixin.qq.com/doc/v3/merchant/4013747667.md) |
 | transfer_remark | string(32) | true | 【转账备注】 转账备注，用户收款时可见该备注信息，UTF8编码，最多允许32个字符 |
-| notify_url | string(256) | false | 【通知地址】 异步接收微信支付结果通知的回调地址，通知url必须为公网可访问的URL，必须为HTTPS，不能携带参数。 |
+| notify_url | string(256) | false | 【通知地址】 异步接收商家转账结果的回调地址，通知url必须为公网可访问的URL，必须为HTTPS，不能携带参数。 |
 | user_recv_perception | string | false | 【用户收款感知】 用户收款时感知的收款原因。不填或填空，将展示转账场景的默认内容。如有其他展示需求，参考 [商家转账产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012711988.md#%EF%BC%882%EF%BC%89%E6%8C%89%E8%BD%AC%E8%B4%A6%E5%9C%BA%E6%99%AF%E5%8F%91%E8%B5%B7%E8%BD%AC%E8%B4%A6) |
 | transfer_scene_report_infos | array[object] | true | 【转账场景报备信息】 需按转账场景准确填写报备信息，参考 [转账场景报备信息字段说明](https://pay.weixin.qq.com/doc/v3/merchant/4013774588.md) |
 | transfer_scene_report_infos.info_type | string(15) | true | 【信息类型】 不能超过15个字符，商户所属转账场景下的信息类型，此字段内容为固定值，需严格按照 [转账场景报备信息字段说明](https://pay.weixin.qq.com/doc/v3/merchant/4013774588.md) 传参。 |
@@ -60,28 +62,28 @@
 | transfer_bill_no | string(64) | true | 【微信转账单号】 微信转账单号，微信商家转账系统返回的唯一标识 |
 | create_time | string | true | 【单据创建时间】 单据受理成功时返回，按照使用rfc3339所定义的格式，格式为yyyy-MM-DDThh:mm:ss+TIMEZONE |
 | state | string | true | 【单据状态】 商家转账订单状态<br>可选取值<br><ul><li>`ACCEPTED`:  转账已受理，可原单重试（非终态）。</li><li>`PROCESSING`:  转账锁定资金中。如果一直停留在该状态，建议检查账户余额是否足够，如余额不足，可充值后再原单重试（非终态）。</li><li>`WAIT_USER_CONFIRM`:  待收款用户确认，当前转账单据资金已锁定，可拉起微信收款确认页面进行收款确认（非终态）。</li><li>`TRANSFERING`:  转账中，可拉起微信收款确认页面再次重试确认收款（非终态）。</li><li>`SUCCESS`:  转账成功，表示转账单据已成功（终态）。</li><li>`FAIL`:  转账失败，表示该笔转账单据已失败。若需重新向用户转账，请重新生成单据并再次发起（终态）。</li><li>`CANCELING`:  转账撤销中，商户撤销请求受理成功，该笔转账正在撤销中，需查单确认撤销的转账单据状态（非终态）。</li><li>`CANCELLED`:  转账撤销完成，代表转账单据已撤销成功（终态）。</li></ul> |
-| package_info | string | false | 【跳转领取页面的package信息】 跳转微信支付收款页的package信息， [APP调起用户确认收款](https://pay.weixin.qq.com/doc/v3/merchant/4012719576.md) 或者 [JSAPI调起用户确认收款](https://pay.weixin.qq.com/doc/v3/merchant/4012716430.md) 时需要使用的参数。仅当转账单据状态为WAIT\_USER\_CONFIRM时返回。<br>单据创建后，用户24小时内不领取将过期关闭，建议拉起用户确认收款页面前，先查单据状态：如单据状态为WAIT\_USER\_CONFIRM，可用之前的package信息拉起；单据到终态时需更换单号重新发起转账。 |
+| package_info | string | false | 【跳转领取页面的package信息】 跳转微信支付收款页的package信息， [APP调起用户确认收款](https://pay.weixin.qq.com/doc/v3/merchant/4012719576.md) 或者 [JSAPI调起用户确认收款](https://pay.weixin.qq.com/doc/v3/merchant/4012716430.md) 时需要使用的参数。仅当转账单据状态为WAIT_USER_CONFIRM时返回。<br>单据创建后，用户24小时内不领取将过期关闭，建议拉起用户确认收款页面前，先查单据状态：如单据状态为WAIT_USER_CONFIRM，可用之前的package信息拉起；单据到终态时需更换单号重新发起转账。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | 请求不符合业务规则 | 请参阅 [产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012711988.md)、[开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012715211.md) 和 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 403 | NO\_AUTH | 没有相关权限 | 请参阅 [产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012711988.md)、[开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012715211.md) |
-| 401 | SIGN\_ERROR | 签名验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | 请求不符合业务规则 | 请参阅 [产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012711988.md)、[开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012715211.md) 和 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 403 | NO_AUTH | 没有相关权限 | 请参阅 [产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012711988.md)、[开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012715211.md) |
+| 401 | SIGN_ERROR | 签名验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 403 | NOT\_ENOUGH | 资金不足 | 确认出资商户余额充足 |
-| 429 | FREQUENCY\_LIMIT\_EXCEED | 频率超限 | 接口请求频率超限，当前请求结果不明确，请降低请求接口频率后，使用相同参数重试 |
-| 429 | RATELIMIT\_EXCEEDED | 频率超限 | 接口或同一单号请求频率超限，当前请求结果不明确，请降低请求接口频率，使用相同参数重试 |
-| 429 | FREQUENCY\_LIMIT | 频率超限 | 接口或同一单号请求频率超限，当前请求结果不明确，请降低请求接口频率，使用相同参数重试 |
-| 400 | ALREADY\_EXISTS | 订单已存在 | 单据状态已经到终态，无法发起转账，请通过查单接口确认转账结果 |
+| 403 | NOT_ENOUGH | 资金不足 | 确认出资商户余额充足 |
+| 429 | FREQUENCY_LIMIT_EXCEED | 频率超限 | 接口请求频率超限，当前请求结果不明确，请降低请求接口频率后，使用相同参数重试 |
+| 429 | RATELIMIT_EXCEEDED | 频率超限 | 接口或同一单号请求频率超限，当前请求结果不明确，请降低请求接口频率，使用相同参数重试 |
+| 429 | FREQUENCY_LIMIT | 频率超限 | 接口或同一单号请求频率超限，当前请求结果不明确，请降低请求接口频率，使用相同参数重试 |
+| 400 | ALREADY_EXISTS | 订单已存在 | 单据状态已经到终态，无法发起转账，请通过查单接口确认转账结果 |
 
 请求示例
 
```

### 创建支付分订单
- ID: `4012587900`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587900.md
- 更新时间变更: 2025-03-06 08:16:47 -> 2026-12-25 02:24:12
- 本地文件: `pages/4012587900.md`

```diff
--- old.md
+++ new.md
@@ -1,3 +1,5 @@
+>更新时间：2026.12.25
+
 当用户申请使用服务时，商户可通过此接口申请创建微信支付分订单，创单成功后，订单状态state为CREATED已创建。
 
 注：该接口支持原参重入，相同参数重复调用可以返回成功。
@@ -26,30 +28,30 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_no | string(32) | true | 【商户服务订单号】商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124; 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| out_order_no | string(32) | true | 【商户服务订单号】商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124; 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 | appid | string(32) | true | 【公众账号ID】是微信开放平台和微信公众平台为开发者的应用程序(APP、小程序、公众号)提供的一个唯一标识。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在商户平台中绑定，详见[直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | service_id | string(32) | true | 【服务ID】商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | service_introduction | string(20) | true | 【服务信息】用于介绍本订单所提供的服务 ，长度不能超过20个字符(汉字、数字、字母、特殊符号都按照1个字符计算)。 |
-| post_payments | array[Payment] | false | 【后付费项目】用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
-| post_payments.name | string(20) | true | 【付费名称】不能超过20个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型，数量范围为\[1,100\]。相同的后付费项目建议合并计算amount和count |
-| post_discounts | array[ServiceOrderCoupon] | false | 【商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
+| post_payments | array[object] | false | 【后付费项目】用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
+| post_payments.name | string(20) | true | 【付费名称】不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型，数量范围为[1,100]。相同的后付费项目建议合并计算amount和count |
+| post_discounts | array[object] | false | 【商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | true | 【优惠名称】用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
 | post_discounts.description | string(30) | true | 【优惠说明】用于描述优惠项目使用条件，不超过30个字符。 |
-| post_discounts.count | integer | false | 【优惠数量】整型，数量范围为\[1,100\]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
+| post_discounts.count | integer | false | 【优惠数量】整型，数量范围为[1,100]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
 | time_range | object | true | 【服务时间段】用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | true | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end\_time 必须晚于或等于 start\_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | true | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end_time 必须晚于或等于 start_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【服务位置】用于描述用户使用服务的地理位置 |
 | location.start_location | string(20) | false | 【服务开始地点】用户开始使用服务的地点，不超过20个字符。 |
 | location.end_location | string(20) | false | 【服务结束地点】用户结束使用服务的地点，不超过20个字符。 |
 | risk_fund | object | true | 【服务风险金】本笔订单的风险金额描述 |
-| risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>DEPOSIT：代表押金<br>ADVANCE：代表预付款<br>CASH\_DEPOSIT：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ESTIMATE\_ORDER\_COST”，代表订单预估费用。<br>详细说明参考[先免模式和先享模式产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012587050.md) |
-| risk_fund.amount | integer | true | 【风险金额】这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total\_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total\_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
+| risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>DEPOSIT：代表押金<br>ADVANCE：代表预付款<br>CASH_DEPOSIT：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ESTIMATE_ORDER_COST”，代表订单预估费用。<br>详细说明参考[先免模式和先享模式产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012587050.md) |
+| risk_fund.amount | integer | true | 【风险金额】这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
 | risk_fund.description | string(30) | false | 【风险说明】用于描述说明该风险金，不能超过30字符。 |
 | attach | string(256) | false | 【商户数据包】商户在创建订单时传入的自定义数据包，用户不可见。用于存放订单的商户自定义数据，需要先进行urlencode编码，总长度不超过256字符。确认订单回调和支付成功回调时会回传该字段给商户。 |
 | notify_url | string(255) | true | 【商户回调地址】商户接收[确认订单回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012587953.md)和[支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012587960.md)的地址，创单时传入，需按照[notify-url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md)规范填写。 |
@@ -57,7 +59,7 @@
 | device | object | false | 【设备信息】 |
 | device.start_device_id | string(50) | false | 【服务开始的设备ID】 某一设备在商户对应服务ID下的唯一标识，由商户自行填写，建议采用设备SN值。售货机、充电宝、充电桩等无人自助设备行业必传。 |
 | device.end_device_id | string(50) | false | 【服务结束的设备ID】 某一设备在商户对应服务ID下的唯一标识，由商户自行填写，建议采用设备SN值。售货机、充电宝、充电桩等无人自助设备行业必传。 |
-| device.materiel_no | string(100) | false | 【物料编码】 若商户参与政策，则填写微信支付运营给到商家的对应加参后的URL链接；若商家未参与政策，则填写商家自有的URL链接。 |
+| device.materiel_no | string(100) | false | 【物料URL】 若商户参与政策，则填写微信支付运营给到商家的对应加参后的URL链接；若商家未参与政策，则填写商家自有的URL链接。 |
 ## 应答参数
 
 200 OK
@@ -66,15 +68,15 @@
 | --- |  --- | --- | --- |
 | appid | string(32) | true | 【公众账号ID】是微信开放平台和微信公众平台为开发者的应用程序(APP、小程序、公众号)提供的一个唯一标识。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在商户平台中绑定，详见[直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | mchid | string(32) | true | 【商户号】调用支付分创单接口提交的商户号，商户号需开通支付分产品权限，且与appid有绑定关系，详见[直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。 |
-| out_order_no | string(32) | true | 【商户服务订单号】商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124; 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| out_order_no | string(32) | true | 【商户服务订单号】商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124; 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 | service_id | string(32) | true | 【服务ID】商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | service_introduction | string(20) | true | 【服务信息】用于介绍本订单所提供的服务 ，长度不能超过20个字符(汉字、数字、字母、特殊符号都按照1个字符计算)。 |
-| state | string(32) | true | 【服务订单状态】表示支付分订单状态<br>CREATED:商户已创建服务订单<br>DOING:服务订单进行中<br>DONE:服务订单完成(终态)<br>REVOKED:商户取消服务订单(终态)<br>EXPIRED:服务订单已失效，"商户已创建服务订单"状态超过30天未变动，则订单失效(终态)<br>该状态需结合collection.state字段和state\_description字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
-| state_description | string | false | 【订单状态说明】此参数用于对服务订单处于DOING状态时的附加说明，非DOIING状态将不会返回该参数。具体状态如下：<br>USER\_CONFIRM：用户已确认状态，表示用户成功确认订单后所处状态。<br>MCH\_COMPLETE：商户已完结状态，指商户调用完结接口成功后至扣款成功前的状态。<br>该状态需结合collection.state字段和state字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
-| post_payments | array[object] | false | 【后付费项目】用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
-| post_payments.name | string(20) | false | 【付费名称】不能超过20个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) 传参。 |
-| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| state | string(32) | true | 【服务订单状态】表示支付分订单状态<br>CREATED:商户已创建服务订单<br>DOING:服务订单进行中<br>DONE:服务订单完成(终态)<br>REVOKED:商户取消服务订单(终态)<br>EXPIRED:服务订单已失效，"商户已创建服务订单"状态超过30天未变动，则订单失效(终态)<br>该状态需结合collection.state字段和state_description字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
+| state_description | string | false | 【订单状态说明】此参数用于对服务订单处于DOING状态时的附加说明，非DOIING状态将不会返回该参数。具体状态如下：<br>USER_CONFIRM：用户已确认状态，表示用户成功确认订单后所处状态。<br>MCH_COMPLETE：商户已完结状态，指商户调用完结接口成功后至扣款成功前的状态。<br>该状态需结合collection.state字段和state字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
+| post_payments | array[object] | false | 【后付费项目】用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
+| post_payments.name | string(20) | false | 【付费名称】不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) 传参。 |
+| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
 | post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型。相同的后付费项目建议合并计算amount和count |
 | post_discounts | array[object] | false | 【后付费商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
@@ -82,12 +84,12 @@
 | post_discounts.amount | integer | false | 【优惠金额】优惠金额 |
 | post_discounts.count | integer | false | 【优惠数量】整型，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
 | risk_fund | object | false | 【服务风险金】本笔订单的风险金额描述 |
-| risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>DEPOSIT：代表押金<br>ADVANCE：代表预付款<br>CASH\_DEPOSIT：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ESTIMATE\_ORDER\_COST”，代表订单预估费用。<br>详细说明参考[先免模式和先享模式产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012587050.md) |
-| risk_fund.amount | integer | true | 【风险金额】<br>这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total\_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total\_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
+| risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>DEPOSIT：代表押金<br>ADVANCE：代表预付款<br>CASH_DEPOSIT：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ESTIMATE_ORDER_COST”，代表订单预估费用。<br>详细说明参考[先免模式和先享模式产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012587050.md) |
+| risk_fund.amount | integer | true | 【风险金额】<br>这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
 | risk_fund.description | string(30) | false | 【风险说明】用于描述说明该风险金，不能超过30字符。 |
 | time_range | object | false | 【服务时间段】用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end\_time 必须晚于或等于 start\_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end_time 必须晚于或等于 start_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【服务位置】服务使用的开始位置和结束位置 |
@@ -96,30 +98,30 @@
 | attach | string(256) | false | 【商户数据包】商户在创建订单时传入的自定义数据包，用户不可见。用于存放订单的商户自定义数据，需要先进行urlencode编码，总长度不超过256字符。确认订单回调和支付成功回调时会回传该字段给商户。 |
 | notify_url | string(256) | false | 【商户回调地址】商户接收[确认订单回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012587953.md)和[支付成功回调通知](https://pay.weixin.qq.com/doc/v3/merchant/4012587960.md)的地址，创单时传入，需按照[notify-url填写注意事项](https://pay.weixin.qq.com/doc/v3/merchant/4012075420.md)规范填写。 |
 | order_id | string(64) | true | 【微信支付服务订单号】支付分订单在微信侧的唯一标识，31位数字，开头由1000000000+年月日组成。 |
-| package | string(300) | true | 【跳转微信侧小程序订单数据】创建支付分订单成功后返回，用于拉起支付分小程序确认订单页面，由数字大小写字母\_-符号组成，不超过300字符。 |
+| package | string(300) | true | 【跳转微信侧小程序订单数据】创建支付分订单成功后返回，用于拉起支付分小程序确认订单页面，由数字大小写字母_-符号组成，不超过300字符。 |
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
-| 400 | INVALID\_ORDER\_STATE | 单据状态错误 | 确认操作是否符合流程 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
-| 400 | ORDER\_CANCELED | 单据已取消 | 当前状态无需操作 |
-| 400 | ORDER\_DONE | 订单已完成 | 当前状态无需操作 |
-| 403 | NO\_AUTH | 商户信息不合法 | 登录商户平台核对，传入正确信息 |
-| 404 | ORDER\_NOT\_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
+| 400 | INVALID_ORDER_STATE | 单据状态错误 | 确认操作是否符合流程 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
+| 400 | ORDER_CANCELED | 单据已取消 | 当前状态无需操作 |
+| 400 | ORDER_DONE | 订单已完成 | 当前状态无需操作 |
+| 403 | NO_AUTH | 商户信息不合法 | 登录商户平台核对，传入正确信息 |
+| 404 | ORDER_NOT_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
+| 500 | SYSTEM_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
 
 请求示例
 
```

### 查询支付分订单
- ID: `4012587902`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587902.md
- 更新时间变更: 2026-12-23 07:22:26 -> 2026-12-25 07:16:55
- 本地文件: `pages/4012587902.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 当商户创建支付分订单成功后当商户创建支付分订单成功后，可以通过该接口查询订单状态，可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)做业务逻辑处理。
 
@@ -58,18 +58,18 @@
 | risk_fund.description | string(30) | false | 【风险说明】用于描述说明该风险金，不能超过30字符。 |
 | total_amount | integer | false | 【总金额】订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total_amount<=创单risk_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total_amount<=服务ID风险金额上限。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
 | need_collection | boolean | false | 【是否需要收款】订单是否需要收款，固定返回true需收款。 |
-| collection | Collection | false | 【收款信息】订单收款信息，仅在调用[完结订单](https://pay.weixin.qq.com/doc/v3/merchant/4012587955.md)后返回(若完结订单 total_amount 等于 0 元，则不返回此字段)。 |
+| collection | object | false | 【收款信息】订单收款信息，仅在调用[完结订单](https://pay.weixin.qq.com/doc/v3/merchant/4012587955.md)后返回(若完结订单 total_amount 等于 0 元，则不返回此字段)。 |
 | collection.state | string(32) | true | 【收款状态】<br>USER_PAYING：待支付<br>USER_PAID：已支付<br>该状态需结合state字段和state_description字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
 | collection.total_amount | integer | false | 【总收款金额】订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total_amount<=创单risk_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total_amount<=服务ID风险金额上限。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
 | collection.paying_amount | integer | false | 【待收金额】用户待支付金额，完结成功后收款成功前，等于订单收款总金额total_amount。收款成功后为0。 |
 | collection.paid_amount | integer | false | 【已收金额】用户已支付金额，完结成功后收款成功前为0，收款成功后等于订单收款总金额total_amount。 |
-| collection.details | array[Detail] | false | 【收款明细列表】收款明细列表。 |
+| collection.details | array[object] | false | 【收款明细列表】收款明细列表。 |
 | collection.details.seq | integer | false | 【收款序号】收款明细编号，从1开始递增 |
 | collection.details.amount | integer | false | 【单笔收款金额】本次实际收款金额 |
 | collection.details.paid_type | string(32) | false | 【收款成功渠道】NEWTON：微信支付分渠道，通过微信支付分渠道自动扣款或用户在支付分订单页主动支付后返回。<br>MCH：商户渠道，用户通过其他渠道支付后，商户调用[同步服务订单信息](https://pay.weixin.qq.com/doc/v3/merchant/4012587962.md)接口成功后返回。<br>该状态需结合state字段和collection.state字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
 | collection.details.paid_time | string(32) | false | 【收款成功时间】支付分订单支付成功时间，yyyyMMddHHmmss格式。 |
 | collection.details.transaction_id | string(64) | false | 【微信支付交易单号】通过支付分渠道收款成功后返回的微信支付订单号(通过微信支付分渠道自动扣款或用户在支付分订单页主动支付后返回)，等于普通支付接口中的transaction_id，[申请退款](https://pay.weixin.qq.com/doc/v3/merchant/4012587971.md)需使用该单号。 |
-| collection.details.promotion_detail | array[PromotionDetail] | false | 【优惠功能】代金券信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
+| collection.details.promotion_detail | array[object] | false | 【优惠功能】代金券信息，当订单支付时，有使用代金券时，该字段将返回所使用的代金券信息。 |
 | collection.details.promotion_detail.coupon_id | string(32) | true | 【券ID】代金券id，单张代金券的编号 |
 | collection.details.promotion_detail.name | string(64) | false | 【优惠名称】代金券名称，代金券活动的名称 |
 | collection.details.promotion_detail.scope | string(32) | false | 【优惠范围】优惠活动中代金券的适用范围，分为两种类型：<br>1、GLOBAL：全场代金券-以订单整体可优惠的金额为优惠门槛的代金券；<br>2、SINGLE：单品优惠-以订单中具体某个单品的总金额为优惠门槛的代金券 |
@@ -80,13 +80,13 @@
 | collection.details.promotion_detail.merchant_contribute | integer | false | 【商户出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“商户出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | collection.details.promotion_detail.other_contribute | integer | false | 【其他出资】代金券有三种出资类型：微信出资、商户出资和其他出资。本参数将返回选择“其他出资类型”时的优惠券面额。<br>1、创建代金券后默认为商户出资类型。如需使用其他两种类型，请与相关行业运营进行沟通。<br>2、在 wechatpay_contribute、merchant_contribute 和 other_contribute 这三个字段中，仅有一个字段会返回出资金额。具体返回哪个字段取决于代金券批次的配置。 |
 | collection.details.promotion_detail.currency | string(32) | false | 【优惠币种】代金券金额所对应的货币种类：CNY：人民币，境内商户号仅支持人民币。 |
-| collection.details.promotion_detail.goods_detail | array[GoodsDetail] | false | 【单品列表】单品列表 |
+| collection.details.promotion_detail.goods_detail | array[object] | false | 【单品列表】单品列表 |
 | collection.details.promotion_detail.goods_detail.goods_id | string(32) | true | 【商品编码】商品编码 |
 | collection.details.promotion_detail.goods_detail.quantity | integer | false | 【商品数量】商品数量 |
 | collection.details.promotion_detail.goods_detail.unit_price | integer | false | 【商品价格】商品价格 |
 | collection.details.promotion_detail.goods_detail.discount_amount | integer | false | 【商品优惠金额】商品优惠金额 |
 | collection.details.promotion_detail.goods_detail.goods_remark | string(128) | false | 【商品备注】商品备注 |
-| time_range | TimeRange | false | 【服务时间】用于描述订单的服务开始和结束时间。 |
+| time_range | object | false | 【服务时间】用于描述订单的服务开始和结束时间。 |
 | time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
 | time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end_time 必须晚于或等于 start_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
```

### 完结支付分订单
- ID: `4012587955`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587955.md
- 更新时间变更: 2025-03-06 08:16:29 -> 2026-12-25 02:28:03
- 本地文件: `pages/4012587955.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
-服务完成后，商户调用本接口，通知微信支付服务已结束(collection.state参数变为USER\_PAYING状态，即用户待支付状态)。
+>更新时间：2026.12.25
+
+服务完成后，商户调用本接口，通知微信支付服务已结束(collection.state参数变为USER_PAYING状态，即用户待支付状态)。
 
 注意：
 
-1、在接口参数中，商户需要通过post\_payments字段，上传本笔订单实际的付费项目明细，不同的场景有不同的传值要求，详见：[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)。
+1、在接口参数中，商户需要通过post_payments字段，上传本笔订单实际的付费项目明细，不同的场景有不同的传值要求，详见：[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)。
 
 2、完结后微信支付会按照一定频率自动发起扣款，直到扣款成功，中间不会自动失效。商户可参考[开发指引](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md)做业务逻辑处理。
 
@@ -30,26 +32,26 @@
 ### Path 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_no | string(64) | true | 【商户服务订单号】商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124; 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| out_order_no | string(64) | true | 【商户服务订单号】商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124; 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | appid | string(32) | true | 【公众账号ID】是微信开放平台和微信公众平台为开发者的应用程序(APP、小程序、公众号)提供的一个唯一标识。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在商户平台中绑定，详见[直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | service_id | string(32) | true | 【服务ID】商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
-| post_payments | array[Payment] | true | 【后付费项目】用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
-| post_payments.name | string(20) | true | 【付费名称】不能超过20个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) 传参。 |
-| post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型，数量范围为\[1,100\]。相同的后付费项目建议合并计算amount和count |
-| post_discounts | array[ServiceOrderCoupon] | false | 【商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
+| post_payments | array[object] | true | 【后付费项目】用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
+| post_payments.name | string(20) | true | 【付费名称】不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) 传参。 |
+| post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型，数量范围为[1,100]。相同的后付费项目建议合并计算amount和count |
+| post_discounts | array[object] | false | 【商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | true | 【优惠名称】用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
 | post_discounts.description | string(30) | true | 【优惠说明】用于描述优惠项目使用条件，不超过30个字符。 |
-| post_discounts.amount | integer | false | 【优惠金额】优惠项目金额。<br>需满足计算条件：total\_amount = 后付费项目金额(post\_payments.amount总和) - 优惠项目金额(post\_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
-| post_discounts.count | integer | false | 【优惠数量】整型，数量范围为\[1,100\]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
-| total_amount | integer | true | 【总金额】订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total\_amount<=创单risk\_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total\_amount<=服务ID风险金额上限。<br>需满足计算条件：total\_amount = 后付费项目金额(post\_payments.amount总和) - 优惠项目金额(post\_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
+| post_discounts.amount | integer | false | 【优惠金额】优惠项目金额。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
+| post_discounts.count | integer | false | 【优惠数量】整型，数量范围为[1,100]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
+| total_amount | integer | true | 【总金额】订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total_amount<=创单risk_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total_amount<=服务ID风险金额上限。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
 | time_range | object | false | 【实际服务时间段】用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间，若创单传入了该字段且和实际服务结束时间一致(无需修改)则该参数可以不填。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：end\_time 必须晚于或等于 start\_time，end\_time 必须早于或等于商户调用完结接口当前时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time，且end\_time必须早于商户调用完结接口当前时间。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间，若创单传入了该字段且和实际服务结束时间一致(无需修改)则该参数可以不填。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：end_time 必须晚于或等于 start_time，end_time 必须早于或等于商户调用完结接口当前时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time，且end_time必须早于商户调用完结接口当前时间。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【实际服务位置】服务使用的开始位置和结束位置 |
@@ -59,7 +61,7 @@
 | device | object | false | 【设备信息】 |
 | device.start_device_id | string(50) | false | 【服务开始的设备ID】 某一设备在商户对应服务ID下的唯一标识，由商户自行填写，建议采用设备SN值。售货机、充电宝、充电桩等无人自助设备行业必传。 |
 | device.end_device_id | string(50) | false | 【服务结束的设备ID】 某一设备在商户对应服务ID下的唯一标识，由商户自行填写，建议采用设备SN值。售货机、充电宝、充电桩等无人自助设备行业必传。 |
-| device.materiel_no | string(100) | false | 【物料编码】 若商户参与政策，则填写微信支付运营给到商家的对应加参后的URL链接；若商家未参与政策，则填写商家自有的URL链接。 |
+| device.materiel_no | string(100) | false | 【物料URL】 若商户参与政策，则填写微信支付运营给到商家的对应加参后的URL链接；若商家未参与政策，则填写商家自有的URL链接。 |
 ## 应答参数
 
 200 OK
@@ -68,16 +70,16 @@
 | --- |  --- | --- | --- |
 | appid | string(32) | true | 【公众账号ID】是微信开放平台和微信公众平台为开发者的应用程序(APP、小程序、公众号)提供的一个唯一标识。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在商户平台中绑定，详见[直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | mchid | string(32) | true | 【商户号】调用支付分创单接口提交的商户号，商户号需开通支付分产品权限，且与appid有绑定关系，详见 [直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。 |
-| out_order_no | string(32) | true | 【商户服务订单号】商户系统内部服务订单号，商户在创建支付分接口中填入的out\_order\_no参数，调用支付分查单接口时out\_order\_no字段和query\_id字段必填一个(不允许都填写或都不填写)。 |
+| out_order_no | string(32) | true | 【商户服务订单号】商户系统内部服务订单号，商户在创建支付分接口中填入的out_order_no参数，调用支付分查单接口时out_order_no字段和query_id字段必填一个(不允许都填写或都不填写)。 |
 | service_id | string(32) | true | 【服务ID】商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | service_introduction | string(20) | true | 【服务信息】用于介绍本订单所提供的服务 ，长度不能超过20个字符(汉字、数字、字母、特殊符号都按照1个字符计算)。 |
-| state | string(32) | true | 【服务订单状态】表示支付分订单状态<br>CREATED:商户已创建服务订单<br>DOING:服务订单进行中<br>DONE:服务订单完成(终态)<br>REVOKED:商户取消服务订单(终态)<br>EXPIRED:服务订单已失效，"商户已创建服务订单"状态超过30天未变动，则订单失效(终态)<br>该状态需结合collection.state字段和state\_description字段一起判断，具体可参考 [支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
-| state_description | string | false | 【订单状态说明】此参数用于对服务订单处于DOING状态时的附加说明，非DOIING状态将不会返回该参数。具体状态如下：<br>USER\_CONFIRM：用户已确认状态，表示用户成功确认订单后所处状态。<br>MCH\_COMPLETE：商户已完结状态，指商户调用完结接口成功后至扣款成功前的状态。<br>该状态需结合collection.state字段和state字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
-| total_amount | integer | true | 【商户收款总金额】订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total\_amount<=创单risk\_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total\_amount<=服务ID风险金额上限。<br>需满足计算条件：total\_amount = 后付费项目金额(post\_payments.amount总和) - 优惠项目金额(post\_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
-| post_payments | array[object] | false | 【后付费项目】用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
-| post_payments.name | string(20) | false | 【付费名称】不能超过20个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
-| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| state | string(32) | true | 【服务订单状态】表示支付分订单状态<br>CREATED:商户已创建服务订单<br>DOING:服务订单进行中<br>DONE:服务订单完成(终态)<br>REVOKED:商户取消服务订单(终态)<br>EXPIRED:服务订单已失效，"商户已创建服务订单"状态超过30天未变动，则订单失效(终态)<br>该状态需结合collection.state字段和state_description字段一起判断，具体可参考 [支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
+| state_description | string | false | 【订单状态说明】此参数用于对服务订单处于DOING状态时的附加说明，非DOIING状态将不会返回该参数。具体状态如下：<br>USER_CONFIRM：用户已确认状态，表示用户成功确认订单后所处状态。<br>MCH_COMPLETE：商户已完结状态，指商户调用完结接口成功后至扣款成功前的状态。<br>该状态需结合collection.state字段和state字段一起判断，具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4012587166.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
+| total_amount | integer | true | 【商户收款总金额】订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total_amount<=创单risk_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total_amount<=服务ID风险金额上限。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
+| post_payments | array[object] | false | 【后付费项目】用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
+| post_payments.name | string(20) | false | 【付费名称】不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
+| post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
 | post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型。相同的后付费项目建议合并计算amount和count |
 | post_discounts | array[object] | false | 【后付费商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
@@ -85,12 +87,12 @@
 | post_discounts.amount | integer | false | 【优惠金额】优惠项目金额 |
 | post_discounts.count | integer | false | 【优惠数量】整型，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
 | risk_fund | object | false | 【服务风险金】本笔订单的风险金额描述 |
-| risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>DEPOSIT：代表押金<br>ADVANCE：代表预付款<br>CASH\_DEPOSIT：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ESTIMATE\_ORDER\_COST”，代表订单预估费用。<br>详细说明参考[先免模式和先享模式产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012587050.md) |
-| risk_fund.amount | integer | true | 【风险金额】这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total\_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total\_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
+| risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>DEPOSIT：代表押金<br>ADVANCE：代表预付款<br>CASH_DEPOSIT：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ESTIMATE_ORDER_COST”，代表订单预估费用。<br>详细说明参考[先免模式和先享模式产品介绍](https://pay.weixin.qq.com/doc/v3/merchant/4012587050.md) |
+| risk_fund.amount | integer | true | 【风险金额】这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
 | risk_fund.description | string(30) | false | 【风险说明】用于描述说明该风险金，不能超过30字符。 |
 | time_range | object | false | 【服务时间段】用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间，若创单传入了该字段且和实际服务结束时间一致(无需修改)则该参数可以不填。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：end\_time 必须晚于或等于 start\_time，end\_time 必须早于或等于商户调用完结接口当前时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time，且end\_time必须早于商户调用完结接口当前时间。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间，若创单传入了该字段且和实际服务结束时间一致(无需修改)则该参数可以不填。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：end_time 必须晚于或等于 start_time，end_time 必须早于或等于商户调用完结接口当前时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time，且end_time必须早于商户调用完结接口当前时间。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【服务位置】服务使用的开始位置和结束位置 |
@@ -103,23 +105,23 @@
 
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
-| 400 | INVALID\_ORDER\_STATE | 单据状态错误 | 确认操作是否符合流程 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
-| 400 | ORDER\_CANCELED | 单据已取消 | 当前状态无需操作 |
-| 400 | ORDER\_DONE | 订单已完成 | 当前状态无需操作 |
-| 403 | NO\_AUTH | 商户信息不合法 | 登录商户平台核对，传入正确信息 |
-| 404 | ORDER\_NOT\_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
+| 400 | INVALID_ORDER_STATE | 单据状态错误 | 确认操作是否符合流程 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
+| 400 | ORDER_CANCELED | 单据已取消 | 当前状态无需操作 |
+| 400 | ORDER_DONE | 订单已完成 | 当前状态无需操作 |
+| 403 | NO_AUTH | 商户信息不合法 | 登录商户平台核对，传入正确信息 |
+| 404 | ORDER_NOT_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
+| 500 | SYSTEM_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
 
 请求示例
 
@@ -170,7 +172,6 @@
     "end_time_remark" : "备注2"
   },
   "location" : {
-    "start_location" : "嗨客时尚主题展餐厅",
     "end_location" : "嗨客时尚主题展餐厅"
   },
   "order_id" : "15646546545165651651",
```

### 修改订单金额
- ID: `4012587957`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587957.md
- 更新时间变更: 2026-12-23 07:27:19 -> 2026-12-25 07:18:34
- 本地文件: `pages/4012587957.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 订单collection.state为USER_PAYING待支付状态时，商户可调用该接口下调收款金额。
 
@@ -40,12 +40,12 @@
 | --- |  --- | --- | --- |
 | appid | string(32) | true | 【公众账号ID】是微信开放平台和微信公众平台为开发者的应用程序(APP、小程序、公众号)提供的一个唯一标识。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在商户平台中绑定，详见[直连商户与AppID账号关联管理](https://kf.qq.com/faq/1801116VJfua1801113QVNVz.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | service_id | string(32) | true | 【服务ID】商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
-| post_payments | array[Payment] | true | 【后付费项目】用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
+| post_payments | array[object] | true | 【后付费项目】用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) |
 | post_payments.name | string(20) | true | 【付费名称】不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
 | post_payments.amount | integer | false | 【付费金额】付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分。需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md)传参。 |
 | post_payments.description | string(30) | false | 【付费说明】对付费项目的详细说明，不超过30个字符，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/merchant/4012587259.md) 传参。 |
 | post_payments.count | integer | false | 【付费数量】后付费项目的数量，为整型。相同的后付费项目建议合并计算amount和count |
-| post_discounts | array[ServiceOrderCoupon] | false | 【后付费商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
+| post_discounts | array[object] | false | 【后付费商户优惠】用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
 | post_discounts.description | string(30) | false | 【优惠说明】用于描述优惠项目使用条件，不超过30个字符。 |
 | post_discounts.amount | integer | false | 【优惠金额】优惠项目金额<br>需满足计算条件:total amount=后付费项目金额(post_payments.amount总和)-优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
@@ -169,13 +169,13 @@
   "state" : "CREATED",
   "state_description" : "MCH_COMPLETE",
   "post_payments" : [
-      {
-        "name" : "就餐费用",
-        "amount" : 40000,
-        "description" : "就餐人均100元",
-        "count" : 4
-      }
-    ],
+    {
+      "name" : "就餐费用",
+      "amount" : 40000,
+      "description" : "就餐人均100元",
+      "count" : 4
+    }
+  ],
   "post_discounts" : [
     {
       "name" : "满20减1元",
@@ -218,7 +218,6 @@
   },
   "attach" : "Easdfowealsdkjfnlaksjdlfkwqoi&wl3l2sald",
   "notify_url" : "https://api.test.com",
-  "openid" : "oUpF8uMuAJO_M2pxb1Q9zNjWeS6o",
   "order_id" : "0000300001201908301055157220022"
 }
 
```

### 同步订单状态
- ID: `4012587962`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587962.md
- 更新时间变更: 2026-12-23 08:37:31 -> 2026-12-25 07:17:59
- 本地文件: `pages/4012587962.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 订单collection.state为USER_PAYING待支付状态时，如果用户通过其他渠道支付了，商户可调用该接口将支付分订单改为已完成状态。
 
@@ -147,8 +147,7 @@
     {
       "name" : "满20减1元",
       "description" : "不与其他优惠叠加",
-      "amount" : 100,
-      "count" : 2
+      "amount" : 100
     }
   ],
   "risk_fund" : {
@@ -165,7 +164,6 @@
     "paid_amount" : 10000,
     "details" : [
       {
-        "seq" : 1,
         "amount" : 10000,
         "paid_type" : "NEWTON",
         "paid_time" : "20091225091210",
```

### 查询退款
- ID: `4012587973`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012587973.md
- 更新时间变更: 2026-12-01 08:01:53 -> 2026-12-25 02:48:56
- 本地文件: `pages/4012587973.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.01
+>更新时间：2026.12.25
 
 提交退款申请后，通过调用该接口查询退款状态。退款有一定延时，建议查询退款状态在提交退款申请后1分钟发起，一般来说零钱支付的退款5分钟内到账，银行卡支付的退款1-3个工作日到账。
 
@@ -25,7 +25,7 @@
 ### Path 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母\_-&#124;@ ，同一退款单号多次请求只退一笔。 |
+| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母_-&#124;@ ，同一退款单号多次请求只退一笔。 |
 ## 应答参数
 
 200 OK
@@ -33,21 +33,21 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | refund_id | string(32) | true | 【微信支付退款号】微信侧返回的退款单唯一标识，由数字组成，50或52开头。 |
-| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母\_-&#124;@ ，同一退款单号多次请求只退一笔。 |
+| out_refund_no | string(64) | true | 【商户退款单号】商户系统内部的退款单号，商户系统内部唯一，只能是数字、大小写字母_-&#124;@ ，同一退款单号多次请求只退一笔。 |
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付分扣款单的唯一标识，非0元结单且支付分渠道扣款成功后[支付成功回调](https://pay.weixin.qq.com/doc/v3/merchant/4012587960.md)和[查询支付分订单](https://pay.weixin.qq.com/doc/v3/merchant/4012587902.md)返回的收款信息明细collection.details中包含该字段。 |
 | out_trade_no | string(32) | true | 【商户订单号】支付分轮询扣款时生成的商户订单号。 |
-| channel | string | true | 【退款渠道】本单资金实际的退款渠道<br>可选取值：<br><ul><li>ORIGINAL: 原路退款</li><li>BALANCE: 退回到余额</li><li>OTHER\_BALANCE: 原账户异常退到其他余额账户</li><li>OTHER\_BANKCARD: 原银行卡异常退到其他银行卡</li></ul> |
+| channel | string | true | 【退款渠道】本单资金实际的退款渠道<br>可选取值：<br><ul><li>ORIGINAL: 原路退款</li><li>BALANCE: 退回到余额</li><li>OTHER_BALANCE: 原账户异常退到其他余额账户</li><li>OTHER_BANKCARD: 原银行卡异常退到其他银行卡</li></ul> |
 | user_received_account | string(64) | true | 【退款入账账户】退款单入账方。<br>取值有以下几种情况:<br>退回银行卡：{银行名称}{卡类型}<br>退回支付用户零钱：支付用户零钱<br>退还商户：商户基本账户商户结算银行账户<br>退回支付用户零钱通：支付用户零钱通<br>退回支付用户银行电子账户：支付用户银行电子账户<br>退回支付用户零花钱：支付用户零花钱<br>退回用户经营账户：用户经营账户<br>退回支付用户来华零钱包：支付用户来华零钱包<br>退回企业支付商户：企业支付商户<br>退回支付用户小金罐：支付用户小金罐<br>退回支付用户分付：支付用户分付<br>退回微银通：{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】退款成功时间，退款状态status为SUCCESS（退款成功）时，返回该字段。遵循rfc3339标准格式，格式为YYYY-MM-DDTHH:mm:ss+TIMEZONE，YYYY-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】退款受理时间，遵循rfc3339标准格式，格式为YYYY-MM-DDTHH:mm:ss+TIMEZONE，YYYY-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单状态。<br>可选取值：<br><ul><li>SUCCESS: 退款成功</li><li>CLOSED: 退款关闭</li><li>PROCESSING: 退款处理中</li><li>ABNORMAL: 退款异常，需商户平台手动处理，参考[交易退款方法介绍](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)</li></ul> |
-| funds_account | string | false | 【资金账户】退款所使用资金对应的资金账户类型<br>可选取值：<br><ul><li>UNSETTLED: 未结算资金</li><li>AVAILABLE: 可用余额</li><li>UNAVAILABLE: 不可用余额</li><li>OPERATION: 运营户</li><li>BASIC: 基本账户（含可用余额和不可用余额）</li><li>ECNY\_BASIC: 数字人民币基本账户</li></ul> |
+| funds_account | string | false | 【资金账户】退款所使用资金对应的资金账户类型<br>可选取值：<br><ul><li>UNSETTLED: 未结算资金</li><li>AVAILABLE: 可用余额</li><li>UNAVAILABLE: 不可用余额</li><li>OPERATION: 运营户</li><li>BASIC: 基本账户（含可用余额和不可用余额）</li><li>ECNY_BASIC: 数字人民币基本账户</li></ul> |
 | amount | object | true | 【金额信息】金额详细信息 |
 | amount.total | integer | true | 【订单金额】原支付交易的订单总金额，单位为分，只能为整数。 |
 | amount.refund | integer | true | 【退款金额】申请退款时传的退款金额，整型，单位为分。 |
 | amount.from | array[object] | false | 【退款出资账户及金额】申请退款时传的出资账户类型及出资金额。 |
-| amount.account | string | true | 【出资账户类型】出资账户类型<br>可选取值：<br><ul><li>AVAILABLE: 可用余额</li><li>UNAVAILABLE: 不可用余额</li></ul> |
-| amount.amount | integer | true | 【出资金额】对应账户出资金额，单位为分 |
+| amount.from.account | string | true | 【出资账户类型】出资账户类型<br>可选取值：<br><ul><li>AVAILABLE: 可用余额</li><li>UNAVAILABLE: 不可用余额</li></ul> |
+| amount.from.amount | integer | true | 【出资金额】对应账户出资金额，单位为分 |
 | amount.payer_total | integer | true | 【用户支付金额】用户现金支付金额，整型，单位为分，例如10元订单用户使用了2元代金券，则该金额为用户实际支付的8元。 |
 | amount.payer_refund | integer | true | 【用户退款金额】指用户实际收到的现金退款金额，数据类型为整型，单位为分。例如在一个10元的订单中，用户使用了2元的代金券，若商户申请退款5元，则用户将收到4元的现金退款(即该字段所示金额)和1元的代金券退款。<br>注：部分退款用户无法继续使用代金券，只有在订单全额退款且代金券未过期的情况下，用户才能继续使用代金券。<br>详情参考 [含优惠退款说明](https://docs.qq.com/doc/DT2NWT3h1ZUpKbXph) |
 | amount.settlement_refund | integer | true | 【应结退款金额】去掉免充值代金券退款金额后的退款金额，整型，单位为分，例如10元订单用户使用了2元代金券(一张免充值1元 + 一张预充值1元)，商户申请退款5元，则该金额为 退款金额5元 - 0.5元免充值代金券退款金额 = 4.5元。 |
@@ -74,19 +74,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查MCHID是否正确 |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单查询失败 | 请检查退款单号是否有误以及订单状态是否正确，如：未支付、已支付未退款 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查MCHID是否正确 |
+| 404 | RESOURCE_NOT_EXISTS | 退款单查询失败 | 请检查退款单号是否有误以及订单状态是否正确，如：未支付、已支付未退款 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012557161`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/merchant/4012557161.md
- 更新时间变更: 2025-01-09 03:19:47 -> 2026-12-25 02:08:49
- 本地文件: `pages/4012557161.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
+>更新时间：2026.12.25
+
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
 1. 退款有一定延时，零钱支付的订单退款一般5分钟内到账，银行卡支付的订单退款一般1-3个工作日到账。
 
-2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY\_LIMITED频率限制报错可间隔1分钟再重试查询。
+2. 同一商户号查询退款频率限制为300qps，如返回FREQUENCY_LIMITED频率限制报错可间隔1分钟再重试查询。
 
 
 
@@ -40,7 +42,7 @@
 | transaction_id | string(32) | true | 【微信支付订单号】微信支付侧订单的唯一标识。 |
 | out_trade_no | string(32) | true | 【商户订单号】商户下单时传入的商户系统内部订单号。 |
 | channel | string | true | 【退款渠道】 订单退款渠道<br>以下枚举：<br><ul><li>`ORIGINAL`: 原路退款</li><li>`BALANCE`: 退回到余额</li><li>`OTHER_BALANCE`: 原账户异常退到其他余额账户</li><li>`OTHER_BANKCARD`: 原银行卡异常退到其他银行卡(发起异常退款成功后返回)</li></ul> |
-| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}{卡尾号}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
+| user_received_account | string(64) | true | 【退款入账账户】 当前退款单的退款入账方，取值有以下几种情况：<br>1）退回银行卡：{银行名称}{卡类型}<br>2）退回支付用户零钱:支付用户零钱<br>3）退还商户:商户基本账户商户结算银行账户<br>4）退回支付用户零钱通:支付用户零钱通<br>5）退回支付用户银行电子账户:支付用户银行电子账户<br>6）退回支付用户零花钱:支付用户零花钱<br>7）退回用户经营账户:用户经营账户<br>8）退回支付用户来华零钱包:支付用户来华零钱包<br>9）退回企业支付商户:企业支付商户<br>10）退回支付用户小金罐:支付用户小金罐<br>11）退回支付用户分付:支付用户分付<br>12）退回微银通:{银行名称}微银通 |
 | success_time | string(64) | false | 【退款成功时间】<br>1、定义：退款成功的时间，该字段在退款状态status为SUCCESS（退款成功）时返回。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE。yyyy-MM-DD 表示年月日；T 字符用于分隔日期和时间部分；HH:mm:ss 表示具体的时分秒；TIMEZONE 表示时区（例如，+08:00 对应东八区时间，即北京时间）。<br>示例：2015-05-20T13:29:35+08:00 表示北京时间2015年5月20日13点29分35秒。 |
 | create_time | string(64) | true | 【退款创建时间】<br>1、定义：提交退款申请成功，微信受理退款申请单的时间。<br>2、格式：遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。 |
 | status | string | true | 【退款状态】退款单的退款处理状态。<br><ul><li>`SUCCESS`: 退款成功</li><li>`CLOSED`: 退款关闭</li><li>`PROCESSING`: 退款处理中</li><li>`ABNORMAL`: 退款异常，退款到银行发现用户的卡作废或者冻结了，导致原路退款银行卡失败，可前往[商户平台](https://pay.weixin.qq.com/)-交易中心，手动处理此笔退款，可参考： [退款异常的处理](https://kf.qq.com/faq/140225MveaUz150107mAVz6F.html)，或者通过 [发起异常退款](https://pay.weixin.qq.com/doc/v3/merchant/4013071193.md) 接口进行处理。<br>注：状态流转说明请参考 [状态流转图](https://pay.weixin.qq.com/doc/v3/merchant/4013071031.md#3%E3%80%81%E9%80%80%E6%AC%BE%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)</li></ul> |
@@ -77,19 +79,19 @@
 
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
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
-| 404 | MCH\_NOT\_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
-| 500 | SYSTEM\_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/merchant/4012365342.md#2.-%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E9%AA%8C%E7%AD%BE%EF%BC%9F%E5%A6%82%E4%BD%95%E9%AA%8C%E7%AD%BE%EF%BC%9F) |
+| 404 | MCH_NOT_EXISTS | MCHID不存在 | 请检查商户号是否正确，商户号获取方式请参考[普通商户模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/merchant/4013070756.md) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查商户退款单号是否有误以及订单状态是否正确，如：未支付 |
+| 500 | SYSTEM_ERROR | 系统超时 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -109,7 +111,7 @@
   "transaction_id" : "1217752501201407033233368018",
   "out_trade_no" : "1217752501201407033233368018",
   "channel" : "ORIGINAL",
-  "user_received_account" : "招商银行信用卡0403",
+  "user_received_account" : "招商银行信用卡",
   "success_time" : "2020-12-01T16:18:12+08:00",
   "create_time" : "2020-12-01T16:18:12+08:00",
   "status" : "SUCCESS",
```

## 附录：所有页面清单

<details>
<summary>点击查看全部 592 个页面</summary>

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
| 17 | [退款申请](pages/4012791862.md) | `4012791862` | 2026-12-23 10:26:43 | JSAPI支付 > API列表 |
| 18 | [查询单笔退款（通过商户退款单号）](pages/4012791863.md) | `4012791863` | 2026-12-25 02:08:49 | JSAPI支付 > API列表 |
| 19 | [发起异常退款](pages/4012791864.md) | `4012791864` | 2024-12-30 07:50:09 | JSAPI支付 > API列表 |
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
| 40 | [退款申请](pages/4013070371.md) | `4013070371` | 2026-12-23 10:26:43 | APP支付 > API列表 |
| 41 | [查询单笔退款（通过商户退款单号）](pages/4013070374.md) | `4013070374` | 2026-12-25 02:08:49 | APP支付 > API列表 |
| 42 | [发起异常退款](pages/4013070379.md) | `4013070379` | 2024-12-30 07:50:09 | APP支付 > API列表 |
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
| 63 | [退款申请](pages/4012810597.md) | `4012810597` | 2026-12-23 10:26:43 | H5支付 > API列表 |
| 64 | [查询单笔退款（按商户退款单号）](pages/4012810601.md) | `4012810601` | 2026-12-25 02:08:49 | H5支付 > API列表 |
| 65 | [发起异常退款](pages/4012810603.md) | `4012810603` | 2024-12-30 07:50:09 | H5支付 > API列表 |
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
| 88 | [退款申请](pages/4012791883.md) | `4012791883` | 2026-12-23 10:26:43 | Native支付 > API列表 |
| 89 | [查询单笔退款（通过商户退款单号）](pages/4012791884.md) | `4012791884` | 2026-12-25 02:08:49 | Native支付 > API列表 |
| 90 | [发起异常退款](pages/4012791885.md) | `4012791885` | 2024-12-30 07:50:09 | Native支付 > API列表 |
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
| 110 | [退款申请](pages/4012791903.md) | `4012791903` | 2026-12-23 10:26:43 | 小程序支付 > API列表 |
| 111 | [查询单笔退款（通过商户退款单号）](pages/4012791904.md) | `4012791904` | 2026-12-25 02:08:49 | 小程序支付 > API列表 |
| 112 | [发起异常退款](pages/4012791905.md) | `4012791905` | 2024-12-30 07:50:09 | 小程序支付 > API列表 |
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
| 126 | [JSAPI合单下单](pages/4012556926.md) | `4012556926` | 2026-12-25 07:19:17 | JSAPI合单支付 > API列表 |
| 127 | [JSAPI调起支付](pages/4012266069.md) | `4012266069` | 2025-02-19 03:55:33 | JSAPI合单支付 > API列表 |
| 128 | [查询合单订单](pages/4013421222.md) | `4013421222` | 2026-12-25 08:48:06 | JSAPI合单支付 > API列表 |
| 129 | [关闭合单订单](pages/4013421225.md) | `4013421225` | 2025-01-14 02:27:08 | JSAPI合单支付 > API列表 |
| 130 | [合单订单支付成功回调通知](pages/4013421231.md) | `4013421231` | 2025-01-14 02:40:06 | JSAPI合单支付 > API列表 |
| 131 | [退款申请](pages/4013421249.md) | `4013421249` | 2026-12-23 10:26:43 | JSAPI合单支付 > API列表 |
| 132 | [查询单笔退款（通过商户退款单号）](pages/4013421261.md) | `4013421261` | 2026-12-25 02:08:49 | JSAPI合单支付 > API列表 |
| 133 | [发起异常退款](pages/4013421269.md) | `4013421269` | 2025-01-09 03:19:49 | JSAPI合单支付 > API列表 |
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
| 145 | [App合单下单](pages/4012556944.md) | `4012556944` | 2026-12-25 07:19:17 | APP合单支付 > API列表 |
| 146 | [App调起支付](pages/4012266043.md) | `4012266043` | 2025-02-19 03:54:39 | APP合单支付 > API列表 |
| 147 | [查询合单订单](pages/4012557006.md) | `4012557006` | 2026-12-25 08:48:06 | APP合单支付 > API列表 |
| 148 | [关闭合单订单](pages/4012577452.md) | `4012577452` | 2025-01-14 02:27:08 | APP合单支付 > API列表 |
| 149 | [合单订单支付成功回调通知](pages/4012158598.md) | `4012158598` | 2025-01-14 02:40:06 | APP合单支付 > API列表 |
| 150 | [退款申请](pages/4012556524.md) | `4012556524` | 2026-12-23 10:26:43 | APP合单支付 > API列表 |
| 151 | [查询单笔退款（通过商户退款单号）](pages/4012556587.md) | `4012556587` | 2026-12-25 02:08:49 | APP合单支付 > API列表 |
| 152 | [发起异常退款](pages/4013420988.md) | `4013420988` | 2025-01-08 02:59:38 | APP合单支付 > API列表 |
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
| 163 | [H5合单下单](pages/4012556961.md) | `4012556961` | 2025-01-14 02:40:23 | H5合单支付 > API列表 |
| 164 | [H5调起支付](pages/4012266131.md) | `4012266131` | 2025-01-09 03:20:15 | H5合单支付 > API列表 |
| 165 | [查询合单订单](pages/4013421126.md) | `4013421126` | 2026-12-25 08:48:06 | H5合单支付 > API列表 |
| 166 | [关闭合单订单](pages/4013421130.md) | `4013421130` | 2025-01-14 02:27:08 | H5合单支付 > API列表 |
| 167 | [合单订单支付成功回调通知](pages/4013421143.md) | `4013421143` | 2025-01-14 02:40:06 | H5合单支付 > API列表 |
| 168 | [退款申请](pages/4013421148.md) | `4013421148` | 2026-12-23 10:26:43 | H5合单支付 > API列表 |
| 169 | [查询单笔退款（通过商户退款单号）](pages/4013421156.md) | `4013421156` | 2026-12-25 02:08:49 | H5合单支付 > API列表 |
| 170 | [发起异常退款](pages/4013421164.md) | `4013421164` | 2025-01-09 03:20:08 | H5合单支付 > API列表 |
| 171 | [退款结果回调通知](pages/4013421172.md) | `4013421172` | 2025-01-09 03:20:06 | H5合单支付 > API列表 |
| 172 | [申请交易账单](pages/4013421176.md) | `4013421176` | 2025-01-09 03:20:05 | H5合单支付 > API列表 |
| 173 | [申请资金账单](pages/4013421185.md) | `4013421185` | 2025-01-09 03:20:04 | H5合单支付 > API列表 |
| 174 | [下载账单](pages/4013421189.md) | `4013421189` | 2025-01-09 03:20:03 | H5合单支付 > API列表 |
| 175 | [开发集成接入用例](pages/4061594145.md) | `4061594145` | 2026-12-01 08:47:17 | H5合单支付 > 附录 |
| 176 | [产品介绍](pages/4012077545.md) | `4012077545` | 2025-08-06 01:36:44 | Native合单支付 |
| 177 | [开发接入准备](pages/4015764779.md) | `4015764779` | 2026-10-19 06:20:28 | Native合单支付 |
| 178 | [开发指引](pages/4012078926.md) | `4012078926` | 2026-06-09 09:46:57 | Native合单支付 |
| 179 | [常见问题](pages/4013421369.md) | `4013421369` | 2026-05-20 09:55:27 | Native合单支付 |
| 180 | [Native合单下单](pages/4012556982.md) | `4012556982` | 2025-01-14 02:40:50 | Native合单支付 > API列表 |
| 181 | [Native调起支付](pages/4012266088.md) | `4012266088` | 2025-03-21 07:38:03 | Native合单支付 > API列表 |
| 182 | [查询合单订单](pages/4013421316.md) | `4013421316` | 2026-12-25 08:48:06 | Native合单支付 > API列表 |
| 183 | [关闭合单订单](pages/4013421330.md) | `4013421330` | 2025-01-14 02:27:08 | Native合单支付 > API列表 |
| 184 | [合单订单支付成功回调通知](pages/4013421336.md) | `4013421336` | 2025-01-14 02:40:06 | Native合单支付 > API列表 |
| 185 | [退款申请](pages/4013421340.md) | `4013421340` | 2026-12-23 10:26:43 | Native合单支付 > API列表 |
| 186 | [查询单笔退款（按商户退款单号）](pages/4013421346.md) | `4013421346` | 2026-12-25 02:08:49 | Native合单支付 > API列表 |
| 187 | [发起异常退款](pages/4013421352.md) | `4013421352` | 2025-01-09 03:19:32 | Native合单支付 > API列表 |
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
| 198 | [小程序合单下单](pages/4012556931.md) | `4012556931` | 2026-12-25 07:19:17 | 小程序合单支付 > API列表 |
| 199 | [小程序调起支付](pages/4012266109.md) | `4012266109` | 2025-01-09 03:27:32 | 小程序合单支付 > API列表 |
| 200 | [查询合单订单](pages/4013421401.md) | `4013421401` | 2026-12-25 08:48:06 | 小程序合单支付 > API列表 |
| 201 | [关闭合单订单](pages/4013421404.md) | `4013421404` | 2025-01-14 02:27:08 | 小程序合单支付 > API列表 |
| 202 | [合单订单支付成功回调通知](pages/4013421407.md) | `4013421407` | 2025-01-14 02:40:06 | 小程序合单支付 > API列表 |
| 203 | [退款申请](pages/4013421410.md) | `4013421410` | 2026-12-23 10:26:43 | 小程序合单支付 > API列表 |
| 204 | [查询单笔退款（通过商户退款单号）](pages/4013421421.md) | `4013421421` | 2026-12-25 02:08:49 | 小程序合单支付 > API列表 |
| 205 | [发起异常退款](pages/4013421429.md) | `4013421429` | 2025-01-09 03:27:24 | 小程序合单支付 > API列表 |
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
| 220 | [医保自费混合收款下单](pages/4016781466.md) | `4016781466` | 2025-12-04 08:22:16 | 医保支付 > API列表 > 医保自费混合订单 |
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
| 246 | [申请退款](pages/4013071036.md) | `4013071036` | 2026-12-23 10:26:43 | 订单退款 > API列表 |
| 247 | [查询单笔退款（通过商户退款单号）](pages/4013071041.md) | `4013071041` | 2026-12-25 02:08:49 | 订单退款 > API列表 |
| 248 | [发起异常退款](pages/4013071193.md) | `4013071193` | 2024-12-30 07:50:09 | 订单退款 > API列表 |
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
| 293 | [申请退款](pages/4071039135.md) | `4071039135` | 2026-12-23 10:26:43 | 高速手机+免密支付 > API列表 |
| 294 | [查询退款](pages/4071039243.md) | `4071039243` | 2026-12-25 02:08:49 | 高速手机+免密支付 > API列表 |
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
| 347 | [创建支付分订单](pages/4012587900.md) | `4012587900` | 2026-12-25 02:24:12 | 微信支付分 > API列表 |
| 348 | [查询支付分订单](pages/4012587902.md) | `4012587902` | 2026-12-25 07:16:55 | 微信支付分 > API列表 |
| 349 | [取消支付分订单](pages/4012587905.md) | `4012587905` | 2025-02-13 11:37:12 | 微信支付分 > API列表 |
| 350 | [JSAPI调起支付分确认订单页](pages/4012587945.md) | `4012587945` | 2024-11-21 08:08:28 | 微信支付分 > API列表 |
| 351 | [确认订单回调通知](pages/4012587953.md) | `4012587953` | 2024-12-10 09:27:47 | 微信支付分 > API列表 |
| 352 | [完结支付分订单](pages/4012587955.md) | `4012587955` | 2026-12-25 02:28:03 | 微信支付分 > API列表 |
| 353 | [修改订单金额](pages/4012587957.md) | `4012587957` | 2026-12-25 07:18:34 | 微信支付分 > API列表 |
| 354 | [支付成功回调通知](pages/4012587960.md) | `4012587960` | 2025-09-15 08:16:57 | 微信支付分 > API列表 |
| 355 | [同步订单状态](pages/4012587962.md) | `4012587962` | 2026-12-25 07:17:59 | 微信支付分 > API列表 |
| 356 | [申请退款](pages/4012587971.md) | `4012587971` | 2024-12-18 07:43:20 | 微信支付分 > API列表 |
| 357 | [查询退款](pages/4012587973.md) | `4012587973` | 2026-12-25 02:48:56 | 微信支付分 > API列表 |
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
| 398 | [退款申请](pages/4012557131.md) | `4012557131` | 2026-12-23 10:26:43 | 微信支付分停车服务 > API列表 > 退款 |
| 399 | [退款结果通知](pages/4012083103.md) | `4012083103` | 2025-02-19 03:54:15 | 微信支付分停车服务 > API列表 > 退款 |
| 400 | [查询单笔退款（通过商户退款单号）](pages/4012557161.md) | `4012557161` | 2026-12-25 02:08:49 | 微信支付分停车服务 > API列表 > 退款 |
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
| 424 | [查询代金券消息通知地址](pages/4012464070.md) | `4012464070` | 2026-10-14 10:37:23 | 代金券 > API列表 > 消息通知地址 |
| 425 | [设置代金券消息通知地址](pages/4012464198.md) | `4012464198` | 2026-10-14 10:37:09 | 代金券 > API列表 > 消息通知地址 |
| 426 | [产品介绍](pages/4012063104.md) | `4012063104` | 2024-07-23 07:30:20 | 委托营销 |
| 427 | [开发接入准备](pages/4012063130.md) | `4012063130` | 2026-05-19 08:10:42 | 委托营销 |
| 428 | [开发指引](pages/4012063233.md) | `4012063233` | 2026-10-19 08:26:15 | 委托营销 |
| 429 | [建立合作关系](pages/4012380498.md) | `4012380498` | 2026-10-16 01:53:59 | 委托营销 > API列表 |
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
| 496 | [产品介绍](pages/4057921652.md) | `4057921652` | 2026-11-09 10:05:02 | 商户API证书 |
| 497 | [常见问题](pages/4058384702.md) | `4058384702` | 2026-11-10 03:02:53 | 商户API证书 |
| 498 | [产品介绍](pages/4012153196.md) | `4012153196` | 2026-05-20 02:34:36 | 微信支付公钥 |
| 499 | [接入易错点](pages/4054257713.md) | `4054257713` | 2026-10-30 12:57:39 | 微信支付公钥 |
| 500 | [常见问题](pages/4013038816.md) | `4013038816` | 2025-03-04 07:15:22 | 微信支付公钥 |
| 501 | [商户签名验签／加解密测试](pages/4014551946.md) | `4014551946` | 2025-05-30 07:01:56 | 微信支付公钥 > API列表 |
| 502 | [回调接口](pages/4015164042.md) | `4015164042` | 2026-04-10 08:15:52 | 微信支付公钥 > API列表 |
| 503 | [如何从平台证书切换成微信支付公钥](pages/4012154180.md) | `4012154180` | 2024-12-12 02:59:29 | 微信支付公钥 > 附录 |
| 504 | [如何从微信支付公钥切换成平台证书](pages/4015419357.md) | `4015419357` | 2026-03-17 09:45:41 | 微信支付公钥 > 附录 |
| 505 | [产品介绍](pages/4012068814.md) | `4012068814` | 2026-05-20 03:19:57 | 平台证书 |
| 506 | [接入易错点](pages/4054257711.md) | `4054257711` | 2026-11-05 08:09:38 | 平台证书 |
| 507 | [常见问题](pages/4012069411.md) | `4012069411` | 2024-11-29 09:45:35 | 平台证书 |
| 508 | [下载平台证书](pages/4012551764.md) | `4012551764` | 2024-09-13 06:16:54 | 平台证书 > API列表 |
| 509 | [平台证书更换操作指引](pages/4012068829.md) | `4012068829` | 2024-12-04 06:35:09 | 平台证书 > 附录 |
| 510 | [产品介绍](pages/4057926232.md) | `4057926232` | 2026-11-09 10:06:23 | APIv3密钥 |
| 511 | [APIv3概述](pages/4012081606.md) | `4012081606` | 2024-11-21 08:19:57 | Optional > 开发须知 |
| 512 | [总述-APIv3如何签名和验签](pages/4012365342.md) | `4012365342` | 2024-11-21 10:51:22 | Optional > 开发须知 |
| 513 | [基本规则](pages/4012081709.md) | `4012081709` | 2024-07-25 02:05:20 | Optional > 开发须知 > 接口规则说明 |
| 514 | [HTTP状态码](pages/4012081717.md) | `4012081717` | 2024-07-25 02:05:20 | Optional > 开发须知 > 接口规则说明 |
| 515 | [开发必要参数说明](pages/4013070756.md) | `4013070756` | 2026-10-13 03:44:45 | Optional > 开发须知 > 开发参数申请和配置 |
| 516 | [mchid与appid申请](pages/4012071573.md) | `4012071573` | 2025-10-28 02:58:17 | Optional > 开发须知 > 开发参数申请和配置 |
| 517 | [管理商户号绑定的APPID账号](pages/4016328613.md) | `4016328613` | 2025-10-28 02:58:17 | Optional > 开发须知 > 开发参数申请和配置 |
| 518 | [管理经营场景](pages/4017312501.md) | `4017312501` | 2026-12-25 02:10:06 | Optional > 开发须知 > 开发参数申请和配置 |
| 519 | [配置APIv3密钥](pages/4012072195.md) | `4012072195` | 2025-10-28 02:58:17 | Optional > 开发须知 > 开发参数申请和配置 |
| 520 | [配置技术负责人账号指引](pages/4015423618.md) | `4015423618` | 2025-08-07 07:33:12 | Optional > 开发须知 > 开发参数申请和配置 |
| 521 | [员工权限管理](pages/4013071427.md) | `4013071427` | 2025-09-19 01:36:09 | Optional > 开发须知 > 开发参数申请和配置 |
| 522 | [申请商户API证书](pages/4012072428.md) | `4012072428` | 2025-10-28 02:59:06 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 523 | [如何更换商户API证书？](pages/4013053057.md) | `4013053057` | 2024-11-19 10:01:05 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 524 | [请求参数里带Path参数（路径参数），如何计算签名](pages/4012365334.md) | `4012365334` | 2025-02-18 08:09:32 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 525 | [请求参数里带Body参数(包体参数），如何计算签名](pages/4012365336.md) | `4012365336` | 2025-02-18 09:53:43 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 526 | [请求参数里有Query（查询参数），如何计算签名](pages/4012365337.md) | `4012365337` | 2025-02-18 09:53:41 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 527 | [图片上传接口，如何计算签名](pages/4012365335.md) | `4012365335` | 2025-03-25 03:03:49 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 528 | [APP调起支付签名](pages/4012365340.md) | `4012365340` | 2025-03-26 09:28:08 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 529 | [JSAPI调起支付签名](pages/4012365339.md) | `4012365339` | 2025-03-26 09:28:07 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 530 | [小程序调起支付签名](pages/4012365341.md) | `4012365341` | 2025-03-26 09:28:05 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 531 | [如何使用微信支付公钥验签](pages/4013053249.md) | `4013053249` | 2024-11-20 06:55:05 | Optional > 开发须知 > 如何验签 |
| 532 | [如何使用平台证书验签名](pages/4013053420.md) | `4013053420` | 2024-11-29 09:43:48 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 533 | [如何使用签名/验签工具](pages/4012365352.md) | `4012365352` | 2024-12-27 04:05:13 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 534 | [如何使用微信支付公钥加密敏感字段](pages/4013053257.md) | `4013053257` | 2025-03-19 08:49:11 | Optional > 开发须知 > 如何加解密敏感字段 |
| 535 | [如何使用平台证书加密敏感字段](pages/4013053264.md) | `4013053264` | 2025-03-19 08:49:03 | Optional > 开发须知 > 如何加解密敏感字段 |
| 536 | [如何使用API证书解密敏感字段](pages/4013053265.md) | `4013053265` | 2024-11-19 09:06:37 | Optional > 开发须知 > 如何加解密敏感字段 |
| 537 | [如何解密回调报文和平台证书](pages/4012071382.md) | `4012071382` | 2024-11-29 08:23:04 | Optional > 开发须知 > 如何解密微信支付回调报文 |
| 538 | [报错：HTTP header缺少微信支付平台证书序列号(Wechatpay-Serial)](pages/4012365346.md) | `4012365346` | 2024-11-19 09:07:14 | Optional > 开发须知 > 常见问题 |
| 539 | [报错：“Http头Authorization值格式错误，请参考《微信支付商户REST API签名规则》”或者“Authorization不合法”](pages/4012365344.md) | `4012365344` | 2026-01-23 03:32:09 | Optional > 开发须知 > 常见问题 |
| 540 | [报错：商户证书序列号有误。请使用签名私钥匹配的证书序列号](pages/4012365345.md) | `4012365345` | 2024-12-12 03:12:16 | Optional > 开发须知 > 常见问题 |
| 541 | [报错：状态码401或者“错误的签名，验签失败”或者“签名错误，请检查后再试”](pages/4012365347.md) | `4012365347` | 2024-12-12 03:12:14 | Optional > 开发须知 > 常见问题 |
| 542 | [调起支付报错：支付验证签名失败](pages/4012365348.md) | `4012365348` | 2025-03-26 09:28:04 | Optional > 开发须知 > 常见问题 |
| 543 | [使用Java加载密钥时，抛出异常InvalidKeyException: Illegal key size](pages/4013053271.md) | `4013053271` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 544 | [使用Java解密时，抛出异常AEADBadTagException: Tag mismatch](pages/4013053274.md) | `4013053274` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 545 | [请求返回{"code":"PARAM_ERROR","message":"平台证书序列号Wechatpay-Serial错误"}](pages/4013053279.md) | `4013053279` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 546 | [为什么微信支付的回调缺少签名的几个HTTP头？](pages/4013053283.md) | `4013053283` | 2024-11-19 09:29:40 | Optional > 开发须知 > 常见问题 |
| 547 | [如何在程序中加载商户API证书私钥](pages/4013053290.md) | `4013053290` | 2025-12-25 06:37:14 | Optional > 开发须知 > 常见问题 |
| 548 | [为什么请求返回401 Unauthorized？](pages/4012072670.md) | `4012072670` | 2024-11-25 08:53:00 | Optional > 开发须知 > 常见问题 |
| 549 | [验证微信支付响应的签名报错：签名验证失败](pages/4016241880.md) | `4016241880` | 2025-10-14 06:40:19 | Optional > 开发须知 > 常见问题 |
| 550 | [调用接口报错：“平台私钥解密失败”](pages/4016913151.md) | `4016913151` | 2025-12-19 02:59:35 | Optional > 开发须知 > 常见问题 |
| 551 | [跨城冗灾升级指引](pages/4012075113.md) | `4012075113` | 2025-03-21 07:37:49 | Optional > 最佳实践 |
| 552 | [支付回调和查单实现指引](pages/4012075249.md) | `4012075249` | 2024-12-18 07:43:24 | Optional > 最佳实践 |
| 553 | [专线商户Notify升级指引](pages/4012075393.md) | `4012075393` | 2024-07-25 03:02:50 | Optional > 最佳实践 |
| 554 | [回调通知注意事项](pages/4012075420.md) | `4012075420` | 2024-07-25 03:03:09 | Optional > 最佳实践 |
| 555 | [最佳安全实践](pages/4012073699.md) | `4012073699` | 2024-11-27 09:15:00 | Optional > 最佳实践 > API安全最佳实践 |
| 556 | [安全漏洞checklist](pages/4012578686.md) | `4012578686` | 2024-11-27 09:14:55 | Optional > 最佳实践 > API安全最佳实践 |
| 557 | [系统漏洞检测及修复](pages/4012575013.md) | `4012575013` | 2025-03-21 07:40:38 | Optional > 最佳实践 > API安全最佳实践 |
| 558 | [Web漏洞检测及修复](pages/4012575097.md) | `4012575097` | 2025-03-21 08:53:52 | Optional > 最佳实践 > API安全最佳实践 |
| 559 | [最新安全漏洞及修复](pages/4012575124.md) | `4012575124` | 2024-11-27 09:14:37 | Optional > 最佳实践 > API安全最佳实践 |
| 560 | [密钥泄漏修复指引](pages/4012073693.md) | `4012073693` | 2024-12-24 01:54:34 | Optional > 最佳实践 > API安全最佳实践 |
| 561 | [国家商用密码简介](pages/4012075987.md) | `4012075987` | 2024-07-25 03:08:24 | Optional > 国家商用密码接入指南 |
| 562 | [获取国家商用密码证书和密钥](pages/4012076002.md) | `4012076002` | 2024-07-25 03:08:45 | Optional > 国家商用密码接入指南 |
| 563 | [APIv3接口使用国家商用密码指引](pages/4012076194.md) | `4012076194` | 2024-07-25 03:09:16 | Optional > 国家商用密码接入指南 |
| 564 | [开户银行全称对照表](pages/4012076270.md) | `4012076270` | 2024-07-25 03:13:45 | Optional > 对照表 |
| 565 | [开户银行对照表](pages/4012076294.md) | `4012076294` | 2025-02-19 07:30:19 | Optional > 对照表 |
| 566 | [银行类型对照表](pages/4012076355.md) | `4012076355` | 2024-07-25 03:20:22 | Optional > 对照表 |
| 567 | [省市区编号对照表](pages/4012076371.md) | `4012076371` | 2024-07-25 03:20:53 | Optional > 对照表 |
| 568 | [优惠费率活动对照表](pages/4012076387.md) | `4012076387` | 2024-12-26 08:48:22 | Optional > 对照表 |
| 569 | [跨境电商二级商户费率对照表](pages/4012076403.md) | `4012076403` | 2024-07-25 03:21:53 | Optional > 对照表 |
| 570 | [商户行业编码](pages/4012076423.md) | `4012076423` | 2024-07-25 03:22:26 | Optional > 对照表 |
| 571 | [特殊行业ID对照表](pages/4012076444.md) | `4012076444` | 2024-07-25 03:22:48 | Optional > 对照表 |
| 572 | [接入模式](pages/4012068443.md) | `4012068443` | 2026-06-01 06:16:12 | Optional > 名词表 |
| 573 | [支付产品](pages/4012068590.md) | `4012068590` | 2024-07-25 02:21:10 | Optional > 名词表 |
| 574 | [业务平台](pages/4012068615.md) | `4012068615` | 2024-07-25 02:22:14 | Optional > 名词表 |
| 575 | [业务系统](pages/4012068672.md) | `4012068672` | 2024-07-25 02:22:32 | Optional > 名词表 |
| 576 | [参数说明](pages/4012068676.md) | `4012068676` | 2026-10-12 13:11:22 | Optional > 名词表 |
| 577 | [常见问题](pages/4016179629.md) | `4016179629` | 2026-08-05 06:14:22 | Optional > 名词表 |
| 578 | [交易投诉运营规范](pages/4012587539.md) | `4012587539` | 2024-09-23 06:56:32 | Optional > 服务运营规范 |
| 579 | [微信支付链路界面与交互规范](pages/4020527461.md) | `4020527461` | 2026-05-19 02:15:33 | Optional > 服务运营规范 |
| 580 | [验签工具](pages/4012076525.md) | `4012076525` | 2025-01-03 07:02:48 | Optional > 开发工具 |
| 581 | [平台证书下载工具](pages/4012076524.md) | `4012076524` | 2024-11-27 09:13:57 | Optional > 开发工具 |
| 582 | [Postman调试工具](pages/4012076519.md) | `4012076519` | 2024-11-29 09:45:15 | Optional > 开发工具 |
| 583 | [产品介绍](pages/4012076542.md) | `4012076542` | 2025-03-21 07:39:41 | Optional > 网络云排查 |
| 584 | [网络问题排查指南](pages/4012076543.md) | `4012076543` | 2025-03-21 07:39:03 | Optional > 网络云排查 |
| 585 | [常见问题](pages/4012076544.md) | `4012076544` | 2024-07-25 03:40:39 | Optional > 网络云排查 |
| 586 | [产品介绍](pages/4012076556.md) | `4012076556` | 2024-07-25 03:42:19 | Optional > 安全医生 |
| 587 | [诊断链接绑定指引](pages/4012076558.md) | `4012076558` | 2024-07-25 03:42:41 | Optional > 安全医生 |
| 588 | [安全联系人设置指引](pages/4012076563.md) | `4012076563` | 2024-07-25 03:43:12 | Optional > 安全医生 |
| 589 | [SDK概述](pages/4012076498.md) | `4012076498` | 2026-04-24 09:15:35 | Optional > SDK |
| 590 | [使用 Java SDK](pages/4012076506.md) | `4012076506` | 2025-05-29 03:32:15 | Optional > SDK |
| 591 | [使用 PHP SDK](pages/4012076511.md) | `4012076511` | 2025-05-29 03:32:09 | Optional > SDK |
| 592 | [使用 Go SDK](pages/4012076515.md) | `4012076515` | 2025-05-29 03:37:00 | Optional > SDK |

</details>