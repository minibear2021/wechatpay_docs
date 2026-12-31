# 微信支付文档更新报告 - 合作伙伴

**文档类型**: 合作伙伴 (partner)
**生成时间**: 20261231_073134
**文档总数**: 951
**数据来源**: https://pay.weixin.qq.com/doc/v3/partner/llms.txt

## 变更概览

- 新增: 2 个页面
- 删除: 0 个页面
- 修改: 72 个页面
- 成功拉取: 74 个页面
- 拉取失败: 0 个页面
- llms.txt 变更: 是

## llms.txt 变更

```diff
--- llms_old.txt
+++ llms.txt
@@ -1,4 +1,4 @@
->更新时间：2026.12.29
+>更新时间：2026.12.31
 
 # 微信支付合作伙伴平台文档中心
 
@@ -1017,6 +1017,10 @@
 - [商户平台处置记录回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012079216.md)
 ## 证书密钥概览
 - [证书密钥概览](https://pay.weixin.qq.com/doc/v3/partner/4025464285.md)
+## 业务IP白名单配置指引
+- [业务IP白名单配置指引](https://pay.weixin.qq.com/doc/v3/partner/4071998709.md)
+## 商户安全加固指引
+- [商户安全加固指引](https://pay.weixin.qq.com/doc/v3/partner/4072060035.md)
 ## 商户API证书
 - [产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4057926576.md)
 - [常见问题](https://pay.weixin.qq.com/doc/v3/partner/4058384718.md)
```

## 新增页面

### 业务IP白名单配置指引
- ID: `4071998709`
- 路径: 业务IP白名单配置指引
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071998709.md
- 更新时间: 2026-12-30 08:34:39
- 本地文件: `pages/4071998709.md`

### 商户安全加固指引
- ID: `4072060035`
- 路径: 商户安全加固指引
- URL: https://pay.weixin.qq.com/doc/v3/partner/4072060035.md
- 更新时间: 2026-12-31 03:45:10
- 本地文件: `pages/4072060035.md`

## 修改页面

### 申请退款
- ID: `4012739034`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012739034.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4012739034.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（按商户退款单号）
- ID: `4012739043`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012739043.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012739043.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013335389`
- 路径: JSAPI支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013335389.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013335389.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 申请退款
- ID: `4013080238`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080238.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4013080238.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（按商户退款单号）
- ID: `4013080239`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080239.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013080239.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013080240`
- 路径: APP支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080240.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013080240.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 申请退款
- ID: `4012759673`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759673.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4012759673.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012759680`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759680.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012759680.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013351901`
- 路径: H5支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013351901.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013351901.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 申请退款
- ID: `4012759727`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759727.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4012759727.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012759733`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759733.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012759733.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013352066`
- 路径: Native支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013352066.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013352066.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 申请退款
- ID: `4012760121`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760121.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4012760121.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012760128`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760128.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012760128.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013352278`
- 路径: 小程序支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013352278.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013352278.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### JSAPI合单下单
- ID: `4012757938`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012757938.md
- 更新时间变更: 2026-12-25 02:51:45 -> 2026-12-30 03:28:57
- 本地文件: `pages/4012757938.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 用户在服务商或子商户前端网页选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166844.md)的预支付交易会话标识(prepay_id)。
 
@@ -36,7 +36,7 @@
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
-| sub_orders | array[UnionSubOrder] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 此处请填写服务商(合单发起方)的商户号 `combine_mchid` |
 | sub_orders.attach | string(128) | true | 【商户数据包】服务商在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的服务商自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462164.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462175.md)均会将此字段返回给服务商，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
```

### 关闭合单订单
- ID: `4013462171`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462171.md
- 更新时间变更: 2025-01-16 08:23:11 -> 2026-12-30 03:29:59
- 本地文件: `pages/4013462171.md`

```diff
--- old.md
+++ new.md
@@ -1,10 +1,10 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
 未支付状态的订单，服务商(合单发起方)可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -40,11 +40,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】合单下单时传入的 `combine_appid`。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
+| sub_orders | array[object] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 合单下单时传入的子商户号。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub\_appid与sub\_mchid有绑定关系。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub_appid与sub_mchid有绑定关系。 |
 ## 应答参数
 
 204 No Content
@@ -56,25 +56,25 @@
 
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
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4013462183`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462183.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4013462183.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462188`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462188.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462188.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013462191`
- 路径: JSAPI合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462191.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462191.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### APP合单下单
- ID: `4012758021`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012758021.md
- 更新时间变更: 2026-12-25 07:19:17 -> 2026-12-30 03:28:17
- 本地文件: `pages/4012758021.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 用户在服务商APP端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166845.md)的预支付交易会话标识(prepay_id)。
 
@@ -36,7 +36,7 @@
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
-| sub_orders | array[ReqSubOrderCompatible] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 此处请填写服务商(合单发起方)的商户号 `combine_mchid` |
 | sub_orders.attach | string(128) | true | 【商户数据包】服务商在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的服务商自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4012761057.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4012231898.md)均会将此字段返回给服务商，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
```

### 关闭合单订单
- ID: `4012761079`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012761079.md
- 更新时间变更: 2025-01-16 08:23:11 -> 2026-12-30 03:29:59
- 本地文件: `pages/4012761079.md`

```diff
--- old.md
+++ new.md
@@ -1,10 +1,10 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
 未支付状态的订单，服务商(合单发起方)可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -40,11 +40,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】合单下单时传入的 `combine_appid`。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
+| sub_orders | array[object] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 合单下单时传入的子商户号。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub\_appid与sub\_mchid有绑定关系。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub_appid与sub_mchid有绑定关系。 |
 ## 应答参数
 
 204 No Content
@@ -56,25 +56,25 @@
 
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
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4012760207`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760207.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4012760207.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012760226`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760226.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012760226.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013461907`
- 路径: APP合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013461907.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013461907.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### H5合单下单
- ID: `4012758208`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012758208.md
- 更新时间变更: 2025-01-16 08:23:19 -> 2026-12-30 03:28:50
- 本地文件: `pages/4012758208.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,6 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
-用户在服务商H5页面选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166846.md)的H5支付链接(h5\_url)。
+用户在服务商H5页面选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166846.md)的H5支付链接(h5_url)。
 
 注意
 
@@ -31,7 +31,7 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】服务商(合单发起方)的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处可以填写这三种类型中的任意一种APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | combine_mchid | string(32) | true | 【合单服务商商户号】 服务商(合单发起方)的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
@@ -42,53 +42,53 @@
 | scene_info.h5_info.app_url | string(128) | false | 【网站URL】 网站URL |
 | scene_info.h5_info.bundle_id | string(128) | false | 【iOS平台BundleID】 iOS平台BundleID |
 | scene_info.h5_info.package_name | string(128) | false | 【Android平台PackageName】 Android平台PackageName |
-| sub_orders | array[ReqSubOrder] | true | 【商品单信息】商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】此处请填写服务商(合单发起方)的商户号 `combine_mchid` |
 | sub_orders.attach | string(128) | true | 【商户数据包】服务商在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的服务商自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462099.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462105.md)均会将此字段返回给服务商，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】商品单的金额，整型，单位为分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 商品单参与方，由服务商为子商户进件后获取，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[H5合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/partner/4013462080.md)-6、账单示意图)，服务商需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入子商户基本账户的不可用余额。服务商可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/partner/4012690683.md)，将收款资金分配给服务商或其他商户及用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/partner/4012466860.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入子商户基本账户的可用余额。</li></ul> |
 | sub_orders.sub_appid | string | false | 【子商户APPID】是子商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处可以填写这三种类型中的任意一种APPID，并确保该 `sub_appid` 与 `sub_mchid` 有绑定关系。具体请参考[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/partner/4012087800.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/partner/4012534537.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462102.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string(255) | true | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462105.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462102.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string(255) | true | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462105.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| h5_url | string(512) | true | 【支付跳转链接】h5\_url为拉起微信支付收银台的中间页面，服务商的H5页面内可通过访问该URL来拉起微信客户端，完成支付，h5\_url的有效期为5分钟。超过有效期则需要重新请求下单接口以获取新的h5\_url。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect\_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/partner/4012166846.md#%E6%94%AF%E4%BB%98%E5%90%8E%E8%BF%94%E5%9B%9E%E6%8C%87%E5%AE%9A%E9%A1%B5%E9%9D%A2%EF%BC%9A)，禁止再拼接其他任何参数。 |
+| h5_url | string(512) | true | 【支付跳转链接】h5_url为拉起微信支付收银台的中间页面，服务商的H5页面内可通过访问该URL来拉起微信客户端，完成支付，h5_url的有效期为5分钟。超过有效期则需要重新请求下单接口以获取新的h5_url。<br>注意：微信支付会根据业务实际情况，调整支付跳转链接的长度和参数数量，因此该参数严禁篡改、拆分或截断。若需支付后跳转到指定页面，仅可在参数后拼接“redirect_url”参数来指定回调页面，参考示例：[支付后返回指定页面](https://pay.weixin.qq.com/doc/v3/partner/4012166846.md#%E6%94%AF%E4%BB%98%E5%90%8E%E8%BF%94%E5%9B%9E%E6%8C%87%E5%AE%9A%E9%A1%B5%E9%9D%A2%EF%BC%9A)，禁止再拼接其他任何参数。 |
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
@@ -104,7 +104,7 @@
 
 ```
 {
-  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&package=1405458241"
+  "h5_url" : "https://wx.tenpay.com/cgi-bin/mmpayweb-bin/checkmweb?prepay_id=wx2016121516420242444321ca0631331346&ct=1788231340&sign=BgAAP1RRtoycVrdicuetcdu3EN4hEqHwyM6poqvnXCWbqps&package=1405458241"
 }
 
 ```
```

### 关闭合单订单
- ID: `4013462102`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462102.md
- 更新时间变更: 2025-01-16 08:23:11 -> 2026-12-30 03:29:59
- 本地文件: `pages/4013462102.md`

```diff
--- old.md
+++ new.md
@@ -1,10 +1,10 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
 未支付状态的订单，服务商(合单发起方)可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -40,11 +40,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】合单下单时传入的 `combine_appid`。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
+| sub_orders | array[object] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 合单下单时传入的子商户号。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub\_appid与sub\_mchid有绑定关系。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub_appid与sub_mchid有绑定关系。 |
 ## 应答参数
 
 204 No Content
@@ -56,25 +56,25 @@
 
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
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4013462113`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462113.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4013462113.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462116`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462116.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462116.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013462123`
- 路径: H5合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462123.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462123.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### Native合单下单
- ID: `4012758240`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012758240.md
- 更新时间变更: 2025-01-16 08:23:16 -> 2026-12-30 03:28:35
- 本地文件: `pages/4012758240.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
 用户在服务商前端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166843.md)的二维码链接 `code_url`。
 
@@ -31,57 +31,57 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】服务商(合单发起方)的APPID。APPID是微信[开放平台](https://open.weixin.qq.com/)(移动应用)或微信[公众平台](https://mp.weixin.qq.com/)(小程序、公众号)为开发者的应用程序提供的唯一标识。此处可以填写这三种类型中的任意一种APPID，并确保该 `combine_appid` 与 `combine_mchid` 有绑定关系。详见：[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
-| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| combine_out_trade_no | string(32) | true | 【合单商户订单号】服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | combine_mchid | string(32) | true | 【合单服务商商户号】 服务商(合单发起方)的商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
-| sub_orders | array[ReqSubOrder] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 此处请填写服务商(合单发起方)的商户号 `combine_mchid` |
 | sub_orders.attach | string(128) | true | 【商户数据包】服务商在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的服务商自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462240.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462250.md)均会将此字段返回给服务商，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
 | sub_orders.amount.total_amount | integer | true | 【标价金额】 商品单的金额，整型，单位为分。 |
 | sub_orders.amount.currency | string(8) | true | 【标价币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母\_-&#124;\*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】 服务商系统内部订单号，要求6~32个字符内，只能是数字、大小写字母_-&#124;*，且在同一个合单服务商商户号 `combine_mchid` 下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 商品单参与方，由服务商为子商户进件后获取，具体请参考[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)。 |
 | sub_orders.description | string(127) | true | 【商品描述】商品信息描述，用户微信账单的商品字段中可见(可参考[Native合单支付模式介绍](https://pay.weixin.qq.com/doc/v3/partner/4012079333.md)-6、账单示意图)，服务商需传递能真实代表商品信息的描述，不能超过127个字符。 |
 | sub_orders.settle_info | object | false | 【结算信息】 结算信息 |
 | sub_orders.settle_info.profit_sharing | boolean | false | 【分账标识】订单的分账标识在下单时设置，传入 `true` 表示在订单支付成功后可进行分账操作。以下是详细说明：<br><ul><li>需要分账（传入 `true`）：<br>订单收款成功后，资金将被冻结并转入子商户基本账户的不可用余额。服务商可通过[请求分账API](https://pay.weixin.qq.com/doc/v3/partner/4012690683.md)，将收款资金分配给服务商或其他商户及用户。完成分账操作后，可通过接口 [解冻剩余资金](https://pay.weixin.qq.com/doc/v3/partner/4012466860.md)，或在支付成功30天后自动解冻。</li><li>不需要分账（传入 `false` 或不传，默认为 `false`）：<br>订单收款成功后，资金不会被冻结，而是直接转入子商户基本账户的可用余额。</li></ul> |
 | sub_orders.sub_appid | string | false | 【子商户APPID】是子商户在微信[开放平台](https://open.weixin.qq.com/)（移动应用）或[公众平台](https://mp.weixin.qq.com/)（公众号/小程序）上申请的一个唯一标识。此处可以填写这三种类型中的任意一种APPID，并确保该 `sub_appid` 与 `sub_mchid` 有绑定关系。具体请参考[商户号绑定APPID操作说明](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md)。 |
 | sub_orders.goods_tag | string(32) | false | 【订单优惠标记】[代金券](https://pay.weixin.qq.com/doc/v3/partner/4012087800.md)在创建时可以配置多个订单优惠标记，标记的内容由创券商户自定义设置。详细参考：[创建代金券批次API](https://pay.weixin.qq.com/doc/v3/partner/4012534537.md)。<br>如果代金券有配置订单优惠标记，则必须在该参数传任意一个配置的订单优惠标记才能使用券。<br>如果代金券没有配置订单优惠标记，则可以不传该参数。<br>示例：<br>如有两个活动，活动A设置了两个优惠标记：WXG1、WXG2；活动B设置了两个优惠标记：WXG1、WXG3；<br>下单时优惠标记传WXG2，则订单参与活动A的优惠；<br>下单时优惠标记传WXG3，则订单参与活动B的优惠；<br>下单时优惠标记传共同的WXG1，则订单参与活动A、B两个活动的优惠； |
-| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462247.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time\_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
-| notify_url | string | true | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462250.md)的地址，需按照 [notify\_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
+| time_expire | string | false | 【支付结束时间】<br>1、定义：支付结束时间是指用户能够完成该笔订单支付的最后时限，并非订单关闭的时间。超过此时间后，用户将无法对该笔订单进行支付。如商户需在超时后关闭订单，请调用[关闭合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462247.md)接口。<br>2、格式要求：支付结束时间需遵循[rfc3339](https://datatracker.ietf.org/doc/html/rfc3339)标准格式： `yyyy-MM-DDTHH:mm:ss+TIMEZONE`。 `yyyy-MM-DD` 表示年月日； `T` 字符用于分隔日期和时间部分； `HH:mm:ss` 表示具体的时分秒； `TIMEZONE` 表示时区（例如， `+08:00` 对应东八区时间，即北京时间）。<br>示例： `2015-05-20T13:29:35+08:00` 表示北京时间2015年5月20日13点29分35秒。<br>3、若未指定支付结束时间，系统默认以下单时间为起始点计算时效；超过 7 天未支付的订单，无法再支付。<br>4、注意事项：<br><ul><li>若当前实际时间已超过订单设置的支付结束时间（time_expire），建议先使用关单接口关闭订单，再使用新的商户订单号重新下单，生成全新订单供用户支付。</li><li>支付结束时间不能早于下单时间后1分钟，若设置的支付结束时间早于该时间，系统将自动调整为下单时间后1分钟作为支付结束时间。</li><li>传递的支付结束时间需在下单时间的7天以内，如超过7天，微信支付会自动将该时间调整为下单时间后的第7天。</li></ul> |
+| notify_url | string | true | 【商户回调地址】服务商接收[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462250.md)的地址，需按照 [notify_url填写注意事项](https://pay.weixin.qq.com/doc/v3/partner/4012082570.md) 规范填写。 |
 ## 应答参数
 
 200 OK
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| code_url | string(512) | true | 【二维码链接】 此URL用于生成支付二维码，然后提供给用户扫码支付。 [Native调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166843.md) 时需要使用的参数，code\_url有效期为2小时，失效后需要重新请求该接口以获取新的code\_url。<br>注意：code\_url并非固定值，使用时按照URL格式转成二维码即可。 |
+| code_url | string(512) | true | 【二维码链接】 此URL用于生成支付二维码，然后提供给用户扫码支付。 [Native调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166843.md) 时需要使用的参数，code_url有效期为2小时，失效后需要重新请求该接口以获取新的code_url。<br>注意：code_url并非固定值，使用时按照URL格式转成二维码即可。 |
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
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 关闭合单订单
- ID: `4013462247`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462247.md
- 更新时间变更: 2025-01-16 08:23:11 -> 2026-12-30 03:29:59
- 本地文件: `pages/4013462247.md`

```diff
--- old.md
+++ new.md
@@ -1,10 +1,10 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
 未支付状态的订单，服务商(合单发起方)可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -40,11 +40,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】合单下单时传入的 `combine_appid`。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
+| sub_orders | array[object] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 合单下单时传入的子商户号。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub\_appid与sub\_mchid有绑定关系。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub_appid与sub_mchid有绑定关系。 |
 ## 应答参数
 
 204 No Content
