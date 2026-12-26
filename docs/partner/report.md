# 微信支付文档更新报告 - 合作伙伴

**文档类型**: 合作伙伴 (partner)
**生成时间**: 20261226_065041
**文档总数**: 949
**数据来源**: https://pay.weixin.qq.com/doc/v3/partner/llms.txt

## 变更概览

- 新增: 0 个页面
- 删除: 0 个页面
- 修改: 68 个页面
- 成功拉取: 68 个页面
- 拉取失败: 0 个页面
- llms.txt 变更: 否

## 修改页面

### 申请退款
- ID: `4012739034`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012739034.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4012739034.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（按商户退款单号）
- ID: `4012739043`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012739043.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4012739043.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013335389`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013335389.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013335389.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4013080238`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080238.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4013080238.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（按商户退款单号）
- ID: `4013080239`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080239.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4013080239.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013080240`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080240.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013080240.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4012759673`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759673.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4012759673.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012759680`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759680.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4012759680.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013351901`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013351901.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013351901.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4012759727`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759727.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4012759727.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012759733`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759733.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4012759733.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013352066`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013352066.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013352066.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4012760121`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760121.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4012760121.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012760128`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760128.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4012760128.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013352278`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013352278.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013352278.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### JSAPI合单下单
- ID: `4012757938`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012757938.md
- 更新时间变更: 2025-01-16 08:23:18 -> 2026-12-25 02:51:45
- 本地文件: `pages/4012757938.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,6 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
-用户在服务商或子商户前端网页选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166844.md)的预支付交易会话标识(prepay\_id)。
+用户在服务商或子商户前端网页选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166844.md)的预支付交易会话标识(prepay_id)。
 
 注意
 
@@ -32,7 +32,7 @@
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】服务商(合单发起方)的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处请填写公众号类型的APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | combine_mchid | string(32) | true | 【合单服务商商户号】 服务商(合单发起方)的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
@@ -42,7 +42,7 @@
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 商品单参与方，由服务商为子商户进件后获取，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[JSAPI合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/partner/4012079332.md)-6、账单示意图)，服务商需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息。 |
@@ -50,40 +50,40 @@
 | sub_orders.sub_appid | string(32) | false | 【子商户APPID】是子商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处请填写公众号类型的APPID(只允许一笔商品单填写该参数)，并确保该 `sub_appid` 与 `sub_mchid` 有绑定关系。具体请参考[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/partner/4012087800.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/partner/4012534537.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
 | combine_payer_info | object | true | 【合单支付者信息】 合单支付者信息， `openid` 和 `sub_openid` 二选一必填。 |
-| combine_payer_info.openid | string(128) | false | 【用户服务商标识】用户在合单服务商商户号绑定的 `combine_appid` 下的唯一标识，获取方式详见[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md)。 |
-| combine_payer_info.sub_openid | string(128) | false | 【用户子商户标识】 用户在子商户号绑定的 `sub_appid` 下的唯一标识，传了此参数则 `sub_appid` 必填，获取方式详见[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md)。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462171.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | false | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462175.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
+| combine_payer_info.openid | string(128) | false | 【用户服务商标识】用户在合单服务商商户号绑定的 `combine_appid` 下的唯一标识，获取方式详见[OpenID获取](https://developers.weixin.qq.com/doc/service/guide/h5/auth.html#%E5%9B%9B%E3%80%81%E6%8D%A2%E5%8F%96%E7%94%A8%E6%88%B7%E6%8E%88%E6%9D%83-Token)。需要注意的是获取OpenID的appid须与下单及调起支付时所使用的 `combine_appid` 保持一致。 |
+| combine_payer_info.sub_openid | string(128) | false | 【用户子商户标识】 用户在子商户号绑定的 `sub_appid` 下的唯一标识，传了此参数则 `sub_appid` 必填，获取方式详见[OpenID获取](https://developers.weixin.qq.com/doc/service/guide/h5/auth.html#%E5%9B%9B%E3%80%81%E6%8D%A2%E5%8F%96%E7%94%A8%E6%88%B7%E6%8E%88%E6%9D%83-Token)。需要注意的是获取OpenID的appid须与下单及调起支付时所使用的 `sub_appid` 保持一致。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462171.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | false | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462175.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
 ## 应答参数
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [JSAPI调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166844.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay\_id。 |
+| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [JSAPI调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166844.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay_id。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4013462183`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462183.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4013462183.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462188`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462188.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4013462188.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013462191`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462191.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013462191.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### APP合单下单
- ID: `4012758021`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012758021.md
- 更新时间变更: 2025-01-16 08:23:20 -> 2026-12-25 07:19:17
- 本地文件: `pages/4012758021.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,6 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
-用户在服务商APP端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166845.md)的预支付交易会话标识(prepay\_id)。
+用户在服务商APP端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166845.md)的预支付交易会话标识(prepay_id)。
 
 注意
 
@@ -31,7 +31,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】服务商(合单发起方)的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处请填写移动应用类型的APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | combine_mchid | string(32) | true | 【合单服务商商户号】 服务商(合单发起方)的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
@@ -42,47 +42,47 @@
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 商品单参与方，由服务商为子商户进件后获取，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[APP合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/partner/4012079331.md)-6、账单示意图)，服务商需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入子商户基本账户的不可用余额。服务商可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/partner/4012690683.md)，将收款资金分配给服务商或其他商户及用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/partner/4012466860.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入子商户基本账户的可用余额。</li></ul> |
 | sub_orders.sub_appid | string | false | 【子商户APPID】是子商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处请填写移动应用类型的APPID，并确保该 `sub_appid` 与 `sub_mchid` 有绑定关系。具体请参考[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/partner/4012087800.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/partner/4012534537.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761079.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | true | 【商户回调地址】服务商接收 [合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012231898.md) 的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761079.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | true | 【商户回调地址】服务商接收 [合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012231898.md) 的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [APP调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166845.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay\_id。 |
+| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [APP调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166845.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay_id。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4012760207`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760207.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4012760207.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012760226`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760226.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4012760226.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013461907`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013461907.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013461907.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4013462113`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462113.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4013462113.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462116`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462116.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4013462116.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013462123`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462123.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013462123.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4013462256`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462256.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4013462256.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462260`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462260.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4013462260.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013462286`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462286.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013462286.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 小程序合单下单
- ID: `4012758246`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012758246.md
- 更新时间变更: 2025-01-16 08:23:15 -> 2026-12-25 02:23:11
- 本地文件: `pages/4012758246.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,6 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
-用户在服务商/子商户小程序端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166847.md)的预支付交易会话标识(prepay\_id)。
+用户在服务商/子商户小程序端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166847.md)的预支付交易会话标识(prepay_id)。
 
 注意
 
@@ -32,7 +32,7 @@
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】服务商(合单发起方)的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处请填写小程序类型的APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | combine_mchid | string(32) | true | 【合单服务商商户号】 服务商(合单发起方)的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
@@ -42,7 +42,7 @@
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 商品单参与方，由服务商为子商户进件后获取，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[小程序合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/partner/4012079334.md)-5、账单示意图)，商户需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息。 |
@@ -50,40 +50,40 @@
 | sub_orders.sub_appid | string(32) | false | 【子商户APPID】是子商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处请填写小程序类型的APPID(只允许一笔商品单填写该参数)，并确保该 `sub_appid` 与 `sub_mchid` 有绑定关系。具体请参考[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/partner/4012087800.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/partner/4012534537.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
 | combine_payer_info | object | true | 【合单支付者信息】 合单支付者信息， `openid` 和 `sub_openid` 二选一必填。 |
-| combine_payer_info.openid | string(128) | false | 【用户服务商标识】用户在合单服务商商户号绑定的 `combine_appid` 下的唯一标识，获取方式详见[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md)。 |
-| combine_payer_info.sub_openid | string(128) | false | 【用户子商户标识】用户在子商户号绑定的 `sub_appid` 下的唯一标识，传了此参数则 `sub_appid` 必填，获取方式详见[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md)。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462566.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | false | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462574.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
+| combine_payer_info.openid | string(128) | false | 【用户服务商标识】用户在合单服务商商户号绑定的 `combine_appid` 下的唯一标识，获取方式详见[OpenID获取](https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html)。需要注意的是获取OpenID的appid须与下单及调起支付时所使用的combine_appid保持一致。 |
+| combine_payer_info.sub_openid | string(128) | false | 【用户子商户标识】用户在子商户号绑定的 `sub_appid` 下的唯一标识，传了此参数则 `sub_appid` 必填，获取方式详见[OpenID获取](https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html)。需要注意的是获取OpenID的appid须与下单及调起支付时所使用的sub_appid保持一致。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462566.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | false | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462574.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
 ## 应答参数
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [小程序调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166847.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay\_id。 |
+| prepay_id | string(64) | true | 【预支付交易会话标识】预支付交易会话标识， [小程序调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166847.md) 时需要使用的参数，有效期为2小时，失效后需要重新请求该接口以获取新的prepay_id。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md)检查传入的参数 |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md)排查 |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅[接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md)检查传入的参数 |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅[签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md)排查 |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md) |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配，参考：[OpenID获取](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md) |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4013462579`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462579.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4013462579.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462581`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462581.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4013462581.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013462582`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462582.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013462582.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4013080625`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080625.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4013080625.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013080626`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080626.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4013080626.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 发起异常退款
- ID: `4013080627`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080627.md
- 更新时间变更: 2025-01-16 07:08:52 -> 2026-12-25 07:08:11
- 本地文件: `pages/4013080627.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.25
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -37,7 +37,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub\_mchid。 |
+| sub_mchid | string(32) | true | 【子商户号（也叫特约商户号）】服务商下单时传入的子商户号sub_mchid。 |
 | out_refund_no | string(64) | true | 【商户退款单号】 商户申请退款时传的商户系统内部退款单号。 |
 | type | string | true | 【异常退款处理方式】 可选：退款至用户银行卡、退款至交易商户银行账户<br>可选取值<br><ul><li>`USER_BANK_CARD`: 退款到用户银行卡</li><li>`MERCHANT_BANK_CARD`: 退款至交易商户银行账户</li></ul> |
 | bank_type | string(16) | false | 【开户银行】 银行类型，采用字符串类型的银行标识，值列表详见 [银行类型](https://pay.weixin.qq.com/doc/v3/partner/4012082814.md)。仅支持招行、交通银行、农行、建行、工商、中行、平安、浦发、中信、光大、民生、兴业、广发、邮储、宁波银行的借记卡。<br>若退款至用户此字段必填。 |
@@ -91,20 +91,20 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012365875.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
-| 404 | RESOURCE\_NOT\_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
-| 500 | SYSTEM\_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 此状态代表本次请求的退款申请失败，请根据具体的错误提示做相应处理。 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md#1.1-%E8%AF%B7%E6%B1%82%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3) |
+| 404 | RESOURCE_NOT_EXISTS | 退款单不存在 | 请检查退款单号是否有误 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 该笔退款为受理中，请调用查单接口确认或降低频率原单重试，重试请勿更换单号 |
+| 500 | SYSTEM_ERROR | 系统超时等 | 请不要更换商户退款单号，请使用相同参数再次调用API。 |
 
 请求示例
 
@@ -144,8 +144,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -165,8 +164,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 申请退款
- ID: `4071039590`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071039590.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4071039590.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询退款
- ID: `4071039633`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071039633.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4071039633.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 创建支付分订单
- ID: `4013138534`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013138534.md
- 更新时间变更: 2024-12-06 08:29:26 -> 2026-12-24 10:26:47
- 本地文件: `pages/4013138534.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.12.06
+>更新时间：2026.12.24
 
 当用户申请使用服务时，商户可通过此接口申请创建微信支付分订单，创单成功后，订单状态state为CREATED已创建。
 