@@ -56,25 +56,25 @@
 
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
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4013462256`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462256.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4013462256.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462260`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462260.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462260.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013462286`
- 路径: Native合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462286.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462286.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 小程序合单下单
- ID: `4012758246`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012758246.md
- 更新时间变更: 2026-12-25 02:23:11 -> 2026-12-30 03:43:59
- 本地文件: `pages/4012758246.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 用户在服务商/子商户小程序端选择微信支付后，服务商需调用该接口在微信支付下单，生成用于[调起支付](https://pay.weixin.qq.com/doc/v3/partner/4012166847.md)的预支付交易会话标识(prepay_id)。
 
@@ -36,7 +36,7 @@
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/partner/4011939750.md) |
-| sub_orders | array[UnionSubOrder] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，一笔合单支付订单可支持1-50笔商品单交易。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 此处请填写服务商(合单发起方)的商户号 `combine_mchid` |
 | sub_orders.attach | string(128) | true | 【商户数据包】服务商在创建订单时可传入自定义数据包，该数据对用户不可见，用于存储订单相关的服务商自定义信息，其总长度限制在128字符以内。支付成功后[查询合单订单API](https://pay.weixin.qq.com/doc/v3/partner/4013462520.md)和[合单订单支付成功回调通知](https://pay.weixin.qq.com/doc/v3/partner/4013462574.md)均会将此字段返回给服务商，并且该字段还会体现在交易账单。 |
 | sub_orders.amount | object | true | 【商品单金额信息】 商品单收款金额信息。 |
```

### 关闭合单订单
- ID: `4013462566`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462566.md
- 更新时间变更: 2025-01-16 08:23:11 -> 2026-12-30 03:29:59
- 本地文件: `pages/4013462566.md`

```diff
--- old.md
+++ new.md
@@ -1,10 +1,10 @@
->更新时间：2025.01.16
+>更新时间：2026.12.30
 
 未支付状态的订单，服务商(合单发起方)可在无需支付时调用此接口关闭订单。常见关单情况包括：
 
 - 用户在商户系统提交取消订单请求，商户需执行关单操作。
 
-- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time\_expire支付截止时间），商户需进行关单处理。
+- 订单超时未支付（超出商户系统设定的可支付时间或下单时的time_expire支付截止时间），商户需进行关单处理。
 
 
 注意
@@ -40,11 +40,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单服务商APPID】合单下单时传入的 `combine_appid`。 |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
+| sub_orders | array[object] | true | 【商品单信息列表】合单下单时传入的商品单信息列表。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 合单下单时传入的商品单商户号。 |
 | sub_orders.out_trade_no | string(32) | true | 【商品单商户订单号】合单下单时传入的商品单商户订单号。 |
 | sub_orders.sub_mchid | string(32) | true | 【子商户号(也叫特约商户号)】 合单下单时传入的子商户号。 |
-| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub\_appid与sub\_mchid有绑定关系。 |
+| sub_orders.sub_appid | string(32) | false | 【子商户APPID】合单下单时传入子商户APPID。该sub_appid与sub_mchid有绑定关系。 |
 ## 应答参数
 
 204 No Content
@@ -56,25 +56,25 @@
 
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
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配，参考：[查询商户号绑定的APPID](https://pay.weixin.qq.com/doc/v3/partner/4013462628.md) |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确，商户号获取方法参考：[服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求，参考：[如何生成签名](https://pay.weixin.qq.com/doc/v3/partner/4012365870.md) |
 | 403 | NOAUTH | 商户无权限 | 请商户联系对接运营申请此接口相关权限，参考：[开发接入准备](https://pay.weixin.qq.com/doc/v3/partner/4013461849.md) |
-| 403 | OUT\_TRADE\_NO\_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
+| 403 | OUT_TRADE_NO_USED | 商户订单号重复 | 请核实商户订单号是否重复提交 |
 | 403 | RULELIMIT | 业务规则限制 | 因业务规则限制请求频率，请查看接口返回的详细信息 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 | 500 | SYSTEMERROR | 系统错误 | 系统异常，请用相同参数重新调用 |
 
 请求示例
```

### 申请退款
- ID: `4013462579`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462579.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4013462579.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（按商户退款单号）
- ID: `4013462581`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462581.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462581.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013462582`
- 路径: 小程序合单支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013462582.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013462582.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 医保自费混合收款下单
- ID: `4012503131`
- 路径: 医保支付（服务商模式） > API列表 > 医保自费混合订单
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012503131.md
- 更新时间变更: 2025-12-05 03:00:28 -> 2026-12-30 07:57:04
- 本地文件: `pages/4012503131.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.12.05
+>更新时间：2026.12.30
 
 从业机构调用该接口向微信医保后台下单
 
@@ -27,24 +27,24 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。</li><li>`wechat_pay_cash_fee` 一定为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
+| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
 | order_type | string | true | 【订单类型】 订单类型<br>可选取值<br><ul><li>`UNKNOWN_ORDER_TYPE`:  未知类型，会被拦截</li><li>`REG_PAY`:  挂号支付</li><li>`DIAG_PAY`:  诊间支付</li><li>`COVID_EXAM_PAY`:  新冠检测费用（核酸）</li><li>`IN_HOSP_PAY`:  住院费支付</li><li>`PHARMACY_PAY`:  药店支付</li><li>`INSURANCE_PAY`:  保险费支付</li><li>`INT_REG_PAY`:  互联网医院挂号支付</li><li>`INT_RE_DIAG_PAY`:  互联网医院复诊支付</li><li>`INT_RX_PAY`:  互联网医院处方支付</li><li>`COVID_ANTIGEN_PAY`:  新冠抗原检测</li><li>`MED_PAY`:  药费支付</li></ul> |
 | appid | string(32) | true | 【从业机构/服务商的公众号ID】 从业机构/服务商的公众号ID |
 | sub_appid | string(32) | true | 【医疗机构的公众号ID】 医疗机构的公众号ID |
 | sub_mchid | string(32) | true | 【医疗机构的商户号】 医疗机构的商户号 |
-| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付。 |
-| sub_openid | string(128) | false | 【用户在sub\_appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付。 |
+| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付。获取方式详见 [参数说明](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md)。 |
+| sub_openid | string(128) | false | 【用户在sub_appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付。 |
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
-| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构/服务商需要调两次接口：<br><ol><li>从业机构/服务商向微信支付下单获取微信支付凭证，请求中会带上out\_trade\_no。</li><li>下单成功后，从业机构/服务商调用混合下单的接口（即该接口），请求中也会带上out\_trade\_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out\_trade\_no应该一致，不要更改。</li><li>纯医保下单时，从业机构/服务商不要生成out\_trade\_no，沿用医院传过来的out\_trade\_no就行。</li></ol><br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要从业机构/服务商关掉自费单，再重新下单，新订单的out\_trade\_no会变化，但serial\_no不变。 |
-| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out\_trade\_no会变化，但serial\_no不变。 |
+| relative.id_digest | string(512) | true | 【个人身份ID摘要】 证件号码MD5摘要，摘要为数字和小写字母组合，并使用微信支付公钥加密。证件号码中如有字母，需要转成大写后再计算MD5；居民身份证为15位时需先转换为18位。<br>例如居民身份证：<br>44030019000101123x<br>按照规则计算后为<br>09eb26e839ff3a2e3980352ae45ef09e<br>再使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
+| relative.card_type | string | true | 【证件类型】 证件类型。支持居民身份证、澳门居民往来内地通行证、台湾居民来往大陆通行证、香港居民往来内地通行证、外国人永久居留证、外国人护照、户口本、港澳居民居住证、台湾居民居住证。<br>可选取值<br><ul><li>`UNKNOWN_USER_CARD_TYPE`:  未知证件类型</li><li>`ID_CARD`:  居民身份证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_MO`:  澳门居民往来内地通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_TW`:  台湾居民来往大陆通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_HK`:  香港居民往来内地通行证</li><li>`FOREIGN_PERMANENT_RESIDENT`:  外国人永久居留证</li><li>`FOREIGNER_PASSPORT`:  外国人护照</li><li>`HOUSEHOLD_REGISTRATION`:  户口本</li><li>`RESIDENCE_PERMIT_FOR_HK_MO`:  港澳居民居住证</li><li>`RESIDENCE_PERMIT_FOR_TW`:  台湾居民居住证</li></ul> |
+| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构/服务商需要调两次接口：<br><ol><li>从业机构/服务商向微信支付下单获取微信支付凭证，请求中会带上out_trade_no。</li><li>下单成功后，从业机构/服务商调用混合下单的接口（即该接口），请求中也会带上out_trade_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out_trade_no应该一致，不要更改。</li><li>纯医保下单时，从业机构/服务商不要生成out_trade_no，沿用医院传过来的out_trade_no就行。</li></ol><br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要从业机构/服务商关掉自费单，再重新下单，新订单的out_trade_no会变化，但serial_no不变。 |
+| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out_trade_no会变化，但serial_no不变。 |
 | pay_order_id | string(64) | false | 【医保局返回的支付单ID】 含医保下单时，医保局返回的支付单ID。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | pay_auth_no | string(40) | false | 【医保局返回的支付授权码】 含医保下单时，医保局返回的支付授权码。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | geo_location | string(40) | false | 【用户定位信息】 含医保下单时必填，用户定位信息，经纬度。格式：经度,纬度。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
@@ -52,12 +52,12 @@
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
@@ -70,7 +70,7 @@
 | extends | string(512) | false | 【扩展字段】 医疗机构与微信医保约定的扩展字段 |
 | attach | string(128) | false | 【附加数据】 查询与通知中返回，医疗机构可用于自定义业务逻辑 |
 | channel_no | string(32) | false | 【渠道号】 由腾讯工程师分配的渠道号，给医疗机构使用，标记医保支付渠道信息。 |
-| med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】 \\* true：到医保局测试环境下医保单<br><ul><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。从业机构/服务商和医疗机构在联调阶段：<br><ol><li>从业机构/服务商可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使银行在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
+| med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】 * true：到医保局测试环境下医保单<br><ul><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。从业机构/服务商和医疗机构在联调阶段：<br><ol><li>从业机构/服务商可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使银行在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
 ## 应答参数
 
 200 OK
@@ -83,16 +83,16 @@
 | med_ins_pay_status | string | true | 【混合订单中医保部分的支付状态】 混合订单中医保部分的支付状态<br>可选取值<br><ul><li>`UNKNOWN_MED_INS_PAY_STATUS`:  未知类型，需报错</li><li>`MED_INS_PAY_CREATED`:  等待支付</li><li>`MED_INS_PAY_SUCCESS`:  支付成功</li><li>`MED_INS_PAY_REFUND`:  已退款</li><li>`MED_INS_PAY_FAIL`:  支付失败</li><li>`NO_MED_INS_PAY`:  订单不含医保部分</li></ul> |
 | paid_time | string(64) | false | 【订单支付时间】 遵循rfc3339标准格式，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE |
 | passthrough_response_content | string(2048) | false | 【支付完成后医保局返回内容】 支付完成后医保局返回内容（透传给医疗机构） |
-| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。</li><li>`wechat_pay_cash_fee` 一定为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
+| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
 | order_type | string | true | 【订单类型】 订单类型<br>可选取值<br><ul><li>`UNKNOWN_ORDER_TYPE`:  未知类型，会被拦截</li><li>`REG_PAY`:  挂号支付</li><li>`DIAG_PAY`:  诊间支付</li><li>`COVID_EXAM_PAY`:  新冠检测费用（核酸）</li><li>`IN_HOSP_PAY`:  住院费支付</li><li>`PHARMACY_PAY`:  药店支付</li><li>`INSURANCE_PAY`:  保险费支付</li><li>`INT_REG_PAY`:  互联网医院挂号支付</li><li>`INT_RE_DIAG_PAY`:  互联网医院复诊支付</li><li>`INT_RX_PAY`:  互联网医院处方支付</li><li>`COVID_ANTIGEN_PAY`:  新冠抗原检测</li><li>`MED_PAY`:  药费支付</li></ul> |
 | appid | string(32) | true | 【从业机构/服务商的公众号ID】 从业机构/服务商的公众号ID |
 | sub_appid | string(32) | true | 【医疗机构的公众号ID】 医疗机构的公众号ID |
 | sub_mchid | string(32) | true | 【医疗机构的商户号】 医疗机构的商户号 |
-| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付。 |
-| sub_openid | string(128) | false | 【用户在sub\_appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付 |
+| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付。 |
+| sub_openid | string(128) | false | 【用户在sub_appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付 |
 | pay_for_relatives | boolean | false | 【是否代亲属支付】 不传默认替本人支付<br><ul><li>代亲属支付：true</li><li>本人支付：false</li></ul> |
-| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构\\服务商需要调两次接口：<br><ol><li>从业机构\\服务商向微信支付下单获取微信支付凭证，请求中会带上out\_trade\_no。</li><li>下单成功后，从业机构\\服务商调用混合下单的接口（即该接口），请求中也会带上out\_trade\_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out\_trade\_no应该一致，不要更改。</li><li>纯医保下单时，从业机构\\服务商不要生成out\_trade\_no，沿用医院传过来的out\_trade\_no就行。</li></ol><br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要从业机构\\服务商关掉自费单，再重新下单，新订单的out\_trade\_no会变化，但serial\_no不变。 |
-| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out\_trade\_no会变化，但serial\_no不变。 |
+| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构\服务商需要调两次接口：<br><ol><li>从业机构\服务商向微信支付下单获取微信支付凭证，请求中会带上out_trade_no。</li><li>下单成功后，从业机构\服务商调用混合下单的接口（即该接口），请求中也会带上out_trade_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out_trade_no应该一致，不要更改。</li><li>纯医保下单时，从业机构\服务商不要生成out_trade_no，沿用医院传过来的out_trade_no就行。</li></ol><br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要从业机构\服务商关掉自费单，再重新下单，新订单的out_trade_no会变化，但serial_no不变。 |
+| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out_trade_no会变化，但serial_no不变。 |
 | pay_order_id | string(64) | false | 【医保局返回的支付单ID】 含医保下单时，医保局返回的支付单ID。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | pay_auth_no | string(40) | false | 【医保局返回的支付授权码】 含医保下单时，医保局返回的支付授权码。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | geo_location | string(40) | false | 【用户定位信息】 含医保下单时必填，用户定位信息，经纬度。格式：经度,纬度。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
@@ -100,12 +100,12 @@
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
@@ -119,48 +119,70 @@
 | attach | string(128) | false | 【附加数据】 查询与通知中返回，医疗机构可用于自定义业务逻辑 |
 | channel_no | string(32) | false | 【渠道号】 由腾讯工程师分配的渠道号，给医疗机构使用，标记医保支付渠道信息。 |
 | med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】<br><ul><li>true：到医保局测试环境下医保单</li><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。从业机构/服务商和医疗机构在联调阶段：<br><ol><li>从业机构/服务商可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使银行在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
-| med_ins_fail_reason | string(2048) | false | 【医保支付失败原因】 仅在医保支付状态为MED\_INS\_PAY\_FAIL时返回，描述医保支付失败的原因。 |
+| med_ins_fail_reason | string(2048) | false | 【医保支付失败原因】 仅在医保支付状态为MED_INS_PAY_FAIL时返回，描述医保支付失败的原因。 |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
 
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
+| 400 | INVALID_REQUEST | 下单请求支付人证件类型（payer.card_type）异常 | 请检查 payer.card_type 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求亲属姓名（relative.name）异常 | 亲属支付时，请检查 relative.name 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求亲属身份 ID 摘要（relative.id_digest）异常 | 亲属支付时，请检查 relative.id_digest 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求亲属证件类型（relative.card_type）异常 | 亲属支付时，请检查 relative.card_type 后重试。 |
+| 400 | INVALID_REQUEST | 暂不支持当前支付人或亲属的证件类型 | 请改用支持的证件类型后重试。 |
+| 400 | PARAM_ERROR | 无效的证件类型。请检查支付人或亲属的证件类型。 | 证件类型请选择身份证 |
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
... 已截断其余 11 行 diff
```

### 医保自费混合收款下单
- ID: `4018300080`
- 路径: 医保支付（间连模式） > API列表 > 医保自费混合订单
- URL: https://pay.weixin.qq.com/doc/v3/partner/4018300080.md
- 更新时间变更: 2026-03-02 06:55:05 -> 2026-12-30 07:57:04
- 本地文件: `pages/4018300080.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.03.02
+>更新时间：2026.12.30
 
 从业机构调用该接口向微信医保后台下单
 
@@ -27,24 +27,24 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。</li><li>`wechat_pay_cash_fee` 一定为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
+| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
 | order_type | string | true | 【订单类型】 订单类型<br>可选取值<br><ul><li>`UNKNOWN_ORDER_TYPE`:  未知类型，会被拦截</li><li>`REG_PAY`:  挂号支付</li><li>`DIAG_PAY`:  诊间支付</li><li>`COVID_EXAM_PAY`:  新冠检测费用（核酸）</li><li>`IN_HOSP_PAY`:  住院费支付</li><li>`PHARMACY_PAY`:  药店支付</li><li>`INSURANCE_PAY`:  保险费支付</li><li>`INT_REG_PAY`:  互联网医院挂号支付</li><li>`INT_RE_DIAG_PAY`:  互联网医院复诊支付</li><li>`INT_RX_PAY`:  互联网医院处方支付</li><li>`COVID_ANTIGEN_PAY`:  新冠抗原检测</li><li>`MED_PAY`:  药费支付</li></ul> |
 | appid | string(32) | true | 【从业机构/服务商的公众号ID】 从业机构/服务商的公众号ID |
 | sub_appid | string(32) | true | 【医疗机构的公众号ID】 医疗机构的公众号ID |
 | sub_mchid | string(32) | true | 【医疗机构的商户号】 医疗机构的商户号 |
-| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付。 |
-| sub_openid | string(128) | false | 【用户在sub\_appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付。 |
+| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付。获取方式详见 [参数说明](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md)。 |
+| sub_openid | string(128) | false | 【用户在sub_appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付。 |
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
-| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构/服务商需要调两次接口：<br><ol><li>从业机构/服务商向微信支付下单获取微信支付凭证，请求中会带上out\_trade\_no。</li><li>下单成功后，从业机构/服务商调用混合下单的接口（即该接口），请求中也会带上out\_trade\_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out\_trade\_no应该一致，不要更改。</li><li>纯医保下单时，从业机构/服务商不要生成out\_trade\_no，沿用医院传过来的out\_trade\_no就行。</li></ol><br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要从业机构/服务商关掉自费单，再重新下单，新订单的out\_trade\_no会变化，但serial\_no不变。 |
-| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out\_trade\_no会变化，但serial\_no不变。 |
+| relative.id_digest | string(512) | true | 【个人身份ID摘要】 证件号码MD5摘要，摘要为数字和小写字母组合，并使用微信支付公钥加密。证件号码中如有字母，需要转成大写后再计算MD5；居民身份证为15位时需先转换为18位。<br>例如居民身份证：<br>44030019000101123x<br>按照规则计算后为<br>09eb26e839ff3a2e3980352ae45ef09e<br>再使用微信支付公钥加密（推荐），请参考 [获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?) 以及 [微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)，也可以使用微信支付平台证书公钥加密，参考 [获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、 [平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
+| relative.card_type | string | true | 【证件类型】 证件类型。支持居民身份证、澳门居民往来内地通行证、台湾居民来往大陆通行证、香港居民往来内地通行证、外国人永久居留证、外国人护照、户口本、港澳居民居住证、台湾居民居住证。<br>可选取值<br><ul><li>`UNKNOWN_USER_CARD_TYPE`:  未知证件类型</li><li>`ID_CARD`:  居民身份证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_MO`:  澳门居民往来内地通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_TW`:  台湾居民来往大陆通行证</li><li>`MAINLAND_TRAVEL_PERMIT_FOR_HK`:  香港居民往来内地通行证</li><li>`FOREIGN_PERMANENT_RESIDENT`:  外国人永久居留证</li><li>`FOREIGNER_PASSPORT`:  外国人护照</li><li>`HOUSEHOLD_REGISTRATION`:  户口本</li><li>`RESIDENCE_PERMIT_FOR_HK_MO`:  港澳居民居住证</li><li>`RESIDENCE_PERMIT_FOR_TW`:  台湾居民居住证</li></ul> |
+| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构/服务商需要调两次接口：<br><ol><li>从业机构/服务商向微信支付下单获取微信支付凭证，请求中会带上out_trade_no。</li><li>下单成功后，从业机构/服务商调用混合下单的接口（即该接口），请求中也会带上out_trade_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out_trade_no应该一致，不要更改。</li><li>纯医保下单时，从业机构/服务商不要生成out_trade_no，沿用医院传过来的out_trade_no就行。</li></ol><br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要从业机构/服务商关掉自费单，再重新下单，新订单的out_trade_no会变化，但serial_no不变。 |
+| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out_trade_no会变化，但serial_no不变。 |
 | pay_order_id | string(64) | false | 【医保局返回的支付单ID】 含医保下单时，医保局返回的支付单ID。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | pay_auth_no | string(40) | false | 【医保局返回的支付授权码】 含医保下单时，医保局返回的支付授权码。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | geo_location | string(40) | false | 【用户定位信息】 含医保下单时必填，用户定位信息，经纬度。格式：经度,纬度。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
@@ -52,12 +52,12 @@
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
@@ -70,7 +70,7 @@
 | extends | string(512) | false | 【扩展字段】 医疗机构与微信医保约定的扩展字段 |
 | attach | string(128) | false | 【附加数据】 查询与通知中返回，医疗机构可用于自定义业务逻辑 |
 | channel_no | string(32) | false | 【渠道号】 由腾讯工程师分配的渠道号，给医疗机构使用，标记医保支付渠道信息。 |
-| med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】 \\* true：到医保局测试环境下医保单<br><ul><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。从业机构/服务商和医疗机构在联调阶段：<br><ol><li>从业机构/服务商可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使银行在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
+| med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】 * true：到医保局测试环境下医保单<br><ul><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。从业机构/服务商和医疗机构在联调阶段：<br><ol><li>从业机构/服务商可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使银行在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
 ## 应答参数
 
 200 OK
@@ -83,16 +83,16 @@
 | med_ins_pay_status | string | true | 【混合订单中医保部分的支付状态】 混合订单中医保部分的支付状态<br>可选取值<br><ul><li>`UNKNOWN_MED_INS_PAY_STATUS`:  未知类型，需报错</li><li>`MED_INS_PAY_CREATED`:  等待支付</li><li>`MED_INS_PAY_SUCCESS`:  支付成功</li><li>`MED_INS_PAY_REFUND`:  已退款</li><li>`MED_INS_PAY_FAIL`:  支付失败</li><li>`NO_MED_INS_PAY`:  订单不含医保部分</li></ul> |
 | paid_time | string(64) | false | 【订单支付时间】 遵循rfc3339标准格式，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE |
 | passthrough_response_content | string(2048) | false | 【支付完成后医保局返回内容】 支付完成后医保局返回内容（透传给医疗机构） |
-| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。</li><li>`wechat_pay_cash_fee` 一定为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。</li><li>`wechat_pay_cash_fee` 一定不为0。</li><li>`cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
+| mix_pay_type | string | true | 【混合支付类型】 混合支付类型<br>可选取值<br><ul><li>`UNKNOWN_MIX_PAY_TYPE`:  未知的混合支付类型，会被拦截。</li><li>`CASH_ONLY`:  只向微信支付下单，没有向医保局下单。包括没有向医保局上传费用明细、预结算。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`INSURANCE_ONLY`:  只向医保局下单，没有向微信支付下单。如果医保局分账结果中有自费部份，但由于有减免抵扣，没有向微信支付下单，也是纯医保。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和可以为0。<br>- `wechat_pay_cash_fee` 一定为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li><li>`CASH_AND_INSURANCE`:  向医保局下单，也向微信支付下单。如果医保预结算全部需自费，也属于混合类型。<br>- `med_ins_gov_fee`、 `med_ins_self_fee`、 `med_ins_other_fee`、 `med_ins_cash_fee` 之和一定不为0。<br>- `wechat_pay_cash_fee` 一定不为0。<br>- `cash_add_detail` 可以不为0， `cash_add_detail` 可以不为0。</li></ul> |
 | order_type | string | true | 【订单类型】 订单类型<br>可选取值<br><ul><li>`UNKNOWN_ORDER_TYPE`:  未知类型，会被拦截</li><li>`REG_PAY`:  挂号支付</li><li>`DIAG_PAY`:  诊间支付</li><li>`COVID_EXAM_PAY`:  新冠检测费用（核酸）</li><li>`IN_HOSP_PAY`:  住院费支付</li><li>`PHARMACY_PAY`:  药店支付</li><li>`INSURANCE_PAY`:  保险费支付</li><li>`INT_REG_PAY`:  互联网医院挂号支付</li><li>`INT_RE_DIAG_PAY`:  互联网医院复诊支付</li><li>`INT_RX_PAY`:  互联网医院处方支付</li><li>`COVID_ANTIGEN_PAY`:  新冠抗原检测</li><li>`MED_PAY`:  药费支付</li></ul> |
 | appid | string(32) | true | 【从业机构/服务商的公众号ID】 从业机构/服务商的公众号ID |
 | sub_appid | string(32) | true | 【医疗机构的公众号ID】 医疗机构的公众号ID |
 | sub_mchid | string(32) | true | 【医疗机构的商户号】 医疗机构的商户号 |
-| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付。 |
-| sub_openid | string(128) | false | 【用户在sub\_appid下的唯一标识】 openid与sub\_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub\_openid时需要使用sub\_appid调起医保自费混合支付 |
+| openid | string(128) | false | 【用户在appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付。 |
+| sub_openid | string(128) | false | 【用户在sub_appid下的唯一标识】 openid与sub_openid二选一，传入openid时需要使用appid调起医保自费混合支付，传入sub_openid时需要使用sub_appid调起医保自费混合支付 |
 | pay_for_relatives | boolean | false | 【是否代亲属支付】 不传默认替本人支付<br><ul><li>代亲属支付：true</li><li>本人支付：false</li></ul> |
-| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构\\服务商需要调两次接口：<br><ol><li>从业机构\\服务商向微信支付下单获取微信支付凭证，请求中会带上out\_trade\_no。</li><li>下单成功后，从业机构\\服务商调用混合下单的接口（即该接口），请求中也会带上out\_trade\_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out\_trade\_no应该一致，不要更改。</li><li>纯医保下单时，从业机构\\服务商不要生成out\_trade\_no，沿用医院传过来的out\_trade\_no就行。</li></ol><br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要从业机构\\服务商关掉自费单，再重新下单，新订单的out\_trade\_no会变化，但serial\_no不变。 |
-| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out\_trade\_no可以对应同一个serial\_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat\_pay\_cash\_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out\_trade\_no会变化，但serial\_no不变。 |
+| out_trade_no | string(64) | true | 【从业机构订单号】 纯自费支付和医保自费混合支付场景均涉及向微信支付下单，从业机构\服务商需要调两次接口：<br><ol><li>从业机构\服务商向微信支付下单获取微信支付凭证，请求中会带上out_trade_no。</li><li>下单成功后，从业机构\服务商调用混合下单的接口（即该接口），请求中也会带上out_trade_no。</li></ol><br>有两点需要注意：<br><ol><li>1和2请求中的out_trade_no应该一致，不要更改。</li><li>纯医保下单时，从业机构\服务商不要生成out_trade_no，沿用医院传过来的out_trade_no就行。</li></ol><br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要从业机构\服务商关掉自费单，再重新下单，新订单的out_trade_no会变化，但serial_no不变。 |
+| serial_no | string(40) | true | 【医疗机构订单号】 例如医院HIS系统订单号。传与【6201】费用明细上传中medOrgOrd字段一样的值，局端会校验，不一致将会支付失败。<br>多个out_trade_no可以对应同一个serial_no。比如用户第一次下单漏算了快递费，导致实际需要用户微信支付的金额（wechat_pay_cash_fee）填错了。此时需要先取消前一笔订单再重新下单，新订单out_trade_no会变化，但serial_no不变。 |
 | pay_order_id | string(64) | false | 【医保局返回的支付单ID】 含医保下单时，医保局返回的支付单ID。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | pay_auth_no | string(40) | false | 【医保局返回的支付授权码】 含医保下单时，医保局返回的支付授权码。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
 | geo_location | string(40) | false | 【用户定位信息】 含医保下单时必填，用户定位信息，经纬度。格式：经度,纬度。<br>纯医保支付或医保自费混合支付时该字段必填，纯自费支付时禁止填写。 |
@@ -100,12 +100,12 @@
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
@@ -119,48 +119,70 @@
 | attach | string(128) | false | 【附加数据】 查询与通知中返回，医疗机构可用于自定义业务逻辑 |
 | channel_no | string(32) | false | 【渠道号】 由腾讯工程师分配的渠道号，给医疗机构使用，标记医保支付渠道信息。 |
 | med_ins_test_env | boolean | false | 【是否到医保局测试环境下单】<br><ul><li>true：到医保局测试环境下医保单</li><li>false或不填：到医保局正式环境下医保单</li></ul><br>该字段主要为了方便接入。从业机构/服务商和医疗机构在联调阶段：<br><ol><li>从业机构/服务商可能在微信支付正式环境下自费单。</li><li>医疗机构只能在医保局测试环境下医保单。</li></ol><br>如果此字段为true，即使银行在微信支付正式环境下自费单，仍然到医保局的测试环境下医保单。 |
-| med_ins_fail_reason | string(2048) | false | 【医保支付失败原因】 仅在医保支付状态为MED\_INS\_PAY\_FAIL时返回，描述医保支付失败的原因。 |
+| med_ins_fail_reason | string(2048) | false | 【医保支付失败原因】 仅在医保支付状态为MED_INS_PAY_FAIL时返回，描述医保支付失败的原因。 |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
 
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
+| 400 | INVALID_REQUEST | 下单请求支付人证件类型（payer.card_type）异常 | 请检查 payer.card_type 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求亲属姓名（relative.name）异常 | 亲属支付时，请检查 relative.name 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求亲属身份 ID 摘要（relative.id_digest）异常 | 亲属支付时，请检查 relative.id_digest 后重试。 |
+| 400 | INVALID_REQUEST | 下单请求亲属证件类型（relative.card_type）异常 | 亲属支付时，请检查 relative.card_type 后重试。 |
+| 400 | INVALID_REQUEST | 暂不支持当前支付人或亲属的证件类型 | 请改用支持的证件类型后重试。 |
+| 400 | PARAM_ERROR | 无效的证件类型。请检查支付人或亲属的证件类型。 | 证件类型请选择身份证 |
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
... 已截断其余 11 行 diff
```

### 申请退款
- ID: `4013080625`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080625.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4013080625.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（通过商户退款单号）
- ID: `4013080626`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080626.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013080626.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 发起异常退款
- ID: `4013080627`
- 路径: 订单退款 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013080627.md
- 更新时间变更: 2026-12-25 07:08:11 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013080627.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，[退款结果通知](https://pay.weixin.qq.com/doc/v3/partner/4013080628.md)或[查询退款](https://pay.weixin.qq.com/doc/v3/partner/4013080626.md)确认状态为退款异常，可调用此接口发起异常退款处理。支持退款至用户、退款至交易商户银行账户两种处理方式。
 
@@ -150,7 +150,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -166,5 +166,4 @@
     }
   ]
 }
-
 ```
```

### 申请退款
- ID: `4071039590`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071039590.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4071039590.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询退款
- ID: `4071039633`
- 路径: 高速手机+免密支付 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071039633.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4071039633.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 申请退款
- ID: `4013138987`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013138987.md
- 更新时间变更: 2026-12-25 07:12:26 -> 2026-12-30 04:14:18
- 本地文件: `pages/4013138987.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。
 
@@ -51,7 +51,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额，单位为分 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，单位为分，只能为整数。 |
 | amount.currency | string(16) | false | 【退款币种】  固定传CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】 指定商品退款需要传此参数，其他场景无需传递 |
+| goods_detail | array[object] | false | 【退款商品】 指定商品退款需要传此参数，其他场景无需传递 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
```

### 查询退款
- ID: `4013139077`
- 路径: 微信支付分 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4013139077.md
- 更新时间变更: 2026-12-25 07:11:49 -> 2026-12-30 03:49:11
- 本地文件: `pages/4013139077.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐间隔1分钟调用该接口轮询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减轮询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……轮询一次)。
 
@@ -143,7 +143,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -159,5 +159,4 @@
     }
   ]
 }
-
 ```
```

### 退款申请
- ID: `4012760545`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760545.md
- 更新时间变更: 2026-12-25 02:25:55 -> 2026-12-30 02:36:51
- 本地文件: `pages/4012760545.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 在交易完成后的一年内（以支付成功时间为起点+365天计算），若因用户或子商户（也叫特约商户）方面导致需进行订单退款，服务商可通过此接口将支付金额的全部或部分原路退还至用户。详细介绍参考：[订单退款-产品介绍](https://pay.weixin.qq.com/doc/v3/partner/4013080622.md)。
 
@@ -52,7 +52,7 @@
 | amount.from.amount | integer | true | 【出资金额】对应账户出资金额 |
 | amount.total | integer | true | 【原订单金额】 原支付交易的订单总金额，币种的最小单位，只能为整数 |
 | amount.currency | string(16) | true | 【退款币种】符合ISO 4217标准的三位字母代码，固定传：CNY，代表人民币。 |
-| goods_detail | array[GoodsDetail] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
+| goods_detail | array[object] | false | 【退款商品】请填写需要指定退款的商品信息，所指定的商品信息需要与下单时传入的单品列表 `goods_detail` 中的对应商品信息一致 ，如无需按照指定商品退款，本字段不填。 |
 | goods_detail.merchant_goods_id | string(32) | true | 【商户侧商品编码】订单下单时传入的商户侧商品编码。 |
 | goods_detail.wechatpay_goods_id | string(32) | false | 【微信侧商品编码】订单下单时传入的微信侧商品编码（没有可不传） |
 | goods_detail.goods_name | string(256) | false | 【商品名称】订单下单时传入的商品名称。 |
@@ -169,7 +169,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "CASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
```

### 查询单笔退款（通过商户退款单号）
- ID: `4012760554`
- 路径: 微信支付分停车服务 > API列表 > 退款
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760554.md
- 更新时间变更: 2026-12-25 07:11:14 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012760554.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 提交退款申请后，推荐每间隔1分钟调用该接口查询一次退款状态，若超过5分钟仍是退款处理中状态，建议开始逐步衰减查询频率(比如之后间隔5分钟、10分钟、20分钟、30分钟……查询一次)。
 
@@ -141,7 +141,7 @@
     {
       "promotion_id" : "109519",
       "scope" : "SINGLE",
-      "type" : "DISCOUNT",
+      "type" : "NOCASH",
       "amount" : 5,
       "refund_amount" : 100,
       "goods_detail" : [
@@ -157,5 +157,4 @@
     }
   ]
 }
-
 ```
```

### 图片上传（营销专用）
- ID: `4012759802`
- 路径: 代金券 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012759802.md
- 更新时间变更: 2024-11-18 09:26:00 -> 2026-12-30 04:21:57
- 本地文件: `pages/4012759802.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.18
+>更新时间：2026.12.30
 
 通过本接口上传图片后可获得图片URL地址。图片URL可在微信支付营销相关的API使用，包括商家券、代金券、支付有礼等。
 
@@ -26,7 +26,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| file | message | true | 将媒体图片进行二进制转换，得到的媒体图片二进制内容，在请求body中上传此二进制内容。媒体图片只支持JPG、BMP、PNG格式，文件大小不能超过2M。 |
+| file | file | true | 将媒体图片进行二进制转换，得到的媒体图片二进制内容，在请求body中上传此二进制内容。媒体图片只支持JPG、BMP、PNG格式，文件大小不能超过2M。 |
 | meta | object | true | 媒体文件元信息，使用json表示，包含两个对象：filename、sha256。 |
 | meta.filename | string(128) | true | 【文件名称】 商户上传的媒体图片的名称，商户自定义，必须以JPG、BMP、PNG为后缀。 |
 | meta.sha256 | string(256) | true | 【文件摘要】 图片文件的文件摘要，即对图片文件的二进制内容进行sha256计算得到的值。 |
@@ -116,7 +116,7 @@
 
 注意
 
-请求包体每行结尾都需要包含\\r\\n（空行也需要）。
+请求包体每行结尾都需要包含\r\n（空行也需要）。
 
 #### 5.发送请求
 
@@ -150,19 +150,19 @@
 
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
-| 400 | PARAM\_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
-| 403 | REQUEST\_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
-| 403 | REQUEST\_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
-| 403 | REQUEST\_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
+| 400 | PARAM_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
+| 403 | REQUEST_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
+| 403 | REQUEST_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
+| 403 | REQUEST_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
 
 请求示例
 
```

### 查询代金券消息通知地址
- ID: `4012464155`
- 路径: 代金券 > API列表 > 消息通知地址
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012464155.md
- 更新时间变更: 2026-12-28 06:44:08 -> 2026-12-28 03:29:49
- 本地文件: `pages/4012464155.md`

```diff
无正文差异，可能仅更新时间发生变化。
```

### 设置代金券消息通知地址
- ID: `4012464176`
- 路径: 代金券 > API列表 > 消息通知地址
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012464176.md
- 更新时间变更: 2026-12-28 06:44:16 -> 2026-12-28 03:29:39
- 本地文件: `pages/4012464176.md`

```diff
无正文差异，可能仅更新时间发生变化。
```

### 建立合作关系
- ID: `4012381469`
- 路径: 委托营销 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012381469.md
- 更新时间变更: 2026-12-28 07:40:22 -> 2026-12-28 02:35:14
- 本地文件: `pages/4012381469.md`

```diff
无正文差异，可能仅更新时间发生变化。
```

### 图片上传（营销专用）
- ID: `4012760270`
- 路径: 支付有礼 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760270.md
- 更新时间变更: 2024-11-18 09:26:00 -> 2026-12-30 04:21:57
- 本地文件: `pages/4012760270.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.18
+>更新时间：2026.12.30
 
 通过本接口上传图片后可获得图片URL地址。图片URL可在微信支付营销相关的API使用，包括商家券、代金券、支付有礼等。
 
@@ -26,7 +26,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| file | message | true | 将媒体图片进行二进制转换，得到的媒体图片二进制内容，在请求body中上传此二进制内容。媒体图片只支持JPG、BMP、PNG格式，文件大小不能超过2M。 |
+| file | file | true | 将媒体图片进行二进制转换，得到的媒体图片二进制内容，在请求body中上传此二进制内容。媒体图片只支持JPG、BMP、PNG格式，文件大小不能超过2M。 |
 | meta | object | true | 媒体文件元信息，使用json表示，包含两个对象：filename、sha256。 |
 | meta.filename | string(128) | true | 【文件名称】 商户上传的媒体图片的名称，商户自定义，必须以JPG、BMP、PNG为后缀。 |
 | meta.sha256 | string(256) | true | 【文件摘要】 图片文件的文件摘要，即对图片文件的二进制内容进行sha256计算得到的值。 |
@@ -116,7 +116,7 @@
 
 注意
 
-请求包体每行结尾都需要包含\\r\\n（空行也需要）。
+请求包体每行结尾都需要包含\r\n（空行也需要）。
 
 #### 5.发送请求
 
@@ -150,19 +150,19 @@
 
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
-| 400 | PARAM\_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
-| 403 | REQUEST\_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
-| 403 | REQUEST\_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
-| 403 | REQUEST\_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
+| 400 | PARAM_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
+| 403 | REQUEST_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
+| 403 | REQUEST_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
+| 403 | REQUEST_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
 
 请求示例
 
```

### 图片上传
- ID: `4015900513`
- 路径: 商家名片会员 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015900513.md
- 更新时间变更: 2025-11-14 07:32:05 -> 2026-12-30 04:21:57
- 本地文件: `pages/4015900513.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.11.14
+>更新时间：2026.12.30
 
 通过本接口上传图片后可获得图片URL地址。图片URL可在微信支付营销相关的API使用，包括商家券、代金券、支付有礼等。
 
@@ -26,7 +26,7 @@
 ### Body 参数
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| file | message | true | 将媒体图片进行二进制转换，得到的媒体图片二进制内容，在请求body中上传此二进制内容。媒体图片只支持JPG、BMP、PNG格式，文件大小不能超过2M。 |
+| file | file | true | 将媒体图片进行二进制转换，得到的媒体图片二进制内容，在请求body中上传此二进制内容。媒体图片只支持JPG、BMP、PNG格式，文件大小不能超过2M。 |
 | meta | object | true | 媒体文件元信息，使用json表示，包含两个对象：filename、sha256。 |
 | meta.filename | string(128) | true | 【文件名称】 商户上传的媒体图片的名称，商户自定义，必须以JPG、BMP、PNG为后缀。 |
 | meta.sha256 | string(256) | true | 【文件摘要】 图片文件的文件摘要，即对图片文件的二进制内容进行sha256计算得到的值。 |
@@ -116,7 +116,7 @@
 
 注意
 
-请求包体每行结尾都需要包含\\r\\n（空行也需要）。
+请求包体每行结尾都需要包含\r\n（空行也需要）。
 
 #### 5.发送请求
 
@@ -150,19 +150,19 @@
 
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
-| 400 | PARAM\_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
-| 403 | REQUEST\_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
-| 403 | REQUEST\_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
-| 403 | REQUEST\_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
+| 400 | PARAM_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
+| 403 | REQUEST_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
+| 403 | REQUEST_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
+| 403 | REQUEST_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
 
 请求示例
 
```

### 创建商品券
- ID: `4015781289`
- 路径: 商品券（单券） > API列表 > 商品券管理
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015781289.md
- 更新时间变更: 2025-12-31 07:51:19 -> 2026-12-28 09:57:55
- 本地文件: `pages/4015781289.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.12.31
+>更新时间：2026.12.28
 
 服务商可以通过该接口为品牌创建商品券和批次。微信支付创建成功后，会返回此次创建的商品券、批次。品牌方可在【经营平台】上配置【活动】对商品券进行投放。
 
@@ -31,30 +31,30 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | out_request_no | string(40) | true | 【创建请求单号】 品牌创建商品券的请求流水号，品牌侧需保持唯一性，可使用 数字、大小写字母、下划线 `_`、短横线 `-` 组成，长度在6-40个字符之间 |
-| scope | string | true | 【优惠范围】 商品券的优惠范围<br>可选取值<br><ul><li>`ALL`:  全场商品可用券，此时券类型 `type` 仅可配置为 `NORMAL` 或 `DISCOUNT`</li><li>`SINGLE`:  部分商品可用券，此时券类型 `type` 配置不受限制，即可配置为 `NORMAL`、 `DISCOUNT` 或 `EXCHANGE`</li></ul> |
-| type | string | true | 【商品券类型】 商品券的优惠类型<br>可选取值<br><ul><li>`NORMAL`:  满减券</li><li>`DISCOUNT`:  折扣券</li><li>`EXCHANGE`:  兑换券， `scope` 优惠范围为 `SINGLE` 时可选</li></ul> |
+| scope | string | true | 【优惠范围】 商品券的优惠范围<br>可选取值<br><ul><li>`ALL`:  全场商品可用券，此时券类型 `type` 仅可配置为 `NORMAL` 或 `DISCOUNT`</li><li>`SINGLE`:  部分商品可用券，此时券类型 `type` 配置不受限制，即可配置为 `NORMAL`、 `DISCOUNT` 或 `EXCHANGE`</li><li>`CATEGORY`:  品类券。适用于商户对某一品类商品提供优惠的场景；系统侧不维护商品/品类清单，具体可用商品范围由商户在 `display_info` 描述、图片等字段中向用户告知，并在核销时由商户自行判定。此时券类型 `type` 仅可配置为 `NORMAL` 或 `DISCOUNT`</li></ul> |
+| type | string | true | 【商品券类型】 商品券的优惠类型<br>可选取值<br><ul><li>`NORMAL`:  满减券</li><li>`DISCOUNT`:  折扣券</li><li>`EXCHANGE`:  兑换券，仅在 `scope` 为 `SINGLE` 时可配置</li></ul> |
 | usage_mode | string | true | 【使用模式】 商品券使用模式<br><ul><li>`SINGLE`:  单券，即用户只能使用一次，使用后券失效</li></ul> |
-| single_usage_info | object | false | 【单券模式信息】 单券模式配置信息，当 `scope` 为 `ALL` 时必填。 |
-| single_usage_info.normal_coupon | object | false | 【满减券使用规则】 本商品券内所有批次均以此规则提供满减优惠，当 `type` 为 `NORMAL` 时填写，其他类型不填写。 |
-| single_usage_info.normal_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受满减优惠。门槛可以为0，即无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| single_usage_info.normal_coupon.discount_amount | integer | true | 【固定减免金额】 固定减免金额，单位为分。 |
-| single_usage_info.discount_coupon | object | false | 【折扣券使用规则】 本商品券内所有批次均以此规则提供折扣优惠，当 `type` 为 `DISCOUNT` 时填写，其他类型不填写。 |
-| single_usage_info.discount_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受折扣优惠。门槛可以为0，即无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| single_usage_info.discount_coupon.percent_off | integer | true | 【固定减免百分比】 表示减免金额为总金额的百分比。例如：填入 `30` 表示减免 30%，即打 7 折 |
+| single_usage_info | object | false | 【单券模式信息】 单券模式配置信息，当且仅当 `usage_mode` 为 `SINGLE` 时选填（是否填写取决于是否需要填写内部字段），其他模式不应填写。 |
+| single_usage_info.normal_coupon | object | false | 【满减券使用规则】 本商品券内所有批次均以此规则提供满减优惠，当且仅当 `type` 为 `NORMAL` 且 `scope` 为 `ALL` 或 `CATEGORY` 时必填，其他类型不应填写。 |
+| single_usage_info.normal_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受满减优惠。门槛可以为0，0元和0.01元都为无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| single_usage_info.normal_coupon.discount_amount | integer | true | 【固定减免金额】 固定减免金额，单位为分，必须大于0。 |
+| single_usage_info.discount_coupon | object | false | 【折扣券使用规则】 本商品券内所有批次均以此规则提供折扣优惠，当且仅当 `type` 为 `DISCOUNT` 且 `scope` 为 `ALL` 或 `CATEGORY` 时必填，其他类型不应填写。 |
+| single_usage_info.discount_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受折扣优惠。门槛可以为0，0元和0.01元都为无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| single_usage_info.discount_coupon.percent_off | integer | true | 【固定减免百分比】 表示减免金额为总金额的百分比，必须大于0。例如：填入 `30` 表示减免 30%，即打 7 折 |
 | display_info | object | true | 【展示信息】 商品券展示信息，展示结果可参考 [商品券示意图(单券模式)](https://pay.weixin.qq.com/doc/v3/partner/4015989376.md#2.1%E3%80%81%E5%95%86%E5%93%81%E5%88%B8%E6%A8%A1%E5%BC%8F) |
-| display_info.name | string(15) | true | 【商品券名称】 商品券名称，长度为3-15个UTF-8字符 |
-| display_info.image_url | string | true | 【商品券图片】 商品图片的链接地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>请参考 [商品券图片设计规范](https://docs.qq.com/doc/DQ2VkYmVUYWpIY2VQ) 进行设计</li><li>要求图片宽高比1:1，建议尺寸1080\*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
-| display_info.background_url | string | true | 【商品券背景图】 商品背景图片的URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170\*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li><li>需要注意保留「商品名称」与「商品图」的安全区域</li></ul> |
-| display_info.detail_image_url_list | array[string] | false | 【商品券详情图列表】 商品详情图URL地址列表，用于最多可上传8张图片，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170\*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li></ul> |
-| display_info.original_price | integer | false | 【商品原价】单位为分，用于对外展示，默认为 0，最大为 10000000。不填写时默认为 0 |
+| display_info.name | string(25) | true | 【商品券名称】 商品券名称，长度为3-25个UTF-8字符 |
+| display_info.image_url | string | false | 【商品券图片】 商品图片的链接地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br>不填时，平台将根据商品券信息同步生成图片，并在应答中返回：<br><ul><li>`scope` 为 `ALL` 或 `CATEGORY` 时，以品牌元素与优惠信息拼接生成</li><li>`scope` 为 `SINGLE` 时，根据单品信息生成</li></ul><br>图片生成失败时本次创建失败，可稍后重试或自行上传图片。<br>自行上传图片时：<br><ul><li>请参考 [商品券图片设计规范](https://docs.qq.com/doc/DQ2VkYmVUYWpIY2VQ) 进行设计</li><li>要求图片宽高比1:1，建议尺寸1080*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
+| display_info.background_url | string | true | 【商品券背景图】 商品背景图片的URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li><li>需要注意保留「商品名称」与「商品图」的安全区域</li></ul> |
+| display_info.detail_image_url_list | array[string] | false | 【商品券详情图列表】 商品详情图URL地址列表，用于最多可上传8张图片，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li></ul> |
+| display_info.original_price | integer | false | 【商品原价】单位为分，用于对外展示，最大为 10000000。不填写时默认为 0 |
 | display_info.combo_package_list | array[object] | false | 【适用商品组合】 当 `scope` 为 `SINGLE` 必填，用于对外展示，其他优惠范围选填。最多配置 50 个组合 |
-| display_info.combo_package_list.name | string(15) | true | 【适用商品名】 长度不超过15个UTF-8字符 |
+| display_info.combo_package_list.name | string(25) | true | 【适用商品名】 长度不超过25个UTF-8字符 |
 | display_info.combo_package_list.pick_count | integer | true | 【可选单品数量】 用户可以从 `choice_list` 中选择的选项数量，例如 10 选 3，则这里填 3 |
-| display_info.combo_package_list.choice_list | array[object] | true | 【单品列表】 套餐内包含的选项列表，记录每个单品的信息，最多99个单品 |
-| display_info.combo_package_list.choice_list.name | string(15) | true | 【单品名称】 长度不超过15个UTF-8字符 |
-| display_info.combo_package_list.choice_list.price | integer | true | 【单品价格】 单位为分 |
+| display_info.combo_package_list.choice_list | array[object] | true | 【单品列表】 套餐内包含的选项列表，记录每个单品的信息，最多99个单品，且不能少于设置的 `pick_count` 数量 |
+| display_info.combo_package_list.choice_list.name | string(25) | true | 【单品名称】 长度不超过25个UTF-8字符 |
+| display_info.combo_package_list.choice_list.price | integer | true | 【单品价格】 单位为分，必须大于0。 |
 | display_info.combo_package_list.choice_list.count | integer | true | 【单品数量】 最多99个 |
-| display_info.combo_package_list.choice_list.image_url | string | false | 【单品图片】 单品图片URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址，接入领券组件和核销组件的品牌方建议填写。<br><ul><li>要求图片宽高比1:1，建议尺寸1080\*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
+| display_info.combo_package_list.choice_list.image_url | string | false | 【单品图片】 单品图片URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址，接入领券组件和核销组件的品牌方建议填写。<br><ul><li>要求图片宽高比1:1，建议尺寸1080*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
 | display_info.combo_package_list.choice_list.mini_program_appid | string | false | 【单品跳转小程序AppID】 品牌方或服务商可展示单品的小程序AppID，小程序需与品牌方或服务商存在绑定关系，接入领券组件和核销组件的品牌方或服务商建议填写。需和 `mini_program_path` 一同填写。 |
 | display_info.combo_package_list.choice_list.mini_program_path | string | false | 【单品跳转小程序路径】 单品展示信息在小程序内的跳转路径，接入领券组件和核销组件的品牌方或服务商建议填写。需和 `mini_program_appid` 一同填写。 |
 | out_product_no | string(40) | false | 【外部商品ID】 品牌侧的商品标识，品牌可自行选择传入，长度不超过40个字符。<br>注：微信支付不校验此参数的唯一性，即允许多个商品券共享外部商品ID。 |
@@ -67,30 +67,30 @@
 | stock.stock_send_rule.max_count_per_user | integer | true | 【每个用户领取次数上限】 每个用户最多可领取本批次的次数，最多 100 次。 |
 | stock.single_usage_rule | object | true | 【单券使用规则】 |
 | stock.single_usage_rule.coupon_available_period | object | true | 【券可核销时间】 确定用户领券后在什么时间段内可以核销 |
-| stock.single_usage_rule.coupon_available_period.available_begin_time | string | true | 【批次开始时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>批次有效期最长不超过365天，摇优惠场景建议设置批次时间大于等于5天。 |
-| stock.single_usage_rule.coupon_available_period.available_end_time | string | true | 【批次结束时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>批次有效期最长不超过365天 |
+| stock.single_usage_rule.coupon_available_period.available_begin_time | string | true | 【批次开始时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>距离当前创建批次的时间不能超过90天，批次有效期最长不超过366天，摇优惠场景建议设置批次时间大于等于5天 |
+| stock.single_usage_rule.coupon_available_period.available_end_time | string | true | 【批次结束时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>批次有效期最长不超过366天 |
 | stock.single_usage_rule.coupon_available_period.available_days | integer | false | 【券生效后N天内可用】 日期区间内，券生效后 N 天内有效，最多365天。例如：<br><ul><li>生效当天内有效填 1</li><li>生效后2天内有效填 2</li><li>依此类推……</li></ul><br>用户在有效期开始前领取商品券，则从有效期第1天开始计算天数，用户在有效期内领取商品券，则从领取当天开始计算天数，无论用户何时领取商品券，商品券在活动有效期结束后均不可用。<br>可配合 `wait_days_after_receive` 一同填写，也可单独填写。<br>注：不可与 `irregular_available_period_list` 同时配置 |
 | stock.single_usage_rule.coupon_available_period.wait_days_after_receive | integer | false | 【领券后需等待N天才生效】 日期区间内，用户领券后需等待 N 天才开始生效，最多30天。例如：<br><ul><li>领券后当天开始生效则无需填写</li><li>领券后第二天开始生效则填写 1</li></ul><br>用户在有效期开始前领取商品券，则从有效期第1天开始计算天数，用户在有效期内领取商品券，则从领取当天开始计算天数。无论用户何时领取商品券，商品券在活动有效期结束后均不可用。<br>需配合 `available_days` 一同填写，不可单独填写。<br>注：不可与 `irregular_available_period_list` 同时配置 |
 | stock.single_usage_rule.coupon_available_period.weekly_available_period | object | false | 【每周固定可用时间】日期区间内，每周固定时间可以使用。可与 `available_days` 和 `wait_days_after_receive` 一同配置，一同配置时条件需同时满足券才可用（时间范围取交集）。<br>注：不可与 `irregular_available_period_list` 同时配置 |
-| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_list | array[string] | false | 【每周可用星期数】 每周特定星期X可用，在日期区间内每周循环有效。例如 配置 `["MONDAY", "FRIDAY"]` 表示每周一和周五可用。配置 `day_period_list` 时此字段必填<br>可选取值<br><ul><li>`MONDAY`:  周一可用</li><li>`TUESDAY`:  周二可用</li><li>`WEDNESDAY`:  周三可用</li><li>`THURSDAY`:  周四可用</li><li>`FRIDAY`:  周五可用</li><li>`SATURDAY`:  周六可用</li><li>`SUNDAY`:  周日可用</li></ul> |
-| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_period_list | array[object] | false | 【当天可用时间段】 生效当天特定时间段内有效，可以配置多个时间段。最多可以配置 3 个时间段。不配置则全天可用。配置此字段后 `day_list` 字段必填 |
-| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_period_list.begin_time | integer | true | 【当天可用开始时间】 当天可用时间距离当天 00:00:00 的秒数，如 `60` 表示当天 00:01:00 开始可用。取值范围 \[0,86399\] 且必须小于 `end_time` |
-| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_period_list.end_time | integer | true | 【当天可用结束时间】 当天结束可用时间距离当天 00:00:00 的秒数，如 `86399` 表示当天 23:59:59 结束可用。取值范围 \[0,86399\] 且必须大于 `begin_time` |
+| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_list | array[string] | true | 【每周可用星期数】 每周特定星期X可用，在日期区间内每周循环有效。例如 配置 `["MONDAY", "FRIDAY"]` 表示每周一和周五可用。<br>可选取值<br><ul><li>`MONDAY`:  周一可用</li><li>`TUESDAY`:  周二可用</li><li>`WEDNESDAY`:  周三可用</li><li>`THURSDAY`:  周四可用</li><li>`FRIDAY`:  周五可用</li><li>`SATURDAY`:  周六可用</li><li>`SUNDAY`:  周日可用</li></ul> |
+| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_period_list | array[object] | false | 【当天可用时间段】 生效当天特定时间段内有效，可以配置多个时间段。最多可以配置 3 个时间段。不配置则全天可用。 |
+| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_period_list.begin_time | integer | true | 【当天可用开始时间】 当天可用时间距离当天 00:00:00 的秒数，如 `60` 表示当天 00:01:00 开始可用。取值范围 [0,86399] 且必须小于 `end_time` |
+| stock.single_usage_rule.coupon_available_period.weekly_available_period.day_period_list.end_time | integer | true | 【当天可用结束时间】 当天结束可用时间距离当天 00:00:00 的秒数，如 `86399` 表示当天 23:59:59 结束可用。取值范围 [0,86399] 且必须大于 `begin_time` |
 | stock.single_usage_rule.coupon_available_period.irregular_available_period_list | array[object] | false | 【指定可用时间段】 可以配置多个无规律时间段，不同区间内请勿重叠，最多可配置2个区间。<br>注：不可与 `available_days`、 `wait_days_after_receive`、 `weekly_available_period` 同时配置 |
 | stock.single_usage_rule.coupon_available_period.irregular_available_period_list.begin_time | string | true | 【开始时间】 区间开始时间，遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。 |
 | stock.single_usage_rule.coupon_available_period.irregular_available_period_list.end_time | string | true | 【结束时间】 区间结束时间，遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。 |
 | stock.single_usage_rule.coupon_available_period.available_seconds | integer | false | 【领取后N秒内有效】 日期区间内，用户领券后立即生效，自领取时刻起 N 秒内可用，不与自然日对齐。取值范围为 3600~86400，且仅支持 3600 的整数倍。<br>注：不可与 `available_days`、 `wait_days_after_receive`、 `weekly_available_period`、 `irregular_available_period_list` 同时配置 |
-| stock.single_usage_rule.normal_coupon | object | false | 【满减券使用规则】 `type` 为 `NORMAL` 且 `scope` 为 `SINGLE` 时必填，其他类型不应填写 |
-| stock.single_usage_rule.normal_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受满减优惠。门槛可以为0，即无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| stock.single_usage_rule.normal_coupon.discount_amount | integer | true | 【固定减免金额】 固定减免金额，单位为分。 |
-| stock.single_usage_rule.discount_coupon | object | false | 【折扣券使用规则】 `type` 为 `DISCOUNT` 且 `scope` 为 `SINGLE` 时必填，其他类型不应填写 |
-| stock.single_usage_rule.discount_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受折扣优惠。门槛可以为0，即无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| stock.single_usage_rule.discount_coupon.percent_off | integer | true | 【固定减免百分比】 表示减免金额为总金额的百分比。例如：填入 `30` 表示减免 30%，即打 7 折 |
-| stock.single_usage_rule.exchange_coupon | object | false | 【兑换券使用规则】 `type` 为 `EXCHANGE` 且 `scope` 为 `SINGLE` 时必填，其他类型不应填写 |
-| stock.single_usage_rule.exchange_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可进行兑换。门槛可以为0，即无门槛兑换。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| stock.single_usage_rule.exchange_coupon.exchange_price | integer | true | 【固定兑换价格】 单位为分 |
+| stock.single_usage_rule.normal_coupon | object | false | 【满减券使用规则】 当且仅当 `type` 为 `NORMAL` 且 `scope` 为 `SINGLE` 时必填，其他类型不应填写 |
+| stock.single_usage_rule.normal_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受满减优惠。门槛可以为0，0元和0.01元都为无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| stock.single_usage_rule.normal_coupon.discount_amount | integer | true | 【固定减免金额】 固定减免金额，单位为分，必须大于0。 |
+| stock.single_usage_rule.discount_coupon | object | false | 【折扣券使用规则】 当且仅当 `type` 为 `DISCOUNT` 且 `scope` 为 `SINGLE` 时必填，其他类型不应填写 |
+| stock.single_usage_rule.discount_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受折扣优惠。门槛可以为0，0元和0.01元都为无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| stock.single_usage_rule.discount_coupon.percent_off | integer | true | 【固定减免百分比】 表示减免金额为总金额的百分比，必须大于0。例如：填入 `30` 表示减免 30%，即打 7 折 |
+| stock.single_usage_rule.exchange_coupon | object | false | 【兑换券使用规则】 当且仅当 `type` 为 `EXCHANGE` 且 `scope` 为 `SINGLE` 时必填，其他类型不应填写 |
+| stock.single_usage_rule.exchange_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可进行兑换。门槛可以为0，0元和0.01元都为无门槛兑换。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| stock.single_usage_rule.exchange_coupon.exchange_price | integer | true | 【固定兑换价格】 单位为分，必须大于或等于0。 |
 | stock.usage_rule_display_info | object | true | 【券使用规则展示信息】 券使用规则展示信息 |
-| stock.usage_rule_display_info.coupon_usage_method_list | array[string] | true | 【券使用方式列表】 可以配置多种使用方式<br>可选取值<br><ul><li>`OFFLINE`:  线下滴码核销，点击券“立即使用”跳转展示券二维码详情（投放计划暂不支持此核销方式）</li><li>`MINI_PROGRAM`:  线上小程序核销，点击券“立即使用”跳转至配置的商家小程序（需要添加小程序AppID和Path）</li><li>`APP`:  APP核销，在商家APP内核销</li><li>`PAYMENT_CODE`:  微信支付付款码核销，点击券“立即使用”将跳转至微信支付钱包付款码，服务商可扫码核销用户券后再扫付款码发起下单，适合线下支付场景</li></ul> |
+| stock.usage_rule_display_info.coupon_usage_method_list | array[string] | true | 【券使用方式列表】 可以配置多种使用方式<br>可选取值<br><ul><li>`OFFLINE`:  线下滴码核销，点击券“立即使用”跳转展示券二维码详情（投放计划暂不支持此核销方式）</li><li>`MINI_PROGRAM`:  线上小程序核销，点击券“立即使用”跳转至配置的商家小程序（需要添加小程序AppID和Path）</li><li>`APP`:  APP核销，在商家APP内核销</li><li>`PAYMENT_CODE`:  微信支付付款码核销，用户点击券“立即使用”将跳转至微信支付钱包付款码，服务商扫描付款码后可通过付款码获取到用户openid，通过openid查询并核销用户券，核销后再发起下单，适合线下支付场景</li></ul> |
 | stock.usage_rule_display_info.mini_program_appid | string | false | 【小程序AppID】 品牌方或服务商小程序AppID，可在微信公众平台查看，该小程序与品牌或服务商存在绑定关系。<br>在 `coupon_usage_method_list` 中包含 `MINI_PROGRAM` 时必填，需和 `mini_program_path` 一同填写。 |
 | stock.usage_rule_display_info.mini_program_path | string | false | 【小程序跳转路径】 品牌方或服务商小程序内部跳转路径。<br>在 `coupon_usage_method_list` 中包含 `MINI_PROGRAM` 时必填，需和 `mini_program_appid` 一同填写。 |
 | stock.usage_rule_display_info.app_path | string | false | 【APP的H5跳转路径】 品牌方或服务商APP的H5跳转路径。在 `app_jump_type` 为 `H5` 时必填 |
@@ -105,20 +105,18 @@
 | stock.coupon_display_info.code_display_mode | string | true | 【用户商品券Code展示模式】 决定用户商品券Code在卡包中的展示形态<br>可选取值<br><ul><li>`INVISIBLE`:  不展示Code</li><li>`BARCODE`:  条形码</li><li>`QRCODE`:  二维码</li></ul> |
 | stock.coupon_display_info.background_color | string | false | 【背景颜色】 券的背景颜色，可设置10种颜色，色值请参考下方说明。颜色取值为颜色图中的颜色名称，不填默认为 `Color020` 。<br>![](https://gtimg.wechatpay.cn/resource/xres/mmpaydoc/static/img/be0dc4f4366fa18064e45fcadb9c7520.png) |
 | stock.coupon_display_info.entrance_mini_program | object | false | 【小程序入口】 展示跳转小程序的入口 |
-| stock.coupon_display_info.entrance_mini_program.appid | string | true | 【小程序AppID】 品牌方小程序的AppID，可在微信公众平台查看，该小程序与品牌存在绑定关系 |
-| stock.coupon_display_info.entrance_mini_program.path | string | true | 【小程序跳转路径】 品牌方小程序内部跳转路径 |
+| stock.coupon_display_info.entrance_mini_program.appid | string | true | 【小程序AppID】 品牌方或服务商小程序的AppID，可在 [微信公众平台](https://mp.weixin.qq.com/) 查看，该小程序与品牌或服务商存在绑定关系 |
+| stock.coupon_display_info.entrance_mini_program.path | string | true | 【小程序跳转路径】 品牌方或服务商小程序内部跳转路径 |
 | stock.coupon_display_info.entrance_mini_program.entrance_wording | string(5) | true | 【入口文案】 小程序入口文案，长度不超过5个UTF-8字符 |
 | stock.coupon_display_info.entrance_mini_program.guidance_wording | string(6) | true | 【引导文案】 小程序入口引导文案，长度不超过6个UTF-8字符 |
 | stock.coupon_display_info.entrance_official_account | object | false | 【公众号入口】 展示跳转公众号的入口 |
-| stock.coupon_display_info.entrance_official_account.appid | string | true | 【公众号AppID】 微信公众号唯一标识，可在微信公众平台查看，该公众号应与品牌方存在绑定关系 |
-| stock.coupon_display_info.entrance_finder | object | false | 【视频号入口】 展示跳转视频号的入口 |
-| stock.coupon_display_info.entrance_finder.finder_id | string | true | 【视频号ID】 关联视频号将展示在优惠券详情的顶部右侧，该视频号应与品牌方存在绑定关系 |
-| stock.coupon_display_info.entrance_finder.finder_video_id | string | true | 【视频号视频ID】 券详情视频内容，支持配置关联视频号下的具体视频内容 |
-| stock.coupon_display_info.entrance_finder.finder_video_cover_image_url | string | true | 【视频号封面图】 截取的视频号图片将在券到期提醒消息、券详情中展示，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>图片尺寸：716像素（宽）\*402像素（高）</li><li>图片大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li></ul> |
+| stock.coupon_display_info.entrance_official_account.appid | string | true | 【公众号AppID】 微信公众号唯一标识，可在 [微信公众平台](https://mp.weixin.qq.com/) 查看，该公众号应与品牌方或服务商存在绑定关系 |
 | stock.notify_config | object | true | 【事件通知配置】 发生券相关事件时，微信支付会向服务商发送通知，需要提供通知相关配置 |
 | stock.notify_config.notify_appid | string | true | 【事件通知AppID】 服务商或者品牌的AppID，支持小程序、服务号、公众号、APP类型的AppID，可在微信公众平台查看，用于券事件通知时计算用户的OpenID，需要与服务商或者品牌存在绑定关系 |
 | stock.store_scope | string | true | 【可用门店范围】 控制该批次可以在品牌下哪些门店使用<br>可选取值<br><ul><li>`NONE`:  无关联门店，该批次对外不展示可用门店信息</li><li>`ALL`:  所有门店可用，该批次在品牌下的所有门店可用，品牌无需为该批次关联门店列表</li><li>`SPECIFIC`:  特定门店可用，品牌需调用关联门店接口关联门店，关联后该批次在关联的门店可用</li></ul> |
 | brand_id | string | true | 【品牌ID】 微信支付为品牌方分配的唯一标识，该品牌应与服务商存在授权关系 |
+| available_product_no_list | array[string(20)] | false | 【可用商品编码列表】 本券允许核销的商品编码，商户可自行选择传入，最多100个，可使用数字、大小写字母组成，长度不超过20个字符。仅优惠范围为单品或品类时可填写，全场不可填写。 |
+| business_mode | string | false | 【业务模式】 商品券的业务模式，不填时默认为 `FREE`。创建后不可修改。<br>可选取值<br><ul><li>`FREE`: 普通券，用户可直接领取，此时批次与批次组均不配置 `trade_info`。</li></ul> |
 ## 应答参数
 
 200 OK
@@ -126,30 +124,30 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | product_coupon_id | string(40) | true | 【商品券ID】 商品券的唯一标识，本接口成功时由微信支付生成 |
-| scope | string | true | 【优惠范围】 商品券优惠范围<br>可选取值<br><ul><li>`ALL`:  全场商品可用券，此时券类型 `type` 仅可配置为 `NORMAL` 或 `DISCOUNT`</li><li>`SINGLE`:  部分商品可用券，此时券类型 `type` 配置不受限制，即可配置为 `NORMAL`、 `DISCOUNT` 或 `EXCHANGE`</li></ul> |
+| scope | string | true | 【优惠范围】 商品券优惠范围<br>可选取值<br><ul><li>`ALL`:  全场商品可用券，此时券类型 `type` 仅可配置为 `NORMAL` 或 `DISCOUNT`</li><li>`SINGLE`:  部分商品可用券，此时券类型 `type` 配置不受限制，即可配置为 `NORMAL`、 `DISCOUNT` 或 `EXCHANGE`</li><li>`CATEGORY`:  品类券。适用于商户对某一品类商品提供优惠的场景；系统侧不维护商品/品类清单，具体可用商品范围由商户在 `display_info` 描述、图片等字段中向用户告知，并在核销时由商户自行判定。此时券类型 `type` 仅可配置为 `NORMAL` 或 `DISCOUNT`</li></ul> |
 | type | string | true | 【商品券类型】 商品券的优惠类型<br>可选取值<br><ul><li>`NORMAL`:  满减券</li><li>`DISCOUNT`:  折扣券</li><li>`EXCHANGE`:  兑换券，仅在 `scope` 为 `SINGLE` 时可配置</li></ul> |
 | usage_mode | string | true | 【使用模式】 商品券使用模式<br><ul><li>`SINGLE`:  单券，即用户只能使用一次，使用后券失效</li></ul> |
-| single_usage_info | object | false | 【单券模式信息】 单券模式配置信息，当 `scope` 为 `ALL` 时必填 |
-| single_usage_info.normal_coupon | object | false | 【满减券使用规则】 本商品券内所有批次均以此规则提供满减优惠，当 `type` 为 `NORMAL` 时填写，其他类型不应填写。 |
-| single_usage_info.normal_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受满减优惠。门槛可以为0，即无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| single_usage_info.normal_coupon.discount_amount | integer | true | 【固定减免金额】 固定减免金额，单位为分。 |
-| single_usage_info.discount_coupon | object | false | 【折扣券使用规则】 本商品券内所有批次均以此规则提供折扣优惠，当 `type` 为 `DISCOUNT` 时填写，其他类型不应填写。 |
-| single_usage_info.discount_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受折扣优惠。门槛可以为0，即无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
-| single_usage_info.discount_coupon.percent_off | integer | true | 【固定减免百分比】 表示减免金额为总金额的百分比。例如：填入 `30` 表示减免 30%，即打 7 折 |
+| single_usage_info | object | false | 【单券模式信息】单券模式配置信息，仅当 usage_mode 为 SINGLE 时提供，其他模式不提供。 |
+| single_usage_info.normal_coupon | object | false | 【满减券使用规则】 本商品券内所有批次均以此规则提供满减优惠，当且仅当 `type` 为 `NORMAL` 且 `scope` 为 `ALL` 或 `CATEGORY` 时必填，其他类型不应填写。 |
+| single_usage_info.normal_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受满减优惠。门槛可以为0，0元和0.01元都为无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| single_usage_info.normal_coupon.discount_amount | integer | true | 【固定减免金额】 固定减免金额，单位为分，必须大于0。 |
+| single_usage_info.discount_coupon | object | false | 【折扣券使用规则】 本商品券内所有批次均以此规则提供折扣优惠，当且仅当 `type` 为 `DISCOUNT` 且 `scope` 为 `ALL` 或 `CATEGORY` 时必填，其他类型不应填写。 |
+| single_usage_info.discount_coupon.threshold | integer | true | 【门槛金额】 使用门槛金额，单位为分，达到该门槛后可享受折扣优惠。门槛可以为0，0元和0.01元都为无门槛。例如：<br><ul><li>满 100 元可用填 `10000`</li><li>满 0.01 元可用填 `1`</li></ul> |
+| single_usage_info.discount_coupon.percent_off | integer | true | 【固定减免百分比】 表示减免金额为总金额的百分比，必须大于0。例如：填入 `30` 表示减免 30%，即打 7 折 |
 | display_info | object | true | 【展示信息】 商品券展示信息 |
-| display_info.name | string(15) | true | 【商品券名称】 商品券名称，长度为3-15个UTF-8字符 |
-| display_info.image_url | string | true | 【商品券图片】 商品图片的链接地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>请参考 [商品券图片设计规范](https://docs.qq.com/doc/DQ2VkYmVUYWpIY2VQ) 进行设计</li><li>要求图片宽高比1:1，建议尺寸1080\*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
-| display_info.background_url | string | true | 【商品券背景图】 商品背景图片的URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170\*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li><li>需要注意保留「商品名称」与「商品图」的安全区域</li></ul> |
-| display_info.detail_image_url_list | array[string] | false | 【商品券详情图列表】 商品详情图URL地址列表，用于最多可上传8张图片，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170\*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li></ul> |
-| display_info.original_price | integer | false | 【商品原价】 单位为分， `scope` 为 `SINGLE` 必填，用于对外展示，其他优惠范围不应填写。 |
+| display_info.name | string(25) | true | 【商品券名称】 商品券名称，长度为3-25个UTF-8字符 |
+| display_info.image_url | string | true | 【商品券图片】 商品图片的链接地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>请参考 [商品券图片设计规范](https://docs.qq.com/doc/DQ2VkYmVUYWpIY2VQ) 进行设计</li><li>要求图片宽高比1:1，建议尺寸1080*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
+| display_info.background_url | string | true | 【商品券背景图】 商品背景图片的URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li><li>需要注意保留「商品名称」与「商品图」的安全区域</li></ul> |
+| display_info.detail_image_url_list | array[string] | false | 【商品券详情图列表】 商品详情图URL地址列表，用于最多可上传8张图片，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址。<br><ul><li>要求图片宽高比65:77，建议尺寸1170*1326</li><li>大小不超过2M</li><li>建议图片格式：JPG/PNG格式</li></ul> |
+| display_info.original_price | integer | false | 【商品原价】 单位为分，用于对外展示，最大为 10000000。不填写时默认为 0 |
 | display_info.combo_package_list | array[object] | false | 【适用商品组合】 当 `scope` 为 `SINGLE` 必填，用于对外展示，其他优惠范围选填。最多配置 50 个组合 |
-| display_info.combo_package_list.name | string(15) | true | 【适用商品名】 长度不超过15个UTF-8字符 |
+| display_info.combo_package_list.name | string(25) | true | 【适用商品名】 长度不超过25个UTF-8字符 |
 | display_info.combo_package_list.pick_count | integer | true | 【可选单品数量】 用户可以从 `choice_list` 中选择的选项数量，例如 10 选 3，则这里填 3 |
-| display_info.combo_package_list.choice_list | array[object] | true | 【单品列表】 套餐内包含的选项列表，记录每个单品的信息，最多99个单品 |
-| display_info.combo_package_list.choice_list.name | string(15) | true | 【单品名称】 长度不超过15个UTF-8字符 |
-| display_info.combo_package_list.choice_list.price | integer | true | 【单品价格】 单位为分 |
+| display_info.combo_package_list.choice_list | array[object] | true | 【单品列表】 套餐内包含的选项列表，记录每个单品的信息，最多99个单品，且不能少于设置的 `pick_count` 数量 |
+| display_info.combo_package_list.choice_list.name | string(25) | true | 【单品名称】 长度不超过25个UTF-8字符 |
+| display_info.combo_package_list.choice_list.price | integer | true | 【单品价格】 单位为分，必须大于0。 |
 | display_info.combo_package_list.choice_list.count | integer | true | 【单品数量】 最多99个 |
-| display_info.combo_package_list.choice_list.image_url | string | false | 【单品图片】 单品图片URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址，接入领券组件和核销组件的品牌方建议填写。<br><ul><li>要求图片宽高比1:1，建议尺寸1080\*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
+| display_info.combo_package_list.choice_list.image_url | string | false | 【单品图片】 单品图片URL地址，仅支持通过【 [图片上传API](https://pay.weixin.qq.com/doc/v3/partner/4015781275.md)】获取的图片URL地址，接入领券组件和核销组件的品牌方建议填写。<br><ul><li>要求图片宽高比1:1，建议尺寸1080*1080</li><li>大小不超过2M</li><li>建议图片格式：透明PNG格式</li><li>需要注意保留透明边距（上下左右各120px）</li></ul> |
 | display_info.combo_package_list.choice_list.mini_program_appid | string | false | 【单品跳转小程序AppID】 品牌方或服务商可展示单品的小程序AppID，小程序需与品牌方或服务商存在绑定关系，接入领券组件和核销组件的品牌方或服务商建议填写。需和 `mini_program_path` 一同填写。 |
 | display_info.combo_package_list.choice_list.mini_program_path | string | false | 【单品跳转小程序路径】 单品展示信息在小程序内的跳转路径，接入领券组件和核销组件的品牌方或服务商建议填写。需和 `mini_program_appid` 一同填写。 |
 | out_product_no | string | false | 【外部商品ID】 商户创建商品券时主动传入的外部商品ID，原样返回 |
@@ -159,7 +157,7 @@
 | stock.stock_id | string(40) | true | 【批次ID】 商品券批次的唯一标识，由微信支付生成 |
 | stock.remark | string(20) | false | 【备注】 仅配置品牌可见，用于自定义信息 |
 | stock.coupon_code_mode | string | true | 【券Code分配模式】 决定发券时用户商品券Code如何产生<br>可选取值<br><ul><li>`WECHATPAY`:  微信支付随机生成，发券时由微信支付系统自动随机生成券码，品牌方无需干预，微信支付随机生成的券Code长度限制为40个字符以内</li><li>`UPLOAD`:  品牌方预上传Code，品牌方需先使用【 [预上传券Code API(单券)](https://pay.weixin.qq.com/doc/v3/partner/4015781572.md)】上传自定义Code，微信支付系统发券时从中随机选取，当预存Code不足时可能影响发券，品牌应及时补充</li><li>`API_ASSIGN`:  品牌方自行指定，品牌方通过【 [向用户发放商品券API](https://pay.weixin.qq.com/doc/v3/partner/4015781605.md)】自行发券时指定，微信支付系统不再进行自动分配。特别注意：这种模式的商品批次只可由品牌方自行发券，无法在摇一摇有优惠等微信支付渠道投放</li></ul> |
-| stock.coupon_code_count_info | object | false | 【品牌方预上传的券Code数量信息】 `coupon_code_mode` 为 `UPLOAD` 时存在此字段 |
+| stock.coupon_code_count_info | object | false | 【品牌方预上传的券Code数量信息】 当且仅当 `coupon_code_mode` 为 `UPLOAD` 时存在此字段 |
 | stock.coupon_code_count_info.total_count | integer | true | 【已上传的Code总数】 品牌方为此批次已经上传过的券Code总数量 |
 | stock.coupon_code_count_info.available_count | integer | true | 【当前可用的Code数】 品牌方为此批次已经上传过的券Code中，当前剩余可用的券Code数量 |
 | stock.stock_send_rule | object | true | 【发放规则】 发放规则 |
@@ -168,30 +166,30 @@
 | stock.stock_send_rule.max_count_per_user | integer | true | 【每个用户领取次数上限】 每个用户最多可领取本批次的次数，最多 100 次。 |
 | stock.single_usage_rule | object | true | 【单券使用规则】 |
 | stock.single_usage_rule.coupon_available_period | object | true | 【券可核销时间】 确定用户领券后在什么时间段内可以核销 |
-| stock.single_usage_rule.coupon_available_period.available_begin_time | string | true | 【批次开始时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>批次有效期最长不超过365天 |
-| stock.single_usage_rule.coupon_available_period.available_end_time | string | true | 【批次结束时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>批次有效期最长不超过365天 |
+| stock.single_usage_rule.coupon_available_period.available_begin_time | string | true | 【批次开始时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>距离当前创建批次的时间不能超过90天，批次有效期最长不超过366天，摇优惠场景建议设置批次时间大于等于5天 |
+| stock.single_usage_rule.coupon_available_period.available_end_time | string | true | 【批次结束时间】 遵循 [rfc3339标准格式](https://www.rfc-editor.org/rfc/rfc3339.html)，格式为yyyy-MM-DDTHH:mm:ss+TIMEZONE，yyyy-MM-DD表示年月日，T出现在字符串中，表示time元素的开头，HH:mm:ss表示时分秒，TIMEZONE表示时区（+08:00表示东八区时间，领先UTC 8小时，即北京时间）。例如：2015-05-20T13:29:35+08:00表示，北京时间2015年5月20日 13点29分35秒。<br>批次有效期最长不超过366天 |
 | stock.single_usage_rule.coupon_available_period.available_days | integer | false | 【券生效后N天内可用】 日期区间内，券生效后 N 天内有效，最多365天。例如：<br><ul><li>生效当天内有效填 1</li><li>生效后2天内有效填 2</li><li>依此类推……</li></ul><br>用户在有效期开始前领取商品券，则从有效期第1天开始计算天数，用户在有效期内领取商品券，则从领取当天开始计算天数，无论用户何时领取商品券，商品券在活动有效期结束后均不可用。<br>可配合 `wait_days_after_receive` 一同填写，也可单独填写。<br>注：不可与 `irregular_available_period_list` 同时配置 |
 | stock.single_usage_rule.coupon_available_period.wait_days_after_receive | integer | false | 【领券后需等待N天才生效】 日期区间内，用户领券后需等待 N 天才开始生效，最多30天。例如：<br><ul><li>领券后当天开始生效则无需填写</li><li>领券后第二天开始生效则填写 1</li></ul><br>用户在有效期开始前领取商品券，则从有效期第1天开始计算天数，用户在有效期内领取商品券，则从领取当天开始计算天数。无论用户何时领取商品券，商品券在活动有效期结束后均不可用。<br>需配合 `available_days` 一同填写，不可单独填写。<br>注：不可与 `irregular_available_period_list` 同时配置 |
 | stock.single_usage_rule.coupon_available_period.weekly_available_period | object | false | 【每周固定可用时间】日期区间内，每周固定时间可以使用。可与 `available_days` 和 `wait_days_after_receive` 一同配置，一同配置时条件需同时满足券才可用（时间范围取交集）。<br>注：不可与 `irregular_available_period_list` 同时配置 |
... 已截断其余 106 行 diff
```

### 创建商品券
- ID: `4016434630`
- 路径: 商品券（多次优惠） > API列表 > 商品券管理
- URL: https://pay.weixin.qq.com/doc/v3/partner/4016434630.md
- 更新时间变更: 2026-12-25 07:15:45 -> 2026-12-29 03:14:37
- 本地文件: `pages/4016434630.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.29
 
 服务商可以通过该接口为品牌创建商品券和批次组。微信支付创建成功后，会返回此次创建的商品券、批次组。品牌方可在【经营平台】上配置【活动】对商品券进行投放。
 
```

### 提交申请单
- ID: `4012719997`
- 路径: 特约商户进件 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012719997.md
- 更新时间变更: 2025-03-26 06:58:27 -> 2026-12-30 04:12:55
- 本地文件: `pages/4012719997.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.03.26
+>更新时间：2026.12.30
 
 服务商（银行、支付机构、电商平台不可用）使用该接口提交商家资料，帮助商家入驻成为微信支付的特约商户。
 
@@ -60,7 +60,7 @@
 | subject_info.business_license_info.license_number | string | true | 【注册号/统一社会信用代码】<br>1、主体为“个体工商户”时，请填写营业执照上的注册号/统一社会信用代码，格式需满足以下任一条件：<br>-15位数字；<br>-18位阿拉伯数字或大写英文字母（不得包含英文字母I/O/Z/S/V），并且以9开头。<br>2、主体为“企业”时，请填写营业执照上的注册号/统一社会信用代码，格式如下：<br>-18位阿拉伯数字或大写英文字母（不得包含英文字母I/O/Z/S/V），并且以9开头。 |
 | subject_info.business_license_info.merchant_name | string(128) | true | 【商户名称】<br>1、长度为2-128个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式；<br>6、个体户证件为以下情况时，按照个体户XXX命名（XXX是营业执照经营人姓名）：营业执照登记名称为空、仅含数字、仅含特殊字符、“无”、“无字号”；<br>7、个体户不能使用“企业”“公司”或“农民专业合作社”结尾。 |
 | subject_info.business_license_info.legal_person | string | true | 【个体户经营者/法定代表人姓名】 请填写营业执照的经营者/法定代表人姓名<br>1、长度为2-100个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符。 |
-| subject_info.business_license_info.license_address | string | false | 【注册地址】 建议填写营业执照的注册地址，若该字段未填写，系统将会查询国家工商信息填入。需注意若工商信息查询不到，则会被审核驳回。<br>1、长度为4-128个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
+| subject_info.business_license_info.license_address | string | false | 【注册地址】 建议填写营业执照的注册地址，若该字段未填写，系统将会查询国家工商信息填入。需注意若工商信息查询不到，则会被审核驳回。<br>1、长度为1-512个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
 | subject_info.business_license_info.period_begin | string | false | 【有效期限开始日期】 建议填写营业执照的有效期限开始时间，若该字段未填写，系统将会查询国家工商信息填入。需注意若工商信息查询不到，则会被审核驳回。<br>1、日期格式应满足合法的YYYY-MM-DD格式；<br>2、开始时间不能小于1900-01-01；<br>3、开始时间不能大于等于当前日期。 |
 | subject_info.business_license_info.period_end | string | false | 【有效期限结束日期】 建议填写营业执照的有效期限结束时间，若该字段未填写，系统将会查询国家工商信息填入。需注意若工商信息查询不到，则会被审核驳回。<br>1、日期格式应满足合法的YYYY-MM-DD格式或长期；<br>2、结束时间需大于开始时间。 |
 | subject_info.certificate_info | object | false | 【登记证书】 主体为政府机关/事业单位/其他组织时，必填。 |
@@ -68,13 +68,13 @@
 | subject_info.certificate_info.cert_type | string | true | 【登记证书类型】<br>1、主体为“政府机关/事业单位/社会组织”时，请上传登记证书类型；<br>2、主体为“个体工商户/企业”时，不填；<br>当主体为事业单位时，选择此枚举值：<br>`CERTIFICATE_TYPE_2388`：事业单位法人证书<br>当主体为政府机关，选择此枚举值：<br>`CERTIFICATE_TYPE_2389`：统一社会信用代码证书<br>当主体为社会组织，选择以下枚举值之一：<br>`CERTIFICATE_TYPE_2389`：统一社会信用代码证书<br>`CERTIFICATE_TYPE_2394`：社会团体法人登记证书<br>`CERTIFICATE_TYPE_2395`：民办非企业单位登记证书<br>`CERTIFICATE_TYPE_2396`：基金会法人登记证书<br>`CERTIFICATE_TYPE_2520`：执业许可证/执业证<br>`CERTIFICATE_TYPE_2521`：基层群众性自治组织特别法人统一社会信用代码证<br>`CERTIFICATE_TYPE_2522`：农村集体经济组织登记证<br>`CERTIFICATE_TYPE_2399`：宗教活动场所登记证<br>`CERTIFICATE_TYPE_2400`：政府部门下发的其他有效证明文件 |
 | subject_info.certificate_info.cert_number | string(32) | true | 【证书号】 请输入与所选证书类型相匹配且符合国家标准规范的证书号，其中除政府证明文件外，需满足18位阿拉伯数字或大写英文字母（不得包含英文字母I/O/Z/S/V） |
 | subject_info.certificate_info.merchant_name | string(128) | true | 【商户名称】 请填写登记证书上的商户名称<br>1、长度为2-128个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
-| subject_info.certificate_info.company_address | string(128) | true | 【注册地址】 请填写登记证书的注册地址<br>1、长度为4-128个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
+| subject_info.certificate_info.company_address | string | true | 【注册地址】 请填写登记证书的注册地址<br>1、长度为1-512个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
 | subject_info.certificate_info.legal_person | string(100) | true | 【法定代表人】 请填写登记证书上的法定代表人姓名<br>1、长度为2-100个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符。 |
 | subject_info.certificate_info.period_begin | string | true | 【有效期限开始日期】<br>1、日期格式应满足合法的YYYY-MM-DD格式；<br>2、开始时间不能小于1900-01-01；<br>3、开始时间不能大于等于当前日期。 |
 | subject_info.certificate_info.period_end | string | true | 【有效期限结束日期】<br>1、日期格式应满足合法的YYYY-MM-DD格式或长期；<br>2、结束时间需大于开始时间。 |
 | subject_info.certificate_letter_copy | string | false | 【单位证明函照片】<br>1、主体类型为政府机关、事业单位选传：<br>  （1）若上传，则审核通过后即可签约，无需汇款验证；<br>  （2）若未上传，则审核通过后，需汇款验证。<br>2、主体为个体户、企业、其他组织等，不需要上传本字段；<br>3、请参照 [示例图](https://kf.qq.com/faq/200114u2y2yQ200114uEz26z.html) 打印单位证明函，全部信息需打印，不支持手写商户信息，并加盖公章；<br>4、可上传1张图片，请填写通过[文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md)预先上传图片生成好的MediaID。 |
 | subject_info.finance_institution_info | object | false | 【金融机构许可证信息】 当主体是金融机构时，必填。 |
-| subject_info.finance_institution_info.finance_type | string | true | 【金融机构类型】 金融机构类型需与营业执照/登记证书上一致，可参考选择金融机构指引。<br>`BANK_AGENT`：银行业, 适用于商业银行、政策性银行、农村合作银行、村镇银行、开发性金融机构等<br>`PAYMENT_AGENT`：支付机构, 适用于非银行类支付机构<br>`INSURANCE`：保险业, 适用于保险、保险中介、保险代理、保险经纪等保险类业务<br>`TRADE_AND_SETTLE`：交易及结算类金融机构, 适用于交易所、登记结算类机构、银行卡清算机构、资金清算中心等<br>`OTHER`：其他金融机构, 适用于财务公司、信托公司、金融资产管理公司、金融租赁公司、汽车金融公司、贷款公司、货币经纪公司、消费金融公司、证券业、金融控股公司、股票、期货、货币兑换、小额贷款公司、金融资产管理、担保公司、商业保理公司、典当行、融资租赁公司、财经咨询等其他金融业务 |
+| subject_info.finance_institution_info.finance_type | string | true | 【金融机构类型】 金融机构类型需与营业执照/登记证书上一致，可参考选择金融机构指引。<br>`BANK_AGENT`：银行业, 适用于商业银行、政策性银行、农村合作银行、村镇银行、开发性金融机构等<br>`PAYMENT_AGENT`：支付机构, 适用于非银行类支付机构<br>`INSURANCE`：保险业, 适用于保险、保险中介、保险代理、保险经纪等保险类业务<br>`TRADE_AND_SETTLE`：交易及结算类金融机构, 适用于交易所、登记结算类机构、银行卡清算机构、资金清算中心等<br>`SMALL_LOAN`:  小额贷款机构，适用于取得小额贷款业务经营资质、不吸收公众存款、主要经营小额贷款业务的地方金融组织<br>`OTHER`：其他金融机构, 适用于财务公司、信托公司、金融资产管理公司、金融租赁公司、汽车金融公司、贷款公司、货币经纪公司、消费金融公司、证券业、金融控股公司、股票、期货、货币兑换、金融资产管理、担保公司、商业保理公司、典当行、融资租赁公司、财经咨询等其他金融业务 |
 | subject_info.finance_institution_info.finance_license_pics | array[string] | true | 【金融机构许可证图片】<br>1、照片应正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS；<br>2、上传彩色照片、彩色扫描件，复印件需加盖公章鲜章；<br>3、水印仅限于微信支付业务相关；<br>4、根据所属金融机构类型的许可证要求提供，详情查看 [金融机构指引](https://kf.qq.com/faq/220215IrMRZ3220215n6buiU.html)；<br>5、请提供为“申请商家主体”所属的许可证，可授权使用总公司/分公司的特殊资质；<br>6、最多可上传5张照片，请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传图片生成好的MediaID。 |
 | subject_info.identity_info | object | true | 【经营者/法定代表人身份证件】<br>1、个体户：请上传经营者的身份证件；<br>2、企业/社会组织：请上传法定代表人的身份证件；<br>3、政府机关/事业单位：请上传法定代表人/经办人的身份证件。 |
 | subject_info.identity_info.id_holder_type | string | false | 【证件持有人类型】<br>1、主体类型为政府机关/事业单位时选传：<br>（1）若上传的是法定代表人证件，则不需要上传该字段。<br>（2）若因政策保密等原因，无法提供法定代表人证件时，可上传经办人。 （经办人：经商户授权办理微信支付业务的人员，授权范围包括但不限于签约，入驻过程需完成账户验证）。<br>2、主体类型为小微/个人卖家/企业/个体户/社会组织时，默认为经营者/法定代表人，不需要上传该字段。<br>可选取值<br><ul><li>`LEGAL`:  经营者/法定代表人</li><li>`SUPER`:  经办人</li></ul> |
@@ -85,7 +85,7 @@
 | subject_info.identity_info.id_card_info.id_card_national | string | true | 【身份证国徽面照片】<br>1、请上传个体户经营者/法定代表人的身份证国徽面照片；<br>2、正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS；<br>3、请上传彩色照片or彩色扫描件，复印件需加盖公章鲜章，可添加“微信支付”相关水印（如微信支付认证），见【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】；<br>4、可上传1张图片，请填写通过[文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md)预先上传图片生成好的MediaID。 |
 | subject_info.identity_info.id_card_info.id_card_name | string(100) | true | 【身份证姓名】<br>1、请填写个体户经营者/法定代表人对应身份证的姓名；<br>2、长度为2-100个字符；<br>3、前后不能有空格、制表符、换行符；<br>4、不能仅含数字、特殊字符；<br>5、仅能填写数字、英文字母、汉字及特殊字符；<br>6、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
 | subject_info.identity_info.id_card_info.id_card_number | string | true | 【身份证号码】<br>1、请填写个体户经营者/法定代表人对应身份证的号码；<br>2、17位数字+1位数字&#124;X ，该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
-| subject_info.identity_info.id_card_info.id_card_address | string(128) | false | 【身份证居住地址】<br>1、主体类型为企业时，需要填写。其他主体类型，无需上传；<br>2、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室；<br>3、长度为4-128个字符；<br>4、前后不能有空格、制表符、换行符；<br>5、不能仅含数字、特殊字符；<br>6、仅能填写数字、英文字母、汉字及特殊字符；<br>7、仅支持utf-8格式；<br>8、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
+| subject_info.identity_info.id_card_info.id_card_address | string | false | 【身份证居住地址】<br>1、主体类型为企业时，需要填写。其他主体类型，无需上传；<br>2、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室；<br>3、长度为1-512个字符；<br>4、前后不能有空格、制表符、换行符；<br>5、不能仅含数字、特殊字符；<br>6、仅能填写数字、英文字母、汉字及特殊字符；<br>7、仅支持utf-8格式；<br>8、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
 | subject_info.identity_info.id_card_info.card_period_begin | string | true | 【身份证有效期开始时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式；<br>2、开始时间不能小于1900-01-01；<br>3、开始时间不能大于等于当前日期。 |
 | subject_info.identity_info.id_card_info.card_period_end | string | true | 【身份证有效期结束时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式或长期；<br>2、结束时间需大于开始时间。 |
 | subject_info.identity_info.id_doc_info | object | false | 【其他类型证件信息】当证件持有人类型为经营者/法定代表人且证件类型不为“身份证”时填写。 |
@@ -93,7 +93,7 @@
 | subject_info.identity_info.id_doc_info.id_doc_copy_back | string | false | 【证件反面照片】<br>1、若证件类型为往来通行证、外国人居留证、港澳居民居住证、台湾居民居住证时，上传证件反面照片；<br>2、若证件类型为护照，无需上传反面照片；<br>3、正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS；<br>4、请上传彩色照片or彩色扫描件，复印件需加盖公章鲜章，可添加“微信支付”相关水印（如微信支付认证），见【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】；<br>5、可上传1张图片，请填写通过[文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md)预先上传图片生成好的MediaID。 |
 | subject_info.identity_info.id_doc_info.id_doc_name | string(100) | true | 【证件姓名】<br>1、请填写经营者/法定代表人的证件姓名；<br>2、长度为2-100个字符；<br>3、前后不能有空格、制表符、换行符；<br>4、不能仅含数字、特殊字符；<br>5、仅能填写数字、英文字母、汉字及特殊字符；<br>6、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
 | subject_info.identity_info.id_doc_info.id_doc_number | string | true | 【证件号码】<br>1、请填写经营者/法定代表人的证件号码：<br>护照（限境外人士）：4-15位 数字&#124;字母&#124;连字符；<br>中国香港居民--来往内地通行证：H/h开头+8或10位数字/字母；<br>中国澳门居民--来往内地通行证：M/m开头+8或10位数字/字母；<br>中国台湾居民--来往大陆通行证：8位数字或10位数字；<br>外国人居留证：15位 数字&#124;字母；<br>台湾居民居住证/港澳居民居住证：17位数字+1位数字&#124;X；<br>2、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
-| subject_info.identity_info.id_doc_info.id_doc_address | string(128) | false | 【证件居住地址】<br>1、主体类型为企业时，需要填写。其他主体类型，无需上传；<br>2、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室；<br>3、长度为4-128个字符；<br>4、前后不能有空格、制表符、换行符；<br>5、不能仅含数字、特殊字符；<br>6、仅能填写数字、英文字母、汉字及特殊字符；<br>7、仅支持utf-8格式；<br>8、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
+| subject_info.identity_info.id_doc_info.id_doc_address | string | false | 【证件居住地址】<br>1、主体类型为企业时，需要填写。其他主体类型，无需上传；<br>2、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室；<br>3、长度为1-512个字符；<br>4、前后不能有空格、制表符、换行符；<br>5、不能仅含数字、特殊字符；<br>6、仅能填写数字、英文字母、汉字及特殊字符；<br>7、仅支持utf-8格式；<br>8、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
 | subject_info.identity_info.id_doc_info.doc_period_begin | string | true | 【证件有效期开始时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式；<br>2、开始时间不能小于1900-01-01；<br>3、开始时间不能大于等于当前日期。 |
 | subject_info.identity_info.id_doc_info.doc_period_end | string | true | 【证件有效期结束时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式或长期；<br>2、结束时间需大于开始时间。 |
 | subject_info.identity_info.owner | boolean | false | 【经营者/法定代表人是否为受益人】该字段即将下线处理，无需传入<br>主体类型为企业时，需要填写：<br>1、若经营者/法定代表人是最终受益人，则填写：true；<br>2、若经营者/法定代表人不是最终受益人，则填写：false。 |
@@ -103,7 +103,7 @@
 | subject_info.ubo_info_list.ubo_id_doc_copy_back | string | false | 【证件反面照片】<br>1、请上传受益人证件的反面照片；<br>2、若证件类型为身份证，请上传国徽面照片；<br>3、若证件类型为护照，无需上传反面照片；<br>4、正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS；<br>5、请上传彩色照片or彩色扫描件，复印件需加盖公章鲜章，可添加“微信支付”相关水印（如微信支付认证），见【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】；<br>6、可上传1张图片，请填写通过[文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md)预先上传图片生成好的MediaID。 |
 | subject_info.ubo_info_list.ubo_id_doc_name | string | true | 【证件姓名】<br>1、长度为2-100个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
 | subject_info.ubo_info_list.ubo_id_doc_number | string | true | 【证件号码】<br>1、可传身份证、来往内地通行证、来往大陆通行证、护照等证件号码，号码规范如下：<br>身份证（限中国大陆居民）：17位数字+1位数字&#124;X；<br>护照（限境外人士）：4-15位 数字&#124;字母&#124;连字符；<br>中国香港居民--来往内地通行证：H/h开头+8或10位数字/字母；<br>中国澳门居民--来往内地通行证：M/m开头+8或10位数字/字母；<br>中国台湾居民--来往大陆通行证：8位数字或10位数字；<br>外国人居留证：15位 数字&#124;字母；<br>台湾居民居住证/港澳居民居住证：17位数字+1位数字&#124;X。<br>2、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
-| subject_info.ubo_info_list.ubo_id_doc_address | string(128) | true | 【证件居住地址】<br>1、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室；<br>2、长度为4-128个字符；<br>3、前后不能有空格、制表符、换行符；<br>4、不能仅含数字、特殊字符；<br>5、仅能填写数字、英文字母、汉字及特殊字符；<br>6、仅支持utf-8格式；<br>7、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
+| subject_info.ubo_info_list.ubo_id_doc_address | string | true | 【证件居住地址】<br>1、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室；<br>2、长度为1-512个字符；<br>3、前后不能有空格、制表符、换行符；<br>4、不能仅含数字、特殊字符；<br>5、仅能填写数字、英文字母、汉字及特殊字符；<br>6、仅支持utf-8格式；<br>7、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md)。 |
 | subject_info.ubo_info_list.ubo_period_begin | string | true | 【证件有效期开始时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式；<br>2、开始时间不能小于1900-01-01；<br>3、开始时间不能大于等于当前日期。 |
 | subject_info.ubo_info_list.ubo_period_end | string | true | 【证件有效期结束时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式或长期；<br>2、结束时间需大于开始时间。 |
 | business_info | object | true | 【经营资料】 请填写商家的经营业务信息、售卖商品/提供服务场景信息 |
@@ -111,30 +111,30 @@
 | business_info.service_phone | string(32) | true | 【客服电话】 将在交易记录中向买家展示，请确保电话畅通以便平台回拨确认<br>1、前后不能有空格、制表符、换行符；<br>2、需满足以下任一条件；<br><ul><li>11位数字的手机号码；</li><li>5-20位数字、连字符“-”、加号“+”。</li></ul> |
 | business_info.sales_info | object | true | 【经营场景】 请根据实际经营情况，填写经营场景 |
 | business_info.sales_info.sales_scenes_type | array[string] | true | 【经营场景类型】<br>1、请勾选实际售卖商品/提供服务场景（至少一项），以便为你开通需要的支付权限；<br>2、建议只勾选目前必须的场景，以便尽快通过入驻审核，其他支付权限可在入驻后再根据实际需要发起申请<br>可选取值<br><ul><li>`SALES_SCENES_STORE`:  线下场所</li><li>`SALES_SCENES_MP`:  服务号与公众号</li><li>`SALES_SCENES_MINI_PROGRAM`:  小程序</li><li>`SALES_SCENES_WEB`:  互联网网站</li><li>`SALES_SCENES_APP`:  App</li><li>`SALES_SCENES_WEWORK`:  企业微信</li></ul> |
-| business_info.sales_info.biz_store_info | object | false | 【线下场所场景】<br>1、审核通过后，服务商可帮商户发起付款码支付、JSAPI支付；<br>2、当"经营场景类型"选择"SALES\_SCENES\_STORE"，该场景资料必填。 |
+| business_info.sales_info.biz_store_info | object | false | 【线下场所场景】<br>1、审核通过后，服务商可帮商户发起付款码支付、JSAPI支付；<br>2、当"经营场景类型"选择"SALES_SCENES_STORE"，该场景资料必填。 |
 | business_info.sales_info.biz_store_info.biz_store_name | string(50) | true | 【线下场所名称】 请填写门店名称<br>1、长度为1-50个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
 | business_info.sales_info.biz_store_info.biz_address_code | string(128) | true | 【线下场所省市编码】<br>1、只能由数字组成；<br>2、详细参见 [微信支付提供的省市对照表](https://pay.weixin.qq.com/doc/v3/partner/4012082815.md)。 |
 | business_info.sales_info.biz_store_info.biz_store_address | string(512) | true | 【线下场所地址】 请填写详细的经营场所信息，如有多个场所，选择一个主要场所填写即可。<br>1、长度为4-512个字符；<br>2、前后不能有空格、制表符、换行符；<br>3、不能仅含数字、特殊字符；<br>4、仅能填写数字、英文字母、汉字及特殊字符；<br>5、仅支持utf-8格式。 |
 | business_info.sales_info.biz_store_info.store_entrance_pic | array[string(1024)] | true | 【线下场所门头照片】<br>1、请上传门头正面照片（要求门店招牌、门框完整、清晰、可辨识）；若为停车场等无固定门头照片的经营场所，可上传岗亭/出入闸口。具体参考【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】；<br>2、请填写通过[文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md)预先上传图片生成好的MediaID。 |
 | business_info.sales_info.biz_store_info.indoor_pic | array[string(1024)] | true | 【线下场所内部照片】<br>1、请上传门店内部环境照片（可辨识经营内容）。若为停车场等无固定门头的经营场所，可上传停车场内部照片。具体参考【[指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】；<br>2、请填写通过[文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md)预先上传图片生成好的MediaID。 |
 | business_info.sales_info.biz_store_info.biz_sub_appid | string(256) | false | 【线下场所对应的商家AppID】<br>1、可填写与商家主体一致且已认证的服务号或公众号、小程序、APP的AppID，其中服务号或公众号AppID需是已认证的服务号、政府或媒体类型的公众号；<br>2、审核通过后，系统将额外为商家开通付款码支付、JSAPI支付的自有交易权限，并完成商家商户号与该AppID的绑定。 |
-| business_info.sales_info.mp_info | object | false | 【服务号或公众号场景】<br>1、审核通过后，服务商可帮商家发起JSAPI支付；<br>2、当"经营场景类型"选择"SALES\_SCENES\_MP"，该场景资料必填。 |
+| business_info.sales_info.mp_info | object | false | 【服务号或公众号场景】<br>1、审核通过后，服务商可帮商家发起JSAPI支付；<br>2、当"经营场景类型"选择"SALES_SCENES_MP"，该场景资料必填。 |
 | business_info.sales_info.mp_info.mp_appid | string(256) | false | 【服务商服务号或公众号AppID】<br>1、服务商服务号或公众号AppID、商家服务号或公众号AppID，二选一必填；<br>2、可填写当前服务商商户号已绑定的服务号或公众号AppID。 |
-| business_info.sales_info.mp_info.mp_sub_appid | string(256) | false | 【商家服务号或公众号AppID】<br>1、服务商服务号或公众号AppID、商家服务号或公众号AppID，二选一必填；<br>2、可填写与商家主体一致且已认证的服务号或公众号AppID，需是已认证的服务号、政府或媒体类型的公众号；<br>3、审核通过后，系统将发起特约商家商户号与该AppID的绑定（即配置为sub\_appid），服务商随后可在发起支付时选择传入该appid，以完成支付，并获取sub\_openid用于数据统计，营销等业务场景。 |
+| business_info.sales_info.mp_info.mp_sub_appid | string(256) | false | 【商家服务号或公众号AppID】<br>1、服务商服务号或公众号AppID、商家服务号或公众号AppID，二选一必填；<br>2、可填写与商家主体一致且已认证的服务号或公众号AppID，需是已认证的服务号、政府或媒体类型的公众号；<br>3、审核通过后，系统将发起特约商家商户号与该AppID的绑定（即配置为sub_appid），服务商随后可在发起支付时选择传入该appid，以完成支付，并获取sub_openid用于数据统计，营销等业务场景。 |
 | business_info.sales_info.mp_info.mp_pics | array[string(1024)] | true | 【服务号或公众号页面截图】<br>1、请提供展示商品/服务的页面截图/设计稿（最多5张），若服务号或公众号未建设完善或未上线请务必提供；<br>2、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传图片生成好的MediaID。 |
-| business_info.sales_info.mini_program_info | object | false | 【小程序场景】<br>1、审核通过后，服务商可帮商家发起JSAPI支付；<br>2、当"经营场景类型"选择"SALES\_SCENES\_MINI\_PROGRAM"，该场景资料必填。 |
+| business_info.sales_info.mini_program_info | object | false | 【小程序场景】<br>1、审核通过后，服务商可帮商家发起JSAPI支付；<br>2、当"经营场景类型"选择"SALES_SCENES_MINI_PROGRAM"，该场景资料必填。 |
 | business_info.sales_info.mini_program_info.mini_program_appid | string(256) | false | 【服务商小程序AppID】<br>1、服务商小程序AppID与商家小程序AppID，二选一必填；<br>2、可填写当前服务商商户号已绑定的小程序AppID。 |
-| business_info.sales_info.mini_program_info.mini_program_sub_appid | string(256) | false | 【商家小程序AppID】<br>1、服务商小程序AppID与商家小程序AppID，二选一必填；<br>2、请填写已认证的小程序AppID；<br>3、完成进件后，系统发起特约商户号与该AppID的绑定（即配置为sub\_appid可在发起支付时传入）<br>（1）若AppID主体与商家主体/服务商主体一致，则直接完成绑定；<br>（2）若AppID主体与商家主体/服务商主体不一致，则商户签约时显示《联合营运承诺函》，并且AppID的管理员需登录公众平台确认绑定意愿。 |
+| business_info.sales_info.mini_program_info.mini_program_sub_appid | string(256) | false | 【商家小程序AppID】<br>1、服务商小程序AppID与商家小程序AppID，二选一必填；<br>2、请填写已认证的小程序AppID；<br>3、完成进件后，系统发起特约商户号与该AppID的绑定（即配置为sub_appid可在发起支付时传入）<br>（1）若AppID主体与商家主体/服务商主体一致，则直接完成绑定；<br>（2）若AppID主体与商家主体/服务商主体不一致，则商户签约时显示《联合营运承诺函》，并且AppID的管理员需登录公众平台确认绑定意愿。 |
 | business_info.sales_info.mini_program_info.mini_program_pics | array[string(1024)] | false | 【小程序截图】<br>1、请提供展示商品/服务的页面截图/设计稿（最多5张），若小程序未建设完善或未上线 请务必提供；<br>2、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传图片生成好的MediaID。 |
-| business_info.sales_info.app_info | object | false | 【App场景】<br>1、审核通过后，服务商可帮商家发起App支付；<br>2、当"经营场景类型"选择"SALES\_SCENES\_APP"，该场景资料必填。 |
+| business_info.sales_info.app_info | object | false | 【App场景】<br>1、审核通过后，服务商可帮商家发起App支付；<br>2、当"经营场景类型"选择"SALES_SCENES_APP"，该场景资料必填。 |
 | business_info.sales_info.app_info.app_appid | string(256) | false | 【服务商应用AppID】<br>1、服务商应用AppID与商家应用AppID，二选一必填；<br>2、可填写当前服务商商户号已绑定的应用AppID。 |
-| business_info.sales_info.app_info.app_sub_appid | string(256) | false | 【商家应用AppID】<br>1、服务商应用AppID与商家应用AppID，二选一必填；<br>2、可填写与商家主体一致且已认证的应用AppID，需是已认证的App；<br>3、审核通过后，系统将发起特约商家商户号与该AppID的绑定（即配置为sub\_appid），服务商随后可在发起支付时选择传入该AppID，以完成支付，并获取sub\_openid用于数据统计，营销等业务场景。 |
+| business_info.sales_info.app_info.app_sub_appid | string(256) | false | 【商家应用AppID】<br>1、服务商应用AppID与商家应用AppID，二选一必填；<br>2、可填写与商家主体一致且已认证的应用AppID，需是已认证的App；<br>3、审核通过后，系统将发起特约商家商户号与该AppID的绑定（即配置为sub_appid），服务商随后可在发起支付时选择传入该AppID，以完成支付，并获取sub_openid用于数据统计，营销等业务场景。 |
 | business_info.sales_info.app_info.app_pics | array[string(1024)] | true | 【App截图】<br>1、请提供APP首页截图、尾页截图、应用内截图、支付页截图各1张；<br>2、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传图片生成好的MediaID。 |
-| business_info.sales_info.web_info | object | false | 【互联网网站场景】<br>1、审核通过后，服务商可帮商家发起JSAPI支付、Native支付；<br>2、当"经营场景类型"选择"SALES\_SCENES\_WEB"，该场景资料必填。 |
+| business_info.sales_info.web_info | object | false | 【互联网网站场景】<br>1、审核通过后，服务商可帮商家发起JSAPI支付、Native支付；<br>2、当"经营场景类型"选择"SALES_SCENES_WEB"，该场景资料必填。 |
 | business_info.sales_info.web_info.domain | string(1024) | true | 【互联网网站域名】<br>1、如为PC端商城、智能终端等场景，可上传官网链接；<br>2、网站域名需ICP备案，若备案主体与申请主体不同，请上传加盖公章的网站授权函。 |
 | business_info.sales_info.web_info.web_authorisation | string(1024) | false | 【网站授权函】<br>1、若备案主体与申请主体不同，请务必上传加盖公章的[网站授权函.doc](https://gtimg.wechatpay.cn/resource/xres/mmpaydoc/static/attachment/bb55b16e3825a5952a531d55fba0f382/网站授权函.doc)；<br>2、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传图片生成好的MediaID。 |
-| business_info.sales_info.web_info.web_appid | string(256) | false | 【互联网网站对应的商家AppID】<br>1、可填写已认证的服务号或公众号、小程序、APP的AppID，其中服务号或公众号AppID需是已认证的服务号、政府或媒体类型的公众号；<br>2、完成进件后，系统发起特约商户号与该AppID的绑定（即配置为sub\_appid，可在发起支付时传入）<br>  （1）若APPID主体与商家主体一致，则直接完成绑定；<br>  （2）若APPID主体与商家主体不一致，则商户签约时显示《联合营运承诺函》，并且 AppID的管理员需登录公众平台确认绑定意愿；（ 暂不支持绑定异主体的应用APPID）。 |
-| business_info.sales_info.wework_info | object | false | 【企业微信场景】<br>1、审核通过后，服务商可帮商家发起企业微信支付；<br>2、当"经营场景类型"选择"SALES\_SCENES\_WEWORK"，该场景资料必填。 |
+| business_info.sales_info.web_info.web_appid | string(256) | false | 【互联网网站对应的商家AppID】<br>1、可填写已认证的服务号或公众号、小程序、APP的AppID，其中服务号或公众号AppID需是已认证的服务号、政府或媒体类型的公众号；<br>2、完成进件后，系统发起特约商户号与该AppID的绑定（即配置为sub_appid，可在发起支付时传入）<br>  （1）若APPID主体与商家主体一致，则直接完成绑定；<br>  （2）若APPID主体与商家主体不一致，则商户签约时显示《联合营运承诺函》，并且 AppID的管理员需登录公众平台确认绑定意愿；（ 暂不支持绑定异主体的应用APPID）。 |
+| business_info.sales_info.wework_info | object | false | 【企业微信场景】<br>1、审核通过后，服务商可帮商家发起企业微信支付；<br>2、当"经营场景类型"选择"SALES_SCENES_WEWORK"，该场景资料必填。 |
 | business_info.sales_info.wework_info.sub_corp_id | string(256) | true | 【商家企业微信CorpID】<br>1、可填写与商家主体一致且已认证的企业微信CorpID；<br>2、审核通过后，系统将为商家开通企业微信专区的自有交易权限，并完成商家商户号与该AppID的绑定，商家可自行发起交易。 |
 | business_info.sales_info.wework_info.wework_pics | array[string(1024)] | true | 【企业微信页面截图】<br>1、最多可上传5张照片；<br>2、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760490.md) 预先上传图片生成好的MediaID。 |
 | settlement_info | object | true | 【结算规则】 请填写商家的结算费率规则、特殊资质等信息 |
@@ -172,23 +172,23 @@
 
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
-| 400 | APPLYMENT\_NOTEXIST | 申请单不存在 | 确认入参，传入正确的申请单编号 |
-| 400 | PARAM\_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
-| 400 | PROCESSING | 存在流程进行中的申请单，请检查是否重入 | 可通过[查询申请单状态](https://pay.weixin.qq.com/doc/v3/partner/4012697168.md)查看此申请单的申请状态，或更换business\_code提交新的申请单 |
-| 403 | NO\_AUTH | 商户权限异常 | 请确认是否已经开通相关权限 |
-| 403 | REQUEST\_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
-| 403 | REQUEST\_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
-| 403 | REQUEST\_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
-| 429 | RATE\_LIMITED | 频率限制 | 请降低调用频率 |
+| 400 | APPLYMENT_NOTEXIST | 申请单不存在 | 确认入参，传入正确的申请单编号 |
+| 400 | PARAM_ERROR | 图片文件为空 | 商户更换文件后，重新调用 |
+| 400 | PROCESSING | 存在流程进行中的申请单，请检查是否重入 | 可通过[查询申请单状态](https://pay.weixin.qq.com/doc/v3/partner/4012697168.md)查看此申请单的申请状态，或更换business_code提交新的申请单 |
+| 403 | NO_AUTH | 商户权限异常 | 请确认是否已经开通相关权限 |
+| 403 | REQUEST_BLOCKED | 未知图片类型 | 图片类型必须为JPG、BMP、PNG |
+| 403 | REQUEST_BLOCKED | 图片meta信息不一致 | 请检查meta信息是否正确 |
+| 403 | REQUEST_BLOCKED | 签名信息不匹配 | 请检查签名信息 |
+| 429 | RATE_LIMITED | 频率限制 | 请降低调用频率 |
 
 请求示例
 
```

### 提交申请单
- ID: `4012722388`
- 路径: 商户开户意愿确认 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012722388.md
- 更新时间变更: 2026-12-25 07:19:17 -> 2026-12-30 03:02:59
- 本地文件: `pages/4012722388.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 渠道商可以通过该接口向微信支付提交商户的联系人、主体等信息，根据指引完成商户开户意愿确认。
 
```

### 下载平台证书
- ID: `4012715700`
- 路径: 平台证书 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012715700.md
- 更新时间变更: 2024-10-15 08:45:31 -> 2026-12-30 03:49:11
- 本地文件: `pages/4012715700.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.10.15
+>更新时间：2026.12.30
 
 提示
 
@@ -54,7 +54,7 @@
 | data.effective_time | integer | false | 【证书启用时间】 启用证书的时间，时间格式为RFC3339。每个平台证书的启用时间是固定的。 |
 | data.expire_time | integer | false | 【证书弃用时间】 弃用证书的时间，时间格式为RFC3339。更换平台证书前，会提前24小时修改老证书的弃用时间，接口返回新老两个平台证书。更换完成后，接口会返回最新的平台证书。 |
 | data.encrypt_certificate | object | true | 【证书信息】 证书内容 |
-| data.encrypt_certificate.algorithm | string(32) | true | 【加密证书的算法】 对开启结果数据进行加密的加密算法，目前只支持AEAD\_AES\_256\_GCM。 |
+| data.encrypt_certificate.algorithm | string(32) | true | 【加密证书的算法】 对开启结果数据进行加密的加密算法，目前只支持AEAD_AES_256_GCM。 |
 | data.encrypt_certificate.nonce | string(16) | true | 【加密证书的随机串】 对应到加密算法中的IV。 |
 | data.encrypt_certificate.associated_data | string(16) | false | 【加密证书的附加数据】 加密证书的附加数据，固定为“certificate"。 |
 | data.encrypt_certificate.ciphertext | string(1048576) | true | 【加密后的证书内容】 使用API KEY和上述参数，可以解密出平台证书的明文。证书明文为PEM格式。（注意：更换证书时会出现PEM格式中的证书失效时间与接口返回的证书弃用时间不一致的情况） |
@@ -78,8 +78,8 @@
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
@@ -89,8 +89,8 @@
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

### 提交申请单
- ID: `4012713017`
- 路径: 平台收付通-电商交易解决方案 > 商户进件 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012713017.md
- 更新时间变更: 2025-02-28 12:07:34 -> 2026-12-30 08:17:52
- 本地文件: `pages/4012713017.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.02.28
+>更新时间：2026.12.30
 
 电商平台，可使用该接口，帮助其二级商户进件成为微信支付商户。
 
@@ -53,10 +53,10 @@
 | business_license_info.business_license_number | string | true | 【营业执照注册号】<br>1、主体为“个体工商户”时，请填写营业执照上的注册号/统一社会信用代码，格式需满足以下任一条件：<br>-15位数字<br>-18位阿拉伯数字或大写英文字母（不得包含英文字母I/O/Z/S/V），并且以9开头<br>2、主体为“企业”时，请填写营业执照上的注册号/统一社会信用代码，格式如下：<br>-18位阿拉伯数字或大写英文字母（不得包含英文字母I/O/Z/S/V），并且以9开头 |
 | business_license_info.merchant_name | string(128) | true | 【商户名称】 请填写登记证书上的商户名称<br>1、长度为2-128个字符<br>2、前后不能有空格、制表符、换行符<br>3、不能仅含数字、特殊字符<br>4、仅能填写数字、英文字母、汉字及特殊字符<br>5、仅支持utf-8格式<br>6、个体户证件为以下情况时，按照个体户XXX命名（XXX是营业执照经营人姓名）：营业执照登记名称为空、仅含数字、仅含特殊字符、“无”、“无字号”<br>7、个体户不能使用“企业”“公司”或“农民专业合作社”结尾 |
 | business_license_info.legal_person | string(100) | true | 【经营者/法定代表人姓名】<br>请填写证件的经营者/法定代表人姓名<br>1、长度为2-100个字符<br>2、前后不能有空格、制表符、换行符<br>3、不能仅含特殊字符<br>4、仅能填写数字、英文字母、汉字及特殊字符 |
-| business_license_info.company_address | string(128) | false | 【注册地址】 1、 主体为“政府机关/事业单位/社会组织”时必填，请填写登记证书的注册地址。<br>2、主体为“企业/个体户”时建议填写营业执照的注册地址，若该字段未填写，系统将会查询国家工商信息填入。需注意若工商信息查询不到，则会被审核驳回。<br>3、长度为4-128个字符<br>4、前后不能有空格、制表符、换行符<br>5、不能仅含数字、特殊字符<br>6、仅能填写数字、英文字母、汉字及特殊字符<br>7、仅支持utf-8格式 |
+| business_license_info.company_address | string | false | 【注册地址】 1、 主体为“政府机关/事业单位/社会组织”时必填，请填写登记证书的注册地址。<br>2、主体为“企业/个体户”时建议填写营业执照的注册地址，若该字段未填写，系统将会查询国家工商信息填入。需注意若工商信息查询不到，则会被审核驳回。<br>3、长度为1-512个字符<br>4、前后不能有空格、制表符、换行符<br>5、不能仅含数字、特殊字符<br>6、仅能填写数字、英文字母、汉字及特殊字符<br>7、仅支持utf-8格式 |
 | business_license_info.business_time | string | false | 【营业期限】 1、主体为“政府机关/事业单位/社会组织”时必填，请填写证件有效期。<br>2、主体为“企业/个体户”时建议填写，若该字段未填写，系统将会查询国家工商信息填入，需注意若工商信息查询不到，则会被审核驳回；若该字段填写且证件有效期结束时间大于等于2099-01-01，系统将默认处理为“长期”。<br>3、日期格式应满足合法的YYYY-MM-DD格式。<br>4、开始时间不能小于1900-01-01。<br>5、若证件有效期为长期，请填写：长期。<br>6、开始时间不能大于等于当前日期，结束时间需大于开始时间。 |
 | finance_institution_info | object | false | 【金融机构许可证信息】 当主体是金融机构时，必填 |
-| finance_institution_info.finance_type | string | true | 【金融机构类型】<br>金融机构类型需与营业执照/登记证书上一致，可参考选择 [金融机构指引](https://kf.qq.com/faq/220215IrMRZ3220215n6buiU.html)。<br>`BANK_AGENT`: 适用于商业银行、政策性银行、农村合作银行、村镇银行、开发性金融机构等<br>`PAYMENT_AGENT`: 适用于非银行类支付机构<br>`INSURANCE`: 适用于保险、保险中介、保险代理、保险经纪等保险类业务<br>`TRADE_AND_SETTLE`: 适用于交易所、登记结算类机构、银行卡清算机构、资金清算中心等<br>`OTHER`: 适用于财务公司、信托公司、金融资产管理公司、金融租赁公司、汽车金融公司、贷款公司、货币经纪公司、消费金融公司、证券业、金融控股公司、股票、期货、货币兑换、小额贷款公司、金融资产管理、担保公司、商业保理公司、典当行、融资租赁公司、财经咨询等其他金融业务 |
+| finance_institution_info.finance_type | string | true | 【金融机构类型】<br>金融机构类型需与营业执照/登记证书上一致，可参考选择 [金融机构指引](https://kf.qq.com/faq/220215IrMRZ3220215n6buiU.html)。<br>`BANK_AGENT`: 适用于商业银行、政策性银行、农村合作银行、村镇银行、开发性金融机构等<br>`PAYMENT_AGENT`: 适用于非银行类支付机构<br>`INSURANCE`: 适用于保险、保险中介、保险代理、保险经纪等保险类业务<br>`TRADE_AND_SETTLE`: 适用于交易所、登记结算类机构、银行卡清算机构、资金清算中心等<br>`SMALL_LOAN`:  小额贷款机构，适用于取得小额贷款业务经营资质、不吸收公众存款、主要经营小额贷款业务的地方金融组织<br>`OTHER`: 适用于财务公司、信托公司、金融资产管理公司、金融租赁公司、汽车金融公司、贷款公司、货币经纪公司、消费金融公司、证券业、金融控股公司、股票、期货、货币兑换、金融资产管理、担保公司、商业保理公司、典当行、融资租赁公司、财经咨询等其他金融业务 |
 | finance_institution_info.finance_license_pics | array | true | 【金融机构许可证图片】<br>1、根据所属金融机构类型的许可证要求提供，详情查看 [金融机构指引](https://kf.qq.com/faq/220215IrMRZ3220215n6buiU.html)。<br>2、请提供为“申请商家主体”所属的许可证，可授权使用总公司/分公司的特殊资质。<br>3、最多可上传5张照片，请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 预先上传图片生成好的MediaID。<br>4、图片要求：<br>（1）照片应正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS；<br>（2）上传彩色照片、彩色扫描件，复印件需加盖公章鲜章。<br>（3）水印仅限于微信支付业务相关。 |
 | id_holder_type | string | false | 【证件持有人类型】1、主体类型为政府机关/事业单位时选传：<br>（1）若上传的是法定代表人证件，则不需要上传该字段。<br>（2）若因政策保密等原因，无法提供法定代表人证件时，可上传经办人。 （经办人：经商户授权办理微信支付业务的人员，授权范围包括但不限于签约，入驻过程需完成账户验证）。<br>2、主体类型为小微/个人卖家/企业/个体户/社会组织时，默认为经营者/法定代表人，不需要上传该字段。<br>可选取值<br><ul><li>`LEGAL`:  经营者/法定代表人</li><li>`SUPER`:  经办人</li></ul> |
 | id_doc_type | string | false | 【经营者/法定代表人证件类型】<br>1、当证件持有人类型为经营者/法定代表人时，需要填写。其他情况，无需上传。<br>2、主体为“小微/个人卖家”，仅支持选择身份证。<br>3、主体为“个体户/企业/事业单位/社会组织”：可选择任一证件类型，主体为“政府机关”仅支持中国大陆居民-身份证类型。<br>4、若没有填写，系统默认选择：身份证。<br>可选取值<br><ul><li>`IDENTIFICATION_TYPE_MAINLAND_IDCARD`:  中国大陆居民-身份证</li><li>`IDENTIFICATION_TYPE_OVERSEA_PASSPORT`:  其他国家或地区居民-护照</li><li>`IDENTIFICATION_TYPE_HONGKONG`:  中国香港居民--来往内地通行证</li><li>`IDENTIFICATION_TYPE_MACAO`:  中国澳门居民--来往内地通行证</li><li>`IDENTIFICATION_TYPE_TAIWAN`:  中国台湾居民--来往大陆通行证</li><li>`IDENTIFICATION_TYPE_FOREIGN_RESIDENT`:  外国人居留证</li><li>`IDENTIFICATION_TYPE_HONGKONG_MACAO_RESIDENT`:  港澳居民居住证</li><li>`IDENTIFICATION_TYPE_TAIWAN_RESIDENT`:  台湾居民居住证</li></ul> |
@@ -82,7 +82,7 @@
 | ubo_info_list.ubo_id_doc_copy_back | string | false | 【证件反面照片】<br>1、请上传受益人证件的反面照片。<br>2、若证件类型为身份证，请上传国徽面照片。<br>3、若证件类型为护照，无需上传反面照片。<br>4、正面拍摄、清晰、四角完整、无反光或遮挡；不得翻拍、截图、镜像、PS。<br>5、请上传彩色照片or彩色扫描件，复印件需加盖公章鲜章，可添加“微信支付”相关水印（如微信支付认证），见【 [指引文档](https://kf.qq.com/faq/230615MjMBRf230615NNn2yY.html)】<br>6、可上传1张图片，请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 预先上传图片生成好的MediaID。 |
 | ubo_info_list.ubo_id_doc_name | string(100) | false | 【证件姓名】<br>1、长度为2-100个字符<br>2、前后不能有空格、制表符、换行符<br>3、不能仅含数字、特殊字符<br>4、仅能填写数字、英文字母、汉字及特殊字符<br>5、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md) |
 | ubo_info_list.ubo_id_doc_number | string | false | 【证件号码】<br>1、可传身份证、来往内地通行证、来往大陆通行证、护照等证件号码，号码规范如下：<br>身份证（限中国大陆居民)：17位数字+1位数字&#124;X<br>护照（限境外人士）：4-15位 数字&#124;字母&#124;连字符<br>中国香港居民--来往内地通行证：H/h开头+8或10位数字/字母<br>中国澳门居民--来往内地通行证：M/m开头+8或10位数字/字母<br>中国台湾居民--来往大陆通行证：8位数字或10位数字<br>外国人居留证：15位 数字&#124;字母<br>台湾居民居住证/港澳居民居住证：17位数字+1位数字&#124;X<br>2、该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md) |
-| ubo_info_list.ubo_id_doc_address | string(128) | false | 【证件居住地址】 1、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室<br>2、长度为4-128个字符<br>3、前后不能有空格、制表符、换行符<br>4、不能仅含数字、特殊字符<br>5、仅能填写数字、英文字母、汉字及特殊字符<br>6、仅支持utf-8格式<br>7、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md) |
+| ubo_info_list.ubo_id_doc_address | string | false | 【证件居住地址】 1、请按照身份证住址填写，如广东省深圳市南山区xx路xx号xx室<br>2、长度为1-512个字符<br>3、前后不能有空格、制表符、换行符<br>4、不能仅含数字、特殊字符<br>5、仅能填写数字、英文字母、汉字及特殊字符<br>6、仅支持utf-8格式<br>7、 该字段需要使用微信支付公钥加密（推荐），请参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/partner/4013038589.md#Q%3A-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID%3F)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059044.md)，也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/partner/4013059181.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/partner/4013059053.md) |
 | ubo_info_list.ubo_id_doc_period_begin | string | false | 【证件有效期开始时间】 1、日期格式应满足合法的YYYY-MM-DD格式<br>2、开始时间不能小于1900-01-01<br>3、开始时间不能大于等于当前日期 |
 | ubo_info_list.ubo_id_doc_period_end | string | false | 【证件有效期结束时间】<br>1、日期格式应满足合法的YYYY-MM-DD格式或长期<br>2、结束时间大于开始时间 |
 | account_info | object | true | 【结算账户信息】 请填写商家提现收款的银行账户信息。 |
@@ -108,7 +108,7 @@
 | sales_scene_info.store_name | string(256) | true | 【店铺名称】<br>请填写店铺全称。 |
 | sales_scene_info.store_url | string(1024) | false | 【店铺链接】<br>1、店铺二维码or店铺链接二选一必填。<br>2、请填写可直接访问店铺主页的链接，需符合网站规范，必须以https://或http://开头，不能有转义字符。 |
 | sales_scene_info.store_qr_code | string(256) | false | 【店铺二维码】<br>1、店铺二维码 or 店铺链接二选一必填。<br>2、若为电商小程序，可上传店铺页面的小程序二维码。<br>3、请填写通过 [文件上传API](https://pay.weixin.qq.com/doc/v3/partner/4012760432.md) 预先上传图片生成好的MediaID，仅能上传1张图片。 |
-| sales_scene_info.mini_program_sub_appid | string(256) | false | 【商家小程序APPID】<br>1、商户自定义字段，可填写已认证的小程序AppID，认证主体需与二级商户主体一致；<br>2、完成入驻后， 系统发起二级商户号与该AppID的绑定（即配置为sub\_appid，可在发起支付时传入） |
+| sales_scene_info.mini_program_sub_appid | string(256) | false | 【商家小程序APPID】<br>1、商户自定义字段，可填写已认证的小程序AppID，认证主体需与二级商户主体一致；<br>2、完成入驻后， 系统发起二级商户号与该AppID的绑定（即配置为sub_appid，可在发起支付时传入） |
 | settlement_info | object | false | 【结算规则】<br>请填写商家的结算费率规则、所属行业等信息。若电商平台未传入，系统将填写默认值 |
 | settlement_info.settlement_id | integer | false | 【结算规则ID】<br>1、选填，请选择二级商户的结算规则ID，需匹配电商平台开通工具箱选择的费率档位，详细参见 [电商二级商户结算规则对照表](https://kf.qq.com/faq/220228qEfuAz220228bMFji6.html)；<br>2、若电商平台未传入，将默认选择0.6%费率对应的结算规则id； |
 | settlement_info.qualification_type | string(200) | false | 【所属行业】<br>1、选填，请填写二级商户所属的行业名称，映射特殊资质要求，详细参见 [电商二级商户结算规则对照表](https://kf.qq.com/faq/220228qEfuAz220228bMFji6.html)；<br>2、若电商平台未传入，将默认填写无需特殊资质的行业名称； |
@@ -130,18 +130,18 @@
 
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
-| 400 | RESOURCE\_ALREADY\_EXISTS | 存在流程进行中的申请单，请检查是否重入 | 可通过查询申请状态查看此申请单的申请状态，或更换out\_request\_no提交新的申请单 |
-| 403 | NO\_AUTH | 商户权限异常 | 请确认是否已经开通相关权限 |
-| 404 | RESOURCE\_NOT\_EXISTS | 申请单不存在 | 确认入参，传入正确的申请单编号 |
+| 400 | RESOURCE_ALREADY_EXISTS | 存在流程进行中的申请单，请检查是否重入 | 可通过查询申请状态查看此申请单的申请状态，或更换out_request_no提交新的申请单 |
+| 403 | NO_AUTH | 商户权限异常 | 请确认是否已经开通相关权限 |
+| 404 | RESOURCE_NOT_EXISTS | 申请单不存在 | 确认入参，传入正确的申请单编号 |
 
 请求示例
 
```

### JSAPI下单
- ID: `4012714678`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714678.md
- 更新时间变更: 2026-12-25 02:45:39 -> 2026-12-30 02:27:31
- 本地文件: `pages/4012714678.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -43,7 +43,7 @@
 | amount | object | true | 【订单金额】 订单金额信息 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
 | amount.currency | string(16) | false | 【货币类型】 CNY：人民币，境内商户号仅支持人民币。 |
-| payer | PartnerJsapiReqPayerInfo | true | 【支付者 】 支付者信息。<br>sp_openid 和 sub_openid 两个字段必须要填一个 |
+| payer | object | true | 【支付者 】 支付者信息。<br>sp_openid 和 sub_openid 两个字段必须要填一个 |
 | payer.sp_openid | string(128) | false | 【用户服务标识】 用户在服务商AppID下的唯一标识。 下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
 | payer.sub_openid | string(128) | false | 【用户子标识】 用户在子商户AppID下的唯一标识。若传sub_openid，那sub_appid必填。下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
 | detail | object | false | 【商品详情】 商品详情描述，该结构去除多余空格换行压缩后，总长度不能超过6144字节。 |
```

### 小程序下单
- ID: `4012714911`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714911.md
- 更新时间变更: 2026-12-25 02:45:39 -> 2026-12-30 02:27:31
- 本地文件: `pages/4012714911.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -43,7 +43,7 @@
 | amount | object | true | 【订单金额】 订单金额信息 |
 | amount.total | integer | true | 【总金额】 订单总金额，单位为分。 |
 | amount.currency | string(16) | false | 【货币类型】 CNY：人民币，境内商户号仅支持人民币。 |
-| payer | PartnerJsapiReqPayerInfo | true | 【支付者 】 支付者信息。<br>sp_openid 和 sub_openid 两个字段必须要填一个 |
+| payer | object | true | 【支付者 】 支付者信息。<br>sp_openid 和 sub_openid 两个字段必须要填一个 |
 | payer.sp_openid | string(128) | false | 【用户服务标识】 用户在服务商AppID下的唯一标识。 下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
 | payer.sub_openid | string(128) | false | 【用户子标识】 用户在子商户AppID下的唯一标识。若传sub_openid，那sub_appid必填。下单前需获取到用户的OpenID， [OpenID获取详见](https://pay.weixin.qq.com/doc/v3/partner/4012081935.md#OpenID)。 |
 | detail | object | false | 【商品详情】 商品详情描述，该结构去除多余空格换行压缩后，总长度不能超过6144字节。 |
```

### H5下单
- ID: `4012714759`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012714759.md
- 更新时间变更: 2026-12-25 02:46:19 -> 2026-12-30 02:19:15
- 本地文件: `pages/4012714759.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的预支付交易会话标识后再按Native、JSAPI、App等不同场景生成交易串调起支付。
 
@@ -60,7 +60,7 @@
 | scene_info.store_info.name | string(256) | false | 【门店名称】 商户侧门店名称 |
 | scene_info.store_info.area_code | string(32) | false | 【地区编码】 地区编码，详细请见 [省市区编号对照表](https://pay.weixin.qq.com/doc/v3/partner/4012082815.md)。 |
 | scene_info.store_info.address | string(512) | false | 【详细地址】 详细的商户门店地址 |
-| scene_info.h5_info | H5Info | true | 【H5场景信息】 H5场景信息 |
+| scene_info.h5_info | object | true | 【H5场景信息】 H5场景信息 |
 | scene_info.h5_info.type | string(32) | true | 【场景类型】 场景类型 |
 | scene_info.h5_info.app_name | string(64) | false | 【应用名称】 应用名称 |
 | scene_info.h5_info.app_url | string(128) | false | 【网站URL】 网站URL |
```

### 合单下单-JSAPI
- ID: `4012760615`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760615.md
- 更新时间变更: 2026-12-25 02:38:01 -> 2026-12-30 03:43:59
- 本地文件: `pages/4012760615.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
@@ -34,7 +34,7 @@
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md)。 |
-| sub_orders | array[UnionSubOrder] | true | 【商品单信息】商品单列表，最多支持商品单条数：50。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表，最多支持商品单条数：50。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单发起方商户号，与发起方Appid有绑定关系 |
 | sub_orders.attach | string(128) | true | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用。 |
 | sub_orders.amount | object | true | 【订单金额】 订单金额 |
```

### 合单下单-APP
- ID: `4012760622`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760622.md
- 更新时间变更: 2026-12-25 07:10:32 -> 2026-12-30 03:27:14
- 本地文件: `pages/4012760622.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
@@ -34,7 +34,7 @@
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
-| sub_orders | array[ReqSubOrderCompatible] | true | 【商品单信息】 商品单列表，最多支持商品单条数：50。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，最多支持商品单条数：50。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 商品单发起方商户号，与发起方Appid有绑定关系 |
 | sub_orders.attach | string(128) | true | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用。 |
 | sub_orders.amount | object | true | 【订单金额】 订单金额 |
```

### 合单下单-H5
- ID: `4012760626`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760626.md
- 更新时间变更: 2026-12-25 02:36:37 -> 2026-12-30 04:22:41
- 本地文件: `pages/4012760626.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
@@ -40,7 +40,7 @@
 | scene_info.h5_info.app_url | string(128) | false | 【网站URL】 网站URL |
 | scene_info.h5_info.bundle_id | string(128) | false | 【iOS平台BundleID】 iOS平台BundleID |
 | scene_info.h5_info.package_name | string(128) | false | 【Android平台PackageName】 Android平台PackageName |
-| sub_orders | array[ReqSubOrder] | true | 【商品单信息】 商品单列表，最多支持商品单条数：50。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，最多支持商品单条数：50。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 商品单发起方商户号，与发起方Appid有绑定关系 |
 | sub_orders.attach | string(128) | true | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用。 |
 | sub_orders.amount | object | true | 【订单金额】 订单金额，指定面值和币种。 |
```

### 合单下单-NATIVE
- ID: `4012760629`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760629.md
- 更新时间变更: 2026-12-25 02:16:37 -> 2026-12-30 03:43:59
- 本地文件: `pages/4012760629.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
@@ -34,7 +34,7 @@
 | scene_info | object | false | 【场景信息】 场景信息 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID) |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md) |
-| sub_orders | array[ReqSubOrder] | true | 【商品单信息】 商品单列表，最多支持商品单条数：50。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表，最多支持商品单条数：50。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 商品单发起方商户号，与发起方Appid有绑定关系 |
 | sub_orders.attach | string(128) | true | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用。 |
 | sub_orders.amount | object | true | 【订单金额】 订单金额，指定面值和币种。 |
```

### 合单下单-小程序
- ID: `4012760633`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012760633.md
- 更新时间变更: 2026-12-25 02:38:01 -> 2026-12-30 03:43:59
- 本地文件: `pages/4012760633.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.12.25
+>更新时间：2026.12.30
 
 使用合单支付接口，用户只输入一次密码，即可完成多个订单的支付。目前最多一次可支持50笔订单进行合单支付。
 
@@ -34,7 +34,7 @@
 | scene_info | object | false | 【场景信息】 支付场景描述。 |
 | scene_info.device_id | string(16) | false | 【商户端设备号】 终端设备号(门店号或收银设备ID)。 |
 | scene_info.payer_client_ip | string(45) | true | 【用户终端IP】 用户端实际IP，支持IPv4和IPv6两种格式的IP地址。<br>IP获取请参考 [获取用户IP指引](https://pay.weixin.qq.com/doc/v2/merchant/4011937139.md)。 |
-| sub_orders | array[UnionSubOrder] | true | 【商品单信息】商品单列表，最多支持商品单条数：50。 |
+| sub_orders | array[object] | true | 【商品单信息】商品单列表，最多支持商品单条数：50。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】商品单发起方商户号，与发起方Appid有绑定关系 |
 | sub_orders.attach | string(128) | true | 【附加数据】 附加数据，在查询API和支付通知中原样返回，可作为自定义参数使用。 |
 | sub_orders.amount | object | true | 【订单金额】 订单金额 |
```

### 合单关闭订单
- ID: `4012761093`
- 路径: 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012761093.md
- 更新时间变更: 2024-10-24 07:09:52 -> 2026-12-30 03:29:52
- 本地文件: `pages/4012761093.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.10.24
+>更新时间：2026.12.30
 
 合单支付订单只能使用此合单关单api完成关单。
 
@@ -33,11 +33,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | combine_appid | string(32) | true | 【合单Appid】 合单发起方的Appid |
-| sub_orders | array[ReqCloseSubOrder] | true | 【商品单信息】 商品单列表。 |
+| sub_orders | array[object] | true | 【商品单信息】 商品单列表。 |
 | sub_orders.mchid | string(32) | true | 【商品单商户号】 商品单商户号，与合单发起方的Appid有绑定关系 |
-| sub_orders.out_trade_no | string(32) | true | 【商品单订单号】 商户系统内部对商品单定义的订单号，要求32个字符内，只能是数字、大小写字母\_-&#124;\* ，且在同一个商户号下唯一。 |
+| sub_orders.out_trade_no | string(32) | true | 【商品单订单号】 商户系统内部对商品单定义的订单号，要求32个字符内，只能是数字、大小写字母_-&#124;* ，且在同一个商户号下唯一。 |
 | sub_orders.sub_mchid | string(32) | true | 【特约商户商户号】 特约商户商户号 |
-| sub_orders.sub_appid | string(32) | false | 【服务商模式下，sub\_mchid对应的sub\_appid】 服务商模式下，sub\_mchid对应的sub\_appid。 |
+| sub_orders.sub_appid | string(32) | false | 【服务商模式下，sub_mchid对应的sub_appid】 服务商模式下，sub_mchid对应的sub_appid。 |
 ## 应答参数
 
 无应答包体
@@ -47,33 +47,33 @@
 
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
-| 400 | INVALID\_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
-| 400 | INVALID\_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
-| 400 | MCH\_NOT\_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
-| 400 | ORDER\_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
-| 401 | SIGN\_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
+| 400 | APPID_MCHID_NOT_MATCH | AppID和mch_id不匹配 | 请确认AppID和mch_id是否匹配 |
+| 400 | INVALID_REQUEST | 输入的请求非法，请求关单的子单信息与下单时的子单信息不一致 | 请检查关单传入的子单信息与下单时传入的子单信息或子单数量是否一致 |
+| 400 | INVALID_REQUEST | 无效请求 | 请根据接口返回的详细信息检查 |
+| 400 | MCH_NOT_EXISTS | 商户号不存在 | 请检查商户号是否正确 |
+| 400 | ORDER_CLOSED | 订单已关闭 | 当前订单已关闭，请重新下单 |
+| 401 | SIGN_ERROR | 签名错误 | 请检查签名参数和方法是否都符合签名算法要求 |
 | 403 | ACCOUNTERROR | 账号异常 | 用户账号异常，无需更多操作 |
 | 403 | NOAUTH | 商户无权限 | 请商户前往申请此接口相关权限 |
 | 403 | NOTENOUGH | 余额不足 | 用户账号余额不足，请用户充值或更换支付卡后再支付 |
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

## 附录：所有页面清单

<details>
<summary>点击查看全部 951 个页面</summary>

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
| 17 | [申请退款](pages/4012739034.md) | `4012739034` | 2026-12-30 02:36:51 | JSAPI支付 > API列表 |
| 18 | [查询单笔退款（按商户退款单号）](pages/4012739043.md) | `4012739043` | 2026-12-30 03:49:11 | JSAPI支付 > API列表 |
| 19 | [发起异常退款](pages/4013335389.md) | `4013335389` | 2026-12-30 03:49:11 | JSAPI支付 > API列表 |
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
| 38 | [申请退款](pages/4013080238.md) | `4013080238` | 2026-12-30 02:36:51 | APP支付 > API列表 |
| 39 | [查询单笔退款（按商户退款单号）](pages/4013080239.md) | `4013080239` | 2026-12-30 03:49:11 | APP支付 > API列表 |
| 40 | [发起异常退款](pages/4013080240.md) | `4013080240` | 2026-12-30 03:49:11 | APP支付 > API列表 |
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
| 59 | [申请退款](pages/4012759673.md) | `4012759673` | 2026-12-30 02:36:51 | H5支付 > API列表 |
| 60 | [查询单笔退款（通过商户退款单号）](pages/4012759680.md) | `4012759680` | 2026-12-30 03:49:11 | H5支付 > API列表 |
| 61 | [发起异常退款](pages/4013351901.md) | `4013351901` | 2026-12-30 03:49:11 | H5支付 > API列表 |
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
| 82 | [申请退款](pages/4012759727.md) | `4012759727` | 2026-12-30 02:36:51 | Native支付 > API列表 |
| 83 | [查询单笔退款（通过商户退款单号）](pages/4012759733.md) | `4012759733` | 2026-12-30 03:49:11 | Native支付 > API列表 |
| 84 | [发起异常退款](pages/4013352066.md) | `4013352066` | 2026-12-30 03:49:11 | Native支付 > API列表 |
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
| 102 | [申请退款](pages/4012760121.md) | `4012760121` | 2026-12-30 02:36:51 | 小程序支付 > API列表 |
| 103 | [查询单笔退款（通过商户退款单号）](pages/4012760128.md) | `4012760128` | 2026-12-30 03:49:11 | 小程序支付 > API列表 |
| 104 | [发起异常退款](pages/4013352278.md) | `4013352278` | 2026-12-30 03:49:11 | 小程序支付 > API列表 |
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
| 116 | [JSAPI合单下单](pages/4012757938.md) | `4012757938` | 2026-12-30 03:28:57 | JSAPI合单支付 > API列表 |
| 117 | [JSAPI调起支付](pages/4012166844.md) | `4012166844` | 2025-02-19 03:55:15 | JSAPI合单支付 > API列表 |
| 118 | [查询合单订单](pages/4013462164.md) | `4013462164` | 2025-01-17 07:39:30 | JSAPI合单支付 > API列表 |
| 119 | [关闭合单订单](pages/4013462171.md) | `4013462171` | 2026-12-30 03:29:59 | JSAPI合单支付 > API列表 |
| 120 | [合单订单支付成功回调通知](pages/4013462175.md) | `4013462175` | 2025-01-16 06:38:52 | JSAPI合单支付 > API列表 |
| 121 | [申请退款](pages/4013462183.md) | `4013462183` | 2026-12-30 02:36:51 | JSAPI合单支付 > API列表 |
| 122 | [查询单笔退款（按商户退款单号）](pages/4013462188.md) | `4013462188` | 2026-12-30 03:49:11 | JSAPI合单支付 > API列表 |
| 123 | [发起异常退款](pages/4013462191.md) | `4013462191` | 2026-12-30 03:49:11 | JSAPI合单支付 > API列表 |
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
| 134 | [APP合单下单](pages/4012758021.md) | `4012758021` | 2026-12-30 03:28:17 | APP合单支付 > API列表 |
| 135 | [APP调起支付](pages/4012166845.md) | `4012166845` | 2025-03-28 10:57:37 | APP合单支付 > API列表 |
| 136 | [查询合单订单](pages/4012761057.md) | `4012761057` | 2025-01-17 07:39:30 | APP合单支付 > API列表 |
| 137 | [关闭合单订单](pages/4012761079.md) | `4012761079` | 2026-12-30 03:29:59 | APP合单支付 > API列表 |
| 138 | [合单订单支付成功回调通知](pages/4012231898.md) | `4012231898` | 2025-01-14 09:59:26 | APP合单支付 > API列表 |
| 139 | [申请退款](pages/4012760207.md) | `4012760207` | 2026-12-30 02:36:51 | APP合单支付 > API列表 |
| 140 | [查询单笔退款（通过商户退款单号）](pages/4012760226.md) | `4012760226` | 2026-12-30 03:49:11 | APP合单支付 > API列表 |
| 141 | [发起异常退款](pages/4013461907.md) | `4013461907` | 2026-12-30 03:49:11 | APP合单支付 > API列表 |
| 142 | [退款结果回调通知](pages/4012231901.md) | `4012231901` | 2025-02-20 03:14:52 | APP合单支付 > API列表 |
| 143 | [申请所有/单个子商户交易账单](pages/4012760228.md) | `4012760228` | 2025-01-16 07:08:51 | APP合单支付 > API列表 |
| 144 | [申请服务商资金账单](pages/4012760229.md) | `4012760229` | 2025-01-16 07:08:50 | APP合单支付 > API列表 |
| 145 | [下载账单](pages/4012231933.md) | `4012231933` | 2025-01-16 06:39:27 | APP合单支付 > API列表 |
| 146 | [开发集成接入用例](pages/4061594122.md) | `4061594122` | 2026-12-01 08:47:17 | APP合单支付 > 附录 |
| 147 | [产品介绍](pages/4013462080.md) | `4013462080` | 2026-05-21 03:35:18 | H5合单支付 |
| 148 | [开发指引](pages/4012166833.md) | `4012166833` | 2026-06-09 09:45:46 | H5合单支付 |
| 149 | [常见问题](pages/4013462145.md) | `4013462145` | 2025-01-16 08:45:12 | H5合单支付 |
| 150 | [H5合单下单](pages/4012758208.md) | `4012758208` | 2026-12-30 03:28:50 | H5合单支付 > API列表 |
| 151 | [H5调起支付](pages/4012166846.md) | `4012166846` | 2025-01-16 06:38:59 | H5合单支付 > API列表 |
| 152 | [查询合单订单](pages/4013462099.md) | `4013462099` | 2025-01-17 07:39:30 | H5合单支付 > API列表 |
| 153 | [关闭合单订单](pages/4013462102.md) | `4013462102` | 2026-12-30 03:29:59 | H5合单支付 > API列表 |
| 154 | [合单订单支付成功回调通知](pages/4013462105.md) | `4013462105` | 2025-01-16 06:39:18 | H5合单支付 > API列表 |
| 155 | [申请退款](pages/4013462113.md) | `4013462113` | 2026-12-30 02:36:51 | H5合单支付 > API列表 |
| 156 | [查询单笔退款（按商户退款单号）](pages/4013462116.md) | `4013462116` | 2026-12-30 03:49:11 | H5合单支付 > API列表 |
| 157 | [发起异常退款](pages/4013462123.md) | `4013462123` | 2026-12-30 03:49:11 | H5合单支付 > API列表 |
| 158 | [退款结果通知](pages/4013462126.md) | `4013462126` | 2025-01-16 06:39:13 | H5合单支付 > API列表 |
| 159 | [申请所有/单个子商户交易账单](pages/4013462129.md) | `4013462129` | 2025-01-16 07:08:51 | H5合单支付 > API列表 |
| 160 | [申请服务商资金账单](pages/4013462134.md) | `4013462134` | 2025-01-16 07:08:50 | H5合单支付 > API列表 |
| 161 | [下载账单](pages/4013462137.md) | `4013462137` | 2025-01-16 06:39:09 | H5合单支付 > API列表 |
| 162 | [开发集成接入用例](pages/4061594124.md) | `4061594124` | 2026-12-01 08:47:17 | H5合单支付 > 附录 |
| 163 | [产品介绍](pages/4012079333.md) | `4012079333` | 2026-05-21 03:33:32 | Native合单支付 |
| 164 | [开发指引](pages/4012166835.md) | `4012166835` | 2026-06-09 09:45:53 | Native合单支付 |
| 165 | [常见问题](pages/4013462413.md) | `4013462413` | 2025-01-16 08:45:12 | Native合单支付 |
| 166 | [Native合单下单](pages/4012758240.md) | `4012758240` | 2026-12-30 03:28:35 | Native合单支付 > API列表 |
| 167 | [Native调起支付](pages/4012166843.md) | `4012166843` | 2025-03-21 07:39:13 | Native合单支付 > API列表 |
| 168 | [查询合单订单](pages/4013462240.md) | `4013462240` | 2025-01-17 07:39:30 | Native合单支付 > API列表 |
| 169 | [关闭合单订单](pages/4013462247.md) | `4013462247` | 2026-12-30 03:29:59 | Native合单支付 > API列表 |
| 170 | [合单订单支付成功回调通知](pages/4013462250.md) | `4013462250` | 2025-01-16 06:40:25 | Native合单支付 > API列表 |
| 171 | [申请退款](pages/4013462256.md) | `4013462256` | 2026-12-30 02:36:51 | Native合单支付 > API列表 |
| 172 | [查询单笔退款（按商户退款单号）](pages/4013462260.md) | `4013462260` | 2026-12-30 03:49:11 | Native合单支付 > API列表 |
| 173 | [发起异常退款](pages/4013462286.md) | `4013462286` | 2026-12-30 03:49:11 | Native合单支付 > API列表 |
| 174 | [退款结果回调通知](pages/4013462327.md) | `4013462327` | 2025-01-16 06:40:21 | Native合单支付 > API列表 |
| 175 | [申请所有/单个子商户交易账单](pages/4013462343.md) | `4013462343` | 2025-01-16 07:08:51 | Native合单支付 > API列表 |
| 176 | [申请服务商资金账单](pages/4013462358.md) | `4013462358` | 2025-01-16 07:08:50 | Native合单支付 > API列表 |
| 177 | [下载账单](pages/4013462389.md) | `4013462389` | 2025-01-16 06:40:18 | Native合单支付 > API列表 |
| 178 | [开发集成接入用例](pages/4061594128.md) | `4061594128` | 2026-12-01 08:47:17 | Native合单支付 > 附录 |
| 179 | [产品介绍](pages/4012079334.md) | `4012079334` | 2026-05-21 03:36:27 | 小程序合单支付 |
| 180 | [开发指引](pages/4012166836.md) | `4012166836` | 2026-06-09 09:45:44 | 小程序合单支付 |
| 181 | [接入易错点](pages/4054257721.md) | `4054257721` | 2026-10-30 13:26:03 | 小程序合单支付 |
| 182 | [常见问题](pages/4013462619.md) | `4013462619` | 2025-09-19 01:41:14 | 小程序合单支付 |
| 183 | [小程序合单下单](pages/4012758246.md) | `4012758246` | 2026-12-30 03:43:59 | 小程序合单支付 > API列表 |
| 184 | [小程序调起支付](pages/4012166847.md) | `4012166847` | 2025-01-16 06:40:11 | 小程序合单支付 > API列表 |
| 185 | [查询合单订单](pages/4013462520.md) | `4013462520` | 2025-01-17 07:39:30 | 小程序合单支付 > API列表 |
| 186 | [关闭合单订单](pages/4013462566.md) | `4013462566` | 2026-12-30 03:29:59 | 小程序合单支付 > API列表 |
| 187 | [合单订单支付成功回调通知](pages/4013462574.md) | `4013462574` | 2025-01-16 06:40:08 | 小程序合单支付 > API列表 |
| 188 | [申请退款](pages/4013462579.md) | `4013462579` | 2026-12-30 02:36:51 | 小程序合单支付 > API列表 |
| 189 | [查询单笔退款（按商户退款单号）](pages/4013462581.md) | `4013462581` | 2026-12-30 03:49:11 | 小程序合单支付 > API列表 |
| 190 | [发起异常退款](pages/4013462582.md) | `4013462582` | 2026-12-30 03:49:11 | 小程序合单支付 > API列表 |
| 191 | [退款结果回调通知](pages/4013462586.md) | `4013462586` | 2025-09-16 08:50:44 | 小程序合单支付 > API列表 |
| 192 | [申请所有/单个子商户交易账单](pages/4013462604.md) | `4013462604` | 2025-01-16 07:08:51 | 小程序合单支付 > API列表 |
| 193 | [申请服务商资金账单](pages/4013462607.md) | `4013462607` | 2025-01-16 07:08:50 | 小程序合单支付 > API列表 |
| 194 | [下载账单](pages/4013462614.md) | `4013462614` | 2025-01-16 06:39:58 | 小程序合单支付 > API列表 |
| 195 | [开发集成接入用例](pages/4061594134.md) | `4061594134` | 2026-12-01 08:47:17 | 小程序合单支付 > 附录 |
| 196 | [产品介绍](pages/4016824698.md) | `4016824698` | 2026-06-08 09:46:22 | 医保支付（服务商模式） |
| 197 | [开发接入准备](pages/4016824704.md) | `4016824704` | 2026-10-22 10:23:24 | 医保支付（服务商模式） |
| 198 | [开发指引](pages/4017149893.md) | `4017149893` | 2026-10-22 06:50:31 | 医保支付（服务商模式） |
| 199 | [接入易错点](pages/4054257722.md) | `4054257722` | 2026-10-30 13:25:18 | 医保支付（服务商模式） |
| 200 | [医保自费混合收款下单](pages/4012503131.md) | `4012503131` | 2026-12-30 07:57:04 | 医保支付（服务商模式） > API列表 > 医保自费混合订单 |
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
| 218 | [医保自费混合收款下单](pages/4018300080.md) | `4018300080` | 2026-12-30 07:57:04 | 医保支付（间连模式） > API列表 > 医保自费混合订单 |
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
| 245 | [申请退款](pages/4013080625.md) | `4013080625` | 2026-12-30 02:36:51 | 订单退款 > API列表 |
| 246 | [查询单笔退款（通过商户退款单号）](pages/4013080626.md) | `4013080626` | 2026-12-30 03:49:11 | 订单退款 > API列表 |
| 247 | [发起异常退款](pages/4013080627.md) | `4013080627` | 2026-12-30 03:49:11 | 订单退款 > API列表 |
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
| 312 | [申请退款](pages/4071039590.md) | `4071039590` | 2026-12-30 02:36:51 | 高速手机+免密支付 > API列表 |
| 313 | [查询退款](pages/4071039633.md) | `4071039633` | 2026-12-30 03:49:11 | 高速手机+免密支付 > API列表 |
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
| 328 | [申请退款](pages/4013138987.md) | `4013138987` | 2026-12-30 04:14:18 | 微信支付分 > API列表 |
| 329 | [查询退款](pages/4013139077.md) | `4013139077` | 2026-12-30 03:49:11 | 微信支付分 > API列表 |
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
| 372 | [退款申请](pages/4012760545.md) | `4012760545` | 2026-12-30 02:36:51 | 微信支付分停车服务 > API列表 > 退款 |
| 373 | [退款结果通知](pages/4012086319.md) | `4012086319` | 2025-02-20 03:14:52 | 微信支付分停车服务 > API列表 > 退款 |
| 374 | [查询单笔退款（通过商户退款单号）](pages/4012760554.md) | `4012760554` | 2026-12-30 03:49:11 | 微信支付分停车服务 > API列表 > 退款 |
| 375 | [开发集成接入用例](pages/4061594138.md) | `4061594138` | 2026-12-01 08:47:17 | 微信支付分停车服务 > 附录 |
| 376 | [现金红包（V2）](pages/4012851209.md) | `4012851209` | 2025-04-25 07:53:50 | 现金红包（V2） |
| 377 | [产品介绍](pages/4012087800.md) | `4012087800` | 2025-10-14 07:18:06 | 代金券 |
| 378 | [开发接入准备](pages/4012087801.md) | `4012087801` | 2026-05-19 08:44:06 | 代金券 |
| 379 | [开发指引](pages/4012087802.md) | `4012087802` | 2026-06-09 07:58:19 | 代金券 |
| 380 | [接入易错点](pages/4054257733.md) | `4054257733` | 2026-10-31 09:44:18 | 代金券 |
| 381 | [常见问题](pages/4015880931.md) | `4015880931` | 2025-12-19 02:28:02 | 代金券 |
| 382 | [核销事件回调通知](pages/4012285807.md) | `4012285807` | 2025-02-20 07:10:47 | 代金券 > API列表 |
| 383 | [图片上传（营销专用）](pages/4012759802.md) | `4012759802` | 2026-12-30 04:21:57 | 代金券 > API列表 |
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
| 397 | [查询代金券消息通知地址](pages/4012464155.md) | `4012464155` | 2026-12-28 03:29:49 | 代金券 > API列表 > 消息通知地址 |
| 398 | [设置代金券消息通知地址](pages/4012464176.md) | `4012464176` | 2026-12-28 03:29:39 | 代金券 > API列表 > 消息通知地址 |
| 399 | [产品介绍](pages/4012071996.md) | `4012071996` | 2024-07-23 08:00:45 | 委托营销 |
| 400 | [开发接入准备](pages/4012071997.md) | `4012071997` | 2026-05-19 08:45:58 | 委托营销 |
| 401 | [开发指引](pages/4012071998.md) | `4012071998` | 2026-10-19 08:26:53 | 委托营销 |
| 402 | [建立合作关系](pages/4012381469.md) | `4012381469` | 2026-12-28 02:35:14 | 委托营销 > API列表 |
| 403 | [查询合作关系列表](pages/4012381479.md) | `4012381479` | 2024-11-18 09:25:58 | 委托营销 > API列表 |
| 404 | [产品介绍](pages/4012072117.md) | `4012072117` | 2025-11-11 11:20:38 | 支付有礼 |
| 405 | [开发接入准备](pages/4012072118.md) | `4012072118` | 2026-05-19 08:46:11 | 支付有礼 |
| 406 | [开发指引](pages/4012072119.md) | `4012072119` | 2026-06-09 09:46:59 | 支付有礼 |
| 407 | [接入易错点](pages/4055251397.md) | `4055251397` | 2026-11-05 02:53:52 | 支付有礼 |
| 408 | [图片上传（营销专用）](pages/4012760270.md) | `4012760270` | 2026-12-30 04:21:57 | 支付有礼 > API列表 |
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
| 486 | [图片上传](pages/4015900513.md) | `4015900513` | 2026-12-30 04:21:57 | 商家名片会员 > API列表 |
| 487 | [创建会员卡模板](pages/4015336970.md) | `4015336970` | 2026-12-04 06:20:32 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 488 | [查询会员卡模板列表](pages/4015336976.md) | `4015336976` | 2026-12-04 06:20:33 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 489 | [查询会员卡模板信息](pages/4015336974.md) | `4015336974` | 2026-12-04 06:20:29 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 490 | [修改会员卡模板信息](pages/4015336977.md) | `4015336977` | 2026-12-04 06:20:29 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 491 | [作废会员卡模板](pages/4015336972.md) | `4015336972` | 2026-12-04 06:20:33 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 492 | [查询用户会员卡信息](pages/4015336980.md) | `4015336980` | 2026-12-04 06:20:29 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 493 | [查询用户在品牌下所有会员卡](pages/4015336984.md) | `4015336984` | 2026-12-04 06:20:31 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 494 | [修改用户会员卡信息](pages/4015336985.md) | `4015336985` | 2026-12-04 06:20:30 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 495 | [作废用户会员卡](pages/4015336983.md) | `4015336983` | 2026-12-04 06:20:32 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 496 | [品牌会员入会组件预授权](pages/4015336986.md) | `4015336986` | 2026-12-04 06:20:34 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 497 | [小程序拉起品牌会员入会组件](pages/4015273633.md) | `4015273633` | 2026-11-17 08:50:18 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 498 | [H5拉起品牌会员入会组件](pages/4015331476.md) | `4015331476` | 2025-12-23 08:54:29 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 499 | [根据OPENID导入用户会员卡](pages/4015336981.md) | `4015336981` | 2026-12-04 06:20:33 | 商家名片会员 > API列表 > 商家同步会员身份 |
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
| 524 | [创建商品券](pages/4015781289.md) | `4015781289` | 2026-12-28 09:57:55 | 商品券（单券） > API列表 > 商品券管理 |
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
| 572 | [创建商品券](pages/4016434630.md) | `4016434630` | 2026-12-29 03:14:37 | 商品券（多次优惠） > API列表 > 商品券管理 |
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
| 691 | [错误信息目录](pages/4071389955.md) | `4071389955` | 2026-12-28 02:34:22 | 微信电子发票 > 附录 |
| 692 | [产品介绍](pages/4012062365.md) | `4012062365` | 2024-10-16 07:11:49 | 特约商户进件 |
| 693 | [开发接入准备](pages/4012062375.md) | `4012062375` | 2026-10-20 10:21:17 | 特约商户进件 |
| 694 | [开发指引](pages/4012062379.md) | `4012062379` | 2026-06-09 09:45:48 | 特约商户进件 |
| 695 | [常见问题](pages/4016058480.md) | `4016058480` | 2026-08-05 06:17:02 | 特约商户进件 |
| 696 | [提交申请单](pages/4012719997.md) | `4012719997` | 2026-12-30 04:12:55 | 特约商户进件 > API列表 |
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
| 708 | [提交申请单](pages/4012722388.md) | `4012722388` | 2026-12-30 03:02:59 | 商户开户意愿确认 > API列表 |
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
| 735 | [业务IP白名单配置指引](pages/4071998709.md) | `4071998709` | 2026-12-30 08:34:39 | 业务IP白名单配置指引 |
| 736 | [商户安全加固指引](pages/4072060035.md) | `4072060035` | 2026-12-31 03:45:10 | 商户安全加固指引 |
| 737 | [产品介绍](pages/4057926576.md) | `4057926576` | 2026-11-09 10:05:28 | 商户API证书 |
| 738 | [常见问题](pages/4058384718.md) | `4058384718` | 2026-11-10 03:03:30 | 商户API证书 |
| 739 | [产品介绍](pages/4012925323.md) | `4012925323` | 2026-05-20 03:21:30 | 微信支付公钥 |
| 740 | [接入易错点](pages/4054257740.md) | `4054257740` | 2026-10-30 13:18:21 | 微信支付公钥 |
| 741 | [常见问题](pages/4013038589.md) | `4013038589` | 2025-03-04 07:15:22 | 微信支付公钥 |
| 742 | [商户签名验签／加解密测试](pages/4015139289.md) | `4015139289` | 2026-04-08 03:50:21 | 微信支付公钥 > API列表 |
| 743 | [回调接口](pages/4019605946.md) | `4019605946` | 2026-04-10 08:15:23 | 微信支付公钥 > API列表 |
| 744 | [如何从平台证书切换成微信支付公钥](pages/4012925289.md) | `4012925289` | 2024-12-12 02:59:29 | 微信支付公钥 > 附录 |
| 745 | [如何从微信支付公钥切换成平台证书](pages/4015419376.md) | `4015419376` | 2026-03-17 09:45:27 | 微信支付公钥 > 附录 |
| 746 | [产品介绍](pages/4012073044.md) | `4012073044` | 2026-05-21 07:25:38 | 平台证书 |
| 747 | [接入易错点](pages/4054257739.md) | `4054257739` | 2026-11-05 08:10:05 | 平台证书 |
| 748 | [常见问题](pages/4012073263.md) | `4012073263` | 2024-11-29 09:45:35 | 平台证书 |
| 749 | [下载平台证书](pages/4012715700.md) | `4012715700` | 2026-12-30 03:49:11 | 平台证书 > API列表 |
| 750 | [平台证书更换操作指引](pages/4012073146.md) | `4012073146` | 2024-12-04 06:35:09 | 平台证书 > 附录 |
| 751 | [产品介绍](pages/4057926638.md) | `4057926638` | 2026-11-09 10:05:53 | APIv3密钥 |
| 752 | [产品介绍](pages/4012086891.md) | `4012086891` | 2026-10-20 10:21:01 | 平台收付通-电商交易解决方案 |
| 753 | [开发接入准备](pages/4012086921.md) | `4012086921` | 2026-10-20 10:20:57 | 平台收付通-电商交易解决方案 |
| 754 | [消费者投诉2.0](pages/4016312079.md) | `4016312079` | 2026-07-16 03:40:54 | 平台收付通-电商交易解决方案 |
| 755 | [开发指引](pages/4012087137.md) | `4012087137` | 2026-06-16 07:46:00 | 平台收付通-电商交易解决方案 > 商户进件 |
| 756 | [常见问题](pages/4012525423.md) | `4012525423` | 2026-05-26 08:53:06 | 平台收付通-电商交易解决方案 > 商户进件 |
| 757 | [提交申请单](pages/4012713017.md) | `4012713017` | 2026-12-30 08:17:52 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 758 | [通过业务申请编号查询申请状态](pages/4012691376.md) | `4012691376` | 2026-12-25 06:31:10 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 759 | [通过申请单ID查询申请状态](pages/4012691469.md) | `4012691469` | 2026-12-25 06:31:10 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 760 | [撤销申请单-使用业务申请编号](pages/4015616721.md) | `4015616721` | 2026-11-30 08:12:33 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 761 | [撤销申请单-使用申请单号](pages/4015616720.md) | `4015616720` | 2026-11-30 08:12:33 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 762 | [修改结算账户](pages/4012761138.md) | `4012761138` | 2026-01-14 06:27:19 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 763 | [查询结算账户](pages/4012761142.md) | `4012761142` | 2026-01-14 06:27:41 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 764 | [查询结算账户修改申请状态](pages/4012761169.md) | `4012761169` | 2025-01-21 03:41:31 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 765 | [文件上传](pages/4012760432.md) | `4012760432` | 2026-05-09 07:02:14 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 766 | [产品介绍](pages/4018153750.md) | `4018153750` | 2026-06-11 07:25:17 | 平台收付通-电商交易解决方案 > 商户注销 |
| 767 | [商户注销资格校验](pages/4016420099.md) | `4016420099` | 2025-11-05 09:41:04 | 平台收付通-电商交易解决方案 > 商户注销 > 注销预校验 > API列表 |
| 768 | [提交注销提现申请](pages/4013892756.md) | `4013892756` | 2026-12-24 08:18:15 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 769 | [商户申请单号查询申请单状态](pages/4013892759.md) | `4013892759` | 2026-12-25 04:03:24 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 770 | [微信支付申请单号查询申请单状态](pages/4013892765.md) | `4013892765` | 2026-12-25 04:05:03 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 771 | [常见问题](pages/4015943239.md) | `4015943239` | 2025-11-07 06:48:10 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） |
| 772 | [提交注销申请单](pages/4012476217.md) | `4012476217` | 2026-12-24 10:33:38 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 773 | [查询注销单状态](pages/4012476223.md) | `4012476223` | 2024-11-05 02:04:20 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 774 | [图片上传](pages/4012691710.md) | `4012691710` | 2024-11-05 02:05:52 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 图片上传 |
| 775 | [提交已注销商户号可用余额提现申请单](pages/4012488950.md) | `4012488950` | 2026-12-23 03:39:16 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 776 | [商户提现申请单号查询提现申请单状态](pages/4012476164.md) | `4012476164` | 2024-11-05 02:15:27 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 777 | [微信支付提现申请单号查询提现申请单状态](pages/4012778400.md) | `4012778400` | 2024-11-05 02:16:19 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 778 | [查询指定主体子商户列表](pages/4033742105.md) | `4033742105` | 2026-08-19 02:04:07 | 平台收付通-电商交易解决方案 > 商户注销 > 商户查询 > API列表 |
| 779 | [开发指引](pages/4012088031.md) | `4012088031` | 2026-06-10 07:28:44 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 780 | [常见问题](pages/4012525474.md) | `4012525474` | 2026-05-09 08:54:23 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 781 | [APP下单](pages/4012714669.md) | `4012714669` | 2026-12-25 02:40:06 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 782 | [APP调起支付](pages/4012090168.md) | `4012090168` | 2025-02-20 03:00:52 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 783 | [JSAPI下单](pages/4012714678.md) | `4012714678` | 2026-12-30 02:27:31 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 784 | [JSAPI调起支付](pages/4012090156.md) | `4012090156` | 2025-02-26 07:08:25 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 785 | [Native下单](pages/4012714902.md) | `4012714902` | 2026-12-25 02:44:50 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 786 | [Native调起支付](pages/4012090180.md) | `4012090180` | 2025-03-21 07:41:33 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 787 | [小程序下单](pages/4012714911.md) | `4012714911` | 2026-12-30 02:27:31 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 788 | [小程序调起支付](pages/4012090181.md) | `4012090181` | 2025-02-26 07:10:30 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 789 | [H5下单](pages/4012714759.md) | `4012714759` | 2026-12-30 02:19:15 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 790 | [H5调起支付](pages/4012090177.md) | `4012090177` | 2024-12-23 02:14:31 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 791 | [微信支付订单号查询订单](pages/4012760565.md) | `4012760565` | 2025-04-07 01:51:41 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 792 | [微信支付商户订单号查询订单](pages/4012760568.md) | `4012760568` | 2025-04-07 01:51:51 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 793 | [关闭订单](pages/4012760574.md) | `4012760574` | 2025-04-07 01:51:49 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 794 | [支付结果通知](pages/4012090195.md) | `4012090195` | 2025-04-07 01:52:18 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 795 | [开发指引](pages/4012089542.md) | `4012089542` | 2026-06-10 07:28:43 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 796 | [常见问题](pages/4012525491.md) | `4012525491` | 2026-05-09 08:54:07 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 797 | [合单下单-JSAPI](pages/4012760615.md) | `4012760615` | 2026-12-30 03:43:59 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 798 | [JSAPI调起支付](pages/4012090843.md) | `4012090843` | 2025-02-19 03:55:15 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 799 | [合单下单-APP](pages/4012760622.md) | `4012760622` | 2026-12-30 03:27:14 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 800 | [APP调起支付](pages/4012090949.md) | `4012090949` | 2025-03-28 10:57:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 801 | [合单下单-H5](pages/4012760626.md) | `4012760626` | 2026-12-30 04:22:41 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 802 | [H5调起支付](pages/4012091014.md) | `4012091014` | 2024-10-28 02:58:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 803 | [合单下单-NATIVE](pages/4012760629.md) | `4012760629` | 2026-12-30 03:43:59 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 804 | [Native调起支付](pages/4012091224.md) | `4012091224` | 2024-10-28 02:54:47 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 805 | [合单下单-小程序](pages/4012760633.md) | `4012760633` | 2026-12-30 03:43:59 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
| 806 | [小程序调起支付](pages/4012091236.md) | `4012091236` | 2025-02-18 11:41:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
| 807 | [合单查询订单](pages/4012761049.md) | `4012761049` | 2024-10-24 07:08:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 808 | [合单关闭订单](pages/4012761093.md) | `4012761093` | 2026-12-30 03:29:52 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 809 | [支付通知](pages/4012237246.md) | `4012237246` | 2024-11-18 09:25:58 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 810 | [开发指引](pages/4012087888.md) | `4012087888` | 2026-06-10 07:27:51 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 811 | [业务示例代码](pages/4015870957.md) | `4015870957` | 2026-06-09 09:46:47 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 812 | [常见问题](pages/4012525463.md) | `4012525463` | 2026-05-21 07:43:02 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 813 | [请求分账](pages/4012691594.md) | `4012691594` | 2025-09-29 06:45:52 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 814 | [查询分账结果](pages/4012477734.md) | `4012477734` | 2025-09-29 02:09:30 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 815 | [请求分账回退](pages/4012477737.md) | `4012477737` | 2025-09-29 02:06:15 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 816 | [查询分账回退结果](pages/4012477740.md) | `4012477740` | 2025-09-29 02:04:34 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 817 | [解冻剩余资金](pages/4012477745.md) | `4012477745` | 2025-09-29 02:03:23 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 818 | [查询订单剩余待分金额](pages/4012477751.md) | `4012477751` | 2025-09-29 02:02:25 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 819 | [添加分账接收方](pages/4012477758.md) | `4012477758` | 2025-09-29 02:01:53 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 820 | [删除分账接收方](pages/4012477759.md) | `4012477759` | 2025-09-29 02:00:58 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 821 | [分账动账通知](pages/4012116672.md) | `4012116672` | 2025-02-19 03:56:03 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 822 | [分账失败处理指引](pages/4015504955.md) | `4015504955` | 2025-07-04 03:08:08 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > 附录 |
| 823 | [业务示例代码](pages/4015593692.md) | `4015593692` | 2026-06-10 07:27:50 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 |
| 824 | [常见问题](pages/4015942503.md) | `4015942503` | 2026-01-22 06:48:53 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 |
| 825 | [请求补差](pages/4012477631.md) | `4012477631` | 2024-11-04 11:30:10 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 826 | [请求补差回退](pages/4012477636.md) | `4012477636` | 2026-12-24 10:32:04 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 827 | [取消补差](pages/4012477639.md) | `4012477639` | 2024-10-24 08:47:04 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 828 | [业务示例代码](pages/4015217874.md) | `4015217874` | 2026-06-10 07:27:49 | 平台收付通-电商交易解决方案 > 交易退款 |
| 829 | [申请退款](pages/4012476892.md) | `4012476892` | 2024-11-04 11:33:40 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 830 | [查询单笔退款（按微信支付退款单号）](pages/4012476908.md) | `4012476908` | 2024-11-04 11:36:44 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 831 | [查询单笔退款（按商户退款单号）](pages/4012476911.md) | `4012476911` | 2024-11-04 11:36:11 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 832 | [退款结果通知](pages/4012124635.md) | `4012124635` | 2024-11-18 09:25:58 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 833 | [查询垫付回补结果](pages/4012476916.md) | `4012476916` | 2024-11-04 11:40:17 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 834 | [垫付退款回补](pages/4012476927.md) | `4012476927` | 2024-11-04 11:41:31 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 835 | [发起异常退款](pages/4015181616.md) | `4015181616` | 2025-06-06 08:23:46 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 836 | [开发集成接入用例](pages/4061594120.md) | `4061594120` | 2026-12-01 08:47:17 | 平台收付通-电商交易解决方案 > 交易退款 > 附录 |
| 837 | [常见问题](pages/4016644075.md) | `4016644075` | 2025-11-21 03:07:14 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 |
| 838 | [查询二级商户账户实时余额](pages/4012476690.md) | `4012476690` | 2024-11-04 11:47:34 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 839 | [查询二级商户账户日终余额](pages/4012476693.md) | `4012476693` | 2024-11-04 11:47:25 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 840 | [查询平台账户实时余额](pages/4012476700.md) | `4012476700` | 2024-11-04 11:46:09 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 841 | [查询平台账户日终余额](pages/4012476702.md) | `4012476702` | 2024-11-04 11:46:15 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 842 | [业务示例代码](pages/4019899593.md) | `4019899593` | 2026-06-10 07:27:45 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 |
| 843 | [常见问题](pages/4014075940.md) | `4014075940` | 2026-06-29 01:57:55 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 |
| 844 | [二级商户预约提现](pages/4012476652.md) | `4012476652` | 2024-12-19 07:33:30 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 845 | [二级商户查询预约提现状态（根据商户预约提现单号查询）](pages/4012476656.md) | `4012476656` | 2024-12-19 07:33:26 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 846 | [二级商户查询预约提现状态（根据微信支付预约提现单号查询）](pages/4012476665.md) | `4012476665` | 2024-12-19 07:33:24 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 847 | [平台预约提现](pages/4012476670.md) | `4012476670` | 2024-12-19 07:33:21 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 848 | [平台查询预约提现状态（根据商户预约提现单号查询）](pages/4012476672.md) | `4012476672` | 2024-12-19 07:33:18 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 849 | [平台查询预约提现状态（根据微信支付预约提现单号查询）](pages/4012476674.md) | `4012476674` | 2024-12-19 07:33:16 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 850 | [二级商户按日终余额预约提现](pages/4013328143.md) | `4013328143` | 2024-12-19 08:08:05 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 851 | [查询二级商户按日终余额预约提现状态](pages/4013328163.md) | `4013328163` | 2024-12-19 08:08:05 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 852 | [按日下载提现异常文件](pages/4012476678.md) | `4012476678` | 2024-12-19 07:11:13 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 853 | [商户提现状态变更通知](pages/4013049135.md) | `4013049135` | 2026-12-15 07:23:32 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 854 | [业务示例代码](pages/4016062108.md) | `4016062108` | 2025-12-04 01:55:05 | 平台收付通-电商交易解决方案 > 账单下载 |
| 855 | [申请交易账单](pages/4012760667.md) | `4012760667` | 2025-04-07 01:51:03 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 856 | [申请资金账单](pages/4012760672.md) | `4012760672` | 2025-04-07 01:50:55 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 857 | [申请分账账单](pages/4012761131.md) | `4012761131` | 2025-01-20 08:06:16 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 858 | [下载账单](pages/4012124894.md) | `4012124894` | 2025-04-16 09:44:14 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 859 | [申请二级商户资金账单](pages/4012760697.md) | `4012760697` | 2024-10-23 08:14:36 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 860 | [下载单个子商户/二级商户资金账单](pages/4014314390.md) | `4014314390` | 2025-04-16 03:21:56 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 861 | [开发集成接入用例](pages/4061594121.md) | `4061594121` | 2026-12-01 08:47:17 | 平台收付通-电商交易解决方案 > 账单下载 > 附录 |
| 862 | [业务示例代码](pages/4015593257.md) | `4015593257` | 2026-06-10 07:27:44 | 平台收付通-电商交易解决方案 > 跨境付款 |
| 863 | [查询订单剩余可出境余额](pages/4012476109.md) | `4012476109` | 2024-11-05 02:17:34 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 864 | [申请资金出境](pages/4012476113.md) | `4012476113` | 2026-12-24 10:35:52 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 865 | [查询出境结果](pages/4012476127.md) | `4012476127` | 2024-11-05 02:23:59 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 866 | [获取购付汇账单文件下载链接](pages/4012476132.md) | `4012476132` | 2024-11-05 02:32:27 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 867 | [提交申请单](pages/4014090649.md) | `4014090649` | 2026-12-24 08:24:20 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 868 | [撤销申请单](pages/4014090672.md) | `4014090672` | 2025-03-31 06:45:49 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 869 | [查询申请单状态-使用业务单号](pages/4014090667.md) | `4014090667` | 2025-03-31 06:45:50 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 870 | [查询申请单状态-使用申请单号](pages/4014090655.md) | `4014090655` | 2025-03-31 06:45:51 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 871 | [APIv3概述](pages/4012081673.md) | `4012081673` | 2024-11-21 08:19:57 | Optional > 开发须知 |
| 872 | [总述-APIv3如何签名和验签](pages/4012365870.md) | `4012365870` | 2024-11-21 10:50:08 | Optional > 开发须知 |
| 873 | [基本规则](pages/4012081726.md) | `4012081726` | 2024-07-25 02:06:07 | Optional > 开发须知 > 接口规则说明 |
| 874 | [HTTP状态码](pages/4012081727.md) | `4012081727` | 2024-07-25 02:07:36 | Optional > 开发须知 > 接口规则说明 |
| 875 | [开发必要参数说明](pages/4013080340.md) | `4013080340` | 2026-10-13 03:52:59 | Optional > 开发须知 > 开发参数申请和配置 |
| 876 | [mchid与appid申请](pages/4012081990.md) | `4012081990` | 2025-10-28 03:00:48 | Optional > 开发须知 > 开发参数申请和配置 |
| 877 | [管理商户号绑定的APPID账号](pages/4016329059.md) | `4016329059` | 2026-11-20 02:33:32 | Optional > 开发须知 > 开发参数申请和配置 |
| 878 | [管理经营场景](pages/4058535594.md) | `4058535594` | 2026-12-25 02:32:04 | Optional > 开发须知 > 开发参数申请和配置 |
| 879 | [配置APIv3密钥](pages/4012081991.md) | `4012081991` | 2025-10-28 03:00:48 | Optional > 开发须知 > 开发参数申请和配置 |
| 880 | [品牌经营API开发必要参数说明](pages/4015981654.md) | `4015981654` | 2025-12-15 01:50:19 | Optional > 开发须知 > 开发参数申请和配置 |
| 881 | [平台员工权限管理](pages/4013080349.md) | `4013080349` | 2025-09-19 01:36:32 | Optional > 开发须知 > 开发参数申请和配置 |
| 882 | [申请商户API证书](pages/4012081992.md) | `4012081992` | 2025-10-28 03:01:36 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 883 | [如何更换商户API证书？](pages/4013058943.md) | `4013058943` | 2024-11-20 03:18:41 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 884 | [请求参数里带Path参数（路径参数），如何计算签名](pages/4012365862.md) | `4012365862` | 2025-02-18 08:09:32 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 885 | [请求参数里带Body参数(包体参数），如何计算签名](pages/4012365864.md) | `4012365864` | 2025-02-18 09:53:43 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 886 | [请求参数里有Query（查询参数），如何计算签名](pages/4012365865.md) | `4012365865` | 2025-02-18 09:53:41 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 887 | [图片上传接口，如何计算签名](pages/4012365863.md) | `4012365863` | 2025-03-25 03:03:49 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 888 | [APP调起支付签名](pages/4012365868.md) | `4012365868` | 2025-03-26 09:28:08 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 889 | [JSAPI调起支付签名](pages/4012365867.md) | `4012365867` | 2025-03-26 09:28:07 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 890 | [小程序调起支付签名](pages/4012365869.md) | `4012365869` | 2025-03-26 09:28:05 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 891 | [如何使用微信支付公钥验签](pages/4013059017.md) | `4013059017` | 2024-11-20 06:55:05 | Optional > 开发须知 > 如何验签 |
| 892 | [如何使用平台证书验签名](pages/4013059030.md) | `4013059030` | 2024-11-29 09:43:48 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 893 | [如何使用签名/验签工具](pages/4012365880.md) | `4012365880` | 2024-12-27 04:05:13 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 894 | [如何使用微信支付公钥加密敏感字段](pages/4013059044.md) | `4013059044` | 2025-03-19 08:49:11 | Optional > 开发须知 > 如何加解密敏感字段 |
| 895 | [如何使用平台证书加密敏感字段](pages/4013059053.md) | `4013059053` | 2025-03-19 08:49:03 | Optional > 开发须知 > 如何加解密敏感字段 |
| 896 | [如何使用API证书解密敏感字段](pages/4013059060.md) | `4013059060` | 2024-11-20 03:29:55 | Optional > 开发须知 > 如何加解密敏感字段 |
| 897 | [如何解密回调报文和平台证书](pages/4012082320.md) | `4012082320` | 2024-11-29 08:22:52 | Optional > 开发须知 > 如何解密微信支付回调报文 |
| 898 | [报错：HTTP header缺少微信支付平台证书序列号(Wechatpay-Serial)](pages/4012365874.md) | `4012365874` | 2024-11-19 09:07:14 | Optional > 开发须知 > 常见问题 |
| 899 | [报错：Http头Authorization值格式错误，请参考《微信支付商户REST API签名规则》或者“Authorization不合法”](pages/4012365872.md) | `4012365872` | 2026-01-23 03:31:55 | Optional > 开发须知 > 常见问题 |
| 900 | [报错：商户证书序列号有误。请使用签名私钥匹配的证书序列号](pages/4012365873.md) | `4012365873` | 2024-12-12 03:12:16 | Optional > 开发须知 > 常见问题 |
| 901 | [报错：状态码401或者“错误的签名，验签失败”或者“签名错误，请检查后再试”](pages/4012365875.md) | `4012365875` | 2024-12-12 03:12:14 | Optional > 开发须知 > 常见问题 |
| 902 | [调起支付报错：支付验证签名失败](pages/4012365876.md) | `4012365876` | 2025-03-26 09:28:04 | Optional > 开发须知 > 常见问题 |
| 903 | [使用Java加载密钥时，抛出异常InvalidKeyException: Illegal key size](pages/4013059103.md) | `4013059103` | 2024-11-20 03:37:11 | Optional > 开发须知 > 常见问题 |
| 904 | [使用Java解密时，抛出异常AEADBadTagException: Tag mismatch](pages/4013059153.md) | `4013059153` | 2024-11-20 03:38:02 | Optional > 开发须知 > 常见问题 |
| 905 | [请求返回{"code":"PARAM_ERROR","message":"平台证书序列号Wechatpay-Serial错误"}](pages/4013059161.md) | `4013059161` | 2024-11-20 03:38:49 | Optional > 开发须知 > 常见问题 |
| 906 | [为什么微信支付的回调缺少签名的几个HTTP头？](pages/4013059166.md) | `4013059166` | 2024-11-20 03:39:20 | Optional > 开发须知 > 常见问题 |
| 907 | [如何在程序中加载商户API证书私钥](pages/4013059175.md) | `4013059175` | 2025-12-25 06:37:41 | Optional > 开发须知 > 常见问题 |
| 908 | [为什么请求返回401 Unauthorized？](pages/4012082324.md) | `4012082324` | 2024-11-25 08:53:06 | Optional > 开发须知 > 常见问题 |
| 909 | [验证微信支付响应的签名报错：签名验证失败](pages/4016241895.md) | `4016241895` | 2025-10-14 06:39:36 | Optional > 开发须知 > 常见问题 |
| 910 | [调用接口报错：“平台私钥解密失败”](pages/4016913182.md) | `4016913182` | 2025-12-19 02:59:24 | Optional > 开发须知 > 常见问题 |
| 911 | [跨城冗灾升级指引](pages/4012082567.md) | `4012082567` | 2025-03-21 07:37:49 | Optional > 最佳实践 |
| 912 | [支付回调和查单实现指引](pages/4012082568.md) | `4012082568` | 2026-10-13 09:08:37 | Optional > 最佳实践 |
| 913 | [专线商户Notify升级指引](pages/4012082569.md) | `4012082569` | 2024-07-25 03:04:49 | Optional > 最佳实践 |
| 914 | [回调通知注意事项](pages/4012082570.md) | `4012082570` | 2024-07-25 03:04:49 | Optional > 最佳实践 |
| 915 | [最佳安全实践](pages/4012082456.md) | `4012082456` | 2024-11-27 09:15:00 | Optional > 最佳实践 > API安全最佳实践 |
| 916 | [安全漏洞checklist](pages/4013059657.md) | `4013059657` | 2024-11-27 09:14:52 | Optional > 最佳实践 > API安全最佳实践 |
| 917 | [系统漏洞检测及修复](pages/4013059668.md) | `4013059668` | 2025-03-21 07:40:38 | Optional > 最佳实践 > API安全最佳实践 |
| 918 | [Web漏洞检测及修复](pages/4013059740.md) | `4013059740` | 2025-03-21 08:53:52 | Optional > 最佳实践 > API安全最佳实践 |
| 919 | [最新安全漏洞及修复](pages/4013059970.md) | `4013059970` | 2024-11-27 09:14:33 | Optional > 最佳实践 > API安全最佳实践 |
| 920 | [密钥泄漏修复指引](pages/4012082455.md) | `4012082455` | 2024-12-24 01:54:38 | Optional > 最佳实践 > API安全最佳实践 |
| 921 | [国家商用密码简介](pages/4012082627.md) | `4012082627` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 922 | [获取国家商用密码证书和密钥](pages/4012082628.md) | `4012082628` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 923 | [APIv3接口使用国家商用密码指引](pages/4012082629.md) | `4012082629` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 924 | [开户银行全称对照表](pages/4012082812.md) | `4012082812` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 925 | [开户银行对照表](pages/4012082813.md) | `4012082813` | 2025-02-19 07:30:19 | Optional > 对照表 |
| 926 | [银行类型对照表](pages/4012082814.md) | `4012082814` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 927 | [省市区编号对照表](pages/4012082815.md) | `4012082815` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 928 | [优惠费率活动对照表](pages/4012082816.md) | `4012082816` | 2024-12-26 08:48:22 | Optional > 对照表 |
| 929 | [跨境电商二级商户费率对照表](pages/4012082817.md) | `4012082817` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 930 | [商户行业编码](pages/4012082818.md) | `4012082818` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 931 | [特殊行业ID对照表](pages/4012082819.md) | `4012082819` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 932 | [接入模式](pages/4012081931.md) | `4012081931` | 2026-06-01 06:16:40 | Optional > 名词表 |
| 933 | [支付产品](pages/4012081932.md) | `4012081932` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 934 | [业务平台](pages/4012081933.md) | `4012081933` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 935 | [业务系统](pages/4012081934.md) | `4012081934` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 936 | [参数说明](pages/4012081935.md) | `4012081935` | 2026-10-13 09:47:01 | Optional > 名词表 |
| 937 | [常见问题](pages/4016183684.md) | `4016183684` | 2026-08-05 06:15:10 | Optional > 名词表 |
| 938 | [微信支付链路界面与交互规范](pages/4020527499.md) | `4020527499` | 2026-05-19 02:15:32 | Optional > 服务运营规范 |
| 939 | [Postman调试工具](pages/4012083114.md) | `4012083114` | 2024-11-29 09:45:15 | Optional > 开发工具 |
| 940 | [平台证书下载工具](pages/4012083115.md) | `4012083115` | 2024-11-27 09:13:57 | Optional > 开发工具 |
| 941 | [验签工具](pages/4012083116.md) | `4012083116` | 2025-01-03 07:02:48 | Optional > 开发工具 |
| 942 | [产品介绍](pages/4012083118.md) | `4012083118` | 2025-03-21 07:39:41 | Optional > 网络云排查 |
| 943 | [网络问题排查指南](pages/4012083119.md) | `4012083119` | 2025-03-21 07:39:03 | Optional > 网络云排查 |
| 944 | [常见问题](pages/4012083120.md) | `4012083120` | 2024-07-25 03:43:58 | Optional > 网络云排查 |
| 945 | [产品介绍](pages/4012083122.md) | `4012083122` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 946 | [诊断链接绑定指引](pages/4012083123.md) | `4012083123` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 947 | [安全联系人设置指引](pages/4012083124.md) | `4012083124` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 948 | [SDK概述](pages/4012083109.md) | `4012083109` | 2026-04-24 09:22:07 | Optional > SDK |
| 949 | [使用 Java SDK](pages/4012083111.md) | `4012083111` | 2025-05-29 03:32:06 | Optional > SDK |
| 950 | [使用 PHP SDK](pages/4012083112.md) | `4012083112` | 2025-05-29 03:32:04 | Optional > SDK |
| 951 | [使用 Go SDK](pages/4012083113.md) | `4012083113` | 2025-05-29 03:36:58 | Optional > SDK |

</details>