@@ -33,26 +33,26 @@
 | service_id | string(32) | true | 【服务ID】 商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | appid | string(32) | true | 【公众账号ID】公众账号ID也称APPID，是(微信开放平台、微信公众平台）为开发者提供的一个唯一标识，用于识别开发者的应用程序(APP、小程序、公众号)。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在服务商平台中绑定，详见 [服务商商户号与AppID账号关联管理](https://kf.qq.com/faq/200520fueQrI200520aQf6Rr.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | sub_mchid | string(32) | true | 【子商户号】服务商下的子商户商户号，普通服务商使用 [特约商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012719997.md) 生成，平台收付通服务商使用 [二级商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012713017.md) 生成。 |
-| sub_appid | string(32) | false | 【子商户公众账号ID】 公众账号ID也称APPID，是(微信开放平台、微信公众平台）为开发者提供的一个唯一标识，用于识别开发者的应用程序(APP、小程序、公众号)。需要登录 [服务商平台](https://pay.weixin.qq.com/index.php/partner/public/home) 操作绑定，具体参考 [服务商为特约商户配置AppID（即sub\_appid）操作方法](https://kf.qq.com/faq/190715yaYnYv1907153mmIbA.html)。 |
-| out_order_no | string(32) | true | 【商户服务订单号】 商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124;\* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| sub_appid | string(32) | false | 【子商户公众账号ID】 公众账号ID也称APPID，是(微信开放平台、微信公众平台）为开发者提供的一个唯一标识，用于识别开发者的应用程序(APP、小程序、公众号)。需要登录 [服务商平台](https://pay.weixin.qq.com/index.php/partner/public/home) 操作绑定，具体参考 [服务商为特约商户配置AppID（即sub_appid）操作方法](https://kf.qq.com/faq/190715yaYnYv1907153mmIbA.html)。 |
+| out_order_no | string(32) | true | 【商户服务订单号】 商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124;* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 | service_introduction | string(20) | true | 【服务信息】 用于介绍本订单所提供的服务 ，长度不能超过20个字符(汉字、数字、字母、特殊符号都按照1个字符计算)。 |
-| post_payments | array[Payment] | false | 【后付费项目】 用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
-| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
-| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
-| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
-| post_payments.count | integer | false | 【付费数量】 后付费项目的数量，为整型，数量范围为\[1,100\]。相同的后付费项目建议合并计算amount和count。 |
-| post_discounts | array[ServiceOrderCoupon] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
+| post_payments | array[object] | false | 【后付费项目】 用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
+| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
+| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
+| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
+| post_payments.count | integer | false | 【付费数量】 后付费项目的数量，为整型，数量范围为[1,100]。相同的后付费项目建议合并计算amount和count。 |
+| post_discounts | array[object] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】 用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
 | post_discounts.description | string(30) | false | 【优惠说明】  用于描述优惠项目使用条件，不超过30个字符。 |
 | post_discounts.amount | integer | false | 【优惠金额】 整型，单位为分，用于描述优惠项目金额。 |
-| post_discounts.count | integer | false | 【优惠数量】 整型，数量范围为\[1,100\]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
+| post_discounts.count | integer | false | 【优惠数量】 整型，数量范围为[1,100]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
 | risk_fund | object | true | 【服务风险金】 本笔订单的风险金额描述 |
 | risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>`DEPOSIT`：代表押金<br>`ADVANCE`：代表预付款<br>`CASH_DEPOSIT`：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ `ESTIMATE_ORDER_COST`"，代表订单预估费用。<br>详细说明参考 [产品介绍-先免模式和先享模式](https://pay.weixin.qq.com/doc/v3/partner/4012586132.md)。 |
-| risk_fund.amount | integer | true | 【风险金额】 这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total\_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total\_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
+| risk_fund.amount | integer | true | 【风险金额】 这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
 | risk_fund.description | string(30) | false | 【风险说明】 用于描述说明该风险金，不能超过30字符。 |
 | time_range | object | true | 【服务时间段】 用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end\_time 必须晚于或等于 start\_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end_time 必须晚于或等于 start_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】  当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】 当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【服务位置】 用于描述用户使用服务的地理位置 |
@@ -71,19 +71,19 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_no | string(32) | true | 【商户服务订单号】 商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124;\* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| out_order_no | string(32) | true | 【商户服务订单号】 商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124;* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 | service_id | string(32) | true | 【服务ID】 商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | appid | string(32) | true | 【公众账号ID】 公众账号ID也称APPID，是(微信开放平台、微信公众平台）为开发者提供的一个唯一标识，用于识别开发者的应用程序(APP、小程序、公众号)。 开发者需要先在微信开放平台或微信公众平台中申请ID，然后在服务商平台中绑定，详见 [服务商商户号与AppID账号关联管理](https://kf.qq.com/faq/200520fueQrI200520aQf6Rr.html)。完结订单和取消订单需要和创单传入的appid保持一致。 |
 | mchid | string(32) | true | 【服务商商户号】 调用支付分创单接口提交的服务商商户号，商户号需开通支付分产品权限，且与appid有绑定关系，详见 [服务商商户号与AppID账号关联管理](https://kf.qq.com/faq/200520fueQrI200520aQf6Rr.html)。 |
-| sub_appid | string(32) | false | 【子商户公众账号ID】 公众账号ID也称APPID，是(微信开放平台、微信公众平台）为开发者提供的一个唯一标识，用于识别开发者的应用程序(APP、小程序、公众号)。需要登录 [服务商平台](https://pay.weixin.qq.com/index.php/partner/public/home) 操作绑定，具体参考 [服务商为特约商户配置AppID（即sub\_appid）操作方法](https://kf.qq.com/faq/190715yaYnYv1907153mmIbA.html)。 |
+| sub_appid | string(32) | false | 【子商户公众账号ID】 公众账号ID也称APPID，是(微信开放平台、微信公众平台）为开发者提供的一个唯一标识，用于识别开发者的应用程序(APP、小程序、公众号)。需要登录 [服务商平台](https://pay.weixin.qq.com/index.php/partner/public/home) 操作绑定，具体参考 [服务商为特约商户配置AppID（即sub_appid）操作方法](https://kf.qq.com/faq/190715yaYnYv1907153mmIbA.html)。 |
 | sub_mchid | string(32) | true | 【子商户号】 服务商下的子商户商户号，普通服务商使用 [特约商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012719997.md) 生成，平台收付通服务商使用 [二级商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012713017.md) 生成。 |
 | service_introduction | string(20) | true | 【服务信息】 用于介绍本订单所提供的服务 ，长度不能超过20个字符(汉字、数字、字母、特殊符号都按照1个字符计算)。 |
-| state | string(32) | true | 【服务订单状态】 表示支付分订单状态<br>`CREATED`:商户已创建服务订单<br>`DOING`:服务订单进行中<br>`DONE`:服务订单完成(终态)<br>`REVOKED`:商户取消服务订单(终态)<br>`EXPIRED`:服务订单已失效，"商户已创建服务订单"状态超过30天未变动，则订单失效(终态)<br>该状态需结合collection.state字段和state\_description字段一起判断，具体可参考 [支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/partner/4012586134.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
+| state | string(32) | true | 【服务订单状态】 表示支付分订单状态<br>`CREATED`:商户已创建服务订单<br>`DOING`:服务订单进行中<br>`DONE`:服务订单完成(终态)<br>`REVOKED`:商户取消服务订单(终态)<br>`EXPIRED`:服务订单已失效，"商户已创建服务订单"状态超过30天未变动，则订单失效(终态)<br>该状态需结合collection.state字段和state_description字段一起判断，具体可参考 [支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/partner/4012586134.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
 | state_description | string(32) | false | 【订单状态说明】此参数用于对服务订单处于DOING状态时的附加说明，非DOIING状态将不会返回该参数。具体状态如下：<br>`USER_CONFIRM`：用户已确认状态，表示用户成功确认订单后所处状态。<br>`MCH_COMPLETE`：商户已完结状态，指商户调用完结接口成功后至扣款成功前的状态。<br>该状态需结合collection.state字段和state字段一起判断，具体可参考 [支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/partner/4012586134.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。 |
-| post_payments | array[object] | false | 【后付费项目】 用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
-| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
-| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
-| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
+| post_payments | array[object] | false | 【后付费项目】 用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
+| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
+| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
+| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md) 传参。 |
 | post_payments.count | integer | false | 【付费数量】 后付费项目的数量，为整型。相同的后付费项目建议合并计算amount和count。 |
 | post_discounts | array[object] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】 用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
@@ -92,11 +92,11 @@
 | post_discounts.count | integer | false | 【优惠数量】  整型，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
 | risk_fund | object | false | 【服务风险金】 本笔订单的风险金额描述 |
 | risk_fund.name | string(30) | true | 【风险名称】<br>(1)、在先免模式下：只能传以下枚举值：<br>`DEPOSIT`：代表押金<br>`ADVANCE`：代表预付款<br>`CASH_DEPOSIT`：代表保证金<br>示例：若在充电宝场景传入"DEPOSIT"，当用户确认订单后，UI界面会显示“租借充电宝免押金XX元”。<br>(2)、先享模式：只能传“ `ESTIMATE_ORDER_COST`"，代表订单预估费用。<br>详细说明参考 [产品介绍-先免模式和先享模式](https://pay.weixin.qq.com/doc/v3/partner/4012586132.md)。 |
-| risk_fund.amount | integer | true | 【风险金额】 这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total\_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total\_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
+| risk_fund.amount | integer | true | 【风险金额】 这笔订单的风险金额，风险金额大小会影响评估，理论上金额越高评估通过率越低，商户按照实际场景传入即可，评估不通过是正常风控拦截。<br>1、该值为整型，必须>0，单位为分。<br>2、该金额必须小于等于“服务ID风险金额”，“服务ID风险金额”上限具体请与微信支付运营确认。<br>3、在先免模式下，服务订单结束后，订单的total_amount（真实收款金额）必须小于等于此处的风险金额；在先享模式下，服务订单结束后，订单的total_amount（真实收款金额）只需小于等于“服务ID风险金额”即可。 |
 | risk_fund.description | string(30) | false | 【风险说明】 用于描述说明该风险金，不能超过30字符。 |
 | time_range | object | false | 【服务时间】 用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end\_time 必须晚于或等于 start\_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end_time 必须晚于或等于 start_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】  当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】 当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【服务位置】 用于描述用户使用服务的地理位置 |
@@ -105,30 +105,30 @@
 | attach | string(256) | false | 【商户数据包】 商户在创建订单时传入的自定义数据包，用户不可见。用于存放订单的商户自定义数据，需要先进行urlencode编码，总长度不超过256字符。 [确认订单回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012586137.md) 和 [支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012586136.md) 时会回传该字段给商户。 |
 | notify_url | string(256) | false | 【商户回调地址】 商户接收 [确认订单回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012586137.md) 和 [支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012586136.md) 的地址，创单时传入，需按照 [notify-url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
 | order_id | string(64) | false | 【微信支付服务订单号】 支付分订单在微信侧的唯一标识，31位数字，开头由1000000000+年月日组成。 |
-| package | string(1024) | false | 【跳转微信侧小程序订单数据】 创建支付分订单成功后返回，用于拉起支付分小程序确认订单页，该数据一小时内有效。由数字大小写字母\_-符号组成，不超过300字符。 |
+| package | string(1024) | false | 【跳转微信侧小程序订单数据】 创建支付分订单成功后返回，用于拉起支付分小程序确认订单页，该数据一小时内有效。由数字大小写字母_-符号组成，不超过300字符。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_ORDER\_STATE | 单据状态错误 | 确认操作是否符合流程 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
-| 400 | ORDER\_CANCELED | 单据已取消 | 当前状态无需操作 |
-| 400 | ORDER\_DONE | 订单已完成 | 当前状态无需操作 |
-| 403 | NO\_AUTH | 商户信息不合法 | 登录服务商平台核对，传入正确信息 |
-| 404 | ORDER\_NOT\_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
+| 400 | INVALID_ORDER_STATE | 单据状态错误 | 确认操作是否符合流程 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
+| 400 | ORDER_CANCELED | 单据已取消 | 当前状态无需操作 |
+| 400 | ORDER_DONE | 订单已完成 | 当前状态无需操作 |
+| 403 | NO_AUTH | 商户信息不合法 | 登录服务商平台核对，传入正确信息 |
+| 404 | ORDER_NOT_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
+| 500 | SYSTEM_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
 
 请求示例
 
```

### 查询支付分订单
- ID: `4013138559`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013138559.md
- 更新时间变更: 2026-12-23 07:12:19 -> 2026-12-25 07:19:03
- 本地文件: `pages/4013138559.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 当商户创建支付分订单成功后，可以通过该接口查询订单状态，可具体可参考[支付分订单状态流转图](https://pay.weixin.qq.com/doc/v3/partner/4012586134.md#2.3%E3%80%81%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%B5%81%E8%BD%AC%E5%9B%BE)。
 
```

### 完结支付分订单
- ID: `4013138598`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013138598.md
- 更新时间变更: 2024-12-06 08:29:26 -> 2026-12-24 10:35:27
- 本地文件: `pages/4013138598.md`

```diff
--- old.md
+++ new.md
@@ -1,10 +1,10 @@
->更新时间：2024.12.06
+>更新时间：2026.12.24
 
-服务完成后，商户调用本接口，通知微信支付服务已结束(collection.state参数变为USER\_PAYING状态，即用户待支付状态)。
+服务完成后，商户调用本接口，通知微信支付服务已结束(collection.state参数变为USER_PAYING状态，即用户待支付状态)。
 
 注意：
 
-1、在接口参数中，商户需要通过post\_payments字段，上传本笔订单实际的付费项目明细，不同的场景有不同的传值要求，详见：[post\_payments(后付费项目)字段传参](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)说明。
+1、在接口参数中，商户需要通过post_payments字段，上传本笔订单实际的付费项目明细，不同的场景有不同的传值要求，详见：[post_payments(后付费项目)字段传参](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)说明。
 
 2、完结后微信支付会按照一定频率自动发起扣款，直到扣款成功，中间不会自动失效。商户可参考[开发指引](https://pay.weixin.qq.com/doc/v3/partner/4012586134.md)做业务逻辑处理。
 
@@ -32,33 +32,33 @@
 ### Path 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_no | string(32) | true | 【商户服务订单号】 商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124;\* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| out_order_no | string(32) | true | 【商户服务订单号】 商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124;* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | service_id | string(32) | true | 【服务ID】  商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | sub_mchid | string(32) | true | 【子商户号】服务商下的子商户商户号，普通服务商使用 [特约商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012719997.md) 生成，平台收付通服务商使用 [二级商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012713017.md) 生成。 |
-| post_payments | array[Payment] | true | 【后付费项目】 用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
-| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
-| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
-| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
-| post_payments.count | integer | false | 【付费数量】 后付费项目的数量，为整型，数量范围为\[1,100\]。相同的后付费项目建议合并计算amount和count。 |
-| post_discounts | array[ServiceOrderCoupon] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
+| post_payments | array[object] | true | 【后付费项目】 用于展示订单后付费项目明细，最多100条，商户需要按照所属行业规程传参，详见 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
+| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
+| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
+| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
+| post_payments.count | integer | false | 【付费数量】 后付费项目的数量，为整型，数量范围为[1,100]。相同的后付费项目建议合并计算amount和count。 |
+| post_discounts | array[object] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】 用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
 | post_discounts.description | string(30) | false | 【优惠说明】 用于描述优惠项目使用条件，不超过30个字符。 |
 | post_discounts.amount | integer | false | 【优惠金额】 整型，单位为分，用于描述优惠项目金额。 |
-| post_discounts.count | integer | false | 【优惠数量】 整型，数量范围为\[1,100\]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
-| total_amount | integer | true | 【总金额】<br>订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total\_amount<=创单risk\_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total\_amount<=服务ID风险金额上限。<br>需满足计算条件：total\_amount = 后付费项目金额(post\_payments.amount总和) - 优惠项目金额(post\_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
+| post_discounts.count | integer | false | 【优惠数量】 整型，数量范围为[1,100]，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
+| total_amount | integer | true | 【总金额】<br>订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total_amount<=创单risk_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total_amount<=服务ID风险金额上限。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
 | time_range | object | false | 【服务时间段】 用于描述订单的服务开始和结束时间。 |
-| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start\_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start\_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
-| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end\_time 必须晚于或等于 start\_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end\_time 必须晚于 start\_time。<br>4、end\_time必须和start\_time时间格式一致，如果start\_time使用OnAccept格式则end\_time必须使用yyyyMMddHHmmss格式。 |
+| time_range.start_time | string(14) | false | 【服务开始时间】<br>1、商户提供服务的开始时间。例如，用户今天下单，商户明天提供服务，这里的时间指的是明天。<br>2、支持格式："yyyyMMddHHmmss"、"yyyyMMdd" 和 "OnAccept"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>传入 OnAccept 表示用户确认订单成功时间为服务开始时间。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMdd 格式，校验精确到日：start_time 必须晚于或等于商户调用创建订单接口的时间。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：start_time 必须晚于调用创建订单接口的时间（考虑系统时差，建议预留一定误差）。 |
+| time_range.end_time | string(14) | false | 【服务结束时间】<br>1、商户提供服务的结束时间。例如，商户明天提供服务，3天后结束服务，这里的时间指的是3天后的时间。<br>2、支持格式："yyyyMMddHHmmss"和"yyyyMMdd"。<br>传入 20091225091010 表示 2009 年 12 月 25 日 9 点 10 分 10 秒。<br>传入 20091225 表示 2009 年 12 月 25 日 0 点 0 分 0 秒。<br>3、微信支付会根据传入时间的精度进行校验：<br>如果是 yyyyMMddHH 格式，校验精确到日：end_time 必须晚于或等于 start_time。<br>如果是 yyyyMMddHHmmss 格式，校验精确到秒：end_time 必须晚于 start_time。<br>4、end_time必须和start_time时间格式一致，如果start_time使用OnAccept格式则end_time必须使用yyyyMMddHHmmss格式。 |
 | time_range.start_time_remark | string(20) | false | 【服务开始时间备注】 当有传入服务开始时间时，可添加备注说明，不超过20个字符。 |
 | time_range.end_time_remark | string(20) | false | 【服务结束时间备注】 当有传入服务结束时间时，可添加备注说明，不超过20个字符。 |
 | location | object | false | 【服务位置】 用于描述用户使用服务的地理位置 |
 | location.start_location | string(20) | false | 【服务开始地点】 用户开始使用服务的地点，不超过20个字符。 |
 | location.end_location | string(20) | false | 【服务结束地点】用户结束使用服务的地点，不超过20个字符。 |
 | profit_sharing | boolean | false | 【微信支付服务分账标记】 支付分订单的分账标识，完结订单时传入true表示需要进行分账。订单收款成功后，资金将被冻结。商户可[请求分账](https://pay.weixin.qq.com/doc/v3/partner/4012690683.md)，将订单收款资金分配给其他商户或用户。调用完结分账接口后，剩余资金将解冻；若未进行分账且距离支付完成时间超过30天，资金也会自动解冻。<br>true：需分账<br>false：不需分账<br>注：不传默认false，不需分账。 |
-| complete_time | string(64) | false | 【完结服务时间】 支付分订单完结时间，使用ISO 8601所定义的格式，需要晚于或等于end\_time，且早于或等于调接口当前时间。<br>格式示例：<br>YYYY-MM-DDTHH:mm:ss.SSSZ<br>YYYY-MM-DDTHH:mm:ssZ<br>YYYY-MM-DDTHH:mm:ss.SSS+08:00<br>YYYY-MM-DDTHH:mm:ss+08:00 |
+| complete_time | string(64) | false | 【完结服务时间】 支付分订单完结时间，使用ISO 8601所定义的格式，需要晚于或等于end_time，且早于或等于调接口当前时间。<br>格式示例：<br>YYYY-MM-DDTHH:mm:ss.SSSZ<br>YYYY-MM-DDTHH:mm:ssZ<br>YYYY-MM-DDTHH:mm:ss.SSS+08:00<br>YYYY-MM-DDTHH:mm:ss+08:00 |
 | goods_tag | string(32) | false | 【订单优惠标记】 代金券在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。如果代金券没有配置订单优惠标记，则可以不传该参数。 |
 | device | object | false | 【设备信息】 |
 | device.start_device_id | string(50) | false | 【服务开始的设备ID】 某一设备在商户对应服务ID下的唯一标识，由商户自行填写，建议采用设备SN值。售货机、充电宝、充电桩等无人自助设备行业必传。 |
@@ -75,23 +75,23 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_ORDER\_STATE | 单据状态错误 | 确认操作是否符合流程 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
-| 400 | ORDER\_CANCELED | 单据已取消 | 当前状态无需操作 |
-| 400 | ORDER\_DONE | 订单已完成 | 当前状态无需操作 |
-| 403 | NO\_AUTH | 商户信息不合法 | 登录[服务商平台](https://pay.weixin.qq.com/index.php/partner/public/home)核对，传入正确信息 |
-| 404 | ORDER\_NOT\_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
+| 400 | INVALID_ORDER_STATE | 单据状态错误 | 确认操作是否符合流程 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请确认相同单号是否使用了不同的参数 |
+| 400 | ORDER_CANCELED | 单据已取消 | 当前状态无需操作 |
+| 400 | ORDER_DONE | 订单已完成 | 当前状态无需操作 |
+| 403 | NO_AUTH | 商户信息不合法 | 登录[服务商平台](https://pay.weixin.qq.com/index.php/partner/public/home)核对，传入正确信息 |
+| 404 | ORDER_NOT_ EXIST | 订单不存在 | 确认入参，传入正确单据 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请求量不要超过接口调用频率限制 |
+| 500 | SYSTEM_ERROR | 系统错误 | 5开头的状态码都为系统问题，请使用相同参数稍后重新调用 |
 
 请求示例
 
```

### 修改支付分订单金额
- ID: `4013138819`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013138819.md
- 更新时间变更: 2024-12-06 08:29:26 -> 2026-12-24 10:35:16
- 本地文件: `pages/4013138819.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,6 @@
->更新时间：2024.12.06
+>更新时间：2026.12.24
 
-订单collection.state为USER\_PAYING待支付状态时，商户可调用该接口下调收款金额。
+订单collection.state为USER_PAYING待支付状态时，商户可调用该接口下调收款金额。
 
 注意：
 
@@ -34,23 +34,23 @@
 ### Path 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_no | string(32) | true | 【商户服务订单号】  商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母\_-&#124;\* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out\_trade\_no 参数。 |
+| out_order_no | string(32) | true | 【商户服务订单号】  商户系统内部服务订单号，要求32个字符内，只能是数字、大小写字母_-&#124;* 且在同一个商户号下唯一。需要开发者特别注意，该参数不可用于申请退款接口中的 out_trade_no 参数。 |
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | service_id | string(32) | false | 【服务ID】 商户支付分服务的唯一标识，由32位数字组成。支付分产品权限审核通过后，微信支付运营会向商户提供该ID。 |
 | sub_mchid | string(32) | true | 【子商户号】服务商下的子商户商户号，普通服务商使用 [特约商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012719997.md) 生成，平台收付通服务商使用 [二级商户进件](https://pay.weixin.qq.com/doc/v3/partner/4012713017.md) 生成。 |
-| post_payments | array[Payment] | true | 【后付费项目】 用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见 [post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
-| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
-| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
-| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照[post\_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
+| post_payments | array[object] | true | 【后付费项目】 用于展示订单后付费项目明细，商户需要按照所属行业规程传参，详见 [post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)。 |
+| post_payments.name | string(20) | false | 【付费名称】 不能超过20个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
+| post_payments.amount | integer | false | 【付费金额】 付费项目金额，整型，大于等于0(等于0时表示不需要扣费)，单位为分，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
+| post_payments.description | string(30) | false | 【付费说明】 对付费项目的详细说明，不超过30个字符，需严格按照[post_payments(后付费项目)字段传参说明](https://pay.weixin.qq.com/doc/v3/partner/4013163663.md)传参。 |
 | post_payments.count | integer | false | 【付费数量】 后付费项目的数量，为整型。相同的后付费项目建议合并计算amount和count。 |
-| post_discounts | array[ServiceOrderCoupon] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
+| post_discounts | array[object] | false | 【商户优惠】 用于展示订单优惠项目明细，最多30条，完结订单时传的收款总金额需满足计算条件(收款总金额=后付费项目amount和-优惠项目amount和) |
 | post_discounts.name | string(20) | false | 【优惠名称】 用于描述优惠项目，不超过20个字符，同一单多个优惠项目名称不可重复。 |
 | post_discounts.description | string(30) | false | 【优惠说明】 用于描述优惠项目使用条件，不超过30个字符。 |
 | post_discounts.amount | integer | false | 【优惠金额】 整型，单位为分，用于描述优惠项目金额。 |
 | post_discounts.count | integer | false | 【优惠数量】 整型，用于描述优惠项目使用数量，例如用户使用了两张同一活动优惠券，则count填2。 |
-| total_amount | integer | true | 【总金额】<br>订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total\_amount<=创单risk\_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total\_amount<=服务ID风险金额上限。<br>需满足计算条件：total\_amount = 后付费项目金额(post\_payments.amount总和) - 优惠项目金额(post\_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
+| total_amount | integer | true | 【总金额】<br>订单最终收款总金额，整型，单位为分，商户调用完结订单接口和修改订单金额接口传入，受服务ID风险金额上限影响，服务ID风险金额上限具体请与BD确认。<br>先免模式：total_amount<=创单risk_fund.amount(押金金额)<=服务ID风险金额上限。<br>先享模式：total_amount<=服务ID风险金额上限。<br>需满足计算条件：total_amount = 后付费项目金额(post_payments.amount总和) - 优惠项目金额(post_discounts.amount总和)，例如商户后付费项目金额总和为10元，优惠项目金额总和为2元，则订单收款总金额为8元。 |
 | reason | string(50) | true | 【修改原因】 支付分修改订单原因，长度不能超过50个字符。 |
 | device | object | false | 【设备信息】 |
 | device.start_device_id | string(50) | false | 【服务开始的设备ID】 某一设备在商户对应服务ID下的唯一标识，由商户自行填写，建议采用设备SN值。售货机、充电宝、充电桩等无人自助设备行业必传。 |
@@ -67,23 +67,23 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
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

### 申请退款
- ID: `4013138987`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013138987.md
- 更新时间变更: 2026-12-23 08:17:59 -> 2026-12-25 07:12:26
- 本地文件: `pages/4013138987.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。
 
@@ -162,8 +162,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -183,8 +182,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 查询退款
- ID: `4013139077`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013139077.md
- 更新时间变更: 2026-12-23 08:22:28 -> 2026-12-25 07:11:49
- 本地文件: `pages/4013139077.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 提交退款申请后，推荐间隔1分钟调用该接口轮询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减轮询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……轮询一次)。
 
@@ -137,8 +137,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -158,8 +157,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 退款申请
- ID: `4012760545`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760545.md
- 更新时间变更: 2026-12-23 08:08:17 -> 2026-12-25 02:25:55
- 本地文件: `pages/4012760545.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -163,8 +163,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012760554`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760554.md
- 更新时间变更: 2026-12-24 02:46:41 -> 2026-12-25 07:11:14
- 本地文件: `pages/4012760554.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -135,8 +135,7 @@
     "settlement_total" : 100,
     "discount_refund" : 10,
     "currency" : "CNY",
-    "refund_fee" : 100,
-    "advance" : 888
+    "refund_fee" : 100
   },
   "promotion_detail" : [
     {
@@ -156,8 +155,7 @@
         }
       ]
     }
-  ],
-  "refund_account" : "REFUND_SOURCE_SUB_MERCHANT"
+  ]
 }
 
 ```
```

### 同业过滤标签管理
- ID: `4012473784`
- 路径: 点金计划 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012473784.md
- 更新时间变更: 2024-11-18 09:25:53 -> 2026-12-24 10:39:39
- 本地文件: `pages/4012473784.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.18
+>更新时间：2026.12.24
 
 服务商帮助特约商户设置点金计划同业过滤信息，最多传入3个同业过滤标签值
 
@@ -27,7 +27,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | sub_mchid | string(32) | true | **【特约商户号】** 需要设置“同业过滤标签”的特约商户号，由微信支付生成并下发。 |
-| advertising_industry_filters | array[IndustryType] | true | **【同业过滤标签值】** 特约商户同业过滤的同业过滤标签值，同业过滤标签最少传一个，最多三个。如已设置同业过滤标签，再次请求传入，视为新增，将覆盖原有同业标签配置。<br>注：若配置完成后需清空标签的，可登陆商户平台手动清空（路径：商户平台->服务商功能->点金计划->特约商户管理->同业过滤标签）<br>可选取值：<br><ul><li>`E_COMMERCE`: 综合电商平台</li></ul><br><ul><li>`LOVE_MARRIAGE`: 婚恋</li></ul><br><ul><li>`POTOGRAPHY`: 摄影摄像机构及服务</li></ul><br><ul><li>`EDUCATION`: 教育</li></ul><br><ul><li>`FINANCE`: 金融</li></ul><br><ul><li>`TOURISM`: 旅游</li></ul><br><ul><li>`SKINCARE`: 护肤彩妆</li></ul><br><ul><li>`FOOD`: 食品</li></ul><br><ul><li>`SPORT`: 运动户外</li></ul><br><ul><li>`JEWELRY_WATCH`: 珠宝钟表</li></ul><br><ul><li>`HEALTHCARE`: 医疗健康</li></ul><br><ul><li>`BUSSINESS`: 商务服务</li></ul><br><ul><li>`PARENTING`: 亲子</li></ul><br><ul><li>`CATERING`: 餐饮美食</li></ul><br><ul><li>`RETAIL`: 零售百货</li></ul><br><ul><li>`SERVICES`: 生活服务</li></ul><br><ul><li>`LAW`: 法律服务</li></ul><br><ul><li>`ESTATE`: 房地产</li></ul><br><ul><li>`TRANSPORTATION`: 交通运输</li></ul><br><ul><li>`ENERGY_SAVING`: 节能环保</li></ul><br><ul><li>`SECURITY`: 安全安保</li></ul><br><ul><li>`BUILDING_MATERIAL`: 家居装修建材</li></ul><br><ul><li>`COMMUNICATION`: 通讯及IT服务</li></ul><br><ul><li>`MERCHANDISE`: 日用百货</li></ul><br><ul><li>`ASSOCIATION`: 机构协会</li></ul><br><ul><li>`COMMUNITY`: 网络资讯及社区</li></ul><br><ul><li>`ONLINE_AVR`: 在线视听与阅读</li></ul><br><ul><li>`WE_MEDIA`: 自媒体</li></ul><br><ul><li>`CAR`: 汽车</li></ul><br><ul><li>`SOFTWARE`: 软件工具</li></ul><br><ul><li>`GAME`: 游戏</li></ul><br><ul><li>`CLOTHING`: 服饰鞋帽箱包</li></ul><br><ul><li>`INDUSTY`: 工业工程</li></ul><br><ul><li>`AGRICULTURE`: 农林牧渔</li></ul><br><ul><li>`PUBLISHING_MEDIA`: 出版传媒</li></ul><br><ul><li>`HOME_DIGITAL`: 数码家电</li></ul> |
+| advertising_industry_filters | array[string] | true | **【同业过滤标签值】** 特约商户同业过滤的同业过滤标签值，同业过滤标签最少传一个，最多三个。如已设置同业过滤标签，再次请求传入，视为新增，将覆盖原有同业标签配置。<br>注：若配置完成后需清空标签的，可登陆商户平台手动清空（路径：商户平台->服务商功能->点金计划->特约商户管理->同业过滤标签）<br>可选取值：<br><ul><li>`E_COMMERCE`: 综合电商平台</li></ul><br><ul><li>`LOVE_MARRIAGE`: 婚恋</li></ul><br><ul><li>`POTOGRAPHY`: 摄影摄像机构及服务</li></ul><br><ul><li>`EDUCATION`: 教育</li></ul><br><ul><li>`FINANCE`: 金融</li></ul><br><ul><li>`TOURISM`: 旅游</li></ul><br><ul><li>`SKINCARE`: 护肤彩妆</li></ul><br><ul><li>`FOOD`: 食品</li></ul><br><ul><li>`SPORT`: 运动户外</li></ul><br><ul><li>`JEWELRY_WATCH`: 珠宝钟表</li></ul><br><ul><li>`HEALTHCARE`: 医疗健康</li></ul><br><ul><li>`BUSSINESS`: 商务服务</li></ul><br><ul><li>`PARENTING`: 亲子</li></ul><br><ul><li>`CATERING`: 餐饮美食</li></ul><br><ul><li>`RETAIL`: 零售百货</li></ul><br><ul><li>`SERVICES`: 生活服务</li></ul><br><ul><li>`LAW`: 法律服务</li></ul><br><ul><li>`ESTATE`: 房地产</li></ul><br><ul><li>`TRANSPORTATION`: 交通运输</li></ul><br><ul><li>`ENERGY_SAVING`: 节能环保</li></ul><br><ul><li>`SECURITY`: 安全安保</li></ul><br><ul><li>`BUILDING_MATERIAL`: 家居装修建材</li></ul><br><ul><li>`COMMUNICATION`: 通讯及IT服务</li></ul><br><ul><li>`MERCHANDISE`: 日用百货</li></ul><br><ul><li>`ASSOCIATION`: 机构协会</li></ul><br><ul><li>`COMMUNITY`: 网络资讯及社区</li></ul><br><ul><li>`ONLINE_AVR`: 在线视听与阅读</li></ul><br><ul><li>`WE_MEDIA`: 自媒体</li></ul><br><ul><li>`CAR`: 汽车</li></ul><br><ul><li>`SOFTWARE`: 软件工具</li></ul><br><ul><li>`GAME`: 游戏</li></ul><br><ul><li>`CLOTHING`: 服饰鞋帽箱包</li></ul><br><ul><li>`INDUSTY`: 工业工程</li></ul><br><ul><li>`AGRICULTURE`: 农林牧渔</li></ul><br><ul><li>`PUBLISHING_MEDIA`: 出版传媒</li></ul><br><ul><li>`HOME_DIGITAL`: 数码家电</li></ul> |
 ## 应答参数
 
 无应答包体
@@ -37,22 +37,22 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 调用方非普通服务商/渠道商 | 只有普通服务商和渠道商才能调用该接口 |
-| 400 | INVALID\_REQUEST | 服务商未开通点金计划 | 请在服务商平台先行开通点金计划后再试 |
-| 400 | INVALID\_REQUEST | 服务商被处罚中 | 请在服务商平台处理处罚后再试 |
-| 400 | INVALID\_REQUEST | 特约商户未开通点金计划 | 该商户暂未开通点金计划，请开通后配置 |
-| 400 | INVALID\_REQUEST | 特约商户被处罚中 | 请让特约商户在商户平台处理处罚后再试 |
-| 400 | INVALID\_REQUEST | 操作失败 | 操作失败，请稍后重试 |
-| 400 | MCH\_NOT\_EXISTS | 特约商户号不存在 | 特约商户号不存在，请确认特约商户号准确性 |
+| 400 | INVALID_REQUEST | 调用方非普通服务商/渠道商 | 只有普通服务商和渠道商才能调用该接口 |
+| 400 | INVALID_REQUEST | 服务商未开通点金计划 | 请在服务商平台先行开通点金计划后再试 |
+| 400 | INVALID_REQUEST | 服务商被处罚中 | 请在服务商平台处理处罚后再试 |
+| 400 | INVALID_REQUEST | 特约商户未开通点金计划 | 该商户暂未开通点金计划，请开通后配置 |
+| 400 | INVALID_REQUEST | 特约商户被处罚中 | 请让特约商户在商户平台处理处罚后再试 |
+| 400 | INVALID_REQUEST | 操作失败 | 操作失败，请稍后重试 |
+| 400 | MCH_NOT_EXISTS | 特约商户号不存在 | 特约商户号不存在，请确认特约商户号准确性 |
 
 请求示例
 
```

### 开通广告展示
- ID: `4012473794`
- 路径: 点金计划 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012473794.md
- 更新时间变更: 2024-11-18 09:25:55 -> 2026-12-24 10:39:11
- 本地文件: `pages/4012473794.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.18
+>更新时间：2026.12.24
 
 此接口为特约商户的点金计划页面开通广告展示功能，可同时配置同业过滤标签，防止特约商户支付后出现同行业的广告内容。最多传入3个同业过滤标签值
 
@@ -27,7 +27,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | sub_mchid | string(32) | true | **【特约商户号】** 需要开通广告展示的特约商户号，由微信支付生成并下发。 |
-| advertising_industry_filters | array[IndustryType] | false | **【同业过滤标签值】** 特约商户同业过滤的同业过滤标签值。如已设置同业过滤标签，再次请求传入，视为新增，将覆盖原有同业标签配置<br>可选取值：<br><ul><li>`E_COMMERCE`: 综合电商平台</li></ul><br><ul><li>`LOVE_MARRIAGE`: 婚恋</li></ul><br><ul><li>`POTOGRAPHY`: 摄影摄像机构及服务</li></ul><br><ul><li>`EDUCATION`: 教育</li></ul><br><ul><li>`FINANCE`: 金融</li></ul><br><ul><li>`TOURISM`: 旅游</li></ul><br><ul><li>`SKINCARE`: 护肤彩妆</li></ul><br><ul><li>`FOOD`: 食品</li></ul><br><ul><li>`SPORT`: 运动户外</li></ul><br><ul><li>`JEWELRY_WATCH`: 珠宝钟表</li></ul><br><ul><li>`HEALTHCARE`: 医疗健康</li></ul><br><ul><li>`BUSSINESS`: 商务服务</li></ul><br><ul><li>`PARENTING`: 亲子</li></ul><br><ul><li>`CATERING`: 餐饮美食</li></ul><br><ul><li>`RETAIL`: 零售百货</li></ul><br><ul><li>`SERVICES`: 生活服务</li></ul><br><ul><li>`LAW`: 法律服务</li></ul><br><ul><li>`ESTATE`: 房地产</li></ul><br><ul><li>`TRANSPORTATION`: 交通运输</li></ul><br><ul><li>`ENERGY_SAVING`: 节能环保</li></ul><br><ul><li>`SECURITY`: 安全安保</li></ul><br><ul><li>`BUILDING_MATERIAL`: 家居装修建材</li></ul><br><ul><li>`COMMUNICATION`: 通讯及IT服务</li></ul><br><ul><li>`MERCHANDISE`: 日用百货</li></ul><br><ul><li>`ASSOCIATION`: 机构协会</li></ul><br><ul><li>`COMMUNITY`: 网络资讯及社区</li></ul><br><ul><li>`ONLINE_AVR`: 在线视听与阅读</li></ul><br><ul><li>`WE_MEDIA`: 自媒体</li></ul><br><ul><li>`CAR`: 汽车</li></ul><br><ul><li>`SOFTWARE`: 软件工具</li></ul><br><ul><li>`GAME`: 游戏</li></ul><br><ul><li>`CLOTHING`: 服饰鞋帽箱包</li></ul><br><ul><li>`INDUSTY`: 工业工程</li></ul><br><ul><li>`AGRICULTURE`: 农林牧渔</li></ul><br><ul><li>`PUBLISHING_MEDIA`: 出版传媒</li></ul><br><ul><li>`HOME_DIGITAL`: 数码家电</li></ul> |
+| advertising_industry_filters | array[string] | false | **【同业过滤标签值】** 特约商户同业过滤的同业过滤标签值。如已设置同业过滤标签，再次请求传入，视为新增，将覆盖原有同业标签配置<br>可选取值：<br><ul><li>`E_COMMERCE`: 综合电商平台</li></ul><br><ul><li>`LOVE_MARRIAGE`: 婚恋</li></ul><br><ul><li>`POTOGRAPHY`: 摄影摄像机构及服务</li></ul><br><ul><li>`EDUCATION`: 教育</li></ul><br><ul><li>`FINANCE`: 金融</li></ul><br><ul><li>`TOURISM`: 旅游</li></ul><br><ul><li>`SKINCARE`: 护肤彩妆</li></ul><br><ul><li>`FOOD`: 食品</li></ul><br><ul><li>`SPORT`: 运动户外</li></ul><br><ul><li>`JEWELRY_WATCH`: 珠宝钟表</li></ul><br><ul><li>`HEALTHCARE`: 医疗健康</li></ul><br><ul><li>`BUSSINESS`: 商务服务</li></ul><br><ul><li>`PARENTING`: 亲子</li></ul><br><ul><li>`CATERING`: 餐饮美食</li></ul><br><ul><li>`RETAIL`: 零售百货</li></ul><br><ul><li>`SERVICES`: 生活服务</li></ul><br><ul><li>`LAW`: 法律服务</li></ul><br><ul><li>`ESTATE`: 房地产</li></ul><br><ul><li>`TRANSPORTATION`: 交通运输</li></ul><br><ul><li>`ENERGY_SAVING`: 节能环保</li></ul><br><ul><li>`SECURITY`: 安全安保</li></ul><br><ul><li>`BUILDING_MATERIAL`: 家居装修建材</li></ul><br><ul><li>`COMMUNICATION`: 通讯及IT服务</li></ul><br><ul><li>`MERCHANDISE`: 日用百货</li></ul><br><ul><li>`ASSOCIATION`: 机构协会</li></ul><br><ul><li>`COMMUNITY`: 网络资讯及社区</li></ul><br><ul><li>`ONLINE_AVR`: 在线视听与阅读</li></ul><br><ul><li>`WE_MEDIA`: 自媒体</li></ul><br><ul><li>`CAR`: 汽车</li></ul><br><ul><li>`SOFTWARE`: 软件工具</li></ul><br><ul><li>`GAME`: 游戏</li></ul><br><ul><li>`CLOTHING`: 服饰鞋帽箱包</li></ul><br><ul><li>`INDUSTY`: 工业工程</li></ul><br><ul><li>`AGRICULTURE`: 农林牧渔</li></ul><br><ul><li>`PUBLISHING_MEDIA`: 出版传媒</li></ul><br><ul><li>`HOME_DIGITAL`: 数码家电</li></ul> |
 ## 应答参数
 
 无应答包体
@@ -37,27 +37,27 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 调用方非普通服务商/渠道商 | 只有普通服务商和渠道商才能调用该接口 |
-| 400 | INVALID\_REQUEST | 服务商未开通点金计划 | 请在服务商平台先行开通点金计划后再试 |
-| 400 | INVALID\_REQUEST | 服务商被处罚中 | 请在服务商平台处理处罚后再试 |
-| 400 | INVALID\_REQUEST | 特约商户未开通点金计划 | 该商户暂未开通点金计划，请开通后配置 |
-| 400 | INVALID\_REQUEST | 特约商户被处罚中 | 请让特约商户在商户平台处理处罚后再试 |
-| 400 | INVALID\_REQUEST | 操作失败 | 操作失败，请稍后重试 |
-| 400 | INVALID\_REQUEST | 特约商户信息逻辑错误 | 特约商户号不存在或不是当前服务商的特约商户 |
-| 400 | INVALID\_REQUEST | 命中频率限制 | 接口调用速度过快，请降低频率调用该接口 |
-| 400 | INVALID\_REQUEST | 商户类型不合法 | 只有普通服务商和普通渠道商才能调用该接口 |
-| 400 | INVALID\_REQUEST | 商户关系错误 | 特约商户号不存在或不是当前服务商的特约商户 |
-| 400 | INVALID\_REQUEST | 服务商未开通点金计划 | 服务商未开通点金计划，请开通服务商后重试 |
-| 400 | MCH\_NOT\_EXISTS | 特约商户号不存在 | 特约商户号不存在，请确认特约商户号准确性 |
+| 400 | INVALID_REQUEST | 调用方非普通服务商/渠道商 | 只有普通服务商和渠道商才能调用该接口 |
+| 400 | INVALID_REQUEST | 服务商未开通点金计划 | 请在服务商平台先行开通点金计划后再试 |
+| 400 | INVALID_REQUEST | 服务商被处罚中 | 请在服务商平台处理处罚后再试 |
+| 400 | INVALID_REQUEST | 特约商户未开通点金计划 | 该商户暂未开通点金计划，请开通后配置 |
+| 400 | INVALID_REQUEST | 特约商户被处罚中 | 请让特约商户在商户平台处理处罚后再试 |
+| 400 | INVALID_REQUEST | 操作失败 | 操作失败，请稍后重试 |
+| 400 | INVALID_REQUEST | 特约商户信息逻辑错误 | 特约商户号不存在或不是当前服务商的特约商户 |
+| 400 | INVALID_REQUEST | 命中频率限制 | 接口调用速度过快，请降低频率调用该接口 |
+| 400 | INVALID_REQUEST | 商户类型不合法 | 只有普通服务商和普通渠道商才能调用该接口 |
+| 400 | INVALID_REQUEST | 商户关系错误 | 特约商户号不存在或不是当前服务商的特约商户 |
+| 400 | INVALID_REQUEST | 服务商未开通点金计划 | 服务商未开通点金计划，请开通服务商后重试 |
+| 400 | MCH_NOT_EXISTS | 特约商户号不存在 | 特约商户号不存在，请确认特约商户号准确性 |
 | 500 | SYSTEM ERROR | 系统繁忙，请稍后重试 | 5开头错误码都为系统问题，请使用相同参数稍后重新调用 |
 
 请求示例
```

### 创建商品券
- ID: `4016434630`
- 路径: 商品券（多次优惠） > API列表 > 商品券管理
- URL: https://pay.weixin.qq.com/doc/v3/partner/4016434630.md
- 更新时间变更: 2026-12-23 09:29:39 -> 2026-12-25 07:15:45
- 本地文件: `pages/4016434630.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.23
+>更新时间：2026.12.25
 
 服务商可以通过该接口为品牌创建商品券和批次组。微信支付创建成功后，会返回此次创建的商品券、批次组。品牌方可在【经营平台】上配置【活动】对商品券进行投放。
 
```

### 查询电子发票
- ID: `4015792567`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015792567.md
- 更新时间变更: 2026-12-24 09:39:16 -> 2026-12-25 07:49:58
- 本地文件: `pages/4015792567.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 商户调用[【开具电子发票】](https://pay.weixin.qq.com/doc/v3/partner/4015792574.md)接口或[【冲红电子发票】](https://pay.weixin.qq.com/doc/v3/partner/4015792575.md)接口或[【将电子发票插入微信用户卡包】](https://pay.weixin.qq.com/doc/v3/partner/4015792579.md)接口成功后，应调用本接口查询电子发票开具/冲红/插卡结果，并获取已开具/冲红/插卡的电子发票信息。
 
@@ -100,7 +100,7 @@
 | fapiao_information.items.discount | boolean | true | 【是否折扣行】 指定该发票行是否折扣行，折扣行必须是被折扣行的下一行 |
 | fapiao_information.remark | string | false | 【备注信息】 备注信息 |
 | fapiao_information.fapiao_error_code | string(32) | false | 【开票失败错误码】 开票失败时存在：<br>业务异常(BIZ_ERROR) - 需要根据错误提示解决处理后，重新申请开票<br>参数异常(PARAM_ERROR) - 需要根据错误提示修改请求参数后，重新申请开票 |
-| fapiao_information.fapiao_error_message | string(256) | false | 【开票失败原因】 开票失败时存在。常见错误信息以及解决方案指引请参考 [错误信息目录](https://iwiki.woa.com/approval/detail/244992) |
+| fapiao_information.fapiao_error_message | string(256) | false | 【开票失败原因】 开票失败时存在。常见错误信息以及解决方案指引请参考 [错误信息目录](https://pay.weixin.qq.com/doc/v3/partner/4071389955.md) |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
```

### 提交申请单
- ID: `4012722388`
- 路径: 商户开户意愿确认 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012722388.md
- 更新时间变更: 2026-12-24 03:27:40 -> 2026-12-25 07:19:17
- 本地文件: `pages/4012722388.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 渠道商可以通过该接口向微信支付提交商户的联系人、主体等信息，根据指引完成商户开户意愿确认。
 
@@ -97,7 +97,7 @@
 | addition_info.confirm_mchid_list | array[string] | false | 【待确认商户号列表】 1、若有填写，创建申请单后，商家可扫码打开申请单的二维码，提前完成授权商户号； 详细流程请看产品指引<br>2、商户号填写要求如下：<br>（1）请确保商户号全称与申请单主体名称一致；<br>（2）如特殊行业商户，请确保商户号结算规则ID与经营许可证匹配；<br>（3）一个申请单最多可以提交20个商户号。<br>3、校验报错说明<br>（1）提交申请单不满足上述要求，则无法创建申请单，返回报错格式参考如下。<br>"123456789:待确认商户号不存在，请检查待确认商户号是否正确;1234567:查询待确认商户信息发生系统失败，请稍后再试[269795842];999990017:待确认商户号不是当前从业机构的特约商户"<br>（2）若服务商需实现剔除报错商户号逻辑，建议根据格式（如标点符号）筛选商户号，不根据报错文案筛选（因后续可能调整文案）。 |
 | addition_info.business_addition_pics | array[string(256)] | false | 【补充材料】 1、最多可上传5个文件（支持照片或PDF文件）；<br>2、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传文件生成好的MediaID。 |
 | addition_info.business_addition_msg | string(512) | false | 【补充说明】 512字以内 |
-| ubo_info_list | array[UBOInfoList] | false | 【最终受益人信息列表(UBO)】该字段即将下线处理，无需传入<br>1、主体类型为小微/个人卖家/个体户/社会组织/政府机关/事业单位时，无需填写<br>2、主体类型为企业时，按照下述要求填写<br>1）若经营者/法定代表人不是最终受益所有人，则需提填写受益所有人信息，最多上传4个。<br>2）若经营者/法定代表人是最终受益所有人之一，可在此填写其他受益所有人信息，最多上传3个。<br>根据国家相关法律法规，需要提供公司受益所有人信息，受益所有人需符合至少以下条件之一：<br>▪️直接或者间接拥有超过25%公司股权或者表决权的自然人。<br>▪️通过人事、财务等其他方式对公司进行控制的自然人。<br>▪️公司的高级管理人员，包括公司的经理、副经理、财务负责人、上市公司董事会秘书和公司章程规定的其他人员。 |
+| ubo_info_list | array[object] | false | 【最终受益人信息列表(UBO)】该字段即将下线处理，无需传入<br>1、主体类型为小微/个人卖家/个体户/社会组织/政府机关/事业单位时，无需填写<br>2、主体类型为企业时，按照下述要求填写<br>1）若经营者/法定代表人不是最终受益所有人，则需提填写受益所有人信息，最多上传4个。<br>2）若经营者/法定代表人是最终受益所有人之一，可在此填写其他受益所有人信息，最多上传3个。<br>根据国家相关法律法规，需要提供公司受益所有人信息，受益所有人需符合至少以下条件之一：<br>▪️直接或者间接拥有超过25%公司股权或者表决权的自然人。<br>▪️通过人事、财务等其他方式对公司进行控制的自然人。<br>▪️公司的高级管理人员，包括公司的经理、副经理、财务负责人、上市公司董事会秘书和公司章程规定的其他人员。 |
 | ubo_info_list.ubo_id_doc_type | string | false | 【证件类型】 请填写受益人的证件类型。<br>枚举值：<br>可选取值<br><ul><li>`IDENTIFICATION_TYPE_IDCARD`:  中国大陆居民-身份证</li><li>`IDENTIFICATION_TYPE_OVERSEA_PASSPORT`:  其他国家或地区居民-护照</li><li>`IDENTIFICATION_TYPE_HONGKONG_PASSPORT`:  中国香港居民-来往内地通行证</li><li>`IDENTIFICATION_TYPE_MACAO_PASSPORT`:  中国澳门居民-来往内地通行证</li><li>`IDENTIFICATION_TYPE_TAIWAN_PASSPORT`:  中国台湾居民-来往大陆通行证</li><li>`IDENTIFICATION_TYPE_FOREIGN_RESIDENT`:  外国人居留证</li><li>`IDENTIFICATION_TYPE_HONGKONG_MACAO_RESIDENT`:  港澳居民居住证</li><li>`IDENTIFICATION_TYPE_TAIWAN_RESIDENT`:  台湾居民居住证</li></ul> |
 | ubo_info_list.ubo_id_doc_copy | string(256) | false | 【证件正面照片】 1、请上传受益人证件的正面照片。<br>2、若证件类型为身份证，请上传人像面照片。<br>3、正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS。<br>4、请上传彩色照片or彩色扫描件，复印件需加盖公章鲜章，可添加“微信支付”相关水印（如微信支付认证），见【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】<br>5、可上传1张图片，请填写通过 [图片上传](https://pay.weixin.qq.com/doc/v3/partner/4012760509.md) 预先上传图片生成好的MediaID。 |
 | ubo_info_list.ubo_id_doc_copy_back | string(256) | false | 【证件反面照片】 1、请上传受益人证件的反面照片。<br>2、若证件类型为身份证，请上传国徽面照片。<br>3、若证件类型为护照，无需上传反面照片。<br>4、正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS。<br>5、请上传彩色照片or彩色扫描件，复印件需加盖公章鲜章，可添加“微信支付”相关水印（如微信支付认证），见【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】<br>6、可上传1张图片，请填写通过[图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760509.md)预先上传图片生成好的MediaID。 |
```

### 提交注销提现申请
- ID: `4013892756`
- 路径: 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013892756.md
- 更新时间变更: 2026-12-14 02:10:11 -> 2026-12-24 08:18:15
- 本地文件: `pages/4013892756.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.14
+>更新时间：2026.12.24
 
 本接口用于商户号注销、商户号注销及提现。当平台二级商户需要注销商户号，或需要注销商户号并提现商户号可用余额的商户，由其所属的平台商户调用此接口发起申请。
 
@@ -51,7 +51,7 @@
 | payee_info.identity_info.id_doc_type | string | false | 【证件类型】 1、对私账户开户人的身份证件类型<br>2、当收款账户为付款到对私银行卡时 必填<br>可选取值<br><ul><li>`IDENTIFICATION_TYPE_ID_CARD`:  中国大陆居民-身份证</li><li>`IDENTIFICATION_TYPE_OVERSEA_PASSPORT`:  其他国家或地区居民-护照</li><li>`IDENTIFICATION_TYPE_HONGKONG_PASSPORT`:  中国香港居民-来往内地通行证</li><li>`IDENTIFICATION_TYPE_MACAO_PASSPORT`:  中国澳门居民-来往内地通行证</li><li>`IDENTIFICATION_TYPE_TAIWAN_PASSPORT`:  中国台湾居民-来往大陆通行证</li><li>`IDENTIFICATION_TYPE_FOREIGN_RESIDENT`:  外国人居留证</li><li>`IDENTIFICATION_TYPE_HONGKONG_MACAO_RESIDENT`:  港澳居民证</li><li>`IDENTIFICATION_TYPE_TAIWAN_RESIDENT`:  台湾居民证</li></ul> |
 | payee_info.identity_info.identification_name | string(2048) | false | 【证件姓名】 1、请填写个体户经营者/法定代表人对应身份证的姓名，2~30个中文字符、英文字符、符号<br>2、该字段需进行加密处理，加密方法详见 [敏感信息加密说明](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)<br>3、当收款账户为付款到对私银行卡时, 必填 |
 | payee_info.identity_info.identification_no | string(2048) | false | 【证件号码】 1、如果证件类型为身份证, 需填写为15位数字或17位数字+1位数字&#124;X ，该字段需进行加密处理，加密方法详见 [敏感信息加密说明](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)<br>2、当收款账户为付款到对私银行卡时, 必填 |
-| proof_medias | array[ProofMedia] | false | 【付款申请材料】 填写条件：<br>主体为企业，且经营证照注吊撤、提现至对私银行账户，必填；<br>主体为事业单位/政府机关/社会组织，必填；<br>商户注销提现后发生银行退票或异常入金，需要再次发起申请，必填；<br>其他情况无需填写，包含主体为小微商户/个体工商户/经营证照存续的企业。<br>材料为注销后可用余额分账及提取申请书，请按经营证照状态提交对应模版：<br>经营证照注吊撤的个体工商户和企业： [模板下载](https://gtimg.wechatpay.cn/resource/xres/img/202612/e588fb5a28f71915a1b84d84cdf416f9.pdf)<br>小微商户/经营证照存续的个体工商户和企业主体： [模板下载](https://gtimg.wechatpay.cn/resource/xres/img/202612/9bc804d5e8f51e9ea0af91e28b5c8fc1.pdf) |
+| proof_medias | array[object] | false | 【付款申请材料】 填写条件：<br>注销并提现：<br><ul><li>主体为企业，经营证照已注销、吊销或撤销，且提现至对私银行账户；</li><li>主体为事业单位、政府机关或社会组织。</li></ul><br>注销后再次提现：<br><ul><li>因银行退票或异常入金再次申请提现，所有主体类型均需填写。</li></ul><br>符合上述必填条件的小微商户、个体工商户及企业，请下载对应的《注销后可用余额分账及提取申请书》，填写后上传。<br><ul><li>经营证照注吊撤的个体工商户和企业： [模板下载](https://gtimg.wechatpay.cn/resource/xres/img/202612/e588fb5a28f71915a1b84d84cdf416f9.pdf)</li><li>小微商户/经营证照存续的个体工商户和企业主体： [模板下载](https://gtimg.wechatpay.cn/resource/xres/img/202612/9bc804d5e8f51e9ea0af91e28b5c8fc1.pdf)</li></ul> |
 | proof_medias.proof_media_type | string | true | 【付款申请材料类型】 付款申请材料类型<br>可选取值<br><ul><li>`WITHDRAWAL_APPLICATION`:  注销后可用余额分账及提取申请书</li></ul> |
 | proof_medias.proof_media | string(1024) | true | 【证明材料照片】 1、请上传材料对应类型的图片<br>2、可上传1张图片，请填写通过 [图片上传](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 接口预先上传图片生成好的MediaID |
 | additional_materials | array[string] | false | 【其他补充材料】 不在上述证明材料中的其他需要服务商补充的，请填写通过 [图片上传](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 接口预先上传图片生成好的MediaID，最多可上传10张图片 |
```

### 商户申请单号查询申请单状态
- ID: `4013892759`
- 路径: 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013892759.md
- 更新时间变更: 2025-09-26 02:25:46 -> 2026-12-25 04:03:24
- 本地文件: `pages/4013892759.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.09.26
+>更新时间：2026.12.25
 
 电商平台发起申请后, 电商平台调用此接口查询审批和出款进度
 
@@ -48,7 +48,7 @@
 | account_info | array[object] | false | 【账户信息】二级商户号已开通的账户信息，仅涉及提取资金类的申请单返回，单据受理及后续状态返回 |
 | account_info.out_account_type | string | true | 【二级商户号的出款子账户类型】 仅返回已开通的账户类型<br>可选取值<br><ul><li>`BASIC_ACCOUNT`:  商户的基本户</li><li>`OPERATE_ACCOUNT`:  商户的运营账户</li><li>`MARGIN_ACCOUNT`:  商户的保证金户</li><li>`TRADE_FEE_ACCOUNT`:  商户的手续费账户</li></ul> |
 | account_info.amount | integer | true | 【账户金额】 单位：分 |
-| confirm_cancel | object | false | 【用于引导商户超级管理员确认注销的信息】 当注销提现申请单状态变更为WAITING\_MERCHANT\_CONFIRM（等待商户确认）时，查单接口会返回此字段组。此时可将对应url转化为二维码，引导商户号员工扫码确认注销。 |
+| confirm_cancel | object | false | 【用于引导商户超级管理员确认注销的信息】 当注销提现申请单状态变更为WAITING_MERCHANT_CONFIRM（等待商户确认）时，查单接口会返回此字段组。此时可将对应url转化为二维码，引导商户号员工扫码确认注销。 |
 | confirm_cancel.confirm_cancel_url | string(1024) | false | 【确认商户注销的页面url】 确认商户注销的页面url，推荐：把url转为二维码，邀请被注销商户的员工使用微信扫描二维码访问，确认注销商户。 |
 
 请求示例
@@ -99,7 +99,7 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
```

### 微信支付申请单号查询申请单状态
- ID: `4013892765`
- 路径: 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013892765.md
- 更新时间变更: 2025-09-26 02:25:56 -> 2026-12-25 04:05:03
- 本地文件: `pages/4013892765.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.09.26
+>更新时间：2026.12.25
 
 微信支付申请单号查询注销申请单状态,电商平台发起申请后, 电商平台调用此接口查询审批和出款进度
 
@@ -48,7 +48,7 @@
 | account_info | array[object] | false | 【账户信息】 二级商户号已开通的账户信息，仅涉及提取资金类的申请单返回，单据受理及后续状态返回 |
 | account_info.out_account_type | string | true | 【二级商户号的出款子账户类型】 仅返回已开通的账户类型<br>可选取值<br><ul><li>`BASIC_ACCOUNT`:  商户的基本户</li><li>`OPERATE_ACCOUNT`:  商户的运营账户</li><li>`MARGIN_ACCOUNT`:  商户的保证金户</li><li>`TRADE_FEE_ACCOUNT`:  商户的手续费账户</li></ul> |
 | account_info.amount | integer | true | 【账户金额】 单位：分 |
-| confirm_cancel | object | false | 【用于引导商户超级管理员确认注销的信息】 当注销提现申请单状态变更为WAITING\_MERCHANT\_CONFIRM（等待商户确认）时，查单接口会返回此字段组。此时可将对应url转化为二维码，引导商户号员工扫码确认注销。 |
+| confirm_cancel | object | false | 【用于引导商户超级管理员确认注销的信息】 当注销提现申请单状态变更为WAITING_MERCHANT_CONFIRM（等待商户确认）时，查单接口会返回此字段组。此时可将对应url转化为二维码，引导商户号员工扫码确认注销。 |
 | confirm_cancel.confirm_cancel_url | string(1024) | false | 【确认商户注销的页面url】 确认商户注销的页面url，推荐：把url转为二维码，邀请被注销商户的员工使用微信扫描二维码访问，确认注销商户。 |
 ## 错误码
 
@@ -56,10 +56,10 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 请求示例
 
```

### 提交注销申请单
- ID: `4012476217`
- 路径: 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012476217.md
- 更新时间变更: 2025-02-17 10:16:34 -> 2026-12-24 10:33:38
- 本地文件: `pages/4012476217.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.02.17
+>更新时间：2026.12.24
 
 电商子商户需注销商户号时，由其所属电商平台服务商调用本接口发起注销申请。
 
@@ -28,9 +28,9 @@
 | --- |  --- | --- | --- |
 | sub_mchid | string(32) | true | 【申请注销的二级商户号】电商平台二级商户号，由微信支付生成并下发 |
 | out_apply_no | string(32) | true | 【商户注销申请单号】商户注销申请单号，由商户自定义生成，要求在服务商维度下是唯一的，必须仅包含大小写字母与数字 |
-| application_info | array[CancelApplicationInfo] | true | 【注销申请材料】注销申请材料，详见下方文档：<br>[注销申请材料](https://docs.qq.com/doc/p/cc53548f88238e7d58337f733b4e2997c4fb3253) |
-| application_info.application_type | string | true | 【注销申请材料类型】注销申请材料类型，详见下方文档：<br>[注销申请材料](https://docs.qq.com/doc/p/cc53548f88238e7d58337f733b4e2997c4fb3253)<br>可选取值：<br><ul><li>`SP_MERCHANT_APPLICATION`: 此枚举值已废弃，请使用新字段 \*SP\_CANCEL\_ACCOUNT\_APPLICATION\* 以及新版本材料</li></ul><br><ul><li>`SUB_MERCHANT_APPLICATION`: 此枚举值已废弃，请使用新字段 \*SUB\_CANCEL\_ACCOUNT\_APPLICATION\* 以及新版本材料</li></ul><br><ul><li>`MISSING_OFFICIAL_SEAL_LETTER`: 此材料已废弃，无需上传</li></ul><br><ul><li>`SP_CANCEL_ACCOUNT_APPLICATION`: 电商服务商注销电商子申请书，请下载模板打印纸质版、填写盖章后拍照。模板文档详见：<br>[微信支付商户号注销申请书-服务商（纸质版）](https://docs.qq.com/doc/p/2ad500a5fb5d1e1216b15f35fce0fd84642b0204)</li></ul><br><ul><li>`SUB_CANCEL_ACCOUNT_APPLICATION`: 电商服务商子商户注销申请书，详见文档：<br>[微信支付商户号注销申请书-电商平台子商户适用（纸质版）](https://docs.qq.com/doc/p/16a704190df2780bbc6e05d2c531ce2f38749870)</li></ul> |
-| application_info.application_media_id | string(512) | true | 【注销申请材料照片ID】注销申请材料照片ID，请填写通过 [上传图片](https://pay.weixin.qq.com/doc/v3/partner/4012691710.md) 接口预先上传图片生成好的media\_id |
+| application_info | array[object] | true | 【注销申请材料】注销申请材料，详见下方文档：<br>[注销申请材料](https://docs.qq.com/doc/p/cc53548f88238e7d58337f733b4e2997c4fb3253) |
+| application_info.application_type | string | true | 【注销申请材料类型】注销申请材料类型，详见下方文档：<br>[注销申请材料](https://docs.qq.com/doc/p/cc53548f88238e7d58337f733b4e2997c4fb3253)<br>可选取值：<br><ul><li>`SP_MERCHANT_APPLICATION`: 此枚举值已废弃，请使用新字段 *SP_CANCEL_ACCOUNT_APPLICATION* 以及新版本材料</li></ul><br><ul><li>`SUB_MERCHANT_APPLICATION`: 此枚举值已废弃，请使用新字段 *SUB_CANCEL_ACCOUNT_APPLICATION* 以及新版本材料</li></ul><br><ul><li>`MISSING_OFFICIAL_SEAL_LETTER`: 此材料已废弃，无需上传</li></ul><br><ul><li>`SP_CANCEL_ACCOUNT_APPLICATION`: 电商服务商注销电商子申请书，请下载模板打印纸质版、填写盖章后拍照。模板文档详见：<br>[微信支付商户号注销申请书-服务商（纸质版）](https://docs.qq.com/doc/p/2ad500a5fb5d1e1216b15f35fce0fd84642b0204)</li></ul><br><ul><li>`SUB_CANCEL_ACCOUNT_APPLICATION`: 电商服务商子商户注销申请书，详见文档：<br>[微信支付商户号注销申请书-电商平台子商户适用（纸质版）](https://docs.qq.com/doc/p/16a704190df2780bbc6e05d2c531ce2f38749870)</li></ul> |
+| application_info.application_media_id | string(512) | true | 【注销申请材料照片ID】注销申请材料照片ID，请填写通过 [上传图片](https://pay.weixin.qq.com/doc/v3/partner/4012691710.md) 接口预先上传图片生成好的media_id |
 ## 应答参数
 
 200 OK
@@ -40,7 +40,7 @@
 | out_apply_no | string(32) | false | 【商户注销申请单号】商户注销申请单号，原样返回请求参数里的内容 |
 | sub_mchid | string(32) | false | 【二级商户号】二级商户号 |
 | reject_reason | string(512) | false | 【驳回原因】受理失败原因 |
-| cancel_state | string | false | 【注销状态】注销状态<br>可选取值：<br><ul><li>`REVIEWING`: 审核中</li></ul><br><ul><li>`REJECTED`: 审核驳回，驳回原因详见reject\_reason</li></ul><br><ul><li>`CANCEL_SUCCESS`: 注销成功</li></ul> |
+| cancel_state | string | false | 【注销状态】注销状态<br>可选取值：<br><ul><li>`REVIEWING`: 审核中</li></ul><br><ul><li>`REJECTED`: 审核驳回，驳回原因详见reject_reason</li></ul><br><ul><li>`CANCEL_SUCCESS`: 注销成功</li></ul> |
 | update_time | string(32) | false | 【最后更新时间】最后更新时间。遵循rfc3339标准格式，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。 |
 ## 错误码
 
@@ -48,26 +48,26 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | INVALID\_REQUEST | 该商户当前不允许注销 | 根据错误提示，对子商户完成相应处理后再申请注销 |
-| 400 | INVALID\_REQUEST | “服务商注销电商子申请书”或“子商户注销电商子申请书”缺失 | 根据错误提示，正确传入该参数 |
-| 400 | INVALID\_REQUEST | media\_id对应的图片不存在 | 使用对应上传API返回的media\_id |
-| 400 | INVALID\_REQUEST | 服务商或子商户不存在 | 请确认mchid填写无误 |
-| 400 | INVALID\_REQUEST | 服务商或子商户已注销 | 商户已注销，不可申请注销 |
-| 400 | INVALID\_REQUEST | 服务商非电商服务商 | 服务商非电商服务商，不可申请注销 |
-| 400 | INVALID\_REQUEST | 子商户非电商子商户 | 子商户非电商子商户，不可申请注销 |
-| 400 | INVALID\_REQUEST | 服务商和子商户无受理关系 | 服务商和子商户无受理关系，不可申请注销 |
-| 400 | INVALID\_REQUEST | 重试请求和原请求数据不一致 | 请使用和原请求一致的参数发起请求 |
-| 400 | INVALID\_REQUEST | 重试请求距离上次请求间隔太久 | 时间间隔过久，不允许重试该请求 |
-| 409 | ALREADY\_EXISTS | 申请单已存在 | 该申请单已受理，无需重试 |
+| 400 | INVALID_REQUEST | 该商户当前不允许注销 | 根据错误提示，对子商户完成相应处理后再申请注销 |
+| 400 | INVALID_REQUEST | “服务商注销电商子申请书”或“子商户注销电商子申请书”缺失 | 根据错误提示，正确传入该参数 |
+| 400 | INVALID_REQUEST | media_id对应的图片不存在 | 使用对应上传API返回的media_id |
+| 400 | INVALID_REQUEST | 服务商或子商户不存在 | 请确认mchid填写无误 |
+| 400 | INVALID_REQUEST | 服务商或子商户已注销 | 商户已注销，不可申请注销 |
+| 400 | INVALID_REQUEST | 服务商非电商服务商 | 服务商非电商服务商，不可申请注销 |
+| 400 | INVALID_REQUEST | 子商户非电商子商户 | 子商户非电商子商户，不可申请注销 |
+| 400 | INVALID_REQUEST | 服务商和子商户无受理关系 | 服务商和子商户无受理关系，不可申请注销 |
+| 400 | INVALID_REQUEST | 重试请求和原请求数据不一致 | 请使用和原请求一致的参数发起请求 |
+| 400 | INVALID_REQUEST | 重试请求距离上次请求间隔太久 | 时间间隔过久，不允许重试该请求 |
+| 409 | ALREADY_EXISTS | 申请单已存在 | 该申请单已受理，无需重试 |
 
 请求示例
 
```

### APP下单
- ID: `4012714669`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714669.md
- 更新时间变更: 2024-10-24 03:39:28 -> 2026-12-25 02:40:06
- 本地文件: `pages/4012714669.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.10.24
+>更新时间：2026.12.25
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -26,19 +26,19 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sp_appid | string(32) | true | 【服务商APPID】服务商移动应用的唯一标识，在 [开放平台](https://open.weixin.qq.com/)(移动应用)申请。此处填写的sp\_appid需要与sp\_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sp_appid | string(32) | true | 【服务商APPID】服务商移动应用的唯一标识，在 [开放平台](https://open.weixin.qq.com/)(移动应用)申请。此处填写的sp_appid需要与sp_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sp_mchid | string(32) | true | 【服务商户号】 服务商户号，由微信支付生成并下发 |
-| sub_appid | string(32) | false | 【子商户/二级商户应用ID】 子商户/二级商户移动应用的唯一标识，在 [开放平台](https://open.weixin.qq.com/)(移动应用)申请。此处填写的sub\_appid需要与sub\_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sub_appid | string(32) | false | 【子商户/二级商户应用ID】 子商户/二级商户移动应用的唯一标识，在 [开放平台](https://open.weixin.qq.com/)(移动应用)申请。此处填写的sub_appid需要与sub_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_mchid | string(32) | true | 【子商户号/二级商户号】 子商户/二级商户的商户号，由微信支付生成并下发。 |
 | description | string(127) | true | 【商品描述】 商品描述 |
-| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母\_-\*且在同一个商户号下唯一 |
-| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
+| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母_-*且在同一个商户号下唯一 |
+| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
 | attach | string(128) | false | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用，实际情况下只有支付完成状态才会返回该字段。 |
 | notify_url | string(255) | true | 【通知地址】 异步接收微信支付结果通知的回调地址，通知URL必须为外网可访问的URL，不能携带参数。 公网域名必须为HTTPS，如果是走专线接入，使用专线NAT IP或者私有回调域名可使用HTTP |
 | goods_tag | string(32) | false | 【订单优惠标记】订单优惠标记 |
 | settle_info | object | false | 【结算信息】 结算信息 |
 | settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，<br>枚举值:<br>true：是<br>false：否 |
-| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
 | support_fapiao | boolean | false | 【电子发票入口开放标识】传入true时，支付成功消息和支付详情页将出现开票入口。需要在微信支付商户平台或微信公众平台开通电子发票功能，传此字段才可生效。<br>true：是<br>false：否 |
 | amount | object | true | 【订单金额】 订单金额 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
@@ -73,31 +73,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 403 | ACCOUNT\_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
-| 403 | NO\_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
-| 403 | RULE\_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
-| 404 | ORDER\_NOT\_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | BANK\_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 403 | ACCOUNT_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
+| 403 | NO_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | RULE_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 404 | ORDER_NOT_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | BANK_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | SYSTEM_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
 
```

### JSAPI下单
- ID: `4012714678`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714678.md
- 更新时间变更: 2024-10-24 03:49:34 -> 2026-12-25 02:45:39
- 本地文件: `pages/4012714678.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.10.24
+>更新时间：2026.12.25
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -26,26 +26,26 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sp_appid | string(32) | true | 【服务商APPID】 是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sp\_appid与sp\_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sp_appid | string(32) | true | 【服务商APPID】 是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sp_appid与sp_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sp_mchid | string(32) | true | 【服务商户号】服务商户号，由微信支付生成并下发 |
-| sub_appid | string(32) | false | 【子商户/二级商户APPID】子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sub\_appid与sub\_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sub_appid | string(32) | false | 【子商户/二级商户APPID】子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sub_appid与sub_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_mchid | string(32) | true | 【子商户号/二级商户号】 子商户/二级商户的商户号，由微信支付生成并下发。 |
 | description | string(127) | true | 【商品描述】 商品描述 |
-| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母\_-\*且在同一个商户号下唯一 |
-| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
+| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母_-*且在同一个商户号下唯一 |
+| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
 | attach | string(128) | false | 【附加数据】附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用，实际情况下只有支付完成状态才会返回该字段。 |
 | notify_url | string(255) | true | 【通知地址】 异步接收微信支付结果通知的回调地址，通知URL必须为外网可访问的URL，不能携带参数。 公网域名必须为HTTPS，如果是走专线接入，使用专线NAT IP或者私有回调域名可使用HTTP |
 | goods_tag | string(32) | false | 【订单优惠标记】订单优惠标记 |
 | settle_info | object | false | 【结算信息】 结算信息 |
 | settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，<br>枚举值:<br>true：是<br>false：否 |
-| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
 | support_fapiao | boolean | false | 【电子发票入口开放标识】 传入true时，支付成功消息和支付详情页将出现开票入口。需要在微信支付商户平台或微信公众平台开通电子发票功能，传此字段才可生效。<br>true：是<br>false：否 |
 | amount | object | true | 【订单金额】 订单金额信息 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
 | amount.currency | string(16) | false | 【货币类型】 CNY：人民币，境内商户号仅支持人民币。 |
-| payer | PartnerJsapiReqPayerInfo | true | 【支付者 】 支付者信息。<br>sp\_openid 和 sub\_openid 两个字段必须要填一个 |
+| payer | PartnerJsapiReqPayerInfo | true | 【支付者 】 支付者信息。<br>sp_openid 和 sub_openid 两个字段必须要填一个 |
 | payer.sp_openid | string(128) | false | 【用户服务标识】 用户在服务商AppID下的唯一标识。 下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
-| payer.sub_openid | string(128) | false | 【用户子标识】 用户在子商户AppID下的唯一标识。若传sub\_openid，那sub\_appid必填。下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
+| payer.sub_openid | string(128) | false | 【用户子标识】 用户在子商户AppID下的唯一标识。若传sub_openid，那sub_appid必填。下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
 | detail | object | false | 【商品详情】 商品详情描述，该结构去除多余空格换行压缩后，总长度不能超过6144字节。 |
 | detail.cost_price | integer | false | 【订单原价】<br>1、商户侧一张小票订单可能被分多次支付，订单原价用于记录整张小票的交易金额。<br>2、当订单原价与支付金额不相等，则不享受优惠。<br>3、该字段主要用于防止同一张小票分多次支付，以享受多次优惠的情况，正常支付订单不必上传此参数。 |
 | detail.invoice_id | string(32) | false | 【商品小票ID】 商家小票ID |
@@ -76,31 +76,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 403 | ACCOUNT\_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
-| 403 | NO\_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
-| 403 | RULE\_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
-| 404 | ORDER\_NOT\_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | BANK\_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 403 | ACCOUNT_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
+| 403 | NO_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | RULE_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 404 | ORDER_NOT_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | BANK_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | SYSTEM_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
 
```

### Native下单
- ID: `4012714902`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714902.md
- 更新时间变更: 2024-10-24 06:18:18 -> 2026-12-25 02:44:50
- 本地文件: `pages/4012714902.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,6 @@
->更新时间：2024.10.24
+>更新时间：2026.12.25
 
-通过本接口来生成支付链接参数code\_url，然后将该参数值生成二维码图片展示给用户。用户在使用微信客户端扫描二维码后，可以直接跳转到微信支付页面完成支付操作。
+通过本接口来生成支付链接参数code_url，然后将该参数值生成二维码图片展示给用户。用户在使用微信客户端扫描二维码后，可以直接跳转到微信支付页面完成支付操作。
 
 
 
@@ -26,19 +26,19 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sp_appid | string(32) | true | 【服务商APPID】是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sp\_appid与sp\_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sp_appid | string(32) | true | 【服务商APPID】是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sp_appid与sp_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sp_mchid | string(32) | true | 【服务商户号】 服务商户号，由微信支付生成并下发 |
-| sub_appid | string(32) | false | 【子商户/二级商户APPID】 子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sub\_appid与sub\_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sub_appid | string(32) | false | 【子商户/二级商户APPID】 子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sub_appid与sub_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_mchid | string(32) | true | 【子商户号/二级商户号】 子商户/二级商户的商户号，由微信支付生成并下发。 |
 | description | string(127) | true | 【商品描述】 商品描述 |
-| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母\_-\*且在同一个商户号下唯一 |
-| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母_-*且在同一个商户号下唯一 |
+| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
 | attach | string(128) | false | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用，实际情况下只有支付完成状态才会返回该字段。 |
 | notify_url | string(255) | true | 【通知地址】 异步接收微信支付结果通知的回调地址，通知URL必须为外网可访问的URL，不能携带参数。 公网域名必须为HTTPS，如果是走专线接入，使用专线NAT IP或者私有回调域名可使用HTTP |
 | goods_tag | string(32) | false | 【订单优惠标记】订单优惠标记，代金券或立减优惠功能的参数。 |
 | settle_info | object | false | 【结算信息】 结算信息 |
 | settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，<br>枚举值:<br>true：是<br>false：否 |
-| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
 | support_fapiao | boolean | false | 【电子发票入口开放标识】 传入true时，支付成功消息和支付详情页将出现开票入口。需要在微信支付商户平台或微信公众平台开通电子发票功能，传此字段才可生效。<br>true：是<br>false：否 |
 | amount | object | true | 【订单金额】 订单金额 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
@@ -66,38 +66,38 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| code_url | string(64) | true | 【二维码链接】 此URL用于生成支付二维码，然后提供给用户扫码支付。<br>注意：code\_url并非固定值，使用时按照URL格式转成二维码即可。 |
+| code_url | string(64) | true | 【二维码链接】 此URL用于生成支付二维码，然后提供给用户扫码支付。<br>注意：code_url并非固定值，使用时按照URL格式转成二维码即可。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 403 | ACCOUNT\_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
-| 403 | NO\_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
-| 403 | RULE\_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
-| 404 | ORDER\_NOT\_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | BANK\_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 403 | ACCOUNT_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
+| 403 | NO_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | RULE_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 404 | ORDER_NOT_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | BANK_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | SYSTEM_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
 
```

### 小程序下单
- ID: `4012714911`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714911.md
- 更新时间变更: 2024-10-24 03:49:34 -> 2026-12-25 02:45:39
- 本地文件: `pages/4012714911.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.10.24
+>更新时间：2026.12.25
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -26,26 +26,26 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sp_appid | string(32) | true | 【服务商APPID】 是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sp\_appid与sp\_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sp_appid | string(32) | true | 【服务商APPID】 是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sp_appid与sp_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sp_mchid | string(32) | true | 【服务商户号】服务商户号，由微信支付生成并下发 |
-| sub_appid | string(32) | false | 【子商户/二级商户APPID】子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sub\_appid与sub\_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sub_appid | string(32) | false | 【子商户/二级商户APPID】子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。需确保该sub_appid与sub_mchid有绑定关系，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_mchid | string(32) | true | 【子商户号/二级商户号】 子商户/二级商户的商户号，由微信支付生成并下发。 |
 | description | string(127) | true | 【商品描述】 商品描述 |
-| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母\_-\*且在同一个商户号下唯一 |
-| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
+| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母_-*且在同一个商户号下唯一 |
+| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
 | attach | string(128) | false | 【附加数据】附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用，实际情况下只有支付完成状态才会返回该字段。 |
 | notify_url | string(255) | true | 【通知地址】 异步接收微信支付结果通知的回调地址，通知URL必须为外网可访问的URL，不能携带参数。 公网域名必须为HTTPS，如果是走专线接入，使用专线NAT IP或者私有回调域名可使用HTTP |
 | goods_tag | string(32) | false | 【订单优惠标记】订单优惠标记 |
 | settle_info | object | false | 【结算信息】 结算信息 |
 | settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，<br>枚举值:<br>true：是<br>false：否 |
-| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
 | support_fapiao | boolean | false | 【电子发票入口开放标识】 传入true时，支付成功消息和支付详情页将出现开票入口。需要在微信支付商户平台或微信公众平台开通电子发票功能，传此字段才可生效。<br>true：是<br>false：否 |
 | amount | object | true | 【订单金额】 订单金额信息 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
 | amount.currency | string(16) | false | 【货币类型】 CNY：人民币，境内商户号仅支持人民币。 |
-| payer | PartnerJsapiReqPayerInfo | true | 【支付者 】 支付者信息。<br>sp\_openid 和 sub\_openid 两个字段必须要填一个 |
+| payer | PartnerJsapiReqPayerInfo | true | 【支付者 】 支付者信息。<br>sp_openid 和 sub_openid 两个字段必须要填一个 |
 | payer.sp_openid | string(128) | false | 【用户服务标识】 用户在服务商AppID下的唯一标识。 下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
-| payer.sub_openid | string(128) | false | 【用户子标识】 用户在子商户AppID下的唯一标识。若传sub\_openid，那sub\_appid必填。下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
+| payer.sub_openid | string(128) | false | 【用户子标识】 用户在子商户AppID下的唯一标识。若传sub_openid，那sub_appid必填。下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
 | detail | object | false | 【商品详情】 商品详情描述，该结构去除多余空格换行压缩后，总长度不能超过6144字节。 |
 | detail.cost_price | integer | false | 【订单原价】<br>1、商户侧一张小票订单可能被分多次支付，订单原价用于记录整张小票的交易金额。<br>2、当订单原价与支付金额不相等，则不享受优惠。<br>3、该字段主要用于防止同一张小票分多次支付，以享受多次优惠的情况，正常支付订单不必上传此参数。 |
 | detail.invoice_id | string(32) | false | 【商品小票ID】 商家小票ID |
@@ -76,31 +76,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 403 | ACCOUNT\_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
-| 403 | NO\_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
-| 403 | RULE\_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
-| 404 | ORDER\_NOT\_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | BANK\_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 403 | ACCOUNT_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
+| 403 | NO_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | RULE_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 404 | ORDER_NOT_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | BANK_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | SYSTEM_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
 
```

### H5下单
- ID: `4012714759`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714759.md
- 更新时间变更: 2024-10-24 06:27:02 -> 2026-12-25 02:46:19
- 本地文件: `pages/4012714759.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.10.24
+>更新时间：2026.12.25
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -26,19 +26,19 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| sp_appid | string(32) | true | 【服务商APPID】是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sp\_appid与sp\_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sp_appid | string(32) | true | 【服务商APPID】是服务商在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sp_appid与sp_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sp_mchid | string(32) | true | 【服务商户号】 服务商户号，由微信支付生成并下发 |
-| sub_appid | string(32) | false | 【子商户/二级商户APPID】 子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sub\_appid与sub\_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
+| sub_appid | string(32) | false | 【子商户/二级商户APPID】 子商户/二级商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处，可以填写这三种类型中的任意一种APPID，并确保该sub_appid与sub_mchid有绑定关系。具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_mchid | string(32) | true | 【子商户号/二级商户号】 子商户/二级商户的商户号，由微信支付生成并下发。 |
 | description | string(127) | true | 【商品描述】 商品描述 |
-| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母\_-\*且在同一个商户号下唯一 |
-| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
+| out_trade_no | string(32) | true | 【商户订单号】 商户系统内部订单号，只能是数字、大小写字母_-*且在同一个商户号下唯一 |
+| time_expire | string(64) | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012760574.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的15天以内，如超过15天，微信支付会自动将该时间调整为下单时间后的第15天。</li></ul> |
 | attach | string(128) | false | 【附加数据】附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用，实际情况下只有支付完成状态才会返回该字段。 |
 | notify_url | string(255) | true | 【通知地址】 异步接收微信支付结果通知的回调地址，通知URL必须为外网可访问的URL，不能携带参数。 公网域名必须为HTTPS，如果是走专线接入，使用专线NAT IP或者私有回调域名可使用HTTP |
 | goods_tag | string(32) | false | 【订单优惠标记】 订单优惠标记 |
 | settle_info | object | false | 【结算信息】 结算信息 |
 | settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，<br>枚举值:<br>true：是<br>false：否 |
-| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
 | support_fapiao | boolean | false | 【电子发票入口开放标识】 传入true时，支付成功消息和支付详情页将出现开票入口。需要在微信支付商户平台或微信公众平台开通电子发票功能，传此字段才可生效。<br>true：是<br>false：否 |
 | amount | object | true | 【订单金额】 订单金额 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
@@ -72,38 +72,38 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| h5_url | string(256) | true | 【支付跳转链接】 h5\_url为拉起微信支付收银台的中间页面，可通过访问该URL来拉起微信客户端，完成支付，h5\_url的有效期为5分钟。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect\_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/partner/4012090177.md)，禁止再拼接其他任何参数。 |
+| h5_url | string(256) | true | 【支付跳转链接】 h5_url为拉起微信支付收银台的中间页面，可通过访问该URL来拉起微信客户端，完成支付，h5_url的有效期为5分钟。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/partner/4012090177.md)，禁止再拼接其他任何参数。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
-| 403 | ACCOUNT\_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
-| 403 | NO\_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
-| 403 | RULE\_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
-| 404 | ORDER\_NOT\_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
-| 500 | BANK\_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
-| 500 | SYSTEM\_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 403 | ACCOUNT_ERROR | 账号异常 | 用户账号异常，无需更多操作 |
+| 403 | NO_AUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | RULE_LIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 404 | ORDER_NOT_EXIST | 订单不存在 | 请检查订单是否发起过交易 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 500 | BANK_ERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | SYSTEM_ERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
 
@@ -118,7 +118,7 @@
 
 ```
 {
-  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&package=1405458241"
+  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&ct=1788231340&sign=BgAAP1RRtoycVrdicuetcdu3EN4hEqHwyM6poqvnXCWbqps&package=1405458241"
 }
 
 ```
```

### 合单下单-JSAPI
- ID: `4012760615`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760615.md
- 更新时间变更: 2024-11-14 08:12:09 -> 2026-12-25 02:38:01
- 本地文件: `pages/4012760615.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,8 @@
->更新时间：2024.11.14
+>更新时间：2026.12.25
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
-订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit\_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
+订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
 
 
 
@@ -30,7 +30,7 @@
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户Appid】 合单发起方的Appid |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方商户号 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及\_-&#124;\* ，且在同一个商户号下唯一 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及_-&#124;* ，且在同一个商户号下唯一 |
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md)。 |
@@ -40,19 +40,19 @@
 | sub_orders.amount | object | true | 【订单金额】 订单金额 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单金额，单位为分 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】 符合ISO 4217标准的三位字母代码，人民币：CNY |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母\_-&#124;\* ，且在同一个商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母_-&#124;* ，且在同一个商户号下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【特约商户商户号】 特约商户商户号 |
 | sub_orders.description | string(127) | true | 【商品描述】 商品简单描述。需传入应用市场上的APP名字-实际商品名称，例如 天天爱消除-游戏充值 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息。 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，枚举值:true：是false：否。 |
-| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户绑定的Appid】 服务商模式下，sub\_mchid对应的sub\_appid |
+| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户绑定的Appid】 服务商模式下，sub_mchid对应的sub_appid |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】 订单优惠标记，使用代金券或立减优惠功能时需要的参数，说明详见 [代金券或立减优惠](https://pay.weixin.qq.com/doc/v3/partner/4012087801.md)。 |
-| combine_payer_info | object | true | 【支付者】 支付者信息，必须指定用户的openid或sub\_openid。 |
+| combine_payer_info | object | true | 【支付者】 支付者信息，必须指定用户的openid或sub_openid。 |
 | combine_payer_info.openid | string(128) | false | 【用户标识】 使用合单Appid获取的对应用户Openid。是用户在商户Appid下的唯一标识。 |
-| combine_payer_info.sub_openid | string(128) | false | 【用户子标识】 服务商模式下，使用某个子商户的Appid获取的对应用户Openid，是用户在该子商户Appid下的唯一标识。openid和sub\_openid可以选传其中之一，如果选择传sub\_openid，则必须传sub\_appid。 |
+| combine_payer_info.sub_openid | string(128) | false | 【用户子标识】 服务商模式下，使用某个子商户的Appid获取的对应用户Openid，是用户在该子商户Appid下的唯一标识。openid和sub_openid可以选传其中之一，如果选择传sub_openid，则必须传sub_appid。 |
 | time_start | string | false | 【支付起始时间】 订单生效时间，按照 [rfc3339格式](https://datatracker.ietf.org/doc/html/rfc3339)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC8小时，即北京时间）如 2018-06-08T10:34:56+08:00 代表，北京时间2018年06月08日10时34分56秒。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
 | notify_url | string(255) | false | 【通知地址】接收微信支付异步通知回调地址，通知url必须为直接可访问的url，不能携带参数。必须使用https协议。 |
 ## 应答参数
 
@@ -65,31 +65,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
 | 202 | USERPAYING | 用户支付中，需要输入密码 | 等待5秒，然后调用被扫订单结果查询API，查询当前订单的不同状态，决定下一步的操作 |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
 | 403 | ACCOUNTERROR | 账号异常 | 用户账号异常，无需更多操作 |
 | 403 | NOAUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | BANKERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 合单下单-APP
- ID: `4012760622`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760622.md
- 更新时间变更: 2024-11-14 08:12:11 -> 2026-12-25 07:10:32
- 本地文件: `pages/4012760622.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,8 @@
->更新时间：2024.11.14
+>更新时间：2026.12.25
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
-订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit\_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
+订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
 
 
 
@@ -29,7 +29,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户Appid】 合单发起方的Appid |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】 商户系统内部订单号，可以是数字、大小写字母以及特殊符号\_-\*的任意组合，且在同一个商户号下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】 商户系统内部订单号，可以是数字、大小写字母以及特殊符号_-*的任意组合，且在同一个商户号下唯一。 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方商户号 |
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
@@ -40,16 +40,16 @@
 | sub_orders.amount | object | true | 【订单金额】 订单金额 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单金额，单位为分 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】 符合ISO 4217标准的三位字母代码，人民币：CNY |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】  商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母\_-&#124;\* ，且在同一个商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】  商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母_-&#124;* ，且在同一个商户号下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【特约商户商户号】 特约商户商户号 |
 | sub_orders.description | string(127) | true | 【商品描述】 商品简单描述。需传入应用市场上的APP名字-实际商品名称，例如 天天爱消除-游戏充值 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账 (枚举值 true:是 false:否) |
-| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
-| sub_orders.sub_appid | string | false | 【子商户绑定的Appid】 服务商模式下，sub\_mchid对应的sub\_appid |
+| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| sub_orders.sub_appid | string | false | 【子商户绑定的Appid】 服务商模式下，sub_mchid对应的sub_appid |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】 订单优惠标记，使用代金券或立减优惠功能时需要的参数，说明详见 [代金券或立减优惠](https://pay.weixin.qq.com/doc/v3/partner/4012087801.md) |
 | time_start | string | false | 【支付起始时间】 订单生效时间，按照 [rfc3339格式](https://datatracker.ietf.org/doc/html/rfc3339)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC8小时，即北京时间）如 2018-06-08T10:34:56+08:00 代表，北京时间2018年06月08日10时34分56秒。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
 | notify_url | string(255) | true | 【通知地址】 接收微信支付异步通知回调地址，通知url必须为直接可访问的url，不能携带参数。必须使用https协议。 |
 ## 应答参数
 
@@ -64,31 +64,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
 | 202 | USERPAYING | 用户支付中，需要输入密码 | 等待5秒，然后调用被扫订单结果查询API，查询当前订单的不同状态，决定下一步的操作 |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
 | 403 | ACCOUNTERROR | 账号异常 | 用户账号异常，无需更多操作 |
 | 403 | NOAUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | BANKERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 合单下单-H5
- ID: `4012760626`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760626.md
- 更新时间变更: 2024-11-14 08:12:10 -> 2026-12-25 02:36:37
- 本地文件: `pages/4012760626.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,8 @@
->更新时间：2024.11.14
+>更新时间：2026.12.25
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
-订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit\_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
+订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
 
 
 
@@ -29,7 +29,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户Appid】 合单发起方的Appid |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及\_-&#124;\* ，且在同一个商户号下唯一 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及_-&#124;* ，且在同一个商户号下唯一 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方商户号 |
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
@@ -46,16 +46,16 @@
 | sub_orders.amount | object | true | 【订单金额】 订单金额，指定面值和币种。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单金额，单位为分 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】 符合ISO 4217标准的三位字母代码，人民币：CNY |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母\_-&#124;\* ，且在同一个商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母_-&#124;* ，且在同一个商户号下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【特约商户商户号】 特约商户商户号 |
 | sub_orders.description | string(127) | true | 【商品描述】 商品简单描述。需传入应用市场上的APP名字-实际商品名称，天天爱消除-游戏充值 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账 (枚举值 true:是 false:否) |
-| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
-| sub_orders.sub_appid | string | false | 【子商户绑定的Appid】 服务商模式下，sub\_mchid对应的sub\_appid |
+| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| sub_orders.sub_appid | string | false | 【子商户绑定的Appid】 服务商模式下，sub_mchid对应的sub_appid |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】 订单优惠标记，使用代金券或立减优惠功能时需要的参数，说明详见 [代金券或立减优惠](https://pay.weixin.qq.com/doc/v3/partner/4012087801.md) |
 | time_start | string | false | 【支付起始时间】 订单生效时间，按照 [rfc3339格式](https://datatracker.ietf.org/doc/html/rfc3339)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC8小时，即北京时间）如 2018-06-08T10:34:56+08:00 代表，北京时间2018年06月08日10时34分56秒。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
 | notify_url | string(255) | true | 【通知地址】 接收微信支付异步通知回调地址，通知url必须为直接可访问的url，不能携带参数。必须使用https协议。 |
 ## 应答参数
 
@@ -63,38 +63,38 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| h5_url | string(512) | true | 【支付跳转链接】 支付跳转链接，链接有效期为5分钟。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect\_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/partner/4012166846.md#%E6%94%AF%E4%BB%98%E5%90%8E%E8%BF%94%E5%9B%9E%E6%8C%87%E5%AE%9A%E9%A1%B5%E9%9D%A2%EF%BC%9A)，禁止再拼接其他任何参数。 |
+| h5_url | string(512) | true | 【支付跳转链接】 支付跳转链接，链接有效期为5分钟。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/partner/4012166846.md#%E6%94%AF%E4%BB%98%E5%90%8E%E8%BF%94%E5%9B%9E%E6%8C%87%E5%AE%9A%E9%A1%B5%E9%9D%A2%EF%BC%9A)，禁止再拼接其他任何参数。 |
 ## 错误码
 
 ### 公共错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
 | 202 | USERPAYING | 用户支付中，需要输入密码 | 等待5秒，然后调用被扫订单结果查询API，查询当前订单的不同状态，决定下一步的操作 |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
 | 403 | ACCOUNTERROR | 账号异常 | 用户账号异常，无需更多操作 |
 | 403 | NOAUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | BANKERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
@@ -110,7 +110,7 @@
 
 ```
 {
-  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&package=1405458241"
+  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&ct=1788231340&sign=BgAAP1RRtoycVrdicuetcdu3EN4hEqHwyM6poqvnXCWbqps&package=1405458241"
 }
 
 ```
```

### 合单下单-NATIVE
- ID: `4012760629`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760629.md
- 更新时间变更: 2024-11-14 08:12:12 -> 2026-12-25 02:16:37
- 本地文件: `pages/4012760629.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,8 @@
->更新时间：2024.11.14
+>更新时间：2026.12.25
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
-订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit\_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
+订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
 
 
 
@@ -29,7 +29,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户Appid】 合单发起方的Appid |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及\_-&#124;\* ，且在同一个商户号下唯一 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及_-&#124;* ，且在同一个商户号下唯一 |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方商户号 |
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
@@ -40,15 +40,15 @@
 | sub_orders.amount | object | true | 【订单金额】 订单金额，指定面值和币种。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单金额，单位为分 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】 符合ISO 4217标准的三位字母代码，人民币：CNY |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母\_-&#124;\* ，且在同一个商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母_-&#124;* ，且在同一个商户号下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【特约商户商户号】 特约商户商户号 |
 | sub_orders.description | string(127) | true | 【商品描述】 商品简单描述。需传入应用市场上的APP名字-实际商品名称，天天爱消除-游戏充值 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账 (枚举值 true:是 false:否) |
-| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
-| sub_orders.sub_appid | string | false | 【子商户绑定的Appid】 服务商模式下，sub\_mchid对应的sub\_appid |
+| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| sub_orders.sub_appid | string | false | 【子商户绑定的Appid】 服务商模式下，sub_mchid对应的sub_appid |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】 订单优惠标记，使用代金券或立减优惠功能时需要的参数，说明详见 [代金券或立减优惠](https://pay.weixin.qq.com/doc/v3/partner/4012087801.md) |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
 | notify_url | string | true | 【通知地址】 接收微信支付异步通知回调地址，通知url必须为直接可访问的url，不能携带参数。必须使用https协议。 |
 ## 应答参数
 
@@ -63,31 +63,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
 | 202 | USERPAYING | 用户支付中，需要输入密码 | 等待5秒，然后调用被扫订单结果查询API，查询当前订单的不同状态，决定下一步的操作 |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
 | 403 | ACCOUNTERROR | 账号异常 | 用户账号异常，无需更多操作 |
 | 403 | NOAUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | BANKERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 合单下单-小程序
- ID: `4012760633`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760633.md
- 更新时间变更: 2024-11-14 08:12:09 -> 2026-12-25 02:38:01
- 本地文件: `pages/4012760633.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,8 @@
->更新时间：2024.11.14
+>更新时间：2026.12.25
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
-订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit\_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
+订单如果需要进行抽佣等，需要在合单中指定需要进行分账（profit_sharing为true）；指定后，交易资金进入二级商户账户，处于冻结状态，可在后续使用分账接口进行分账，利用分账完结进行资金解冻，实现抽佣和对二级商户的账期。
 
 
 
@@ -30,7 +30,7 @@
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单商户Appid】 合单发起方的Appid |
 | combine_mchid | string(32) | true | 【合单商户号】 合单发起方商户号 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及\_-&#124;\* ，且在同一个商户号下唯一 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】 合单支付总订单号，最短2个字符，最长32个字符，只能是数字、大小写字母，以及_-&#124;* ，且在同一个商户号下唯一 |
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md)。 |
@@ -40,19 +40,19 @@
 | sub_orders.amount | object | true | 【订单金额】 订单金额 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单金额，单位为分 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】 符合ISO 4217标准的三位字母代码，人民币：CNY |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母\_-&#124;\* ，且在同一个商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 商户系统内部订单号，最短2个字符，最长32个字符，只能是数字、大小写字母_-&#124;* ，且在同一个商户号下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【特约商户商户号】 特约商户商户号 |
 | sub_orders.description | string(127) | true | 【商品描述】 商品简单描述。需传入应用市场上的APP名字-实际商品名称，例如 天天爱消除-游戏充值 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息。 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【是否指定分账】 是否指定分账，枚举值:true：是false：否。 |
-| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit\_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户绑定的Appid】 服务商模式下，sub\_mchid对应的sub\_appid |
+| sub_orders.settle_info.subsidy_amount | integer | false | 【补差金额】 SettleInfo.profit_sharing为true时，该金额才生效。<br>注意：单笔订单最高补差金额为5000元。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户绑定的Appid】 服务商模式下，sub_mchid对应的sub_appid |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】 订单优惠标记，使用代金券或立减优惠功能时需要的参数，说明详见 [代金券或立减优惠](https://pay.weixin.qq.com/doc/v3/partner/4012087801.md)。 |
-| combine_payer_info | object | true | 【支付者】 支付者信息，必须指定用户的openid或sub\_openid。 |
+| combine_payer_info | object | true | 【支付者】 支付者信息，必须指定用户的openid或sub_openid。 |
 | combine_payer_info.openid | string(128) | false | 【用户标识】 使用合单Appid获取的对应用户Openid。是用户在商户Appid下的唯一标识。 |
-| combine_payer_info.sub_openid | string(128) | false | 【用户子标识】 服务商模式下，使用某个子商户的Appid获取的对应用户Openid，是用户在该子商户Appid下的唯一标识。openid和sub\_openid可以选传其中之一，如果选择传sub\_openid，则必须传sub\_appid。 |
+| combine_payer_info.sub_openid | string(128) | false | 【用户子标识】 服务商模式下，使用某个子商户的Appid获取的对应用户Openid，是用户在该子商户Appid下的唯一标识。openid和sub_openid可以选传其中之一，如果选择传sub_openid，则必须传sub_appid。 |
 | time_start | string | false | 【支付起始时间】 订单生效时间，按照 [rfc3339格式](https://datatracker.ietf.org/doc/html/rfc3339)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC8小时，即北京时间）如 2018-06-08T10:34:56+08:00 代表，北京时间2018年06月08日10时34分56秒。 |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[合单关闭订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761093.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
 | notify_url | string(255) | false | 【通知地址】接收微信支付异步通知回调地址，通知url必须为直接可访问的url，不能携带参数。必须使用https协议。 |
 ## 应答参数
 
@@ -65,31 +65,31 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
 | 202 | USERPAYING | 用户支付中，需要输入密码 | 等待5秒，然后调用被扫订单结果查询API，查询当前订单的不同状态，决定下一步的操作 |
-| 400 | APPID\_MCHID\_NOT\_MATCH | AppID和mch\_id不匹配 | 请确认AppID和mch\_id是否匹配 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
 | 403 | ACCOUNTERROR | 账号异常 | 用户账号异常，无需更多操作 |
 | 403 | NOAUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 403 | TRADE\_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
+| 403 | TRADE_ERROR | 交易错误 | 因业务原因交易失败，请查看接口返回的详细信息 |
 | 404 | ORDERNOTEXIST | 订单不存在 | 请检查订单是否发起过交易 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | BANKERROR | 银行系统异常 | 银行系统异常，请用相同参数重新调用 |
-| 500 | INVALID\_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
-| 500 | OPENID\_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
+| 500 | INVALID_TRANSACTIONID | 订单号非法 | 请检查微信支付订单号是否正确 |
+| 500 | OPENID_MISMATCH | OpenID和AppID不匹配 | 请确认OpenID和AppID是否匹配 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 请求补差回退
- ID: `4012477636`
- 路径: 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012477636.md
- 更新时间变更: 2024-11-04 11:30:36 -> 2026-12-24 10:32:04
- 本地文件: `pages/4012477636.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.04
+>更新时间：2026.12.24
 
 订单发送退款的时候，可以对补差成功的补差单发起回退。
 
@@ -8,7 +8,7 @@
 
 3. 一笔微信退款单只允许补差回退一次。
 
-4. 系统异常（如返回SYSTEM\_ERROR），请使用相同参数稍后重新调用，请务必用原商户补差回退单号和原参数来重入此接口。
+4. 系统异常（如返回SYSTEM_ERROR），请使用相同参数稍后重新调用，请务必用原商户补差回退单号和原参数来重入此接口。
 
 
 
@@ -36,13 +36,13 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | sub_mchid | string(32) | true | **【电商平台二级商户号】** 补差的电商平台二级商户，填写微信支付分配的商户号 |
-| out_order_no | string(64) | true | **【商户补差回退单号】** 商户系统内部的补差回退单号，在商户系统内部唯一，同一补差回退单号多次请求等同一次。只能是数字、大小写字母\_-&#124;\*@ |
+| out_order_no | string(64) | true | **【商户补差回退单号】** 商户系统内部的补差回退单号，在商户系统内部唯一，同一补差回退单号多次请求等同一次。只能是数字、大小写字母_-&#124;*@ |
 | transaction_id | string(64) | true | **【微信订单号】** 微信支付订单号 |
 | refund_id | string(64) | false | **【微信退款单号】** 微信退款单号，微信系统退款返回的唯一标识。因用户账户异常而无法退款时可不传，其他情况必传 |
 | amount | integer | true | **【补差回退金额】** 补差回退金额，单位为分，只能为整数，不能超过补差单的补差金额。如果指定了出资账户及金额，则必须为所有出资账户的金额之和 |
 | description | string(80) | true | **【补差回退描述】** 补差回退描述，查询的时候原样带回来 |
 | subsidy_id | string(64) | false | **【微信补差单号】** 微信补差单号，微信系统返回的唯一标识 |
-| from | array[ReturnFrom] | false | **【回退出资账户及金额】** 回退需要从指定账户出资时，传递此参数指定出资金额（币种的最小单位，只能为整数）。 当前仅支持从一个账户出资。使用场景需要满足以下条件：1、本次回退金额和已回退金额之和不超过该补差单的补差金额；2、本次回退的金额不超过指定的账户的实际可用资金 |
+| from | array[object] | false | **【回退出资账户及金额】** 回退需要从指定账户出资时，传递此参数指定出资金额（币种的最小单位，只能为整数）。 当前仅支持从一个账户出资。使用场景需要满足以下条件：1、本次回退金额和已回退金额之和不超过该补差单的补差金额；2、本次回退的金额不超过指定的账户的实际可用资金 |
 | from.account | string | false | **【出资账户类型】** 下面枚举值多选一。 枚举值： AVAILABLE : 可用余额 UNAVAILABLE : 不可用余额<br>可选取值：<br><ul><li>`AVAILABLE`: 可用余额</li></ul><br><ul><li>`UNAVAILABLE`: 不可用余额</li></ul> |
 | from.amount | integer | false | **【出资金额】** 对应账户出资金额 |
 ## 应答参数
@@ -55,7 +55,7 @@
 | transaction_id | string | true | **【微信订单号】** 微信支付订单号 |
 | subsidy_refund_id | string | true | **【微信补差回退单号】** 微信补差回退单号，微信补差回退系统返回的唯一标识 |
 | refund_id | string | false | **【微信退款单号】** 微信退款单号，微信系统退款返回的唯一标识。因用户账户异常而无法退款时可不传，其他情况必传 |
-| out_order_no | string | true | **【商户补差回退单号】** 商户系统内部的补差回退单号，在商户系统内部唯一，同一补差回退单号多次请求等同一次。只能是数字、大小写字母\_-&#124;\*@ |
+| out_order_no | string | true | **【商户补差回退单号】** 商户系统内部的补差回退单号，在商户系统内部唯一，同一补差回退单号多次请求等同一次。只能是数字、大小写字母_-&#124;*@ |
 | amount | integer | true | **【补差回退金额】** 补差回退金额 |
 | description | string | true | **【补差回退描述】** 补差回退描述 |
 | result | string | true | **【补差回退结果】** 补差回退结果<br>可选取值：<br><ul><li>`SUCCESS`: 已成功</li></ul><br><ul><li>`FAIL`: 已失败</li></ul> |
@@ -70,16 +70,16 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 429 | FREQUENCY\_LIMITED | 频率限制 | 请降低频率后重试 |
+| 429 | FREQUENCY_LIMITED | 频率限制 | 请降低频率后重试 |
 
 请求示例
 
```

### 申请资金出境
- ID: `4012476113`
- 路径: 平台收付通-电商交易解决方案 > 跨境付款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012476113.md
- 更新时间变更: 2024-11-05 02:22:26 -> 2026-12-24 10:35:52
- 本地文件: `pages/4012476113.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.05
+>更新时间：2026.12.24
 
 商户发起资金出境请求，需要传微信支付单号，商户出境单号，出境金额等信息 接口请求成功仅代表受理成功，如需知晓业务执行情况请通过查询接口获取。
 
@@ -26,12 +26,12 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_id | string(64) | true | 【商户出境单号】订单的主键，唯一定义此资源的标识，此参数只能由数字，大小写字母\_-组成。<br>由商户在发起资金出境请求时生成，要求在同一个商户号下唯一。 |
+| out_order_id | string(64) | true | 【商户出境单号】订单的主键，唯一定义此资源的标识，此参数只能由数字，大小写字母_-组成。<br>由商户在发起资金出境请求时生成，要求在同一个商户号下唯一。 |
 | sub_mchid | string(64) | true | 【二级商户号】申请资金出境的二级商户号 |
 | transaction_id | string(64) | true | 【微信订单号】微信支付返回的支付订单号 |
 | amount | integer | true | 【出境金额】需要出境的人民币金额，单位：分 |
 | foreign_currency | string(20) | true | 【境外收款币种】境外收款币种。<br>注：微信支付分配的收款人识别号属性下所关联的币种，会校验该币种字段与收款人识别号的相关性。 |
-| goods_info | array[GoodsInfo] | false | 【商品信息】必填字段，goods\_info数量不能超过10个 |
+| goods_info | array[object] | false | 【商品信息】必填字段，goods_info数量不能超过10个 |
 | goods_info.goods_name | string(128) | true | 【商品名称】商品的名称 |
 | goods_info.goods_category | string(32) | true | 【商品类目】填写说明：商户自编的分类，可支持最短一级，最长二级的分类。如为二级类目，以/间隔 |
 | goods_info.goods_unit_price | integer | true | 【商品单价】商品单价，单位：分 |
@@ -56,11 +56,11 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| out_order_id | string(64) | true | 【商户出境单号】订单的主键，唯一定义此资源的标识，此参数只能由数字，大小写字母\_-组成。<br>由商户在发起资金出境请求时生成，要求在同一个商户号下唯一。 |
+| out_order_id | string(64) | true | 【商户出境单号】订单的主键，唯一定义此资源的标识，此参数只能由数字，大小写字母_-组成。<br>由商户在发起资金出境请求时生成，要求在同一个商户号下唯一。 |
 | sub_mchid | string(64) | true | 【二级商户号】申请资金出境的二级商户号 |
 | order_id | string(128) | true | 【微信出境单号】微信出境单号 |
 | result | string(128) | true | 【出境结果】出境的结果， 枚举值：<br><ul><li>ACCEPT：已受理</li><li>SUCCESS：出境成功</li><li>FAIL：出境失败</li></ul> |
-| fail_reason | string(128) | false | 【出境失败的原因】当result为FAIL时，会出现此字段，标明出境失败原因，如果是SYSTEM\_ERROR可以重新发起重试<br>失败原因：<br><ul><li>MCHID\_FROZEN：商户已冻结，转账失败</li><li>DEAL\_TIMEOUT：单据已过期</li><li>TRADE\_SUIT：交易订单被交易投诉冻结</li><li>DEPARTURE\_AMOUNT\_NO\_ENOUGH：剩余可出境金额不足</li><li>BASIC\_AMOUNT\_NO\_ENOUGH：商户基本户余额不足</li><li>PAYMENT\_NOT\_SUPPORT\_DEPARTURE：该笔订单不支持出境</li><li>OUT\_ORDER\_ID\_DUPLICATE：同一个out\_order\_id用于不同的支付订单</li><li>RISK\_CONTROL：订单被风控拦截</li><li>SYSTEM\_ERROR：系统失败</li><li>FEE\_ACCOUNT\_NOT\_OPEN：电商平台承担手续费但是未开通手续费账户或者手续费账户被处罚</li><li>PAYER\_ACCOUNT\_ABNORMAL：资金出境方账户异常</li><li>GOODS\_INFO\_ILLEGAL: 资金出境申请商品信息非法</li><li>FOREIGN\_CURRENCY\_NOT\_SUPPORT: 不支持的币种类型，请换币种重试，目前支持主流币种：HKD、USD、EUR、JPY、GBP、CAD、AUD、SGD、NZD、KRW、QAR、MOP、AED、MYR、EGP、THB、PHP、MNT、TRY、CZK、KHR、HUF</li><li>PAYEE\_INFO\_ILLEGAL：校验收款人信息失败</li><li>PRESALE\_INFO\_ILLEGAL：资金出境申请预售信息非法</li><li>示例值：DEPARTURE\_AMOUNT\_NO\_ENOUGH</li></ul> |
+| fail_reason | string(128) | false | 【出境失败的原因】当result为FAIL时，会出现此字段，标明出境失败原因，如果是SYSTEM_ERROR可以重新发起重试<br>失败原因：<br><ul><li>MCHID_FROZEN：商户已冻结，转账失败</li><li>DEAL_TIMEOUT：单据已过期</li><li>TRADE_SUIT：交易订单被交易投诉冻结</li><li>DEPARTURE_AMOUNT_NO_ENOUGH：剩余可出境金额不足</li><li>BASIC_AMOUNT_NO_ENOUGH：商户基本户余额不足</li><li>PAYMENT_NOT_SUPPORT_DEPARTURE：该笔订单不支持出境</li><li>OUT_ORDER_ID_DUPLICATE：同一个out_order_id用于不同的支付订单</li><li>RISK_CONTROL：订单被风控拦截</li><li>SYSTEM_ERROR：系统失败</li><li>FEE_ACCOUNT_NOT_OPEN：电商平台承担手续费但是未开通手续费账户或者手续费账户被处罚</li><li>PAYER_ACCOUNT_ABNORMAL：资金出境方账户异常</li><li>GOODS_INFO_ILLEGAL: 资金出境申请商品信息非法</li><li>FOREIGN_CURRENCY_NOT_SUPPORT: 不支持的币种类型，请换币种重试，目前支持主流币种：HKD、USD、EUR、JPY、GBP、CAD、AUD、SGD、NZD、KRW、QAR、MOP、AED、MYR、EGP、THB、PHP、MNT、TRY、CZK、KHR、HUF</li><li>PAYEE_INFO_ILLEGAL：校验收款人信息失败</li><li>PRESALE_INFO_ILLEGAL：资金出境申请预售信息非法</li><li>示例值：DEPARTURE_AMOUNT_NO_ENOUGH</li></ul> |
 | amount | integer | true | 【请求出境人民币金额】需要出境的人民币金额，单位：分 |
 | foreign_amount | integer | false | 【真实出境外币金额】真实出境的外币金额，单位：该币种最小计价单位，当result为SUCCESS时有这个字段 |
 | foreign_currency | string(20) | true | 【外币币种】出境的目标币种，由商户在资金出境申请接口传入。 |
@@ -77,18 +77,18 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/partner/4012082324.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
 
 ### 业务错误码
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 403 | NO\_AUTH | 商户无权限申请资金出境 | 商户无权限申请资金出境，请申请相关权限 |
-| 404 | NOT\_FOUND | 请求的资源不存在 | 预售订单号或尾款订单号不存在，请检查重试 |
-| 429 | FREQUENCY\_LIMITED | 资金出境限频 | 请求频率过高，请于1分钟后重试 |
+| 403 | NO_AUTH | 商户无权限申请资金出境 | 商户无权限申请资金出境，请申请相关权限 |
+| 404 | NOT_FOUND | 请求的资源不存在 | 预售订单号或尾款订单号不存在，请检查重试 |
+| 429 | FREQUENCY_LIMITED | 资金出境限频 | 请求频率过高，请于1分钟后重试 |
 
 请求示例
 
```

### 提交申请单
- ID: `4014090649`
- 路径: 平台收付通-电商交易解决方案 > 修改主体信息 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4014090649.md
- 更新时间变更: 2026-12-11 07:57:11 -> 2026-12-24 08:24:20
- 本地文件: `pages/4014090649.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.11
+>更新时间：2026.12.24
 
 服务商使用该接口提交商家主体资料变更申请，帮助商家修改主体资料。
 
@@ -64,7 +64,7 @@
 | legal_person_info.card_period_begin | string(128) | false | 【证件有效期开始时间】 1、当证件持有人类型为法人时，需要填写。<br>2、日期格式应满足合法的yyyy-MM-DD格式<br>3、开始时间不能小于1900-01-01<br>4、开始时间不能大于等于当前日期 |
 | legal_person_info.card_period_end | string(128) | false | 【证件有效期结束时间】 1、当证件持有人类型为法人时，需要填写。<br>2、日期格式应满足合法的yyyy-MM-DD格式或长期<br>3、结束时间需大于开始时间 |
 | legal_person_info.as_ubo | boolean | false | 【经营者/法人是否为受益人】 主体类型为企业时，需要填写：<br>1、若经营者/法人是最终受益人，则填写：true。<br>2、若经营者/法人不是最终受益人，则填写：false。 |
-| ubo_info_list | array[UboInfo] | false | 【最终受益人信息列表】 主体资料变更范围未指定仅变更经营证件资料，且主体类型为企业、社会组织时必填。<br>若经营者/法人不是最终受益所有人，则需提填写受益所有人信息，最多上传4个。<br>若经营者/法人是最终受益所有人之一，可在此填写其他受益所有人信息，最多上传3个。<br>根据国家相关法律法规，需要提供公司受益所有人信息，受益所有人需符合至少以下条件之一：<br>1、直接或者间接拥有超过25%公司股权或者表决权的自然人。<br>2、通过人事、财务等其他方式对公司进行控制的自然人。<br>3、公司的高级管理人员，包括公司的经理、副经理、财务负责人、上市公司董事会秘书和公司章程规定的其他人员。 |
+| ubo_info_list | array[object] | false | 【最终受益人信息列表】 主体资料变更范围未指定仅变更经营证件资料，且主体类型为企业、社会组织时必填。<br>若经营者/法人不是最终受益所有人，则需提填写受益所有人信息，最多上传4个。<br>若经营者/法人是最终受益所有人之一，可在此填写其他受益所有人信息，最多上传3个。<br>根据国家相关法律法规，需要提供公司受益所有人信息，受益所有人需符合至少以下条件之一：<br>1、直接或者间接拥有超过25%公司股权或者表决权的自然人。<br>2、通过人事、财务等其他方式对公司进行控制的自然人。<br>3、公司的高级管理人员，包括公司的经理、副经理、财务负责人、上市公司董事会秘书和公司章程规定的其他人员。 |
 | ubo_info_list.id_doc_type | string | true | 【证件类型】 请填写受益人的证件类型。<br>可选取值<br><ul><li>`IDENTIFICATION_TYPE_IDCARD`:  中国大陆居民-身份证</li><li>`IDENTIFICATION_TYPE_OVERSEA_PASSPORT`:  其他国家或地区居民-护照</li><li>`IDENTIFICATION_TYPE_HONGKONG_PASSPORT`:  中国香港居民-来往内地通行证</li><li>`IDENTIFICATION_TYPE_MACAO_PASSPORT`:  中国澳门居民-来往内地通行证</li><li>`IDENTIFICATION_TYPE_TAIWAN_PASSPORT`:  中国台湾居民-来往大陆通行证</li><li>`IDENTIFICATION_TYPE_FOREIGN_RESIDENT`:  外国人居留证</li><li>`IDENTIFICATION_TYPE_HONGKONG_MACAO_RESIDENT`:  港澳居民证</li><li>`IDENTIFICATION_TYPE_TAIWAN_RESIDENT`:  台湾居民证</li></ul> |
 | ubo_info_list.card_front | string(256) | true | 【证件正面照片】 1、当证件持有人类型为法人时，请上传法人证件的正面照片。其他情况，无需上传。<br>2、若法人证件类型为身份证，请上传人像面照片。<br>3、请填写通过 [《图片上传API》](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 预先上传图片生成好的MediaID |
 | ubo_info_list.card_back | string(256) | false | 【证件反面照片】 1、当证件持有人类型为法人时，请上传法人证件的反面照片。其他情况，无需上传。<br>2、若法人证件类型为身份证，请上传国徽面照片。<br>3、若证件类型为护照，无需上传反面照片。<br>4、请填写通过 [《图片上传API》](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 预先上传图片生成好的MediaID。 |
```

## 附录：所有页面清单

<details>
<summary>点击查看全部 949 个页面</summary>

| 序号 | 标题（链接） | ID | 更新时间 | 完整路径 |
|------|-------------|----|----------|----------|
| 1 | [微信支付接入Skill](pages/4019636341.md) | `4019636341` | 2026-12-24 08:30:23 | Skills |
| 2 | [Go](pages/4015119446.md) | `4015119446` | 2025-05-29 03:20:44 | 示例代码 |
| 3 | [Java](pages/4014985777.md) | `4014985777` | 2025-05-27 08:03:58 | 示例代码 |
| 4 | [付款码支付（V2）](pages/4012851192.md) | `4012851192` | 2025-04-25 07:54:10 | 付款码支付（V2） |
| 5 | [刷脸支付](pages/4012851199.md) | `4012851199` | 2024-10-28 07:53:13 | 刷脸支付 |
| 6 | [产品介绍](pages/4012069852.md) | `4012069852` | 2026-05-21 03:22:54 | JSAPI支付 |
| 7 | [开发接入准备](pages/4012069853.md) | `4012069853` | 2026-10-13 13:00:01 | JSAPI支付 |
| 8 | [开发指引](pages/4012069859.md) | `4012069859` | 2026-11-02 03:09:17 | JSAPI支付 |
| 9 | [接入易错点](pages/4054250946.md) | `4054250946` | 2026-11-05 08:11:23 | JSAPI支付 |
| 10 | [常见问题](pages/4013334850.md) | `4013334850` | 2026-08-05 06:16:19 | JSAPI支付 |
| 11 | [JSAPI下单](pages/4012738519.md) | `4012738519` | 2026-10-11 07:44:07 | JSAPI支付 > API列表 |
| 12 | [JSAPI调起支付](pages/4012069855.md) | `4012069855` | 2025-02-26 07:08:25 | JSAPI支付 > API列表 |
| 13 | [微信支付订单号查询订单](pages/4012738964.md) | `4012738964` | 2025-01-16 07:08:59 | JSAPI支付 > API列表 |
| 14 | [关闭订单](pages/4012739019.md) | `4012739019` | 2025-01-16 07:08:55 | JSAPI支付 > API列表 |
| 15 | [支付成功回调通知](pages/4012085146.md) | `4012085146` | 2025-02-20 03:15:13 | JSAPI支付 > API列表 |
| 16 | [商户订单号查询订单](pages/4012739008.md) | `4012739008` | 2025-01-16 07:08:54 | JSAPI支付 > API列表 |
| 17 | [申请退款](pages/4012739034.md) | `4012739034` | 2026-12-25 02:25:55 | JSAPI支付 > API列表 |
| 18 | [查询单笔退款（按商户退款单号）](pages/4012739043.md) | `4012739043` | 2026-12-25 07:11:14 | JSAPI支付 > API列表 |
| 19 | [发起异常退款](pages/4013335389.md) | `4013335389` | 2026-12-25 07:08:11 | JSAPI支付 > API列表 |
| 20 | [退款结果回调通知](pages/4012085298.md) | `4012085298` | 2025-02-20 03:14:52 | JSAPI支付 > API列表 |
| 21 | [申请所有/单个子商户交易账单](pages/4012739068.md) | `4012739068` | 2025-01-16 07:08:51 | JSAPI支付 > API列表 |
| 22 | [申请服务商资金账单](pages/4012739125.md) | `4012739125` | 2025-01-16 07:08:50 | JSAPI支付 > API列表 |
| 23 | [下载账单](pages/4012085421.md) | `4012085421` | 2024-12-23 03:48:08 | JSAPI支付 > API列表 |
| 24 | [管理商户号绑定的APPID账号](pages/4013335081.md) | `4013335081` | 2024-12-23 08:19:22 | JSAPI支付 > 附录 |
| 25 | [配置JSAPI支付授权目录](pages/4013335127.md) | `4013335127` | 2024-12-20 08:32:45 | JSAPI支付 > 附录 |
| 26 | [开发集成接入用例](pages/4061594127.md) | `4061594127` | 2026-12-01 08:47:17 | JSAPI支付 > 附录 |
| 27 | [产品介绍](pages/4013080227.md) | `4013080227` | 2026-05-21 03:24:50 | APP支付 |
| 28 | [开发接入准备](pages/4013080228.md) | `4013080228` | 2026-05-19 08:36:11 | APP支付 |
| 29 | [开发指引](pages/4013080246.md) | `4013080246` | 2026-06-09 09:46:14 | APP支付 |
| 30 | [接入易错点](pages/4054257714.md) | `4054257714` | 2026-10-30 13:29:24 | APP支付 |
| 31 | [常见问题](pages/4013080245.md) | `4013080245` | 2026-05-21 03:25:44 | APP支付 |
| 32 | [APP下单](pages/4013080231.md) | `4013080231` | 2025-03-31 06:14:51 | APP支付 > API列表 |
| 33 | [APP调起支付](pages/4013080233.md) | `4013080233` | 2025-02-18 08:14:07 | APP支付 > API列表 |
| 34 | [微信支付订单号查询订单](pages/4013080234.md) | `4013080234` | 2025-01-16 07:08:59 | APP支付 > API列表 |
| 35 | [商户订单号查询订单](pages/4013080235.md) | `4013080235` | 2025-01-16 07:08:54 | APP支付 > API列表 |
| 36 | [关闭订单](pages/4013080236.md) | `4013080236` | 2025-01-16 07:08:55 | APP支付 > API列表 |
| 37 | [支付成功回调通知](pages/4013080237.md) | `4013080237` | 2025-01-14 02:26:27 | APP支付 > API列表 |
| 38 | [申请退款](pages/4013080238.md) | `4013080238` | 2026-12-25 02:25:55 | APP支付 > API列表 |
| 39 | [查询单笔退款（按商户退款单号）](pages/4013080239.md) | `4013080239` | 2026-12-25 07:11:14 | APP支付 > API列表 |
| 40 | [发起异常退款](pages/4013080240.md) | `4013080240` | 2026-12-25 07:08:11 | APP支付 > API列表 |
| 41 | [退款结果通知](pages/4013080241.md) | `4013080241` | 2024-12-30 07:47:39 | APP支付 > API列表 |
| 42 | [申请所有/单个子商户交易账单](pages/4013080242.md) | `4013080242` | 2025-01-16 07:08:51 | APP支付 > API列表 |
| 43 | [申请服务商资金账单](pages/4013080243.md) | `4013080243` | 2025-01-16 07:08:50 | APP支付 > API列表 |
| 44 | [下载账单](pages/4013080230.md) | `4013080230` | 2024-12-23 03:48:08 | APP支付 > API列表 |
| 45 | [管理商户号绑定的APPID账号](pages/4013357894.md) | `4013357894` | 2024-12-24 02:07:53 | APP支付 > 附录 |
| 46 | [OpenSDK接入指南](pages/4013369798.md) | `4013369798` | 2024-12-25 10:48:19 | APP支付 > 附录 |
| 47 | [开发集成接入用例](pages/4061593819.md) | `4061593819` | 2026-12-01 08:47:17 | APP支付 > 附录 |
| 48 | [产品介绍](pages/4012074916.md) | `4012074916` | 2026-05-21 03:26:43 | H5支付 |
| 49 | [开发接入准备](pages/4012074917.md) | `4012074917` | 2026-05-19 08:36:25 | H5支付 |
| 50 | [开发指引](pages/4012074915.md) | `4012074915` | 2026-06-09 09:46:10 | H5支付 |
| 51 | [接入易错点](pages/4054257717.md) | `4054257717` | 2026-11-05 08:10:31 | H5支付 |
| 52 | [常见问题](pages/4013336079.md) | `4013336079` | 2026-09-01 07:43:14 | H5支付 |
| 53 | [H5下单](pages/4012738604.md) | `4012738604` | 2025-03-31 06:14:50 | H5支付 > API列表 |
| 54 | [H5调起支付](pages/4012085683.md) | `4012085683` | 2024-12-23 02:14:31 | H5支付 > API列表 |
| 55 | [支付成功回调通知](pages/4012085680.md) | `4012085680` | 2025-02-20 03:15:13 | H5支付 > API列表 |
| 56 | [微信支付订单号查询订单](pages/4012738969.md) | `4012738969` | 2025-01-16 07:08:59 | H5支付 > API列表 |
| 57 | [商户订单号查询订单](pages/4012759661.md) | `4012759661` | 2025-01-16 07:08:54 | H5支付 > API列表 |
| 58 | [关闭订单](pages/4012759669.md) | `4012759669` | 2025-01-16 07:08:55 | H5支付 > API列表 |
| 59 | [申请退款](pages/4012759673.md) | `4012759673` | 2026-12-25 02:25:55 | H5支付 > API列表 |
| 60 | [查询单笔退款（通过商户退款单号）](pages/4012759680.md) | `4012759680` | 2026-12-25 07:11:14 | H5支付 > API列表 |
| 61 | [发起异常退款](pages/4013351901.md) | `4013351901` | 2026-12-25 07:08:11 | H5支付 > API列表 |
| 62 | [退款结果通知](pages/4012085681.md) | `4012085681` | 2025-02-20 03:14:52 | H5支付 > API列表 |
| 63 | [申请所有/单个子商户交易账单](pages/4012759683.md) | `4012759683` | 2025-01-16 07:08:51 | H5支付 > API列表 |
| 64 | [申请服务商资金账单](pages/4012759690.md) | `4012759690` | 2025-01-16 07:08:50 | H5支付 > API列表 |
| 65 | [下载账单](pages/4012085682.md) | `4012085682` | 2024-12-23 03:48:08 | H5支付 > API列表 |
| 66 | [管理商户号绑定的APPID账号](pages/4013336007.md) | `4013336007` | 2024-12-23 08:19:20 | H5支付 > 附录 |
| 67 | [配置H5支付域名](pages/4013336019.md) | `4013336019` | 2026-09-18 02:15:50 | H5支付 > 附录 |
| 68 | [H5收银台适老化字体规范](pages/4013358769.md) | `4013358769` | 2024-12-24 03:30:20 | H5支付 > 附录 |
| 69 | [获取用户ip指引](pages/4018675960.md) | `4018675960` | 2026-03-13 07:56:12 | H5支付 > 附录 |
| 70 | [开发集成接入用例](pages/4061594125.md) | `4061594125` | 2026-12-01 08:47:17 | H5支付 > 附录 |
| 71 | [产品介绍](pages/4012076267.md) | `4012076267` | 2026-05-21 03:28:32 | Native支付 |
| 72 | [开发接入准备](pages/4012076268.md) | `4012076268` | 2026-05-19 08:36:38 | Native支付 |
| 73 | [开发指引](pages/4012076269.md) | `4012076269` | 2026-06-09 09:46:06 | Native支付 |
| 74 | [接入易错点](pages/4054257719.md) | `4054257719` | 2026-10-30 14:15:36 | Native支付 |
| 75 | [常见问题](pages/4013352076.md) | `4013352076` | 2026-05-21 03:29:23 | Native支付 |
| 76 | [Native下单](pages/4012738659.md) | `4012738659` | 2025-03-31 06:15:38 | Native支付 > API列表 |
| 77 | [Native调起支付](pages/4012085878.md) | `4012085878` | 2025-03-21 07:41:33 | Native支付 > API列表 |
| 78 | [支付成功回调通知](pages/4012085875.md) | `4012085875` | 2025-02-20 03:15:13 | Native支付 > API列表 |
| 79 | [关闭订单](pages/4012759725.md) | `4012759725` | 2025-01-16 07:08:55 | Native支付 > API列表 |
| 80 | [微信支付订单号查询订单](pages/4012738971.md) | `4012738971` | 2025-01-16 07:08:59 | Native支付 > API列表 |
| 81 | [商户订单号查询订单](pages/4012759714.md) | `4012759714` | 2025-01-16 07:08:54 | Native支付 > API列表 |
| 82 | [申请退款](pages/4012759727.md) | `4012759727` | 2026-12-25 02:25:55 | Native支付 > API列表 |
| 83 | [查询单笔退款（通过商户退款单号）](pages/4012759733.md) | `4012759733` | 2026-12-25 07:11:14 | Native支付 > API列表 |
| 84 | [发起异常退款](pages/4013352066.md) | `4013352066` | 2026-12-25 07:08:11 | Native支付 > API列表 |
| 85 | [退款结果回调通知](pages/4012085876.md) | `4012085876` | 2025-02-20 03:14:52 | Native支付 > API列表 |
| 86 | [申请所有/单个子商户交易账单](pages/4012759737.md) | `4012759737` | 2025-01-16 07:08:51 | Native支付 > API列表 |
| 87 | [申请服务商资金账单](pages/4012759741.md) | `4012759741` | 2025-01-16 07:08:50 | Native支付 > API列表 |
| 88 | [下载账单](pages/4012085877.md) | `4012085877` | 2024-12-23 03:48:08 | Native支付 > API列表 |
| 89 | [管理商户号绑定的APPID账号](pages/4013352075.md) | `4013352075` | 2024-12-23 07:21:48 | Native支付 > 附录 |
| 90 | [开发集成接入用例](pages/4061594129.md) | `4061594129` | 2026-12-01 08:47:17 | Native支付 > 附录 |
| 91 | [产品介绍](pages/4012085810.md) | `4012085810` | 2026-05-21 03:31:05 | 小程序支付 |
| 92 | [开发接入准备](pages/4012076731.md) | `4012076731` | 2026-05-19 08:36:53 | 小程序支付 |
| 93 | [开发指引](pages/4012076732.md) | `4012076732` | 2026-06-09 09:46:05 | 小程序支付 |
| 94 | [接入易错点](pages/4054257720.md) | `4054257720` | 2026-11-05 08:11:04 | 小程序支付 |
| 95 | [常见问题](pages/4013352071.md) | `4013352071` | 2026-08-05 09:20:10 | 小程序支付 |
| 96 | [JSAPI/小程序下单](pages/4012759974.md) | `4012759974` | 2025-03-31 06:14:54 | 小程序支付 > API列表 |
| 97 | [小程序调起支付](pages/4012085827.md) | `4012085827` | 2025-02-26 07:10:30 | 小程序支付 > API列表 |
| 98 | [支付成功回调通知](pages/4012085801.md) | `4012085801` | 2025-02-20 03:15:13 | 小程序支付 > API列表 |
| 99 | [关闭订单](pages/4012760108.md) | `4012760108` | 2025-01-16 07:08:55 | 小程序支付 > API列表 |
| 100 | [微信支付订单号查询订单](pages/4012738973.md) | `4012738973` | 2025-01-16 07:08:59 | 小程序支付 > API列表 |
| 101 | [商户订单号查询订单](pages/4012760115.md) | `4012760115` | 2025-01-16 07:08:54 | 小程序支付 > API列表 |
| 102 | [申请退款](pages/4012760121.md) | `4012760121` | 2026-12-25 02:25:55 | 小程序支付 > API列表 |
| 103 | [查询单笔退款（通过商户退款单号）](pages/4012760128.md) | `4012760128` | 2026-12-25 07:11:14 | 小程序支付 > API列表 |
| 104 | [发起异常退款](pages/4013352278.md) | `4013352278` | 2026-12-25 07:08:11 | 小程序支付 > API列表 |
| 105 | [退款结果回调通知](pages/4012085802.md) | `4012085802` | 2025-02-20 03:14:52 | 小程序支付 > API列表 |
| 106 | [申请所有/单个子商户交易账单](pages/4012760132.md) | `4012760132` | 2025-01-16 07:08:51 | 小程序支付 > API列表 |
| 107 | [申请服务商资金账单](pages/4012760136.md) | `4012760136` | 2025-01-16 07:08:50 | 小程序支付 > API列表 |
| 108 | [下载账单](pages/4012085803.md) | `4012085803` | 2024-12-23 03:48:08 | 小程序支付 > API列表 |
| 109 | [管理商户号绑定的APPID账号](pages/4013352070.md) | `4013352070` | 2024-12-23 07:21:48 | 小程序支付 > 附录 |
| 110 | [开发集成接入用例](pages/4061594135.md) | `4061594135` | 2026-12-01 08:47:17 | 小程序支付 > 附录 |
| 111 | [产品介绍](pages/4012079332.md) | `4012079332` | 2026-05-21 08:20:51 | JSAPI合单支付 |
| 112 | [开发接入准备](pages/4013461849.md) | `4013461849` | 2026-05-21 08:21:02 | JSAPI合单支付 |
| 113 | [开发指引](pages/4012166834.md) | `4012166834` | 2026-06-09 09:46:02 | JSAPI合单支付 |
| 114 | [接入易错点](pages/4054257619.md) | `4054257619` | 2026-10-30 13:29:40 | JSAPI合单支付 |
| 115 | [常见问题](pages/4013462212.md) | `4013462212` | 2025-01-16 08:45:12 | JSAPI合单支付 |
| 116 | [JSAPI合单下单](pages/4012757938.md) | `4012757938` | 2026-12-25 02:51:45 | JSAPI合单支付 > API列表 |
| 117 | [JSAPI调起支付](pages/4012166844.md) | `4012166844` | 2025-02-19 03:55:15 | JSAPI合单支付 > API列表 |
| 118 | [查询合单订单](pages/4013462164.md) | `4013462164` | 2025-01-17 07:39:30 | JSAPI合单支付 > API列表 |
| 119 | [关闭合单订单](pages/4013462171.md) | `4013462171` | 2025-01-16 08:23:11 | JSAPI合单支付 > API列表 |
| 120 | [合单订单支付成功回调通知](pages/4013462175.md) | `4013462175` | 2025-01-16 06:38:52 | JSAPI合单支付 > API列表 |
| 121 | [申请退款](pages/4013462183.md) | `4013462183` | 2026-12-25 02:25:55 | JSAPI合单支付 > API列表 |
| 122 | [查询单笔退款（按商户退款单号）](pages/4013462188.md) | `4013462188` | 2026-12-25 07:11:14 | JSAPI合单支付 > API列表 |
| 123 | [发起异常退款](pages/4013462191.md) | `4013462191` | 2026-12-25 07:08:11 | JSAPI合单支付 > API列表 |
| 124 | [退款结果通知](pages/4013462195.md) | `4013462195` | 2025-01-16 06:38:47 | JSAPI合单支付 > API列表 |
| 125 | [申请所有/单个子商户交易账单](pages/4013462197.md) | `4013462197` | 2025-01-16 07:08:51 | JSAPI合单支付 > API列表 |
| 126 | [申请服务商资金账单](pages/4013462202.md) | `4013462202` | 2025-01-16 07:08:50 | JSAPI合单支付 > API列表 |
| 127 | [下载账单](pages/4013462207.md) | `4013462207` | 2025-01-16 06:38:43 | JSAPI合单支付 > API列表 |
| 128 | [合单支付-商户号绑定APPID操作说明](pages/4013462628.md) | `4013462628` | 2025-01-16 06:39:56 | JSAPI合单支付 > 附录 |
| 129 | [开发集成接入用例](pages/4061594126.md) | `4061594126` | 2026-12-01 08:47:17 | JSAPI合单支付 > 附录 |
| 130 | [产品介绍](pages/4012079331.md) | `4012079331` | 2026-05-21 03:36:02 | APP合单支付 |
| 131 | [开发指引](pages/4012166832.md) | `4012166832` | 2026-06-09 09:45:58 | APP合单支付 |
| 132 | [接入易错点](pages/4054257716.md) | `4054257716` | 2026-10-30 13:28:33 | APP合单支付 |
| 133 | [常见问题](pages/4013461863.md) | `4013461863` | 2025-01-16 08:45:12 | APP合单支付 |
| 134 | [APP合单下单](pages/4012758021.md) | `4012758021` | 2026-12-25 07:19:17 | APP合单支付 > API列表 |
| 135 | [APP调起支付](pages/4012166845.md) | `4012166845` | 2025-03-28 10:57:37 | APP合单支付 > API列表 |
| 136 | [查询合单订单](pages/4012761057.md) | `4012761057` | 2025-01-17 07:39:30 | APP合单支付 > API列表 |
| 137 | [关闭合单订单](pages/4012761079.md) | `4012761079` | 2025-01-16 08:23:11 | APP合单支付 > API列表 |
| 138 | [合单订单支付成功回调通知](pages/4012231898.md) | `4012231898` | 2025-01-14 09:59:26 | APP合单支付 > API列表 |
| 139 | [申请退款](pages/4012760207.md) | `4012760207` | 2026-12-25 02:25:55 | APP合单支付 > API列表 |
| 140 | [查询单笔退款（通过商户退款单号）](pages/4012760226.md) | `4012760226` | 2026-12-25 07:11:14 | APP合单支付 > API列表 |
| 141 | [发起异常退款](pages/4013461907.md) | `4013461907` | 2026-12-25 07:08:11 | APP合单支付 > API列表 |
| 142 | [退款结果回调通知](pages/4012231901.md) | `4012231901` | 2025-02-20 03:14:52 | APP合单支付 > API列表 |
| 143 | [申请所有/单个子商户交易账单](pages/4012760228.md) | `4012760228` | 2025-01-16 07:08:51 | APP合单支付 > API列表 |
| 144 | [申请服务商资金账单](pages/4012760229.md) | `4012760229` | 2025-01-16 07:08:50 | APP合单支付 > API列表 |
| 145 | [下载账单](pages/4012231933.md) | `4012231933` | 2025-01-16 06:39:27 | APP合单支付 > API列表 |
| 146 | [开发集成接入用例](pages/4061594122.md) | `4061594122` | 2026-12-01 08:47:17 | APP合单支付 > 附录 |
| 147 | [产品介绍](pages/4013462080.md) | `4013462080` | 2026-05-21 03:35:18 | H5合单支付 |
| 148 | [开发指引](pages/4012166833.md) | `4012166833` | 2026-06-09 09:45:46 | H5合单支付 |
| 149 | [常见问题](pages/4013462145.md) | `4013462145` | 2025-01-16 08:45:12 | H5合单支付 |
| 150 | [H5合单下单](pages/4012758208.md) | `4012758208` | 2025-01-16 08:23:19 | H5合单支付 > API列表 |
| 151 | [H5调起支付](pages/4012166846.md) | `4012166846` | 2025-01-16 06:38:59 | H5合单支付 > API列表 |
| 152 | [查询合单订单](pages/4013462099.md) | `4013462099` | 2025-01-17 07:39:30 | H5合单支付 > API列表 |
| 153 | [关闭合单订单](pages/4013462102.md) | `4013462102` | 2025-01-16 08:23:11 | H5合单支付 > API列表 |
| 154 | [合单订单支付成功回调通知](pages/4013462105.md) | `4013462105` | 2025-01-16 06:39:18 | H5合单支付 > API列表 |
| 155 | [申请退款](pages/4013462113.md) | `4013462113` | 2026-12-25 02:25:55 | H5合单支付 > API列表 |
| 156 | [查询单笔退款（按商户退款单号）](pages/4013462116.md) | `4013462116` | 2026-12-25 07:11:14 | H5合单支付 > API列表 |
| 157 | [发起异常退款](pages/4013462123.md) | `4013462123` | 2026-12-25 07:08:11 | H5合单支付 > API列表 |
| 158 | [退款结果通知](pages/4013462126.md) | `4013462126` | 2025-01-16 06:39:13 | H5合单支付 > API列表 |
| 159 | [申请所有/单个子商户交易账单](pages/4013462129.md) | `4013462129` | 2025-01-16 07:08:51 | H5合单支付 > API列表 |
| 160 | [申请服务商资金账单](pages/4013462134.md) | `4013462134` | 2025-01-16 07:08:50 | H5合单支付 > API列表 |
| 161 | [下载账单](pages/4013462137.md) | `4013462137` | 2025-01-16 06:39:09 | H5合单支付 > API列表 |
| 162 | [开发集成接入用例](pages/4061594124.md) | `4061594124` | 2026-12-01 08:47:17 | H5合单支付 > 附录 |
| 163 | [产品介绍](pages/4012079333.md) | `4012079333` | 2026-05-21 03:33:32 | Native合单支付 |
| 164 | [开发指引](pages/4012166835.md) | `4012166835` | 2026-06-09 09:45:53 | Native合单支付 |
| 165 | [常见问题](pages/4013462413.md) | `4013462413` | 2025-01-16 08:45:12 | Native合单支付 |
| 166 | [Native合单下单](pages/4012758240.md) | `4012758240` | 2025-01-16 08:23:16 | Native合单支付 > API列表 |
| 167 | [Native调起支付](pages/4012166843.md) | `4012166843` | 2025-03-21 07:39:13 | Native合单支付 > API列表 |
| 168 | [查询合单订单](pages/4013462240.md) | `4013462240` | 2025-01-17 07:39:30 | Native合单支付 > API列表 |
| 169 | [关闭合单订单](pages/4013462247.md) | `4013462247` | 2025-01-16 08:23:11 | Native合单支付 > API列表 |
| 170 | [合单订单支付成功回调通知](pages/4013462250.md) | `4013462250` | 2025-01-16 06:40:25 | Native合单支付 > API列表 |
| 171 | [申请退款](pages/4013462256.md) | `4013462256` | 2026-12-25 02:25:55 | Native合单支付 > API列表 |
| 172 | [查询单笔退款（按商户退款单号）](pages/4013462260.md) | `4013462260` | 2026-12-25 07:11:14 | Native合单支付 > API列表 |
| 173 | [发起异常退款](pages/4013462286.md) | `4013462286` | 2026-12-25 07:08:11 | Native合单支付 > API列表 |
| 174 | [退款结果回调通知](pages/4013462327.md) | `4013462327` | 2025-01-16 06:40:21 | Native合单支付 > API列表 |
| 175 | [申请所有/单个子商户交易账单](pages/4013462343.md) | `4013462343` | 2025-01-16 07:08:51 | Native合单支付 > API列表 |
| 176 | [申请服务商资金账单](pages/4013462358.md) | `4013462358` | 2025-01-16 07:08:50 | Native合单支付 > API列表 |
| 177 | [下载账单](pages/4013462389.md) | `4013462389` | 2025-01-16 06:40:18 | Native合单支付 > API列表 |
| 178 | [开发集成接入用例](pages/4061594128.md) | `4061594128` | 2026-12-01 08:47:17 | Native合单支付 > 附录 |
| 179 | [产品介绍](pages/4012079334.md) | `4012079334` | 2026-05-21 03:36:27 | 小程序合单支付 |
| 180 | [开发指引](pages/4012166836.md) | `4012166836` | 2026-06-09 09:45:44 | 小程序合单支付 |
| 181 | [接入易错点](pages/4054257721.md) | `4054257721` | 2026-10-30 13:26:03 | 小程序合单支付 |
| 182 | [常见问题](pages/4013462619.md) | `4013462619` | 2025-09-19 01:41:14 | 小程序合单支付 |
| 183 | [小程序合单下单](pages/4012758246.md) | `4012758246` | 2026-12-25 02:23:11 | 小程序合单支付 > API列表 |
| 184 | [小程序调起支付](pages/4012166847.md) | `4012166847` | 2025-01-16 06:40:11 | 小程序合单支付 > API列表 |
| 185 | [查询合单订单](pages/4013462520.md) | `4013462520` | 2025-01-17 07:39:30 | 小程序合单支付 > API列表 |
| 186 | [关闭合单订单](pages/4013462566.md) | `4013462566` | 2025-01-16 08:23:11 | 小程序合单支付 > API列表 |
| 187 | [合单订单支付成功回调通知](pages/4013462574.md) | `4013462574` | 2025-01-16 06:40:08 | 小程序合单支付 > API列表 |
| 188 | [申请退款](pages/4013462579.md) | `4013462579` | 2026-12-25 02:25:55 | 小程序合单支付 > API列表 |
| 189 | [查询单笔退款（按商户退款单号）](pages/4013462581.md) | `4013462581` | 2026-12-25 07:11:14 | 小程序合单支付 > API列表 |
| 190 | [发起异常退款](pages/4013462582.md) | `4013462582` | 2026-12-25 07:08:11 | 小程序合单支付 > API列表 |
| 191 | [退款结果回调通知](pages/4013462586.md) | `4013462586` | 2025-09-16 08:50:44 | 小程序合单支付 > API列表 |
| 192 | [申请所有/单个子商户交易账单](pages/4013462604.md) | `4013462604` | 2025-01-16 07:08:51 | 小程序合单支付 > API列表 |
| 193 | [申请服务商资金账单](pages/4013462607.md) | `4013462607` | 2025-01-16 07:08:50 | 小程序合单支付 > API列表 |
| 194 | [下载账单](pages/4013462614.md) | `4013462614` | 2025-01-16 06:39:58 | 小程序合单支付 > API列表 |
| 195 | [开发集成接入用例](pages/4061594134.md) | `4061594134` | 2026-12-01 08:47:17 | 小程序合单支付 > 附录 |
| 196 | [产品介绍](pages/4016824698.md) | `4016824698` | 2026-06-08 09:46:22 | 医保支付（服务商模式） |
| 197 | [开发接入准备](pages/4016824704.md) | `4016824704` | 2026-10-22 10:23:24 | 医保支付（服务商模式） |
| 198 | [开发指引](pages/4017149893.md) | `4017149893` | 2026-10-22 06:50:31 | 医保支付（服务商模式） |
| 199 | [接入易错点](pages/4054257722.md) | `4054257722` | 2026-10-30 13:25:18 | 医保支付（服务商模式） |
| 200 | [医保自费混合收款下单](pages/4012503131.md) | `4012503131` | 2025-12-05 03:00:28 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
| 201 | [使用医保自费混合订单号查看下单结果](pages/4012503155.md) | `4012503155` | 2025-12-05 02:58:26 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
| 202 | [使用服务商订单号查看下单结果](pages/4012503286.md) | `4012503286` | 2026-04-17 08:57:34 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
| 203 | [小程序调起医保自费混合支付](pages/4012166993.md) | `4012166993` | 2024-10-25 06:46:01 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
| 204 | [JSAPI调起医保自费混合支付](pages/4012809233.md) | `4012809233` | 2024-10-25 06:46:01 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
| 205 | [医保混合收款成功通知](pages/4012165722.md) | `4012165722` | 2024-10-25 06:46:01 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
| 206 | [医保退款通知](pages/4012166534.md) | `4012166534` | 2025-12-05 02:58:45 | 医保支付（服务商模式） > API列表 > 医保退款 |
| 207 | [报错排查指引](pages/4020401184.md) | `4020401184` | 2026-05-14 09:13:41 | 医保支付（服务商模式） > 常见问题 |
| 208 | [业务&接口规则类问题](pages/4017415847.md) | `4017415847` | 2026-05-14 09:14:42 | 医保支付（服务商模式） > 常见问题 |
| 209 | [申请医保支付权限](pages/4016971494.md) | `4016971494` | 2026-10-26 02:49:34 | 医保支付（服务商模式） > 附录 |
| 210 | [接入医保亲情付指引](pages/4016970670.md) | `4016970670` | 2026-05-20 06:23:29 | 医保支付（服务商模式） > 附录 |
| 211 | [UI规范与页面说明](pages/4021595914.md) | `4021595914` | 2026-06-08 09:46:27 | 医保支付（服务商模式） > 附录 |
| 212 | [测试及环境切换](pages/4021773695.md) | `4021773695` | 2026-06-11 08:58:23 | 医保支付（服务商模式） > 附录 |
| 213 | [开发集成接入用例](pages/4061594132.md) | `4061594132` | 2026-12-01 08:47:17 | 医保支付（服务商模式） > 附录 |
| 214 | [产品介绍](pages/4018300086.md) | `4018300086` | 2026-06-08 09:46:19 | 医保支付（间连模式） |
| 215 | [开发接入准备](pages/4018300089.md) | `4018300089` | 2026-09-18 08:04:03 | 医保支付（间连模式） |
| 216 | [开发指引](pages/4016824703.md) | `4016824703` | 2026-10-22 06:50:28 | 医保支付（间连模式） |
| 217 | [接入易错点](pages/4054257723.md) | `4054257723` | 2026-10-30 14:15:25 | 医保支付（间连模式） |
| 218 | [医保自费混合收款下单](pages/4018300080.md) | `4018300080` | 2026-03-02 06:55:05 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
| 219 | [使用医保自费混合订单号查看下单结果](pages/4018300081.md) | `4018300081` | 2026-03-02 06:55:05 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
| 220 | [使用从业机构订单号查看下单结果](pages/4018300082.md) | `4018300082` | 2026-03-02 06:55:05 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
| 221 | [小程序调起医保自费混合支付](pages/4018300079.md) | `4018300079` | 2026-03-02 06:55:05 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
| 222 | [JSAPI调起医保自费混合支付](pages/4018300083.md) | `4018300083` | 2026-03-02 06:55:05 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
| 223 | [医保混合收款成功通知](pages/4018303231.md) | `4018303231` | 2026-07-03 08:22:01 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
| 224 | [医保退款通知](pages/4018300085.md) | `4018300085` | 2026-03-02 02:58:27 | 医保支付（间连模式） > API列表 > 医保退款 |
| 225 | [报错排查指引](pages/4020401288.md) | `4020401288` | 2026-05-14 09:14:51 | 医保支付（间连模式） > 常见问题 |
| 226 | [业务&接口规则类问题](pages/4018300095.md) | `4018300095` | 2026-05-14 09:21:12 | 医保支付（间连模式） > 常见问题 |
| 227 | [申请医保支付权限](pages/4016824701.md) | `4016824701` | 2026-10-26 02:50:21 | 医保支付（间连模式） > 附录 |
| 228 | [接入医保亲情付指引](pages/4018300091.md) | `4018300091` | 2026-05-20 06:44:13 | 医保支付（间连模式） > 附录 |
| 229 | [UI规范与页面说明](pages/4021595913.md) | `4021595913` | 2026-06-08 09:46:25 | 医保支付（间连模式） > 附录 |
| 230 | [测试及环境切换](pages/4021774021.md) | `4021774021` | 2026-06-11 08:58:22 | 医保支付（间连模式） > 附录 |
| 231 | [开发集成接入用例](pages/4061594133.md) | `4061594133` | 2026-12-01 08:47:17 | 医保支付（间连模式） > 附录 |
| 232 | [产品介绍](pages/4027117103.md) | `4027117103` | 2026-07-22 08:12:43 | 医保一码付 |
| 233 | [开发接入准备](pages/4027117104.md) | `4027117104` | 2026-07-22 08:14:15 | 医保一码付 |
| 234 | [开发指引](pages/4027117105.md) | `4027117105` | 2026-07-29 07:41:29 | 医保一码付 |
| 235 | [接入易错点](pages/4054257725.md) | `4054257725` | 2026-10-30 13:24:22 | 医保一码付 |
| 236 | [签约入口说明](pages/4027117109.md) | `4027117109` | 2026-07-29 07:26:22 | 医保一码付 > 附录 |
| 237 | [申请一码付权限](pages/4027117107.md) | `4027117107` | 2026-07-22 08:13:31 | 医保一码付 > 附录 |
| 238 | [测试信息准备和验收注意事项](pages/4027117108.md) | `4027117108` | 2026-07-22 08:08:00 | 医保一码付 > 附录 |
| 239 | [产品介绍](pages/4013080622.md) | `4013080622` | 2026-05-21 03:44:04 | 订单退款 |
| 240 | [开发接入准备](pages/4013080630.md) | `4013080630` | 2026-05-19 08:38:56 | 订单退款 |
| 241 | [开发指引](pages/4013080623.md) | `4013080623` | 2026-11-27 06:45:03 | 订单退款 |
| 242 | [业务示例代码](pages/4015217325.md) | `4015217325` | 2026-06-10 07:28:38 | 订单退款 |
| 243 | [接入易错点](pages/4054257729.md) | `4054257729` | 2026-10-30 13:23:43 | 订单退款 |
| 244 | [常见问题](pages/4013080629.md) | `4013080629` | 2026-08-05 06:12:19 | 订单退款 |
| 245 | [申请退款](pages/4013080625.md) | `4013080625` | 2026-12-25 02:25:55 | 订单退款 > API列表 |
| 246 | [查询单笔退款（通过商户退款单号）](pages/4013080626.md) | `4013080626` | 2026-12-25 07:11:14 | 订单退款 > API列表 |
| 247 | [发起异常退款](pages/4013080627.md) | `4013080627` | 2026-12-25 07:08:11 | 订单退款 > API列表 |
| 248 | [退款结果通知](pages/4013080628.md) | `4013080628` | 2024-12-30 07:47:39 | 订单退款 > API列表 |
| 249 | [退款操作指引](pages/4013080632.md) | `4013080632` | 2024-11-26 08:21:24 | 订单退款 > 附录 |
| 250 | [微信支付退款最佳实践](pages/4014960215.md) | `4014960215` | 2026-06-10 07:28:37 | 订单退款 > 附录 |
| 251 | [开发集成接入用例](pages/4061594136.md) | `4061594136` | 2026-12-01 08:47:17 | 订单退款 > 附录 |
| 252 | [产品介绍](pages/4013080592.md) | `4013080592` | 2026-07-10 09:13:53 | 下载账单 |
| 253 | [开发指引](pages/4013080593.md) | `4013080593` | 2026-10-13 13:30:23 | 下载账单 |
| 254 | [业务示例代码](pages/4015988147.md) | `4015988147` | 2025-12-03 04:00:07 | 下载账单 |
| 255 | [接入易错点](pages/4054257727.md) | `4054257727` | 2026-10-30 14:14:58 | 下载账单 |
| 256 | [常见问题](pages/4013080602.md) | `4013080602` | 2026-05-09 08:57:11 | 下载账单 |
| 257 | [申请所有/单个特约商户交易账单](pages/4013080595.md) | `4013080595` | 2025-01-16 07:08:51 | 下载账单 > API列表 |
| 258 | [申请服务商资金账单](pages/4013080596.md) | `4013080596` | 2025-01-16 07:08:50 | 下载账单 > API列表 |
| 259 | [申请单个子商户资金账单](pages/4012760249.md) | `4012760249` | 2024-10-21 08:45:00 | 下载账单 > API列表 |
| 260 | [下载账单](pages/4013080597.md) | `4013080597` | 2024-12-23 03:48:08 | 下载账单 > API列表 |
| 261 | [交易账单详细说明](pages/4013080599.md) | `4013080599` | 2026-01-16 03:53:05 | 下载账单 > 附录 |
| 262 | [资金账单详细说明](pages/4013080600.md) | `4013080600` | 2024-11-26 08:21:16 | 下载账单 > 附录 |
| 263 | [平台下载账单操作指引](pages/4013080601.md) | `4013080601` | 2024-11-26 08:21:11 | 下载账单 > 附录 |
| 264 | [开发集成接入用例](pages/4061594130.md) | `4061594130` | 2026-12-01 08:47:17 | 下载账单 > 附录 |
| 265 | [产品介绍](pages/4012072582.md) | `4012072582` | 2025-05-13 02:17:34 | 分账 |
| 266 | [开发接入准备](pages/4012072589.md) | `4012072589` | 2026-05-19 09:30:27 | 分账 |
| 267 | [开发指引](pages/4012072601.md) | `4012072601` | 2026-06-09 09:46:15 | 分账 |
| 268 | [接入易错点](pages/4054257730.md) | `4054257730` | 2026-10-30 13:24:12 | 分账 |
| 269 | [常见问题](pages/4014547107.md) | `4014547107` | 2026-08-05 06:16:06 | 分账 |
| 270 | [请求分账](pages/4012690683.md) | `4012690683` | 2025-09-29 01:58:27 | 分账 > API列表 |
| 271 | [查询分账结果](pages/4012466850.md) | `4012466850` | 2025-09-29 03:51:23 | 分账 > API列表 |
| 272 | [请求分账回退](pages/4012466854.md) | `4012466854` | 2025-09-29 03:50:46 | 分账 > API列表 |
| 273 | [查询分账回退结果](pages/4012466858.md) | `4012466858` | 2025-09-29 03:49:39 | 分账 > API列表 |
| 274 | [解冻剩余资金](pages/4012466860.md) | `4012466860` | 2025-09-29 03:49:07 | 分账 > API列表 |
| 275 | [查询剩余待分金额](pages/4012457927.md) | `4012457927` | 2025-09-29 03:48:45 | 分账 > API列表 |
| 276 | [查询最大分账比例](pages/4012466864.md) | `4012466864` | 2025-09-29 03:48:29 | 分账 > API列表 |
| 277 | [添加分账接收方](pages/4012690944.md) | `4012690944` | 2025-09-29 03:48:04 | 分账 > API列表 |
| 278 | [删除分账接收方](pages/4012466868.md) | `4012466868` | 2025-09-29 03:47:32 | 分账 > API列表 |
| 279 | [分账动账通知](pages/4012075216.md) | `4012075216` | 2025-02-19 03:56:03 | 分账 > API列表 |
| 280 | [申请分账账单](pages/4012761140.md) | `4012761140` | 2025-09-29 03:47:03 | 分账 > API列表 |
| 281 | [下载账单](pages/4012075366.md) | `4012075366` | 2024-10-30 06:42:53 | 分账 > API列表 |
| 282 | [分账失败处理指引](pages/4015504885.md) | `4015504885` | 2025-07-04 03:08:11 | 分账 > 附录 |
| 283 | [开发集成接入用例](pages/4061594131.md) | `4061594131` | 2026-12-01 08:47:17 | 分账 > 附录 |
| 284 | [产品介绍](pages/4019514964.md) | `4019514964` | 2026-06-30 08:50:38 | 停车缴费服务 |
| 285 | [开发接入准备](pages/4019515014.md) | `4019515014` | 2026-07-23 03:49:02 | 停车缴费服务 |
| 286 | [开发指引](pages/4020339052.md) | `4020339052` | 2026-06-30 08:50:38 | 停车缴费服务 |
| 287 | [接入易错点](pages/4054257726.md) | `4054257726` | 2026-10-30 13:24:53 | 停车缴费服务 |
| 288 | [常见问题](pages/4019514982.md) | `4019514982` | 2026-06-30 08:50:38 | 停车缴费服务 |
| 289 | [提交停车场进件申请](pages/4019557780.md) | `4019557780` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 290 | [查询停车场进件申请单](pages/4019557794.md) | `4019557794` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 291 | [查询停车场进件申请单列表](pages/4019557811.md) | `4019557811` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 292 | [撤回停车场进件申请](pages/4019557799.md) | `4019557799` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 293 | [同步车辆入场通知](pages/4019557757.md) | `4019557757` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 294 | [同步车辆离场通知](pages/4019557725.md) | `4019557725` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 295 | [同步支付结果通知](pages/4019557765.md) | `4019557765` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 296 | [同步非临停扩展支付](pages/4020338487.md) | `4020338487` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 297 | [查询停车场信息](pages/4023070758.md) | `4023070758` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 298 | [查询停车费用](pages/4019557825.md) | `4019557825` | 2026-06-29 02:59:56 | 停车缴费服务 > API列表 |
| 299 | [商户查费回调](pages/4024070065.md) | `4024070065` | 2026-08-13 09:05:25 | 停车缴费服务 > API列表 |
| 300 | [产品介绍](pages/4070029513.md) | `4070029513` | 2026-12-08 09:48:22 | 高速手机+免密支付 |
| 301 | [开发接入准备](pages/4070029514.md) | `4070029514` | 2026-12-16 09:40:15 | 高速手机+免密支付 |
| 302 | [开发指引](pages/4070029516.md) | `4070029516` | 2026-12-17 08:04:42 | 高速手机+免密支付 |
| 303 | [预签约](pages/4070039293.md) | `4070039293` | 2026-12-17 03:14:49 | 高速手机+免密支付 > API列表 |
| 304 | [通过签约协议号查询签约信息](pages/4070039350.md) | `4070039350` | 2026-12-17 02:27:43 | 高速手机+免密支付 > API列表 |
| 305 | [通过商户签约号查询签约信息](pages/4070039402.md) | `4070039402` | 2026-12-17 02:27:43 | 高速手机+免密支付 > API列表 |
| 306 | [解约](pages/4070039492.md) | `4070039492` | 2026-12-16 11:56:53 | 高速手机+免密支付 > API列表 |
| 307 | [签解约通知](pages/4070042606.md) | `4070042606` | 2026-12-17 10:07:35 | 高速手机+免密支付 > API列表 |
| 308 | [创建代扣订单](pages/4070039553.md) | `4070039553` | 2026-12-16 11:56:53 | 高速手机+免密支付 > API列表 |
| 309 | [支付结果通知](pages/4070042615.md) | `4070042615` | 2026-12-17 08:05:22 | 高速手机+免密支付 > API列表 |
| 310 | [查询订单详情](pages/4070042620.md) | `4070042620` | 2026-12-16 11:56:54 | 高速手机+免密支付 > API列表 |
| 311 | [拉起签约小程序](pages/4071039421.md) | `4071039421` | 2026-12-10 02:26:46 | 高速手机+免密支付 > API列表 |
| 312 | [申请退款](pages/4071039590.md) | `4071039590` | 2026-12-25 02:25:55 | 高速手机+免密支付 > API列表 |
| 313 | [查询退款](pages/4071039633.md) | `4071039633` | 2026-12-25 07:11:14 | 高速手机+免密支付 > API列表 |
| 314 | [退款回调](pages/4071041118.md) | `4071041118` | 2026-12-10 02:26:46 | 高速手机+免密支付 > API列表 |
| 315 | [产品介绍](pages/4012586132.md) | `4012586132` | 2026-05-26 09:26:57 | 微信支付分 |
| 316 | [开发接入准备](pages/4012586133.md) | `4012586133` | 2026-10-20 02:53:34 | 微信支付分 |
| 317 | [开发指引](pages/4012586134.md) | `4012586134` | 2026-10-20 02:54:40 | 微信支付分 |
| 318 | [接入易错点](pages/4054257731.md) | `4054257731` | 2026-10-30 13:22:44 | 微信支付分 |
| 319 | [常见问题](pages/4012586139.md) | `4012586139` | 2026-05-09 08:57:42 | 微信支付分 |
| 320 | [创建支付分订单](pages/4013138534.md) | `4013138534` | 2026-12-24 10:26:47 | 微信支付分 > API列表 |
| 321 | [查询支付分订单](pages/4013138559.md) | `4013138559` | 2026-12-25 07:19:03 | 微信支付分 > API列表 |
| 322 | [取消支付分订单](pages/4013138589.md) | `4013138589` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 323 | [确认订单回调通知](pages/4012586137.md) | `4012586137` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 324 | [完结支付分订单](pages/4013138598.md) | `4013138598` | 2026-12-24 10:35:27 | 微信支付分 > API列表 |
| 325 | [修改支付分订单金额](pages/4013138819.md) | `4013138819` | 2026-12-24 10:35:16 | 微信支付分 > API列表 |
| 326 | [同步支付分订单状态](pages/4013138975.md) | `4013138975` | 2024-12-06 08:29:39 | 微信支付分 > API列表 |
| 327 | [支付成功回调通知](pages/4012586136.md) | `4012586136` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 328 | [申请退款](pages/4013138987.md) | `4013138987` | 2026-12-25 07:12:26 | 微信支付分 > API列表 |
| 329 | [查询退款](pages/4013139077.md) | `4013139077` | 2026-12-25 07:11:49 | 微信支付分 > API列表 |
| 330 | [退款结果通知](pages/4012586138.md) | `4012586138` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 331 | [JSAPI调起支付分确认订单页](pages/4012607505.md) | `4012607505` | 2024-12-05 07:33:34 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 |
| 332 | [Android](pages/4012607507.md) | `4012607507` | 2024-12-05 07:31:51 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > APP调起支付分确认订单页 |
| 333 | [iOS](pages/4012607508.md) | `4012607508` | 2024-12-05 07:32:18 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > APP调起支付分确认订单页 |
| 334 | [鸿蒙](pages/4015271745.md) | `4015271745` | 2025-06-18 06:57:03 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > APP调起支付分确认订单页 |
| 335 | [wx.openBusinessView](pages/4012607510.md) | `4012607510` | 2024-12-05 07:32:49 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > 小程序调起支付分确认订单页 |
| 336 | [wx.navigateToMiniProgram（停止新增）](pages/4012607511.md) | `4012607511` | 2024-12-05 07:33:11 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > 小程序调起支付分确认订单页 |
| 337 | [JSAPI调起支付分订单详情页](pages/4012607518.md) | `4012607518` | 2024-12-05 07:36:11 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 |
| 338 | [Android](pages/4012607513.md) | `4012607513` | 2024-12-05 07:34:23 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > APP调起支付分订单详情页 |
| 339 | [iOS](pages/4012607514.md) | `4012607514` | 2024-12-05 07:34:53 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > APP调起支付分订单详情页 |
| 340 | [鸿蒙](pages/4015271776.md) | `4015271776` | 2025-06-18 06:57:00 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > APP调起支付分订单详情页 |
| 341 | [wx.openBusinessView](pages/4012607516.md) | `4012607516` | 2024-12-05 07:35:16 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > 小程序调起支付分订单详情页 |
| 342 | [wx.navigateToMiniProgram（停止新增）](pages/4012607517.md) | `4012607517` | 2024-12-05 07:35:36 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > 小程序调起支付分订单详情页 |
| 343 | [支付分合作品牌线上应用规范](pages/4012586152.md) | `4012586152` | 2025-03-20 07:09:22 | 微信支付分 > 附录 |
| 344 | [支付分权限申请邮件模板](pages/4012586142.md) | `4012586142` | 2024-12-09 02:47:16 | 微信支付分 > 附录 |
| 345 | [测试微信号配置指引](pages/4012586141.md) | `4012586141` | 2024-12-09 10:14:05 | 微信支付分 > 附录 |
| 346 | [服务ID新增绑定邮件流程](pages/4012624851.md) | `4012624851` | 2024-12-09 10:13:56 | 微信支付分 > 附录 |
| 347 | [开发集成接入用例](pages/4061594137.md) | `4061594137` | 2026-12-01 08:47:17 | 微信支付分 > 附录 |
| 348 | [总览](pages/4013163663.md) | `4013163663` | 2024-12-09 09:41:21 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 349 | [二轮电动车充电桩](pages/4012586150.md) | `4012586150` | 2024-12-09 09:41:03 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 350 | [充电宝](pages/4012586148.md) | `4012586148` | 2024-12-09 09:40:59 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 351 | [共享单车](pages/4012586145.md) | `4012586145` | 2024-12-09 09:40:55 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 352 | [快递行业](pages/4012586144.md) | `4012586144` | 2024-12-09 09:40:52 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 353 | [智慧零售(无人设备)](pages/4012586146.md) | `4012586146` | 2026-08-20 10:19:32 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 354 | [汽车充电桩](pages/4012586149.md) | `4012586149` | 2024-12-09 09:40:46 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 355 | [汽车租赁](pages/4012586151.md) | `4012586151` | 2024-12-09 09:40:42 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 356 | [酒店行业](pages/4012586147.md) | `4012586147` | 2024-12-09 10:14:02 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 357 | [产品介绍](pages/4012085549.md) | `4012085549` | 2026-06-12 09:58:58 | 微信支付分停车服务 |
| 358 | [开发接入准备](pages/4012085632.md) | `4012085632` | 2026-06-12 09:59:11 | 微信支付分停车服务 |
| 359 | [开发指引](pages/4012085711.md) | `4012085711` | 2026-10-19 08:12:08 | 微信支付分停车服务 |
| 360 | [接入易错点](pages/4054257732.md) | `4054257732` | 2026-10-30 13:22:03 | 微信支付分停车服务 |
| 361 | [常见问题](pages/4016183529.md) | `4016183529` | 2025-12-12 02:16:53 | 微信支付分停车服务 |
| 362 | [创建停车入场](pages/4012533994.md) | `4012533994` | 2025-02-21 08:25:44 | 微信支付分停车服务 > API列表 > 停车入场 |
| 363 | [停车入场状态变更通知](pages/4012085798.md) | `4012085798` | 2025-02-19 07:23:03 | 微信支付分停车服务 > API列表 > 停车入场 |
| 364 | [查询车牌服务开通信息](pages/4012534183.md) | `4012534183` | 2025-02-21 08:25:08 | 微信支付分停车服务 > API列表 > 服务 |
| 365 | [小程序调起微信支付分停车服务开通页](pages/4012085969.md) | `4012085969` | 2024-10-31 07:43:33 | 微信支付分停车服务 > API列表 > 服务 |
| 366 | [H5调起微信支付分停车服务开通页](pages/4012085997.md) | `4012085997` | 2024-10-31 07:46:05 | 微信支付分停车服务 > API列表 > 服务 |
| 367 | [App拉起微信支付分停车服务开通页](pages/4012086028.md) | `4012086028` | 2024-10-22 09:54:33 | 微信支付分停车服务 > API列表 > 服务 |
| 368 | [查询订单](pages/4012534441.md) | `4012534441` | 2025-02-21 08:26:35 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 369 | [扣费受理](pages/4012534427.md) | `4012534427` | 2025-03-11 03:03:56 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 370 | [订单支付结果通知](pages/4012086059.md) | `4012086059` | 2025-02-19 07:20:38 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 371 | [微信垫资还款](pages/4012086207.md) | `4012086207` | 2024-11-04 02:10:45 | 微信支付分停车服务 > API列表 > 还款 |
| 372 | [退款申请](pages/4012760545.md) | `4012760545` | 2026-12-25 02:25:55 | 微信支付分停车服务 > API列表 > 退款 |
| 373 | [退款结果通知](pages/4012086319.md) | `4012086319` | 2025-02-20 03:14:52 | 微信支付分停车服务 > API列表 > 退款 |
| 374 | [查询单笔退款（通过商户退款单号）](pages/4012760554.md) | `4012760554` | 2026-12-25 07:11:14 | 微信支付分停车服务 > API列表 > 退款 |
| 375 | [开发集成接入用例](pages/4061594138.md) | `4061594138` | 2026-12-01 08:47:17 | 微信支付分停车服务 > 附录 |
| 376 | [现金红包（V2）](pages/4012851209.md) | `4012851209` | 2025-04-25 07:53:50 | 现金红包（V2） |
| 377 | [产品介绍](pages/4012087800.md) | `4012087800` | 2025-10-14 07:18:06 | 代金券 |
| 378 | [开发接入准备](pages/4012087801.md) | `4012087801` | 2026-05-19 08:44:06 | 代金券 |
| 379 | [开发指引](pages/4012087802.md) | `4012087802` | 2026-06-09 07:58:19 | 代金券 |
| 380 | [接入易错点](pages/4054257733.md) | `4054257733` | 2026-10-31 09:44:18 | 代金券 |
| 381 | [常见问题](pages/4015880931.md) | `4015880931` | 2025-12-19 02:28:02 | 代金券 |
| 382 | [核销事件回调通知](pages/4012285807.md) | `4012285807` | 2025-02-20 07:10:47 | 代金券 > API列表 |
| 383 | [图片上传（营销专用）](pages/4012759802.md) | `4012759802` | 2024-11-18 09:26:00 | 代金券 > API列表 |
| 384 | [创建代金券批次](pages/4012534537.md) | `4012534537` | 2024-11-18 09:25:53 | 代金券 > API列表 > 批次 |
| 385 | [激活代金券批次](pages/4012460237.md) | `4012460237` | 2024-11-18 09:26:00 | 代金券 > API列表 > 批次 |
| 386 | [暂停代金券批次](pages/4012460340.md) | `4012460340` | 2024-11-18 09:26:00 | 代金券 > API列表 > 批次 |
| 387 | [重启代金券批次](pages/4012460448.md) | `4012460448` | 2024-11-18 09:25:43 | 代金券 > API列表 > 批次 |
| 388 | [条件查询批次列表](pages/4012460518.md) | `4012460518` | 2025-03-25 08:44:52 | 代金券 > API列表 > 批次 |
| 389 | [查询批次详情](pages/4012460606.md) | `4012460606` | 2025-03-25 08:44:50 | 代金券 > API列表 > 批次 |
| 390 | [查询代金券可用商户](pages/4012463409.md) | `4012463409` | 2024-11-18 09:25:45 | 代金券 > API列表 > 批次 |
| 391 | [查询代金券可用单品](pages/4012463475.md) | `4012463475` | 2024-11-18 09:25:55 | 代金券 > API列表 > 批次 |
| 392 | [下载批次退款明细](pages/4012463548.md) | `4012463548` | 2024-11-18 09:25:43 | 代金券 > API列表 > 批次 |
| 393 | [下载批次核销明细](pages/4012463698.md) | `4012463698` | 2024-11-18 09:25:53 | 代金券 > API列表 > 批次 |
| 394 | [根据商户号查用户的券](pages/4012494237.md) | `4012494237` | 2024-11-18 09:25:43 | 代金券 > API列表 > 券 |
| 395 | [发放指定批次的代金券](pages/4012463807.md) | `4012463807` | 2024-11-18 09:25:41 | 代金券 > API列表 > 券 |
| 396 | [查询代金券详情](pages/4012492796.md) | `4012492796` | 2024-11-18 09:26:04 | 代金券 > API列表 > 券 |
| 397 | [查询代金券消息通知地址](pages/4012464155.md) | `4012464155` | 2026-10-14 10:37:21 | 代金券 > API列表 > 消息通知地址 |
| 398 | [设置代金券消息通知地址](pages/4012464176.md) | `4012464176` | 2026-10-14 10:37:20 | 代金券 > API列表 > 消息通知地址 |
| 399 | [产品介绍](pages/4012071996.md) | `4012071996` | 2024-07-23 08:00:45 | 委托营销 |
| 400 | [开发接入准备](pages/4012071997.md) | `4012071997` | 2026-05-19 08:45:58 | 委托营销 |
| 401 | [开发指引](pages/4012071998.md) | `4012071998` | 2026-10-19 08:26:53 | 委托营销 |
| 402 | [建立合作关系](pages/4012381469.md) | `4012381469` | 2026-10-16 01:54:44 | 委托营销 > API列表 |
| 403 | [查询合作关系列表](pages/4012381479.md) | `4012381479` | 2024-11-18 09:25:58 | 委托营销 > API列表 |
| 404 | [产品介绍](pages/4012072117.md) | `4012072117` | 2025-11-11 11:20:38 | 支付有礼 |
| 405 | [开发接入准备](pages/4012072118.md) | `4012072118` | 2026-05-19 08:46:11 | 支付有礼 |
| 406 | [开发指引](pages/4012072119.md) | `4012072119` | 2026-06-09 09:46:59 | 支付有礼 |
| 407 | [接入易错点](pages/4055251397.md) | `4055251397` | 2026-11-05 02:53:52 | 支付有礼 |
| 408 | [图片上传（营销专用）](pages/4012760270.md) | `4012760270` | 2024-11-18 09:26:00 | 支付有礼 > API列表 |
| 409 | [创建全场满额送活动](pages/4012492900.md) | `4012492900` | 2024-11-18 09:25:56 | 支付有礼 > API列表 > 支付有礼活动 |
| 410 | [获取活动详情接口](pages/4012492967.md) | `4012492967` | 2024-11-18 09:25:58 | 支付有礼 > API列表 > 支付有礼活动 |
| 411 | [获取活动发券商户号](pages/4012466191.md) | `4012466191` | 2024-11-18 09:25:52 | 支付有礼 > API列表 > 支付有礼活动 |
| 412 | [获取活动指定商品列表](pages/4012466492.md) | `4012466492` | 2024-11-18 09:25:51 | 支付有礼 > API列表 > 支付有礼活动 |
| 413 | [终止活动](pages/4012466633.md) | `4012466633` | 2024-11-18 09:25:39 | 支付有礼 > API列表 > 支付有礼活动 |
| 414 | [新增活动发券商户号](pages/4012466735.md) | `4012466735` | 2024-11-18 09:25:55 | 支付有礼 > API列表 > 支付有礼活动 |
| 415 | [获取支付有礼活动列表](pages/4012493214.md) | `4012493214` | 2024-11-18 09:25:51 | 支付有礼 > API列表 > 支付有礼活动 |
| 416 | [删除活动发券商户号](pages/4012466827.md) | `4012466827` | 2024-11-18 09:25:40 | 支付有礼 > API列表 > 支付有礼活动 |
| 417 | [产品介绍](pages/4012072233.md) | `4012072233` | 2025-03-21 10:25:07 | 小程序发券插件 |
| 418 | [开发接入准备](pages/4012072234.md) | `4012072234` | 2026-05-19 08:46:25 | 小程序发券插件 |
| 419 | [接入易错点](pages/4054257736.md) | `4054257736` | 2026-10-30 13:21:43 | 小程序发券插件 |
| 420 | [小程序发券插件](pages/4012285878.md) | `4012285878` | 2025-02-19 03:55:31 | 小程序发券插件 > API列表 |
| 421 | [产品介绍](pages/4012075048.md) | `4012075048` | 2025-03-21 07:41:31 | H5发券 |
| 422 | [开发接入准备](pages/4012075086.md) | `4012075086` | 2026-05-19 08:46:39 | H5发券 |
| 423 | [H5发券](pages/4012285900.md) | `4012285900` | 2025-03-21 07:39:58 | H5发券 > API列表 |
| 424 | [产品介绍](pages/4012075220.md) | `4012075220` | 2025-03-21 07:41:21 | 智慧商圈 |
| 425 | [开发接入准备](pages/4012075231.md) | `4012075231` | 2026-05-19 08:46:54 | 智慧商圈 |
| 426 | [开发指引](pages/4012075386.md) | `4012075386` | 2026-06-09 07:58:14 | 智慧商圈 |
| 427 | [接入易错点](pages/4054257737.md) | `4054257737` | 2026-10-30 13:19:25 | 智慧商圈 |
| 428 | [常见问题](pages/4016111726.md) | `4016111726` | 2026-08-07 08:09:47 | 智慧商圈 |
| 429 | [商圈会员积分服务授权结果通知](pages/4012076406.md) | `4012076406` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 430 | [商圈会员场内支付结果通知](pages/4012076414.md) | `4012076414` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 431 | [商圈会员积分同步](pages/4012474133.md) | `4012474133` | 2024-11-18 09:25:47 | 智慧商圈 > API列表 |
| 432 | [商圈会员场内退款结果通知](pages/4012076419.md) | `4012076419` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 433 | [商圈会员积分服务授权查询](pages/4012474135.md) | `4012474135` | 2024-11-18 09:25:40 | 智慧商圈 > API列表 |
| 434 | [商圈会员待积分状态查询](pages/4012474129.md) | `4012474129` | 2024-11-28 06:23:32 | 智慧商圈 > API列表 |
| 435 | [商圈会员停车状态同步](pages/4012474127.md) | `4012474127` | 2024-11-28 06:23:40 | 智慧商圈 > API列表 |
| 436 | [开发集成接入用例](pages/4061594141.md) | `4061594141` | 2026-12-01 08:47:17 | 智慧商圈 > 附录 |
| 437 | [产品介绍](pages/4012076036.md) | `4012076036` | 2026-06-10 07:28:54 | 支付即服务 |
| 438 | [开发接入准备](pages/4012076037.md) | `4012076037` | 2026-05-19 08:47:09 | 支付即服务 |
| 439 | [开发指引](pages/4012076038.md) | `4012076038` | 2026-06-09 09:46:56 | 支付即服务 |
| 440 | [常见问题](pages/4016913657.md) | `4016913657` | 2025-12-19 02:14:14 | 支付即服务 |
| 441 | [服务人员查询](pages/4012688558.md) | `4012688558` | 2025-01-09 03:09:59 | 支付即服务 > API列表 |
| 442 | [服务人员注册](pages/4012688564.md) | `4012688564` | 2025-01-09 03:10:21 | 支付即服务 > API列表 |
| 443 | [服务人员更新](pages/4012688570.md) | `4012688570` | 2025-01-09 03:10:22 | 支付即服务 > API列表 |
| 444 | [服务人员分配](pages/4012474145.md) | `4012474145` | 2024-11-18 09:26:02 | 支付即服务 > API列表 |
| 445 | [服务人员称谓申请指引](pages/4012076039.md) | `4012076039` | 2024-07-24 02:26:28 | 支付即服务 > 附录 |
| 446 | [免开发版本操作指引](pages/4012076040.md) | `4012076040` | 2026-10-20 10:23:28 | 支付即服务 > 附录 |
| 447 | [个人微信服务人员注册](pages/4012076041.md) | `4012076041` | 2024-08-02 07:09:59 | 支付即服务 > 附录 |
| 448 | [产品介绍](pages/4012072130.md) | `4012072130` | 2025-09-04 06:45:36 | 点金计划 |
| 449 | [开发接入准备](pages/4012072158.md) | `4012072158` | 2026-10-20 10:23:07 | 点金计划 |
| 450 | [开发指引](pages/4012072262.md) | `4012072262` | 2026-06-09 09:46:53 | 点金计划 |
| 451 | [常见问题](pages/4016241762.md) | `4016241762` | 2026-01-23 03:27:42 | 点金计划 |
| 452 | [点金计划管理](pages/4012473796.md) | `4012473796` | 2024-11-18 09:26:00 | 点金计划 > API列表 |
| 453 | [商家小票管理](pages/4012473788.md) | `4012473788` | 2024-11-18 09:25:49 | 点金计划 > API列表 |
| 454 | [同业过滤标签管理](pages/4012473784.md) | `4012473784` | 2026-12-24 10:39:39 | 点金计划 > API列表 |
| 455 | [开通广告展示](pages/4012473794.md) | `4012473794` | 2026-12-24 10:39:11 | 点金计划 > API列表 |
| 456 | [关闭广告展示](pages/4012473781.md) | `4012473781` | 2024-11-18 09:25:47 | 点金计划 > API列表 |
| 457 | [小程序左上角返回键管理](pages/4012072514.md) | `4012072514` | 2025-02-19 07:20:53 | 点金计划 > API列表 |
| 458 | [产品介绍](pages/4016433410.md) | `4016433410` | 2026-11-06 09:13:06 | 品牌入驻 |
| 459 | [开发指引](pages/4016985537.md) | `4016985537` | 2026-10-20 08:20:32 | 品牌入驻 |
| 460 | [常见问题](pages/4017027854.md) | `4017027854` | 2026-01-04 03:49:11 | 品牌入驻 |
| 461 | [提交入驻申请](pages/4016249989.md) | `4016249989` | 2026-10-27 03:41:46 | 品牌入驻 > API列表 |
| 462 | [根据业务申请编号查询申请状态](pages/4016257694.md) | `4016257694` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 463 | [根据申请单ID查询申请状态](pages/4016257685.md) | `4016257685` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 464 | [撤销申请](pages/4016257700.md) | `4016257700` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 465 | [图片上传](pages/4016276333.md) | `4016276333` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 466 | [品牌能力介绍](pages/4016433389.md) | `4016433389` | 2026-04-02 12:48:03 | 品牌入驻 > 附录 |
| 467 | [服务商申请品牌授权流程](pages/4016026183.md) | `4016026183` | 2026-03-11 09:48:51 | 品牌入驻 > 附录 |
| 468 | [产品介绍](pages/4016433952.md) | `4016433952` | 2025-11-12 07:52:53 | 商家名片 |
| 469 | [常见问题](pages/4017027862.md) | `4017027862` | 2026-01-04 03:49:05 | 商家名片 |
| 470 | [商家名片开发指引](pages/4016914463.md) | `4016914463` | 2026-06-10 07:28:50 | 商家名片 > 开发指引 |
| 471 | [交易连接名片开发指引](pages/4016985845.md) | `4016985845` | 2026-06-10 07:28:47 | 商家名片 > 开发指引 |
| 472 | [提交商家名片配置申请](pages/4016468440.md) | `4016468440` | 2025-11-13 06:54:09 | 商家名片 > API列表 > 商家名片配置 |
| 473 | [发布商家名片配置](pages/4016475176.md) | `4016475176` | 2025-11-13 06:54:27 | 商家名片 > API列表 > 商家名片配置 |
| 474 | [撤销商家名片配置申请](pages/4016475172.md) | `4016475172` | 2025-11-13 06:54:39 | 商家名片 > API列表 > 商家名片配置 |
| 475 | [查询商家名片配置申请状态](pages/4016475174.md) | `4016475174` | 2025-11-13 06:54:51 | 商家名片 > API列表 > 商家名片配置 |
| 476 | [获取商家名片预览二维码](pages/4016641998.md) | `4016641998` | 2025-11-20 07:20:12 | 商家名片 > API列表 > 商家名片配置 |
| 477 | [添加交易连接名片规则申请](pages/4016333302.md) | `4016333302` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 478 | [解除已生效交易连接名片场景](pages/4016366804.md) | `4016366804` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 479 | [撤销交易连接名片配置申请](pages/4016366797.md) | `4016366797` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 480 | [查询已生效交易连接名片规则](pages/4016366785.md) | `4016366785` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 481 | [根据业务申请编号查询添加申请状态](pages/4016366816.md) | `4016366816` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 482 | [商家名片&交易连接名片配置指引](pages/4016433970.md) | `4016433970` | 2026-04-02 12:57:33 | 商家名片 > 附录 |
| 483 | [产品介绍](pages/4015274636.md) | `4015274636` | 2026-11-05 07:18:49 | 商家名片会员 |
| 484 | [开发指引](pages/4015274639.md) | `4015274639` | 2026-10-12 03:08:03 | 商家名片会员 |
| 485 | [常见问题](pages/4017418554.md) | `4017418554` | 2026-01-30 07:18:54 | 商家名片会员 |
| 486 | [图片上传](pages/4015900513.md) | `4015900513` | 2025-11-14 07:32:05 | 商家名片会员 > API列表 |
| 487 | [创建会员卡模板](pages/4015336970.md) | `4015336970` | 2026-11-11 06:32:15 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 488 | [查询会员卡模板列表](pages/4015336976.md) | `4015336976` | 2026-11-11 06:30:44 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 489 | [查询会员卡模板信息](pages/4015336974.md) | `4015336974` | 2026-11-11 06:34:35 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 490 | [修改会员卡模板信息](pages/4015336977.md) | `4015336977` | 2026-11-11 06:35:06 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 491 | [作废会员卡模板](pages/4015336972.md) | `4015336972` | 2026-11-17 08:49:38 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 492 | [查询用户会员卡信息](pages/4015336980.md) | `4015336980` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 493 | [查询用户在品牌下所有会员卡](pages/4015336984.md) | `4015336984` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 494 | [修改用户会员卡信息](pages/4015336985.md) | `4015336985` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 495 | [作废用户会员卡](pages/4015336983.md) | `4015336983` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 496 | [品牌会员入会组件预授权](pages/4015336986.md) | `4015336986` | 2025-11-19 04:10:23 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 497 | [小程序拉起品牌会员入会组件](pages/4015273633.md) | `4015273633` | 2026-11-17 08:50:18 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 498 | [H5拉起品牌会员入会组件](pages/4015331476.md) | `4015331476` | 2025-12-23 08:54:29 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 499 | [根据OPENID导入用户会员卡](pages/4015336981.md) | `4015336981` | 2025-06-22 08:21:27 | 商家名片会员 > API列表 > 商家同步会员身份 |
| 500 | [同步会员开通结果](pages/4015336979.md) | `4015336979` | 2025-06-22 08:22:08 | 商家名片会员 > API列表 > 商家同步会员身份 |
| 501 | [会员卡事件通知](pages/4015283692.md) | `4015283692` | 2026-11-04 07:44:04 | 商家名片会员 > API列表 > 事件通知 |
| 502 | [下单同步用户实时动态](pages/4015534755.md) | `4015534755` | 2026-10-20 11:53:26 | 商家名片会员 > API列表 > 用户动态 |
| 503 | [产品介绍](pages/4015782374.md) | `4015782374` | 2026-12-17 08:34:15 | 摇一摇有优惠 |
| 504 | [开发接入准备](pages/4016060552.md) | `4016060552` | 2026-10-20 08:46:40 | 摇一摇有优惠 |
| 505 | [开发指引](pages/4016110225.md) | `4016110225` | 2026-12-17 08:44:02 | 摇一摇有优惠 |
| 506 | [接入易错点](pages/4056988153.md) | `4056988153` | 2026-11-06 09:33:47 | 摇一摇有优惠 |
| 507 | [投放计划功能介绍](pages/4016402231.md) | `4016402231` | 2026-06-10 07:28:14 | 摇一摇有优惠 > 附录 |
| 508 | [品牌信息用户端展示规则](pages/4016110939.md) | `4016110939` | 2025-11-07 03:08:03 | 摇一摇有优惠 > 附录 |
| 509 | [权限申请](pages/4015788437.md) | `4015788437` | 2026-11-13 02:43:55 | 摇一摇有优惠 > 附录 |
| 510 | [运营规则](pages/4017294537.md) | `4017294537` | 2026-01-20 09:27:40 | 摇一摇有优惠 > 附录 |
| 511 | [产品介绍](pages/4016111064.md) | `4016111064` | 2026-12-23 07:02:30 | 投放计划 |
| 512 | [开发指引](pages/4071591111.md) | `4071591111` | 2026-12-23 07:00:59 | 投放计划 |
| 513 | [常见问题](pages/4017418618.md) | `4017418618` | 2026-12-17 03:34:39 | 投放计划 |
| 514 | [创建投放计划](pages/4016184554.md) | `4016184554` | 2026-12-21 07:02:17 | 投放计划 > API列表 |
| 515 | [分页查询投放计划列表](pages/4016184563.md) | `4016184563` | 2026-12-23 06:50:17 | 投放计划 > API列表 |
| 516 | [更新投放计划](pages/4016184594.md) | `4016184594` | 2026-12-11 07:35:15 | 投放计划 > API列表 |
| 517 | [终止投放计划](pages/4016184572.md) | `4016184572` | 2025-09-27 11:06:52 | 投放计划 > API列表 |
| 518 | [设置投放计划回调地址](pages/4016184598.md) | `4016184598` | 2026-12-11 07:35:15 | 投放计划 > API列表 |
| 519 | [投放计划状态变更通知](pages/4016168699.md) | `4016168699` | 2026-12-23 06:51:46 | 投放计划 > API列表 |
| 520 | [产品介绍](pages/4015989376.md) | `4015989376` | 2026-11-26 06:36:42 | 商品券（单券） |
| 521 | [开发指引](pages/4015788446.md) | `4015788446` | 2026-07-08 12:14:11 | 商品券（单券） |
| 522 | [常见问题](pages/4016950421.md) | `4016950421` | 2025-12-23 02:29:29 | 商品券（单券） |
| 523 | [图片上传](pages/4015781275.md) | `4015781275` | 2025-11-07 03:39:13 | 商品券（单券） > API列表 |
| 524 | [创建商品券](pages/4015781289.md) | `4015781289` | 2025-12-31 07:51:19 | 商品券（单券） > API列表 > 商品券管理 |
| 525 | [修改商品券](pages/4015781296.md) | `4015781296` | 2025-08-20 03:37:14 | 商品券（单券） > API列表 > 商品券管理 |
| 526 | [查询商品券](pages/4015781292.md) | `4015781292` | 2025-08-20 03:37:35 | 商品券（单券） > API列表 > 商品券管理 |
| 527 | [失效商品券](pages/4015781290.md) | `4015781290` | 2025-08-20 03:38:31 | 商品券（单券） > API列表 > 商品券管理 |
| 528 | [添加商品券批次](pages/4015781304.md) | `4015781304` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 529 | [查询商品券批次列表](pages/4015781553.md) | `4015781553` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 530 | [查询商品券指定批次](pages/4015781542.md) | `4015781542` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 531 | [修改商品券批次](pages/4015781556.md) | `4015781556` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 532 | [修改商品券批次发放预算](pages/4015781561.md) | `4015781561` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 533 | [失效商品券批次](pages/4015781532.md) | `4015781532` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 534 | [批次关联门店](pages/4015781302.md) | `4015781302` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 535 | [查询批次关联门店列表](pages/4015781546.md) | `4015781546` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 536 | [批次取消关联门店](pages/4015781537.md) | `4015781537` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 537 | [预上传券Code](pages/4015781572.md) | `4015781572` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 538 | [向用户发放商品券](pages/4015781605.md) | `4015781605` | 2026-12-18 08:31:51 | 商品券（单券） > API列表 > 商品券发放 |
| 539 | [确认发放用户商品券](pages/4015781575.md) | `4015781575` | 2026-12-18 08:31:45 | 商品券（单券） > API列表 > 商品券发放 |
| 540 | [向用户预发放商品券](pages/4016434365.md) | `4016434365` | 2026-12-02 07:49:31 | 商品券（单券） > API列表 > 商品券发放 > 小程序发券组件 |
| 541 | [调起小程序发券组件](pages/4016434346.md) | `4016434346` | 2025-12-23 09:05:06 | 商品券（单券） > API列表 > 商品券发放 > 小程序发券组件 |
| 542 | [核销用户商品券](pages/4015781608.md) | `4015781608` | 2026-12-18 08:31:52 | 商品券（单券） > API列表 > 商品券核销 |
| 543 | [调起小程序核销组件](pages/4016110739.md) | `4016110739` | 2025-11-07 08:58:44 | 商品券（单券） > API列表 > 商品券核销 |
| 544 | [查询用户商品券详情](pages/4015781582.md) | `4015781582` | 2026-12-18 08:31:49 | 商品券（单券） > API列表 > 商品券查询 |
| 545 | [指定券状态查询用户商品券列表](pages/4015781590.md) | `4015781590` | 2026-12-18 08:31:52 | 商品券（单券） > API列表 > 商品券查询 |
| 546 | [失效用户商品券](pages/4015781578.md) | `4015781578` | 2026-12-18 08:31:49 | 商品券（单券） > API列表 > 商品券失效与退券 |
| 547 | [退券](pages/4015781599.md) | `4015781599` | 2026-12-18 08:31:48 | 商品券（单券） > API列表 > 商品券失效与退券 |
| 548 | [获取商品券事件通知地址](pages/4015781284.md) | `4015781284` | 2025-08-28 02:02:45 | 商品券（单券） > API列表 > 商品券回调通知 |
| 549 | [设置商品券事件通知地址](pages/4015781286.md) | `4015781286` | 2025-08-28 02:02:45 | 商品券（单券） > API列表 > 商品券回调通知 |
| 550 | [商品券回调通知](pages/4015780862.md) | `4015780862` | 2026-12-18 06:54:19 | 商品券（单券） > API列表 > 商品券回调通知 |
| 551 | [提交图片生成任务](pages/4017327735.md) | `4017327735` | 2026-01-26 03:27:31 | 商品券（单券） > API列表 > 生成商品券头图 |
| 552 | [查询图片生成任务执行结果](pages/4017327739.md) | `4017327739` | 2026-01-26 03:27:31 | 商品券（单券） > API列表 > 生成商品券头图 |
| 553 | [图片生成回调通知](pages/4017327744.md) | `4017327744` | 2026-01-26 03:27:31 | 商品券（单券） > API列表 > 生成商品券头图 |
| 554 | [小程序发券组件开发指引](pages/4016434329.md) | `4016434329` | 2026-11-26 08:23:48 | 商品券（单券） > 附录 |
| 555 | [小程序核销组件开发指引](pages/4016110741.md) | `4016110741` | 2026-04-02 14:44:14 | 商品券（单券） > 附录 |
| 556 | [品牌、服务商、appid关联关系](pages/4018984107.md) | `4018984107` | 2026-03-26 06:44:08 | 商品券（单券） > 附录 |
| 557 | [商品券可核销时间规则说明（coupon_available_period）](pages/4016675999.md) | `4016675999` | 2025-11-25 03:05:19 | 商品券（单券） > 附录 |
| 558 | [商品券客户端消息推送页面](pages/4019005729.md) | `4019005729` | 2026-03-27 06:57:51 | 商品券（单券） > 附录 |
| 559 | [商品券结构及修改说明](pages/4018984452.md) | `4018984452` | 2026-03-27 02:47:11 | 商品券（单券） > 附录 |
| 560 | [品类券头图设计规范](pages/4043213639.md) | `4043213639` | 2026-09-21 09:21:27 | 商品券（单券） > 附录 |
| 561 | [券类型选型](pages/4043817598.md) | `4043817598` | 2026-09-23 02:56:41 | 商品券（单券） > 附录 |
| 562 | [商品券单券字段梳理](pages/4071876424.md) | `4071876424` | 2026-12-25 02:29:56 | 商品券（单券） > 附录 |
| 563 | [【单券-全场-折扣券】API请求示例](pages/4016756270.md) | `4016756270` | 2025-12-02 13:12:50 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 564 | [【单券-全场-满减券】API请求示例](pages/4016756271.md) | `4016756271` | 2025-12-02 13:13:02 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 565 | [【单券-单品-折扣券】API请求示例](pages/4016756272.md) | `4016756272` | 2025-12-25 11:53:38 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 566 | [【单券-单品-满减券】API请求示例](pages/4016756273.md) | `4016756273` | 2025-12-25 11:54:13 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 567 | [【单券-单品-兑换券】API请求示例](pages/4016756274.md) | `4016756274` | 2025-12-25 11:55:51 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 568 | [产品介绍](pages/4016438787.md) | `4016438787` | 2026-11-26 06:41:03 | 商品券（多次优惠） |
| 569 | [开发指引](pages/4016438816.md) | `4016438816` | 2026-06-10 07:28:08 | 商品券（多次优惠） |
| 570 | [常见问题](pages/4016950439.md) | `4016950439` | 2025-12-23 02:29:27 | 商品券（多次优惠） |
| 571 | [图片上传](pages/4016435731.md) | `4016435731` | 2025-11-07 06:33:45 | 商品券（多次优惠） > API列表 |
| 572 | [创建商品券](pages/4016434630.md) | `4016434630` | 2026-12-25 07:15:45 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 573 | [修改商品券](pages/4016434633.md) | `4016434633` | 2025-11-07 03:42:29 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 574 | [查询商品券](pages/4016434632.md) | `4016434632` | 2025-11-07 03:42:29 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 575 | [失效商品券](pages/4016434631.md) | `4016434631` | 2025-11-07 03:42:29 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 576 | [添加商品券批次组](pages/4016280622.md) | `4016280622` | 2025-11-20 03:00:43 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 577 | [查询商品券批次列表](pages/4016434641.md) | `4016434641` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 578 | [查询商品券指定批次](pages/4016434649.md) | `4016434649` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 579 | [修改商品券批次组](pages/4016280633.md) | `4016280633` | 2025-11-20 03:00:41 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 580 | [修改商品券批次组发放预算](pages/4016280642.md) | `4016280642` | 2025-11-20 03:00:40 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 581 | [批次组批量关联门店](pages/4016280620.md) | `4016280620` | 2025-11-20 03:00:37 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 582 | [批次组批量取消关联门店](pages/4016280629.md) | `4016280629` | 2025-11-20 03:00:33 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 583 | [查询批次关联门店列表](pages/4016434665.md) | `4016434665` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 584 | [预上传券Code](pages/4016434668.md) | `4016434668` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 585 | [向用户发放商品券批次组](pages/4016280664.md) | `4016280664` | 2026-12-18 08:31:55 | 商品券（多次优惠） > API列表 > 商品券发放 |
| 586 | [确认发放用户商品券](pages/4016435562.md) | `4016435562` | 2026-12-18 08:31:45 | 商品券（多次优惠） > API列表 > 商品券发放 |
| 587 | [向用户预发放商品券批次组](pages/4016280670.md) | `4016280670` | 2026-12-02 07:49:33 | 商品券（多次优惠） > API列表 > 商品券发放 > 小程序发券组件 |
| 588 | [调起小程序发券组件](pages/4016435568.md) | `4016435568` | 2025-12-23 08:54:20 | 商品券（多次优惠） > API列表 > 商品券发放 > 小程序发券组件 |
| 589 | [核销用户商品券](pages/4016435636.md) | `4016435636` | 2026-12-18 08:31:52 | 商品券（多次优惠） > API列表 > 商品券核销 |
| 590 | [调起小程序核销组件](pages/4016435640.md) | `4016435640` | 2025-11-07 08:58:05 | 商品券（多次优惠） > API列表 > 商品券核销 |
| 591 | [查询用户商品券详情](pages/4016435702.md) | `4016435702` | 2026-12-18 08:31:49 | 商品券（多次优惠） > API列表 > 商品券查询 |
| 592 | [指定券状态查询用户商品券列表](pages/4016435703.md) | `4016435703` | 2026-12-18 08:31:52 | 商品券（多次优惠） > API列表 > 商品券查询 |
| 593 | [失效用户商品券组](pages/4016280658.md) | `4016280658` | 2026-12-18 08:31:55 | 商品券（多次优惠） > API列表 > 商品券失效与退券 |
| 594 | [退券](pages/4016435674.md) | `4016435674` | 2026-12-18 08:31:48 | 商品券（多次优惠） > API列表 > 商品券失效与退券 |
| 595 | [获取商品券事件通知地址](pages/4016435718.md) | `4016435718` | 2025-11-07 06:32:46 | 商品券（多次优惠） > API列表 > 商品券回调通知 |
| 596 | [设置商品券事件通知地址](pages/4016435719.md) | `4016435719` | 2025-11-07 06:32:46 | 商品券（多次优惠） > API列表 > 商品券回调通知 |
| 597 | [商品券回调通知](pages/4016435717.md) | `4016435717` | 2026-12-18 06:55:49 | 商品券（多次优惠） > API列表 > 商品券回调通知 |
| 598 | [提交图片生成任务](pages/4017327752.md) | `4017327752` | 2026-01-26 03:27:42 | 商品券（多次优惠） > API列表 > 生成商品券头图 |
| 599 | [查询图片生成任务执行结果](pages/4017327753.md) | `4017327753` | 2026-01-26 03:27:42 | 商品券（多次优惠） > API列表 > 生成商品券头图 |
| 600 | [图片生成回调通知](pages/4017327759.md) | `4017327759` | 2026-01-26 03:27:42 | 商品券（多次优惠） > API列表 > 生成商品券头图 |
| 601 | [小程序发券组件开发指引](pages/4016435566.md) | `4016435566` | 2026-11-26 08:24:20 | 商品券（多次优惠） > 附录 |
| 602 | [小程序核销组件开发指引](pages/4016435642.md) | `4016435642` | 2026-04-02 14:46:11 | 商品券（多次优惠） > 附录 |
| 603 | [品牌、服务商、appid关联关系](pages/4018984192.md) | `4018984192` | 2026-03-26 06:44:07 | 商品券（多次优惠） > 附录 |
| 604 | [商品券可核销时间规则说明（coupon_available_period）](pages/4016676012.md) | `4016676012` | 2025-11-25 11:47:16 | 商品券（多次优惠） > 附录 |
| 605 | [商品券客户端消息推送页面](pages/4019005741.md) | `4019005741` | 2026-03-27 06:57:49 | 商品券（多次优惠） > 附录 |
| 606 | [商品券结构及修改说明](pages/4018984437.md) | `4018984437` | 2026-03-27 02:47:05 | 商品券（多次优惠） > 附录 |
| 607 | [品类券头图设计规范](pages/4043213651.md) | `4043213651` | 2026-09-21 09:21:25 | 商品券（多次优惠） > 附录 |
| 608 | [商品券多次优惠字段梳理](pages/4071876469.md) | `4071876469` | 2026-12-25 02:32:16 | 商品券（多次优惠） > 附录 |
| 609 | [【多次优惠-全场-折扣券】API请求示例](pages/4016756283.md) | `4016756283` | 2025-12-04 07:57:31 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 610 | [【多次优惠-全场-满减券】API请求示例](pages/4016756284.md) | `4016756284` | 2025-12-04 07:59:00 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 611 | [【多次优惠-单品-折扣券】API请求示例](pages/4016756285.md) | `4016756285` | 2025-12-04 08:00:48 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 612 | [【多次优惠-单品-满减券】API请求示例](pages/4016756286.md) | `4016756286` | 2025-12-04 08:01:18 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 613 | [【多次优惠-单品-兑换券】API请求示例](pages/4016756287.md) | `4016756287` | 2025-12-04 08:01:50 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 614 | [产品介绍](pages/4016628074.md) | `4016628074` | 2025-11-19 02:54:10 | 品牌门店 |
| 615 | [开发指引](pages/4016628135.md) | `4016628135` | 2026-11-11 03:58:05 | 品牌门店 |
| 616 | [常见问题](pages/4016705104.md) | `4016705104` | 2025-11-27 04:06:48 | 品牌门店 |
| 617 | [创建品牌门店](pages/4015783183.md) | `4015783183` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 618 | [查询品牌门店](pages/4015783153.md) | `4015783153` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 619 | [查询品牌门店列表](pages/4016756674.md) | `4016756674` | 2025-12-16 02:56:33 | 品牌门店 > API列表 |
| 620 | [更新品牌门店](pages/4015783158.md) | `4015783158` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 621 | [删除品牌门店](pages/4015783113.md) | `4015783113` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 622 | [暂停门店营业](pages/4016756671.md) | `4016756671` | 2025-12-16 02:56:33 | 品牌门店 > API列表 |
| 623 | [恢复门店营业](pages/4016756672.md) | `4016756672` | 2025-12-16 02:56:33 | 品牌门店 > API列表 |
| 624 | [品牌经营平台管理品牌门店](pages/4016689827.md) | `4016689827` | 2025-11-25 10:04:14 | 品牌门店 > 附录 |
| 625 | [获得品牌已授权且在生效中的产品权限信息](pages/4017410365.md) | `4017410365` | 2026-01-29 09:12:34 | 品牌服务商授权 > API列表 |
| 626 | [产品介绍](pages/4012072620.md) | `4012072620` | 2024-07-23 08:51:32 | 连锁品牌分账 |
| 627 | [开发接入准备](pages/4012072625.md) | `4012072625` | 2026-05-19 09:30:42 | 连锁品牌分账 |
| 628 | [开发指引](pages/4012072637.md) | `4012072637` | 2026-06-09 09:46:07 | 连锁品牌分账 |
| 629 | [业务示例代码](pages/4015871675.md) | `4015871675` | 2026-06-09 09:46:50 | 连锁品牌分账 |
| 630 | [常见问题](pages/4015981574.md) | `4015981574` | 2026-02-06 03:12:47 | 连锁品牌分账 |
| 631 | [请求分账](pages/4012692975.md) | `4012692975` | 2025-09-29 03:46:37 | 连锁品牌分账 > API列表 |
| 632 | [查询分账结果](pages/4012467002.md) | `4012467002` | 2025-09-29 03:45:52 | 连锁品牌分账 > API列表 |
| 633 | [请求分账回退](pages/4012467097.md) | `4012467097` | 2025-09-29 03:43:29 | 连锁品牌分账 > API列表 |
| 634 | [查询分账回退结果](pages/4012467011.md) | `4012467011` | 2025-09-29 03:43:57 | 连锁品牌分账 > API列表 |
| 635 | [解冻剩余资金](pages/4012467016.md) | `4012467016` | 2025-09-29 03:43:07 | 连锁品牌分账 > API列表 |
| 636 | [查询订单剩余待分金额](pages/4012467021.md) | `4012467021` | 2025-09-29 03:42:34 | 连锁品牌分账 > API列表 |
| 637 | [查询最大分账比例](pages/4012467022.md) | `4012467022` | 2025-09-29 03:42:11 | 连锁品牌分账 > API列表 |
| 638 | [添加分账接收方](pages/4012467100.md) | `4012467100` | 2025-09-29 03:41:51 | 连锁品牌分账 > API列表 |
| 639 | [删除分账接收方](pages/4012467103.md) | `4012467103` | 2025-09-29 02:38:34 | 连锁品牌分账 > API列表 |
| 640 | [分账动账通知](pages/4012075400.md) | `4012075400` | 2025-02-19 03:56:03 | 连锁品牌分账 > API列表 |
| 641 | [申请分账账单](pages/4012715572.md) | `4012715572` | 2025-09-29 02:37:48 | 连锁品牌分账 > API列表 |
| 642 | [下载账单](pages/4012076073.md) | `4012076073` | 2024-10-30 06:42:53 | 连锁品牌分账 > API列表 |
| 643 | [分账失败处理指引](pages/4015504918.md) | `4015504918` | 2025-07-04 03:08:09 | 连锁品牌分账 > 附录 |
| 644 | [清关报关（V2）](pages/4012851220.md) | `4012851220` | 2025-04-25 07:53:42 | 清关报关（V2） |
| 645 | [产品介绍](pages/4012072827.md) | `4012072827` | 2025-08-25 10:00:14 | 消费者投诉2.0 |
| 646 | [开发接入准备](pages/4012072844.md) | `4012072844` | 2026-05-19 09:30:57 | 消费者投诉2.0 |
| 647 | [开发指引](pages/4012072858.md) | `4012072858` | 2026-10-20 03:51:53 | 消费者投诉2.0 |
| 648 | [业务示例代码](pages/4015933338.md) | `4015933338` | 2026-06-09 09:46:01 | 消费者投诉2.0 |
| 649 | [接入易错点](pages/4054257738.md) | `4054257738` | 2026-10-30 14:13:17 | 消费者投诉2.0 |
| 650 | [常见问题](pages/4016111688.md) | `4016111688` | 2026-11-05 09:31:00 | 消费者投诉2.0 |
| 651 | [查询投诉单列表](pages/4012691285.md) | `4012691285` | 2025-09-02 02:28:31 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 652 | [查询投诉单详情](pages/4012691648.md) | `4012691648` | 2025-08-28 02:43:42 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 653 | [查询投诉单协商历史](pages/4012691802.md) | `4012691802` | 2025-08-28 02:43:30 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 654 | [投诉通知回调](pages/4012076174.md) | `4012076174` | 2025-02-19 03:56:03 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 655 | [创建投诉通知回调地址](pages/4012458106.md) | `4012458106` | 2025-08-28 02:43:28 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 656 | [查询投诉通知回调地址](pages/4012459065.md) | `4012459065` | 2025-08-28 02:43:23 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 657 | [更新投诉通知回调地址](pages/4012459287.md) | `4012459287` | 2025-08-28 02:43:25 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 658 | [删除投诉通知回调地址](pages/4012460474.md) | `4012460474` | 2025-08-28 02:43:21 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 659 | [回复用户](pages/4012467213.md) | `4012467213` | 2025-09-01 02:27:29 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 660 | [反馈处理完成](pages/4012467217.md) | `4012467217` | 2025-09-01 02:25:00 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 661 | [更新退款审批结果](pages/4012467218.md) | `4012467218` | 2025-09-01 02:24:26 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 662 | [回复需要即时服务的投诉单](pages/4017151726.md) | `4017151726` | 2026-01-22 08:02:14 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 663 | [图片上传接口](pages/4012467222.md) | `4012467222` | 2025-09-01 02:10:00 | 消费者投诉2.0 > API列表 > 商户反馈图片 |
| 664 | [图片请求接口](pages/4012467223.md) | `4012467223` | 2025-09-02 02:43:19 | 消费者投诉2.0 > API列表 > 商户反馈图片 |
| 665 | [产品介绍](pages/4015792553.md) | `4015792553` | 2025-11-28 08:19:11 | 微信电子发票 |
| 666 | [开发接入准备](pages/4015792554.md) | `4015792554` | 2026-10-20 10:23:12 | 微信电子发票 |
| 667 | [开发指引](pages/4015792556.md) | `4015792556` | 2026-12-24 07:01:07 | 微信电子发票 |
| 668 | [业务示例代码](pages/4016078358.md) | `4016078358` | 2026-12-23 06:38:16 | 微信电子发票 |
| 669 | [常见问题](pages/4016960715.md) | `4016960715` | 2026-08-05 06:11:58 | 微信电子发票 |
| 670 | [获取开通服务商电子发票能力邀请链接](pages/4015941495.md) | `4015941495` | 2026-12-24 09:39:17 | 微信电子发票 > API列表 |
| 671 | [获取邀请开通的商户信息](pages/4015941524.md) | `4015941524` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 672 | [检查子商户开票功能状态](pages/4015792561.md) | `4015792561` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 673 | [创建电子发票卡券模板](pages/4015792562.md) | `4015792562` | 2026-12-07 06:26:29 | 微信电子发票 > API列表 |
| 674 | [配置开发选项](pages/4015792563.md) | `4015792563` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 675 | [获取用户抬头填写链接](pages/4015770776.md) | `4015770776` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 676 | [获取用户填写抬头信息](pages/4015784260.md) | `4015784260` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 677 | [开具通用行业电子发票](pages/4015792574.md) | `4015792574` | 2026-12-02 07:06:06 | 微信电子发票 > API列表 |
| 678 | [开具不动产租赁行业电子发票](pages/4015941740.md) | `4015941740` | 2026-12-02 07:06:04 | 微信电子发票 > API列表 |
| 679 | [开具成品油行业电子发票](pages/4016760559.md) | `4016760559` | 2026-12-02 07:06:06 | 微信电子发票 > API列表 |
| 680 | [开具旅客运输行业电子发票](pages/4025863376.md) | `4025863376` | 2026-12-02 07:06:07 | 微信电子发票 > API列表 |
| 681 | [冲红电子发票](pages/4015792575.md) | `4015792575` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 682 | [查询电子发票](pages/4015792567.md) | `4015792567` | 2026-12-25 07:49:58 | 微信电子发票 > API列表 |
| 683 | [获取发票下载信息](pages/4015792576.md) | `4015792576` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 684 | [下载发票文件](pages/4015792569.md) | `4015792569` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 685 | [用户发票抬头填写完成通知](pages/4015792559.md) | `4015792559` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 686 | [发票开具结果通知](pages/4015792570.md) | `4015792570` | 2026-12-15 07:24:01 | 微信电子发票 > API列表 |
| 687 | [发票插入用户卡包成功通知](pages/4015792578.md) | `4015792578` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 688 | [发票冲红结果通知](pages/4015792571.md) | `4015792571` | 2026-12-15 07:24:01 | 微信电子发票 > API列表 |
| 689 | [发票卡券作废通知](pages/4015792560.md) | `4015792560` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 690 | [成品油单位转换公式](pages/4016730844.md) | `4016730844` | 2026-07-27 06:19:53 | 微信电子发票 > 附录 |
| 691 | [错误信息目录](pages/4071389955.md) | `4071389955` | 2026-12-23 03:18:02 | 微信电子发票 > 附录 |
| 692 | [产品介绍](pages/4012062365.md) | `4012062365` | 2024-10-16 07:11:49 | 特约商户进件 |
| 693 | [开发接入准备](pages/4012062375.md) | `4012062375` | 2026-10-20 10:21:17 | 特约商户进件 |
| 694 | [开发指引](pages/4012062379.md) | `4012062379` | 2026-06-09 09:45:48 | 特约商户进件 |
| 695 | [常见问题](pages/4016058480.md) | `4016058480` | 2026-08-05 06:17:02 | 特约商户进件 |
| 696 | [提交申请单](pages/4012719997.md) | `4012719997` | 2025-03-26 06:58:27 | 特约商户进件 > API列表 |
| 697 | [申请单号查询申请状态](pages/4012697052.md) | `4012697052` | 2025-03-24 04:07:15 | 特约商户进件 > API列表 |
| 698 | [业务申请编号查询申请状态](pages/4012697168.md) | `4012697168` | 2025-03-24 04:07:17 | 特约商户进件 > API列表 |
| 699 | [修改结算账户](pages/4012761102.md) | `4012761102` | 2025-01-22 01:35:52 | 特约商户进件 > API列表 |
| 700 | [查询结算账户](pages/4012761113.md) | `4012761113` | 2025-01-21 03:41:29 | 特约商户进件 > API列表 |
| 701 | [查询结算账户修改申请状态](pages/4012761120.md) | `4012761120` | 2025-01-21 03:41:31 | 特约商户进件 > API列表 |
| 702 | [文件上传](pages/4012760490.md) | `4012760490` | 2026-05-09 07:01:44 | 特约商户进件 > API列表 |
| 703 | [视频上传](pages/4012761084.md) | `4012761084` | 2024-11-18 09:25:56 | 特约商户进件 > API列表 |
| 704 | [产品介绍](pages/4012064820.md) | `4012064820` | 2024-10-24 08:22:24 | 商户开户意愿确认 |
| 705 | [开发接入准备](pages/4012064824.md) | `4012064824` | 2026-10-22 11:09:03 | 商户开户意愿确认 |
| 706 | [开发指引](pages/4012064832.md) | `4012064832` | 2026-10-20 07:56:31 | 商户开户意愿确认 |
| 707 | [常见问题](pages/4016644196.md) | `4016644196` | 2026-01-16 03:48:52 | 商户开户意愿确认 |
| 708 | [提交申请单](pages/4012722388.md) | `4012722388` | 2026-12-25 07:19:17 | 商户开户意愿确认 > API列表 |
| 709 | [撤销申请单](pages/4012697627.md) | `4012697627` | 2024-12-04 02:03:31 | 商户开户意愿确认 > API列表 |
| 710 | [查询申请单审核结果](pages/4012697715.md) | `4012697715` | 2024-11-04 07:59:30 | 商户开户意愿确认 > API列表 |
| 711 | [获取商户开户意愿确认状态](pages/4012467549.md) | `4012467549` | 2024-10-24 09:20:46 | 商户开户意愿确认 > API列表 |
| 712 | [图片上传](pages/4012760509.md) | `4012760509` | 2024-11-18 09:25:43 | 商户开户意愿确认 > API列表 |
| 713 | [产品介绍](pages/4016022264.md) | `4016022264` | 2025-09-17 04:03:07 | 合作伙伴订阅 |
| 714 | [开发指引](pages/4016022266.md) | `4016022266` | 2025-09-16 03:35:57 | 合作伙伴订阅 |
| 715 | [常见问题](pages/4016550707.md) | `4016550707` | 2026-08-05 06:17:27 | 合作伙伴订阅 |
| 716 | [产品介绍](pages/4012165270.md) | `4012165270` | 2026-10-20 08:13:40 | 商户被管控能力及原因查询 |
| 717 | [查询子商户管控情况](pages/4012803072.md) | `4012803072` | 2026-11-30 09:27:52 | 商户被管控能力及原因查询 > API列表 |
| 718 | [产品介绍](pages/4012064898.md) | `4012064898` | 2026-05-25 07:06:33 | 不活跃商户身份核实 |
| 719 | [开发接入准备](pages/4012064902.md) | `4012064902` | 2026-05-19 09:33:57 | 不活跃商户身份核实 |
| 720 | [开发指引](pages/4012064909.md) | `4012064909` | 2026-06-09 09:45:41 | 不活跃商户身份核实 |
| 721 | [常见问题](pages/4012064915.md) | `4012064915` | 2024-07-24 08:05:05 | 不活跃商户身份核实 |
| 722 | [发起不活跃商户身份核实](pages/4012471357.md) | `4012471357` | 2025-08-08 07:33:04 | 不活跃商户身份核实 > API列表 |
| 723 | [查询不活跃商户身份核实结果](pages/4012471359.md) | `4012471359` | 2025-08-08 08:00:48 | 不活跃商户身份核实 > API列表 |
| 724 | [关键概念](pages/4012064904.md) | `4012064904` | 2024-10-25 02:37:34 | 不活跃商户身份核实 > 附录 |
| 725 | [产品介绍](pages/4012064844.md) | `4012064844` | 2026-03-10 07:23:55 | 商户平台处置通知（下线中） |
| 726 | [开发接入准备](pages/4012064851.md) | `4012064851` | 2026-05-19 09:33:15 | 商户平台处置通知（下线中） |
| 727 | [开发指引](pages/4012064853.md) | `4012064853` | 2026-10-20 08:03:31 | 商户平台处置通知（下线中） |
| 728 | [业务示例代码](pages/4015949382.md) | `4015949382` | 2025-09-03 03:01:42 | 商户平台处置通知（下线中） |
| 729 | [查询商户违规通知回调地址](pages/4012471327.md) | `4012471327` | 2025-08-28 09:27:26 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 730 | [修改商户违规通知回调地址](pages/4012471330.md) | `4012471330` | 2026-11-30 02:50:55 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 731 | [创建商户违规通知回调地址](pages/4012471333.md) | `4012471333` | 2026-11-30 02:50:56 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 732 | [删除商户违规通知回调地址](pages/4012471334.md) | `4012471334` | 2025-08-28 09:27:05 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 733 | [商户平台处置记录回调通知](pages/4012079216.md) | `4012079216` | 2025-02-19 03:56:03 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 734 | [证书密钥概览](pages/4025464285.md) | `4025464285` | 2026-07-21 04:03:55 | 证书密钥概览 |
| 735 | [产品介绍](pages/4057926576.md) | `4057926576` | 2026-11-09 10:05:28 | 商户API证书 |
| 736 | [常见问题](pages/4058384718.md) | `4058384718` | 2026-11-10 03:03:30 | 商户API证书 |
| 737 | [产品介绍](pages/4012925323.md) | `4012925323` | 2026-05-20 03:21:30 | 微信支付公钥 |
| 738 | [接入易错点](pages/4054257740.md) | `4054257740` | 2026-10-30 13:18:21 | 微信支付公钥 |
| 739 | [常见问题](pages/4013038589.md) | `4013038589` | 2025-03-04 07:15:22 | 微信支付公钥 |
| 740 | [商户签名验签／加解密测试](pages/4015139289.md) | `4015139289` | 2026-04-08 03:50:21 | 微信支付公钥 > API列表 |
| 741 | [回调接口](pages/4019605946.md) | `4019605946` | 2026-04-10 08:15:23 | 微信支付公钥 > API列表 |
| 742 | [如何从平台证书切换成微信支付公钥](pages/4012925289.md) | `4012925289` | 2024-12-12 02:59:29 | 微信支付公钥 > 附录 |
| 743 | [如何从微信支付公钥切换成平台证书](pages/4015419376.md) | `4015419376` | 2026-03-17 09:45:27 | 微信支付公钥 > 附录 |
| 744 | [产品介绍](pages/4012073044.md) | `4012073044` | 2026-05-21 07:25:38 | 平台证书 |
| 745 | [接入易错点](pages/4054257739.md) | `4054257739` | 2026-11-05 08:10:05 | 平台证书 |
| 746 | [常见问题](pages/4012073263.md) | `4012073263` | 2024-11-29 09:45:35 | 平台证书 |
| 747 | [下载平台证书](pages/4012715700.md) | `4012715700` | 2024-10-15 08:45:31 | 平台证书 > API列表 |
| 748 | [平台证书更换操作指引](pages/4012073146.md) | `4012073146` | 2024-12-04 06:35:09 | 平台证书 > 附录 |
| 749 | [产品介绍](pages/4057926638.md) | `4057926638` | 2026-11-09 10:05:53 | APIv3密钥 |
| 750 | [产品介绍](pages/4012086891.md) | `4012086891` | 2026-10-20 10:21:01 | 平台收付通-电商交易解决方案 |
| 751 | [开发接入准备](pages/4012086921.md) | `4012086921` | 2026-10-20 10:20:57 | 平台收付通-电商交易解决方案 |
| 752 | [消费者投诉2.0](pages/4016312079.md) | `4016312079` | 2026-07-16 03:40:54 | 平台收付通-电商交易解决方案 |
| 753 | [开发指引](pages/4012087137.md) | `4012087137` | 2026-06-16 07:46:00 | 平台收付通-电商交易解决方案 > 商户进件 |
| 754 | [常见问题](pages/4012525423.md) | `4012525423` | 2026-05-26 08:53:06 | 平台收付通-电商交易解决方案 > 商户进件 |
| 755 | [提交申请单](pages/4012713017.md) | `4012713017` | 2025-02-28 12:07:34 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 756 | [通过业务申请编号查询申请状态](pages/4012691376.md) | `4012691376` | 2026-12-25 06:31:10 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 757 | [通过申请单ID查询申请状态](pages/4012691469.md) | `4012691469` | 2026-12-25 06:31:10 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 758 | [撤销申请单-使用业务申请编号](pages/4015616721.md) | `4015616721` | 2026-11-30 08:12:33 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 759 | [撤销申请单-使用申请单号](pages/4015616720.md) | `4015616720` | 2026-11-30 08:12:33 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 760 | [修改结算账户](pages/4012761138.md) | `4012761138` | 2026-01-14 06:27:19 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 761 | [查询结算账户](pages/4012761142.md) | `4012761142` | 2026-01-14 06:27:41 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 762 | [查询结算账户修改申请状态](pages/4012761169.md) | `4012761169` | 2025-01-21 03:41:31 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 763 | [文件上传](pages/4012760432.md) | `4012760432` | 2026-05-09 07:02:14 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 764 | [产品介绍](pages/4018153750.md) | `4018153750` | 2026-06-11 07:25:17 | 平台收付通-电商交易解决方案 > 商户注销 |
| 765 | [商户注销资格校验](pages/4016420099.md) | `4016420099` | 2025-11-05 09:41:04 | 平台收付通-电商交易解决方案 > 商户注销 > 注销预校验 > API列表 |
| 766 | [提交注销提现申请](pages/4013892756.md) | `4013892756` | 2026-12-24 08:18:15 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 767 | [商户申请单号查询申请单状态](pages/4013892759.md) | `4013892759` | 2026-12-25 04:03:24 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 768 | [微信支付申请单号查询申请单状态](pages/4013892765.md) | `4013892765` | 2026-12-25 04:05:03 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 769 | [常见问题](pages/4015943239.md) | `4015943239` | 2025-11-07 06:48:10 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） |
| 770 | [提交注销申请单](pages/4012476217.md) | `4012476217` | 2026-12-24 10:33:38 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 771 | [查询注销单状态](pages/4012476223.md) | `4012476223` | 2024-11-05 02:04:20 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 772 | [图片上传](pages/4012691710.md) | `4012691710` | 2024-11-05 02:05:52 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 图片上传 |
| 773 | [提交已注销商户号可用余额提现申请单](pages/4012488950.md) | `4012488950` | 2026-12-23 03:39:16 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 774 | [商户提现申请单号查询提现申请单状态](pages/4012476164.md) | `4012476164` | 2024-11-05 02:15:27 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 775 | [微信支付提现申请单号查询提现申请单状态](pages/4012778400.md) | `4012778400` | 2024-11-05 02:16:19 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 776 | [查询指定主体子商户列表](pages/4033742105.md) | `4033742105` | 2026-08-19 02:04:07 | 平台收付通-电商交易解决方案 > 商户注销 > 商户查询 > API列表 |
| 777 | [开发指引](pages/4012088031.md) | `4012088031` | 2026-06-10 07:28:44 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 778 | [常见问题](pages/4012525474.md) | `4012525474` | 2026-05-09 08:54:23 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 779 | [APP下单](pages/4012714669.md) | `4012714669` | 2026-12-25 02:40:06 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 780 | [APP调起支付](pages/4012090168.md) | `4012090168` | 2025-02-20 03:00:52 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 781 | [JSAPI下单](pages/4012714678.md) | `4012714678` | 2026-12-25 02:45:39 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 782 | [JSAPI调起支付](pages/4012090156.md) | `4012090156` | 2025-02-26 07:08:25 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 783 | [Native下单](pages/4012714902.md) | `4012714902` | 2026-12-25 02:44:50 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 784 | [Native调起支付](pages/4012090180.md) | `4012090180` | 2025-03-21 07:41:33 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 785 | [小程序下单](pages/4012714911.md) | `4012714911` | 2026-12-25 02:45:39 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 786 | [小程序调起支付](pages/4012090181.md) | `4012090181` | 2025-02-26 07:10:30 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 787 | [H5下单](pages/4012714759.md) | `4012714759` | 2026-12-25 02:46:19 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 788 | [H5调起支付](pages/4012090177.md) | `4012090177` | 2024-12-23 02:14:31 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 789 | [微信支付订单号查询订单](pages/4012760565.md) | `4012760565` | 2025-04-07 01:51:41 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 790 | [微信支付商户订单号查询订单](pages/4012760568.md) | `4012760568` | 2025-04-07 01:51:51 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 791 | [关闭订单](pages/4012760574.md) | `4012760574` | 2025-04-07 01:51:49 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 792 | [支付结果通知](pages/4012090195.md) | `4012090195` | 2025-04-07 01:52:18 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 793 | [开发指引](pages/4012089542.md) | `4012089542` | 2026-06-10 07:28:43 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 794 | [常见问题](pages/4012525491.md) | `4012525491` | 2026-05-09 08:54:07 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 795 | [合单下单-JSAPI](pages/4012760615.md) | `4012760615` | 2026-12-25 02:38:01 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 796 | [JSAPI调起支付](pages/4012090843.md) | `4012090843` | 2025-02-19 03:55:15 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 797 | [合单下单-APP](pages/4012760622.md) | `4012760622` | 2026-12-25 07:10:32 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 798 | [APP调起支付](pages/4012090949.md) | `4012090949` | 2025-03-28 10:57:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 799 | [合单下单-H5](pages/4012760626.md) | `4012760626` | 2026-12-25 02:36:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 800 | [H5调起支付](pages/4012091014.md) | `4012091014` | 2024-10-28 02:58:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 801 | [合单下单-NATIVE](pages/4012760629.md) | `4012760629` | 2026-12-25 02:16:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 802 | [Native调起支付](pages/4012091224.md) | `4012091224` | 2024-10-28 02:54:47 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 803 | [合单下单-小程序](pages/4012760633.md) | `4012760633` | 2026-12-25 02:38:01 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
| 804 | [小程序调起支付](pages/4012091236.md) | `4012091236` | 2025-02-18 11:41:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
| 805 | [合单查询订单](pages/4012761049.md) | `4012761049` | 2024-10-24 07:08:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 806 | [合单关闭订单](pages/4012761093.md) | `4012761093` | 2024-10-24 07:09:52 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 807 | [支付通知](pages/4012237246.md) | `4012237246` | 2024-11-18 09:25:58 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 808 | [开发指引](pages/4012087888.md) | `4012087888` | 2026-06-10 07:27:51 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 809 | [业务示例代码](pages/4015870957.md) | `4015870957` | 2026-06-09 09:46:47 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 810 | [常见问题](pages/4012525463.md) | `4012525463` | 2026-05-21 07:43:02 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 811 | [请求分账](pages/4012691594.md) | `4012691594` | 2025-09-29 06:45:52 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 812 | [查询分账结果](pages/4012477734.md) | `4012477734` | 2025-09-29 02:09:30 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 813 | [请求分账回退](pages/4012477737.md) | `4012477737` | 2025-09-29 02:06:15 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 814 | [查询分账回退结果](pages/4012477740.md) | `4012477740` | 2025-09-29 02:04:34 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 815 | [解冻剩余资金](pages/4012477745.md) | `4012477745` | 2025-09-29 02:03:23 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 816 | [查询订单剩余待分金额](pages/4012477751.md) | `4012477751` | 2025-09-29 02:02:25 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 817 | [添加分账接收方](pages/4012477758.md) | `4012477758` | 2025-09-29 02:01:53 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 818 | [删除分账接收方](pages/4012477759.md) | `4012477759` | 2025-09-29 02:00:58 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 819 | [分账动账通知](pages/4012116672.md) | `4012116672` | 2025-02-19 03:56:03 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 820 | [分账失败处理指引](pages/4015504955.md) | `4015504955` | 2025-07-04 03:08:08 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > 附录 |
| 821 | [业务示例代码](pages/4015593692.md) | `4015593692` | 2026-06-10 07:27:50 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 |
| 822 | [常见问题](pages/4015942503.md) | `4015942503` | 2026-01-22 06:48:53 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 |
| 823 | [请求补差](pages/4012477631.md) | `4012477631` | 2024-11-04 11:30:10 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 824 | [请求补差回退](pages/4012477636.md) | `4012477636` | 2026-12-24 10:32:04 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 825 | [取消补差](pages/4012477639.md) | `4012477639` | 2024-10-24 08:47:04 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 826 | [业务示例代码](pages/4015217874.md) | `4015217874` | 2026-06-10 07:27:49 | 平台收付通-电商交易解决方案 > 交易退款 |
| 827 | [申请退款](pages/4012476892.md) | `4012476892` | 2024-11-04 11:33:40 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 828 | [查询单笔退款（按微信支付退款单号）](pages/4012476908.md) | `4012476908` | 2024-11-04 11:36:44 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 829 | [查询单笔退款（按商户退款单号）](pages/4012476911.md) | `4012476911` | 2024-11-04 11:36:11 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 830 | [退款结果通知](pages/4012124635.md) | `4012124635` | 2024-11-18 09:25:58 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 831 | [查询垫付回补结果](pages/4012476916.md) | `4012476916` | 2024-11-04 11:40:17 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 832 | [垫付退款回补](pages/4012476927.md) | `4012476927` | 2024-11-04 11:41:31 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 833 | [发起异常退款](pages/4015181616.md) | `4015181616` | 2025-06-06 08:23:46 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 834 | [开发集成接入用例](pages/4061594120.md) | `4061594120` | 2026-12-01 08:47:17 | 平台收付通-电商交易解决方案 > 交易退款 > 附录 |
| 835 | [常见问题](pages/4016644075.md) | `4016644075` | 2025-11-21 03:07:14 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 |
| 836 | [查询二级商户账户实时余额](pages/4012476690.md) | `4012476690` | 2024-11-04 11:47:34 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 837 | [查询二级商户账户日终余额](pages/4012476693.md) | `4012476693` | 2024-11-04 11:47:25 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 838 | [查询平台账户实时余额](pages/4012476700.md) | `4012476700` | 2024-11-04 11:46:09 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 839 | [查询平台账户日终余额](pages/4012476702.md) | `4012476702` | 2024-11-04 11:46:15 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 840 | [业务示例代码](pages/4019899593.md) | `4019899593` | 2026-06-10 07:27:45 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 |
| 841 | [常见问题](pages/4014075940.md) | `4014075940` | 2026-06-29 01:57:55 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 |
| 842 | [二级商户预约提现](pages/4012476652.md) | `4012476652` | 2024-12-19 07:33:30 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 843 | [二级商户查询预约提现状态（根据商户预约提现单号查询）](pages/4012476656.md) | `4012476656` | 2024-12-19 07:33:26 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 844 | [二级商户查询预约提现状态（根据微信支付预约提现单号查询）](pages/4012476665.md) | `4012476665` | 2024-12-19 07:33:24 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 845 | [平台预约提现](pages/4012476670.md) | `4012476670` | 2024-12-19 07:33:21 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 846 | [平台查询预约提现状态（根据商户预约提现单号查询）](pages/4012476672.md) | `4012476672` | 2024-12-19 07:33:18 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 847 | [平台查询预约提现状态（根据微信支付预约提现单号查询）](pages/4012476674.md) | `4012476674` | 2024-12-19 07:33:16 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 848 | [二级商户按日终余额预约提现](pages/4013328143.md) | `4013328143` | 2024-12-19 08:08:05 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 849 | [查询二级商户按日终余额预约提现状态](pages/4013328163.md) | `4013328163` | 2024-12-19 08:08:05 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 850 | [按日下载提现异常文件](pages/4012476678.md) | `4012476678` | 2024-12-19 07:11:13 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 851 | [商户提现状态变更通知](pages/4013049135.md) | `4013049135` | 2026-12-15 07:23:32 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 852 | [业务示例代码](pages/4016062108.md) | `4016062108` | 2025-12-04 01:55:05 | 平台收付通-电商交易解决方案 > 账单下载 |
| 853 | [申请交易账单](pages/4012760667.md) | `4012760667` | 2025-04-07 01:51:03 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 854 | [申请资金账单](pages/4012760672.md) | `4012760672` | 2025-04-07 01:50:55 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 855 | [申请分账账单](pages/4012761131.md) | `4012761131` | 2025-01-20 08:06:16 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 856 | [下载账单](pages/4012124894.md) | `4012124894` | 2025-04-16 09:44:14 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 857 | [申请二级商户资金账单](pages/4012760697.md) | `4012760697` | 2024-10-23 08:14:36 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 858 | [下载单个子商户/二级商户资金账单](pages/4014314390.md) | `4014314390` | 2025-04-16 03:21:56 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 859 | [开发集成接入用例](pages/4061594121.md) | `4061594121` | 2026-12-01 08:47:17 | 平台收付通-电商交易解决方案 > 账单下载 > 附录 |
| 860 | [业务示例代码](pages/4015593257.md) | `4015593257` | 2026-06-10 07:27:44 | 平台收付通-电商交易解决方案 > 跨境付款 |
| 861 | [查询订单剩余可出境余额](pages/4012476109.md) | `4012476109` | 2024-11-05 02:17:34 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 862 | [申请资金出境](pages/4012476113.md) | `4012476113` | 2026-12-24 10:35:52 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 863 | [查询出境结果](pages/4012476127.md) | `4012476127` | 2024-11-05 02:23:59 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 864 | [获取购付汇账单文件下载链接](pages/4012476132.md) | `4012476132` | 2024-11-05 02:32:27 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 865 | [提交申请单](pages/4014090649.md) | `4014090649` | 2026-12-24 08:24:20 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 866 | [撤销申请单](pages/4014090672.md) | `4014090672` | 2025-03-31 06:45:49 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 867 | [查询申请单状态-使用业务单号](pages/4014090667.md) | `4014090667` | 2025-03-31 06:45:50 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 868 | [查询申请单状态-使用申请单号](pages/4014090655.md) | `4014090655` | 2025-03-31 06:45:51 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 869 | [APIv3概述](pages/4012081673.md) | `4012081673` | 2024-11-21 08:19:57 | Optional > 开发须知 |
| 870 | [总述-APIv3如何签名和验签](pages/4012365870.md) | `4012365870` | 2024-11-21 10:50:08 | Optional > 开发须知 |
| 871 | [基本规则](pages/4012081726.md) | `4012081726` | 2024-07-25 02:06:07 | Optional > 开发须知 > 接口规则说明 |
| 872 | [HTTP状态码](pages/4012081727.md) | `4012081727` | 2024-07-25 02:07:36 | Optional > 开发须知 > 接口规则说明 |
| 873 | [开发必要参数说明](pages/4013080340.md) | `4013080340` | 2026-10-13 03:52:59 | Optional > 开发须知 > 开发参数申请和配置 |
| 874 | [mchid与appid申请](pages/4012081990.md) | `4012081990` | 2025-10-28 03:00:48 | Optional > 开发须知 > 开发参数申请和配置 |
| 875 | [管理商户号绑定的APPID账号](pages/4016329059.md) | `4016329059` | 2026-11-20 02:33:32 | Optional > 开发须知 > 开发参数申请和配置 |
| 876 | [管理经营场景](pages/4058535594.md) | `4058535594` | 2026-12-25 02:32:04 | Optional > 开发须知 > 开发参数申请和配置 |
| 877 | [配置APIv3密钥](pages/4012081991.md) | `4012081991` | 2025-10-28 03:00:48 | Optional > 开发须知 > 开发参数申请和配置 |
| 878 | [品牌经营API开发必要参数说明](pages/4015981654.md) | `4015981654` | 2025-12-15 01:50:19 | Optional > 开发须知 > 开发参数申请和配置 |
| 879 | [平台员工权限管理](pages/4013080349.md) | `4013080349` | 2025-09-19 01:36:32 | Optional > 开发须知 > 开发参数申请和配置 |
| 880 | [申请商户API证书](pages/4012081992.md) | `4012081992` | 2025-10-28 03:01:36 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 881 | [如何更换商户API证书？](pages/4013058943.md) | `4013058943` | 2024-11-20 03:18:41 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 882 | [请求参数里带Path参数（路径参数），如何计算签名](pages/4012365862.md) | `4012365862` | 2025-02-18 08:09:32 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 883 | [请求参数里带Body参数(包体参数），如何计算签名](pages/4012365864.md) | `4012365864` | 2025-02-18 09:53:43 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 884 | [请求参数里有Query（查询参数），如何计算签名](pages/4012365865.md) | `4012365865` | 2025-02-18 09:53:41 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 885 | [图片上传接口，如何计算签名](pages/4012365863.md) | `4012365863` | 2025-03-25 03:03:49 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 886 | [APP调起支付签名](pages/4012365868.md) | `4012365868` | 2025-03-26 09:28:08 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 887 | [JSAPI调起支付签名](pages/4012365867.md) | `4012365867` | 2025-03-26 09:28:07 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 888 | [小程序调起支付签名](pages/4012365869.md) | `4012365869` | 2025-03-26 09:28:05 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 889 | [如何使用微信支付公钥验签](pages/4013059017.md) | `4013059017` | 2024-11-20 06:55:05 | Optional > 开发须知 > 如何验签 |
| 890 | [如何使用平台证书验签名](pages/4013059030.md) | `4013059030` | 2024-11-29 09:43:48 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 891 | [如何使用签名/验签工具](pages/4012365880.md) | `4012365880` | 2024-12-27 04:05:13 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 892 | [如何使用微信支付公钥加密敏感字段](pages/4013059044.md) | `4013059044` | 2025-03-19 08:49:11 | Optional > 开发须知 > 如何加解密敏感字段 |
| 893 | [如何使用平台证书加密敏感字段](pages/4013059053.md) | `4013059053` | 2025-03-19 08:49:03 | Optional > 开发须知 > 如何加解密敏感字段 |
| 894 | [如何使用API证书解密敏感字段](pages/4013059060.md) | `4013059060` | 2024-11-20 03:29:55 | Optional > 开发须知 > 如何加解密敏感字段 |
| 895 | [如何解密回调报文和平台证书](pages/4012082320.md) | `4012082320` | 2024-11-29 08:22:52 | Optional > 开发须知 > 如何解密微信支付回调报文 |
| 896 | [报错：HTTP header缺少微信支付平台证书序列号(Wechatpay-Serial)](pages/4012365874.md) | `4012365874` | 2024-11-19 09:07:14 | Optional > 开发须知 > 常见问题 |
| 897 | [报错：Http头Authorization值格式错误，请参考《微信支付商户REST API签名规则》或者“Authorization不合法”](pages/4012365872.md) | `4012365872` | 2026-01-23 03:31:55 | Optional > 开发须知 > 常见问题 |
| 898 | [报错：商户证书序列号有误。请使用签名私钥匹配的证书序列号](pages/4012365873.md) | `4012365873` | 2024-12-12 03:12:16 | Optional > 开发须知 > 常见问题 |
| 899 | [报错：状态码401或者“错误的签名，验签失败”或者“签名错误，请检查后再试”](pages/4012365875.md) | `4012365875` | 2024-12-12 03:12:14 | Optional > 开发须知 > 常见问题 |
| 900 | [调起支付报错：支付验证签名失败](pages/4012365876.md) | `4012365876` | 2025-03-26 09:28:04 | Optional > 开发须知 > 常见问题 |
| 901 | [使用Java加载密钥时，抛出异常InvalidKeyException: Illegal key size](pages/4013059103.md) | `4013059103` | 2024-11-20 03:37:11 | Optional > 开发须知 > 常见问题 |
| 902 | [使用Java解密时，抛出异常AEADBadTagException: Tag mismatch](pages/4013059153.md) | `4013059153` | 2024-11-20 03:38:02 | Optional > 开发须知 > 常见问题 |
| 903 | [请求返回{"code":"PARAM_ERROR","message":"平台证书序列号Wechatpay-Serial错误"}](pages/4013059161.md) | `4013059161` | 2024-11-20 03:38:49 | Optional > 开发须知 > 常见问题 |
| 904 | [为什么微信支付的回调缺少签名的几个HTTP头？](pages/4013059166.md) | `4013059166` | 2024-11-20 03:39:20 | Optional > 开发须知 > 常见问题 |
| 905 | [如何在程序中加载商户API证书私钥](pages/4013059175.md) | `4013059175` | 2025-12-25 06:37:41 | Optional > 开发须知 > 常见问题 |
| 906 | [为什么请求返回401 Unauthorized？](pages/4012082324.md) | `4012082324` | 2024-11-25 08:53:06 | Optional > 开发须知 > 常见问题 |
| 907 | [验证微信支付响应的签名报错：签名验证失败](pages/4016241895.md) | `4016241895` | 2025-10-14 06:39:36 | Optional > 开发须知 > 常见问题 |
| 908 | [调用接口报错：“平台私钥解密失败”](pages/4016913182.md) | `4016913182` | 2025-12-19 02:59:24 | Optional > 开发须知 > 常见问题 |
| 909 | [跨城冗灾升级指引](pages/4012082567.md) | `4012082567` | 2025-03-21 07:37:49 | Optional > 最佳实践 |
| 910 | [支付回调和查单实现指引](pages/4012082568.md) | `4012082568` | 2026-10-13 09:08:37 | Optional > 最佳实践 |
| 911 | [专线商户Notify升级指引](pages/4012082569.md) | `4012082569` | 2024-07-25 03:04:49 | Optional > 最佳实践 |
| 912 | [回调通知注意事项](pages/4012082570.md) | `4012082570` | 2024-07-25 03:04:49 | Optional > 最佳实践 |
| 913 | [最佳安全实践](pages/4012082456.md) | `4012082456` | 2024-11-27 09:15:00 | Optional > 最佳实践 > API安全最佳实践 |
| 914 | [安全漏洞checklist](pages/4013059657.md) | `4013059657` | 2024-11-27 09:14:52 | Optional > 最佳实践 > API安全最佳实践 |
| 915 | [系统漏洞检测及修复](pages/4013059668.md) | `4013059668` | 2025-03-21 07:40:38 | Optional > 最佳实践 > API安全最佳实践 |
| 916 | [Web漏洞检测及修复](pages/4013059740.md) | `4013059740` | 2025-03-21 08:53:52 | Optional > 最佳实践 > API安全最佳实践 |
| 917 | [最新安全漏洞及修复](pages/4013059970.md) | `4013059970` | 2024-11-27 09:14:33 | Optional > 最佳实践 > API安全最佳实践 |
| 918 | [密钥泄漏修复指引](pages/4012082455.md) | `4012082455` | 2024-12-24 01:54:38 | Optional > 最佳实践 > API安全最佳实践 |
| 919 | [国家商用密码简介](pages/4012082627.md) | `4012082627` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 920 | [获取国家商用密码证书和密钥](pages/4012082628.md) | `4012082628` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 921 | [APIv3接口使用国家商用密码指引](pages/4012082629.md) | `4012082629` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 922 | [开户银行全称对照表](pages/4012082812.md) | `4012082812` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 923 | [开户银行对照表](pages/4012082813.md) | `4012082813` | 2025-02-19 07:30:19 | Optional > 对照表 |
| 924 | [银行类型对照表](pages/4012082814.md) | `4012082814` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 925 | [省市区编号对照表](pages/4012082815.md) | `4012082815` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 926 | [优惠费率活动对照表](pages/4012082816.md) | `4012082816` | 2024-12-26 08:48:22 | Optional > 对照表 |
| 927 | [跨境电商二级商户费率对照表](pages/4012082817.md) | `4012082817` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 928 | [商户行业编码](pages/4012082818.md) | `4012082818` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 929 | [特殊行业ID对照表](pages/4012082819.md) | `4012082819` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 930 | [接入模式](pages/4012081931.md) | `4012081931` | 2026-06-01 06:16:40 | Optional > 名词表 |
| 931 | [支付产品](pages/4012081932.md) | `4012081932` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 932 | [业务平台](pages/4012081933.md) | `4012081933` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 933 | [业务系统](pages/4012081934.md) | `4012081934` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 934 | [参数说明](pages/4012081935.md) | `4012081935` | 2026-10-13 09:47:01 | Optional > 名词表 |
| 935 | [常见问题](pages/4016183684.md) | `4016183684` | 2026-08-05 06:15:10 | Optional > 名词表 |
| 936 | [微信支付链路界面与交互规范](pages/4020527499.md) | `4020527499` | 2026-05-19 02:15:32 | Optional > 服务运营规范 |
| 937 | [Postman调试工具](pages/4012083114.md) | `4012083114` | 2024-11-29 09:45:15 | Optional > 开发工具 |
| 938 | [平台证书下载工具](pages/4012083115.md) | `4012083115` | 2024-11-27 09:13:57 | Optional > 开发工具 |
| 939 | [验签工具](pages/4012083116.md) | `4012083116` | 2025-01-03 07:02:48 | Optional > 开发工具 |
| 940 | [产品介绍](pages/4012083118.md) | `4012083118` | 2025-03-21 07:39:41 | Optional > 网络云排查 |
| 941 | [网络问题排查指南](pages/4012083119.md) | `4012083119` | 2025-03-21 07:39:03 | Optional > 网络云排查 |
| 942 | [常见问题](pages/4012083120.md) | `4012083120` | 2024-07-25 03:43:58 | Optional > 网络云排查 |
| 943 | [产品介绍](pages/4012083122.md) | `4012083122` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 944 | [诊断链接绑定指引](pages/4012083123.md) | `4012083123` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 945 | [安全联系人设置指引](pages/4012083124.md) | `4012083124` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 946 | [SDK概述](pages/4012083109.md) | `4012083109` | 2026-04-24 09:22:07 | Optional > SDK |
| 947 | [使用 Java SDK](pages/4012083111.md) | `4012083111` | 2025-05-29 03:32:06 | Optional > SDK |
| 948 | [使用 PHP SDK](pages/4012083112.md) | `4012083112` | 2025-05-29 03:32:04 | Optional > SDK |
| 949 | [使用 Go SDK](pages/4012083113.md) | `4012083113` | 2025-05-29 03:36:58 | Optional > SDK |

</details>