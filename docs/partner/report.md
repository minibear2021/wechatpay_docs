# 微信支付文档更新报告 - 合作伙伴

**文档类型**: 合作伙伴 (partner)
**生成时间**: 20261209_120558
**文档总数**: 930
**数据来源**: https://pay.weixin.qq.com/doc/v3/partner/llms.txt

## 变更概览

- 新增: 0 个页面
- 删除: 0 个页面
- 修改: 5 个页面
- 成功拉取: 5 个页面
- 拉取失败: 0 个页面
- llms.txt 变更: 是

## llms.txt 变更

```diff
--- llms_old.txt
+++ llms.txt
@@ -1,4 +1,4 @@
->更新时间：2026.12.08
+>更新时间：2026.12.09
 
 # 微信支付合作伙伴平台文档中心
 
```

## 修改页面

### 创建电子发票卡券模板
- ID: `4015792562`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015792562.md
- 更新时间变更: 2025-12-03 02:09:53 -> 2026-12-07 06:26:29
- 本地文件: `pages/4015792562.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.12.03
+>更新时间：2026.12.07
 
 为商户创建电子发票的卡券模板，该卡券模板在开具的电子发票插入微信用户卡包时使用。调用该接口将覆盖商户之前配置的电子发票卡券模板。
 
@@ -32,7 +32,7 @@
 | card_appid | string(32) | true | 【插卡服务号AppID】 插卡服务号AppID。AppID需要与服务商或子商户商户号绑定，具体请参考 [服务商模式开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md) |
 | card_template_information | object | true | 【卡券模板信息】 卡券模板信息 |
 | card_template_information.payee_name | string(32) | false | 【收款方名称】 收款方名称。显示在电子发票卡券信息中，若不传则默认取商户名称 |
-| card_template_information.logo_url | string(1024) | true | 【卡券logo地址】 卡券logo地址。使用插卡服务号身份调用 [【上传永久素材】](https://developers.weixin.qq.com/doc/service/api/material/permanent/api_addmaterial.html) 接口上传logo图片，得到的图片素材url地址 |
+| card_template_information.logo_url | string(1024) | false | 【卡券logo地址】 卡券logo地址。使用插卡服务号身份调用 [【上传永久素材】](https://developers.weixin.qq.com/doc/service/api/material/permanent/api_addmaterial.html) 接口上传logo图片，得到的图片素材url地址<br>如果参数为空，默认使用 【 [微信电子发票默认LOGO](https://gtimg.wechatpay.cn/resource/xres/img/202312/598d88ba4eea29499948f3368b3ba511_131x131.png)】 |
 | card_template_information.custom_cell | object | false | 【卡券自定义cell位配置】 卡券自定义cell位配置。需要在卡券详情中增加 |
 | card_template_information.custom_cell.words | string(5) | true | 【cell位文字】 展示在卡券详情页自定义cell位上的文字 |
 | card_template_information.custom_cell.description | string(6) | true | 【cell位描述】 展示在卡券详情页自定义cell位右侧的描述 |
@@ -46,21 +46,22 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | card_appid | string(32) | true | 【插卡服务号AppID】 卡券模板所属的服务号AppID |
-| card_id | string(32) | true | 【卡券模板ID】 卡券模板ID |
+| card_id | string(32) | true | 【普通发票卡券模板ID】 普通发票卡券模板ID |
+| special_fapiao_card_id | string(32) | true | 【专用发票卡券模板ID】 专用发票卡券模板ID |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | APPID\_MCHID\_NOT\_MATCH | appid与mchid不匹配 | 请检查公众号appid是否已被服务商或子商户绑定 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | APPID_MCHID_NOT_MATCH | appid与mchid不匹配 | 请检查公众号appid是否已被服务商或子商户绑定 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 
 请求示例
 
@@ -76,7 +77,8 @@
 ```
 {
   "card_appid" : "wxb1170446a4c0a5a2",
-  "card_id" : "p4gLgvn_cxVCQez17kaBJnZHPcXs"
+  "card_id" : "p4gLgvn_cxVCQez17kaBJnZHPcXs",
+  "special_fapiao_card_id" : "p4gLgvn_cxVCQez17kaBJnZHPcXs"
 }
 
 ```
```

### 开具通用行业电子发票
- ID: `4015792574`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015792574.md
- 更新时间变更: 2026-11-05 12:26:57 -> 2026-12-02 07:06:06
- 本地文件: `pages/4015792574.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
->更新时间：2026.11.05
+>更新时间：2026.12.02
 
 商户完成收款后，调用本接口开具通用行业电子发票并插入微信用户的卡包。请求的交易信息必须真实存在。
 
-注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过【查询电子发票】接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao\_information.fapiao\_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过【查询电子发票】接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao_information.fapiao_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+
+换开发票场景下，需要更换用户填写的抬头信息时，可以通过更换fapiao_apply_id进行换开。
 
 
 
@@ -46,7 +48,7 @@
 | buyer_information.fapiao_bill_type | string | false | 【开具的发票类型】 用户选择提交开具发票的类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | buyer_information.user_apply_message | string(100) | false | 【留言信息】 用户申请开票时提交的留言信息 |
 | fapiao_information | object | true | 【需要开具的数电发票信息】 需要开具的通用行业数电发票信息 |
-| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线\_、竖线&#124;、星号\*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE\_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao\_id重新开票。1个fapiao\_apply\_id下最多支持5个fapiao\_id |
+| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线_、竖线&#124;、星号*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao_id重新开票。1个fapiao_apply_id下最多支持5个fapiao_id |
 | fapiao_information.total_amount | integer | true | 【总价税合计】 总价税合计，所有发票行单行金额合计的累加，展示在发票的价税合计处，单位：分 注意：所有发票的总价税合计之和不能超过交易的总金额 |
 | fapiao_information.items | array[object] | true | 【发票行信息】 发票行信息 |
 | fapiao_information.items.tax_code | string(32) | true | 【税局侧规定的货物或应税劳务、服务税收分类编码】 税局侧规定的货物或应税劳务、服务税收分类编码。可自行指定符合税务部门规定的货物或应税劳务、服务编码 |
@@ -57,11 +59,11 @@
 | fapiao_information.items.total_amount | integer | true | 【单行金额合计】 单行金额和税费的和，折扣行的金额为负数，非折扣行的金额为正数，单位:分 |
 | fapiao_information.items.tax_rate | integer | true | 【税率】 税率，单位为万分之一，如1300代表13%。<br>现在支持的税率为0、1%、1.5%、3%、5%、6%、9%、10%、11%、13%、16%、17% |
 | fapiao_information.items.discount | boolean | true | 【是否折扣行】 指定该发票行是否折扣行，折扣行必须是被折扣行的下一行 |
-| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退 |
+| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退; 19:按2%简易征收; 20:按3%简易征收减按1.5%计征 |
 | fapiao_information.export_business_policy_code | integer | false | 【出口业务适用政策代码】 1:退税政策; 2:免税政策; 3:征税政策 |
 | fapiao_information.vat_refund_levy_code | integer | false | 【增值税即征即退代码】 1:软件产品; 2:资源综合利用产品; 3:管道运输服务; 4:有形动产融资租赁服务; 5:有形动产融资性售后回租服务; 6:新型墙体材料; 7:风力发电产品; 8:光伏发电产品; 9:动漫软件产品; 10:飞机维修劳务; 11:黄金; 12:铂金 |
 | fapiao_information.billing_person_id | string(64) | true | 【开票人ID】 税局乐企系统登记的开票人ID |
-| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的开票人名称的脱敏格式，格式为：除最后一个字外其它字用\*填充的姓名+空格+身份证后四位 |
+| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的开票人名称的脱敏格式，格式为：除最后一个字外其它字用*填充的姓名+空格+身份证后四位 |
 | fapiao_information.fapiao_bill_type | string | true | 【发票类型】 商户提交申请开票的发票类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | fapiao_information.transaction_information | array[object] | true | 【交易信息】 发票对应的交易信息，最大支持传入10条交易信息 |
 | fapiao_information.transaction_information.pay_channel | string | true | 【支付渠道】 发票对应交易所属的交易渠道<br>可选取值<br><ul><li>`WECHAT_PAY`:  微信支付</li></ul> |
@@ -69,6 +71,7 @@
 | fapiao_information.transaction_information.out_trade_no | string(64) | false | 【支付商户订单号】 发票对应交易的商户订单号，商户系统内部订单号。微信支付交易渠道时，支付订单号、支付商户订单号必须传递其中一个参数 |
 | fapiao_information.transaction_information.amount | integer | true | 【交易金额】 发票对应交易信息的下单金额，单位：分 |
 | fapiao_information.remark | string(255) | false | 【发票备注】 发票备注 |
+| fapiao_information.subtract_tax_levy_code | string | false | 【减按征税类型代码】 减按征税类型代码<br>可选取值<br><ul><li>`SELL_USED_FIXED_ASSETS`:  销售自己使用过的固定资产</li><li>`OLD_GOODS_SELL`:  旧货经营企业销售旧货</li><li>`PRIOR_3_PERCENT_INVOICE_CORRECTION`:  前期已开具3%征收率的发票，发生销售折让、中止或者退回等情形需要开具3%征收率的红字发票，或者开票有误需要重新开具3%征收率的发票</li><li>`WAIVE_1_PERCENT_REDUCED_RATE`:  因为实际经营业务需要，放弃享受减按1%征收率征收增值税政策</li></ul> |
 ## 应答参数
 
 无应答包体
@@ -78,26 +81,26 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 400 | RESOURCE\_ALREADY\_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
-| 400 | INVALID\_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
-| 400 | INVALID\_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
-| 403 | NO\_AUTH | 商户乐企不动产租赁发票能力未授权 | 确认商户是否发起不动产租赁发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限 |
-| 403 | RULE\_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
-| 403 | RULE\_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
-| 403 | RULE\_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
-| 403 | RULE\_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
-| 404 | RESOURCE\_NOT\_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 400 | RESOURCE_ALREADY_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
+| 400 | INVALID_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
+| 400 | INVALID_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
+| 403 | NO_AUTH | 商户乐企不动产租赁发票能力未授权 | 确认商户是否发起不动产租赁发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限 |
+| 403 | RULE_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
+| 403 | RULE_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
+| 403 | RULE_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
+| 403 | RULE_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
+| 404 | RESOURCE_NOT_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
+| 429 | FREQUENCY_LIMITED | 频率超限，相同交易单号，一分钟内只能请求一次 | 请降低请求接口频率 |
 
 请求示例
 
```

### 开具不动产租赁行业电子发票
- ID: `4015941740`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015941740.md
- 更新时间变更: 2026-11-05 12:26:56 -> 2026-12-02 07:06:04
- 本地文件: `pages/4015941740.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
->更新时间：2026.11.05
+>更新时间：2026.12.02
 
 商户完成收款后，调用本接口开具不动产租赁行业电子发票并插入微信用户的卡包。请求的交易信息必须真实存在。
 
-注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过[【查询电子发票】](https://pay.weixin.qq.com/doc/v3/partner/4015792567.md)接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao\_information.fapiao\_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过[【查询电子发票】](https://pay.weixin.qq.com/doc/v3/partner/4015792567.md)接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao_information.fapiao_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+
+换开发票场景下，需要更换用户填写的抬头信息时，可以通过更换fapiao_apply_id进行换开。
 
 
 
@@ -46,7 +48,7 @@
 | buyer_information.fapiao_bill_type | string | false | 【开具的发票类型】 用户选择提交开具发票的类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | buyer_information.user_apply_message | string(100) | false | 【留言信息】 用户申请开票时提交的留言信息 |
 | fapiao_information | object | true | 【需要开具的数电发票信息】 需要开具的不动产租赁特定行业数电发票信息 |
-| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线\_、竖线&#124;、星号\*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE\_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao\_id重新开票。1个fapiao\_apply\_id下最多支持5个fapiao\_id |
+| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线_、竖线&#124;、星号*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao_id重新开票。1个fapiao_apply_id下最多支持5个fapiao_id |
 | fapiao_information.total_amount | integer | true | 【总价税合计】 总价税合计，所有发票行单行金额合计的累加，展示在发票的价税合计处，单位：分 注意：所有发票的总价税合计之和不能超过交易的总金额 |
 | fapiao_information.items | array[object] | true | 【发票行信息】 发票行信息 |
 | fapiao_information.items.tax_code | string(32) | true | 【税局侧规定的货物或应税劳务、服务税收分类编码】 税局侧规定的货物或应税劳务、服务税收分类编码。可自行指定符合税务部门规定的货物或应税劳务、服务编码；当税收分类编码为3040502020102000000 个人出租住房时，销售方（纳税人）必须为个体工商户或自然人。个体工商户指的是税局【登记注册类型】为个体工商户。因乐企当前预检不支持个人或者个人工商户接入，暂时不支持个人出租房业务 |
@@ -57,7 +59,7 @@
 | fapiao_information.items.total_amount | integer | true | 【单行金额合计】 单行金额和税费的和，折扣行的金额为负数，非折扣行的金额为正数，单位:分 |
 | fapiao_information.items.tax_rate | integer | true | 【税率】 税率，单位为万分之一，如1300代表13%。<br>现在支持的税率为0、1%、1.5%、3%、5%、6%、9%、10%、11%、13%、16%、17% |
 | fapiao_information.items.discount | boolean | true | 【是否折扣行】 指定该发票行是否折扣行，折扣行必须是被折扣行的下一行 |
-| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退 |
+| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退; 19:按2%简易征收; 20:按3%简易征收减按1.5%计征 |
 | fapiao_information.items.real_estate_leasing_information | object | false | 【不动产租赁特定行业额外信息】 不动产租赁特定行业额外信息 |
 | fapiao_information.items.real_estate_leasing_information.province | string(20) | true | 【不动产坐落省份】 不动产坐落省份必须以省、自治区、特别行政区、北京市、天津市、上海市、重庆市任意一个关键词结尾。涉及多笔不动产租赁订单时，该字段值必须相同 |
 | fapiao_information.items.real_estate_leasing_information.city | string(20) | false | 【不动产坐落城市】 不动产坐落城市。必须以市、盟、自治州、地区、区任意一个关键词结尾。不动产坐落地址（省）”为香港特别行政区、澳门特别行政区、台湾省时，“不动产坐落地址（市）”可为空，其他情况必填。当“不动产坐落地址（省）”填写重庆市、海南省时，“不动产坐落地址（市）”可以“县”结尾 |
@@ -66,11 +68,11 @@
 | fapiao_information.items.real_estate_leasing_information.lease_period_end | string(32) | true | 【租赁期止】 租赁期起，遵循 [RFC3339](https://tools.ietf.org/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE |
 | fapiao_information.items.real_estate_leasing_information.cross_city_flag | boolean | true | 【跨地（市）标志】 销售方营业执照注册地址与不动产地址中地市一致时，为false，不一致时，为true |
 | fapiao_information.items.real_estate_leasing_information.certificate_no | string | false | 【产权证书/不动产权证号】 有"产权证书/不动产权证号"时，则填入详细证号。 无"产权证书/不动产权证号"时，则不填。<br>注意：该字段为密文字段，需要使用微信支付公钥加密（推荐），参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/merchant/4013038816.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)；也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
-| fapiao_information.items.real_estate_leasing_information.plate_no | array[string] | false | 【车牌号】 发票行信息tax\_code为"3040502020200000000"时，此处必填，否则为空。最多填入3个车牌号 |
+| fapiao_information.items.real_estate_leasing_information.plate_no | array[string] | false | 【车牌号】 发票行信息tax_code为"3040502020200000000"时，此处必填，否则为空。最多填入3个车牌号 |
 | fapiao_information.export_business_policy_code | integer | false | 【出口业务适用政策代码】 1:退税政策; 2:免税政策; 3:征税政策 |
 | fapiao_information.vat_refund_levy_code | integer | false | 【增值税即征即退代码】 1:软件产品; 2:资源综合利用产品; 3:管道运输服务; 4:有形动产融资租赁服务; 5:有形动产融资性售后回租服务; 6:新型墙体材料; 7:风力发电产品; 8:光伏发电产品; 9:动漫软件产品; 10:飞机维修劳务; 11:黄金; 12:铂金 |
 | fapiao_information.billing_person_id | string(64) | true | 【开票人ID】 税局乐企系统登记的开票人ID |
-| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的脱敏后开票人名称，格式为：除最后一个字外其它字用\*填充的姓名+空格+身份证后四位 |
+| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的脱敏后开票人名称，格式为：除最后一个字外其它字用*填充的姓名+空格+身份证后四位 |
 | fapiao_information.fapiao_bill_type | string | true | 【发票类型】 商户提交申请开票的发票类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | fapiao_information.transaction_information | array[object] | true | 【交易信息】 发票对应的交易信息，最大支持传入10条交易信息 |
 | fapiao_information.transaction_information.pay_channel | string | true | 【支付渠道】 发票对应交易所属的交易渠道<br>可选取值<br><ul><li>`WECHAT_PAY`:  微信支付</li></ul> |
@@ -78,6 +80,7 @@
 | fapiao_information.transaction_information.out_trade_no | string(64) | false | 【支付商户订单号】 发票对应交易的商户订单号，商户系统内部订单号。微信支付交易渠道时，支付订单号、支付商户订单号必须传递其中一个参数 |
 | fapiao_information.transaction_information.amount | integer | true | 【交易金额】 发票对应交易信息的下单金额，单位：分 |
 | fapiao_information.remark | string(255) | false | 【发票备注】 发票备注 |
+| fapiao_information.subtract_tax_levy_code | string | false | 【减按征税代码类型】 减按征税代码类型<br>可选取值<br><ul><li>`PERSONAL_HOUSE_RENTAL`:  个人出租住房</li><li>`HOUSE_RENTAL`:  住房租赁</li><li>`PRIOR_3_PERCENT_INVOICE_CORRECTION`:  前期已开具3%征收率的发票，发生销售折让、中止或者退回等情形需要开具3%征收率的红字发票，或者开票有误需要重新开具3%征收率的发票</li><li>`WAIVE_1_PERCENT_REDUCED_RATE`:  因为实际经营业务需要，放弃享受减按1%征收率征收增值税政策</li></ul> |
 ## 应答参数
 
 无应答包体
@@ -87,27 +90,27 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 400 | RESOURCE\_ALREADY\_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
-| 400 | INVALID\_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
-| 400 | INVALID\_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
-| 400 | INVALID\_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
-| 403 | NO\_AUTH | 商户乐企不动产租赁发票能力未授权 | 确认商户是否发起不动产租赁发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
-| 403 | RULE\_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
-| 403 | RULE\_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
-| 403 | RULE\_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
-| 403 | RULE\_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
-| 404 | RESOURCE\_NOT\_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 400 | RESOURCE_ALREADY_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
+| 400 | INVALID_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
+| 400 | INVALID_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
+| 400 | INVALID_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
+| 403 | NO_AUTH | 商户乐企不动产租赁发票能力未授权 | 确认商户是否发起不动产租赁发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
+| 403 | RULE_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
+| 403 | RULE_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
+| 403 | RULE_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
+| 403 | RULE_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
+| 404 | RESOURCE_NOT_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
+| 429 | FREQUENCY_LIMITED | 频率超限，相同交易单号，一分钟内只能请求一次 | 请降低请求接口频率 |
 
 请求示例
 
```

### 开具成品油行业电子发票
- ID: `4016760559`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4016760559.md
- 更新时间变更: 2026-11-05 12:26:57 -> 2026-12-02 07:06:06
- 本地文件: `pages/4016760559.md`

```diff
--- old.md
+++ new.md
@@ -1,6 +1,10 @@
->更新时间：2026.11.05
+>更新时间：2026.12.02
 
-商户完成收款后，调用本接口开具成品油行业电子发票并插入微信用户的卡包。请求的交易信息必须真实存在。  注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过【查询电子发票】接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao\_information.fapiao\_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+商户完成收款后，调用本接口开具成品油行业电子发票并插入微信用户的卡包。请求的交易信息必须真实存在。 注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过【查询电子发票】接口获取开票结果及开票信息。
+
+蓝字发票开具失败时，可以通过更换fapiao_information.fapiao_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+
+换开发票场景下，需要更换用户填写的抬头信息时，可以通过更换fapiao_apply_id进行换开。
 
 
 
@@ -44,7 +48,7 @@
 | buyer_information.fapiao_bill_type | string | false | 【开具的发票类型】 用户选择提交开具发票的类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | buyer_information.user_apply_message | string(100) | false | 【留言信息】 用户申请开票时提交的留言信息 |
 | fapiao_information | object | true | 【需要开具的数电发票信息】 需要开具的成品油行业数电发票信息 |
-| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线\_、竖线&#124;、星号\*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE\_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao\_id重新开票。1个fapiao\_apply\_id下最多支持5个fapiao\_id |
+| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线_、竖线&#124;、星号*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao_id重新开票。1个fapiao_apply_id下最多支持5个fapiao_id |
 | fapiao_information.total_amount | integer | true | 【总价税合计】 总价税合计，所有发票行单行金额合计的累加，展示在发票的价税合计处，单位：分 注意：所有发票的总价税合计之和不能超过交易的总金额 |
 | fapiao_information.items | array[object] | true | 【发票行信息】 发票行信息 |
 | fapiao_information.items.tax_code | string(32) | true | 【税局侧规定的货物或应税劳务、服务税收分类编码】 税局侧规定的货物或应税劳务、服务税收分类编码。可自行指定符合税务部门规定的货物或应税劳务、服务编码。成品油业务仅支持10701010开头的税收分类编码。<br>服务税收分类编码为1070101020100000000航空煤油成品油发票的、1070101040200000000燃料油定点直供发票的、1070101050200000000石脑油定点直供发票的，均须单独开具，不得相互混开或与其他发票混开。 |
@@ -55,7 +59,7 @@
 | fapiao_information.items.total_amount | integer | true | 【单行金额合计】 单行金额和税费的和，折扣行的金额为负数，非折扣行的金额为正数，单位:分 |
 | fapiao_information.items.tax_rate | integer | true | 【税率】 税率，单位为万分之一，如1300代表13%。<br>现在支持的税率为0、1%、1.5%、3%、5%、6%、9%、10%、11%、13%、16%、17% |
 | fapiao_information.items.discount | boolean | true | 【是否折扣行】 指定该发票行是否折扣行，折扣行必须是被折扣行的下一行 |
-| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退 |
+| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退; 19:按2%简易征收; 20:按3%简易征收减按1.5%计征 |
 | fapiao_information.items.refined_oil_information | object | false | 【成品油行业额外信息】 当开票商户，经主管税务机关核定行业性质为成品油经销企业时，成品油行业额外信息必填 |
 | fapiao_information.items.refined_oil_information.station | string(100) | true | 【成品油站点】 成品油交易的站点 |
 | fapiao_information.items.refined_oil_information.trade_time | string(32) | true | 【交易时间】 完成此次交易时，使用油枪加油的操作时间。遵循 [RFC3339](https://tools.ietf.org/html/rfc3339) 标准格式：yyyy-MM-DDTHH:mm:ss+TIMEZONE |
@@ -63,7 +67,7 @@
 | fapiao_information.export_business_policy_code | integer | false | 【出口业务适用政策代码】 1:退税政策; 2:免税政策; 3:征税政策 |
 | fapiao_information.vat_refund_levy_code | integer | false | 【增值税即征即退代码】 1:软件产品; 2:资源综合利用产品; 3:管道运输服务; 4:有形动产融资租赁服务; 5:有形动产融资性售后回租服务; 6:新型墙体材料; 7:风力发电产品; 8:光伏发电产品; 9:动漫软件产品; 10:飞机维修劳务; 11:黄金; 12:铂金 |
 | fapiao_information.billing_person_id | string(64) | true | 【开票人ID】 税局乐企系统登记的开票人ID |
-| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的脱敏后开票人名称，格式为：除最后一个字外其它字用\*填充的姓名+空格+身份证后四位 |
+| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的脱敏后开票人名称，格式为：除最后一个字外其它字用*填充的姓名+空格+身份证后四位 |
 | fapiao_information.fapiao_bill_type | string | true | 【发票类型】 商户提交申请开票的发票类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | fapiao_information.transaction_information | array[object] | true | 【交易信息】 发票对应的交易信息，最大支持传入10条交易信息 |
 | fapiao_information.transaction_information.pay_channel | string | true | 【支付渠道】 发票对应交易所属的交易渠道<br>可选取值<br><ul><li>`WECHAT_PAY`:  微信支付</li></ul> |
@@ -71,6 +75,7 @@
 | fapiao_information.transaction_information.out_trade_no | string(64) | false | 【支付商户订单号】 发票对应交易的商户订单号，商户系统内部订单号。微信支付交易渠道时，支付订单号、支付商户订单号必须传递其中一个参数 |
 | fapiao_information.transaction_information.amount | integer | true | 【交易金额】 发票对应交易信息的下单金额，单位：分 |
 | fapiao_information.remark | string(255) | false | 【发票备注】 发票备注 |
+| fapiao_information.subtract_tax_levy_code | string | false | 【减按征税类型代码】 减按征税类型代码<br>可选取值<br><ul><li>`PRIOR_3_PERCENT_INVOICE_CORRECTION`:  前期已开具3%征收率的发票，发生销售折让、中止或者退回等情形需要开具3%征收率的红字发票，或者开票有误需要重新开具3%征收率的发票</li><li>`WAIVE_1_PERCENT_REDUCED_RATE`:  因为实际经营业务需要，放弃享受减按1%征收率征收增值税政策</li></ul> |
 ## 应答参数
 
 无应答包体
@@ -80,27 +85,27 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 400 | RESOURCE\_ALREADY\_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
-| 400 | INVALID\_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
-| 400 | INVALID\_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
-| 400 | INVALID\_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
-| 403 | NO\_AUTH | 商户乐企成品油发票能力未授权 | 确认商户是否发起成品油发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
-| 403 | RULE\_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
-| 403 | RULE\_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
-| 403 | RULE\_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
-| 403 | RULE\_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
-| 404 | RESOURCE\_NOT\_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 400 | RESOURCE_ALREADY_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
+| 400 | INVALID_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
+| 400 | INVALID_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
+| 400 | INVALID_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
+| 403 | NO_AUTH | 商户乐企成品油发票能力未授权 | 确认商户是否发起成品油发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
+| 403 | RULE_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
+| 403 | RULE_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
+| 403 | RULE_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
+| 403 | RULE_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
+| 404 | RESOURCE_NOT_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
+| 429 | FREQUENCY_LIMITED | 频率超限，相同交易单号，一分钟内只能请求一次 | 请降低请求接口频率 |
 
 请求示例
 
```

### 开具旅客运输行业电子发票
- ID: `4025863376`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4025863376.md
- 更新时间变更: 2026-11-05 12:26:58 -> 2026-12-02 07:06:07
- 本地文件: `pages/4025863376.md`

```diff
--- old.md
+++ new.md
@@ -1,8 +1,10 @@
->更新时间：2026.11.05
+>更新时间：2026.12.02
 
 商户完成收款后，调用本接口开具旅客运输行业电子发票并插入微信用户的卡包。请求的交易信息必须真实存在。
 
-注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过【查询电子发票】接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao\_information.fapiao\_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+注意：本接口成功返回仅代表开票请求已被受理，当开票完成时，微信支付会根据商户配置的回调地址进行回调通知，商户也可以通过【查询电子发票】接口获取开票结果及开票信息。蓝字发票开具失败时，可以通过更换fapiao_information.fapiao_id，重新填写发票信息进行重试。每个申请单可至多重试4次。
+
+换开发票场景下，需要更换用户填写的抬头信息时，可以通过更换fapiao_apply_id进行换开。
 
 
 
@@ -46,7 +48,7 @@
 | buyer_information.fapiao_bill_type | string | false | 【开具的发票类型】 用户选择提交开具发票的类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | buyer_information.user_apply_message | string(100) | false | 【留言信息】 用户申请开票时提交的留言信息 |
 | fapiao_information | object | true | 【需要开具的数电发票信息】 需要开具的旅客运输行业数电发票信息 |
-| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线\_、竖线&#124;、星号\*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE\_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao\_id重新开票。1个fapiao\_apply\_id下最多支持5个fapiao\_id |
+| fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张要开具的发票。只能是字母、数字、中划线-、下划线_、竖线&#124;、星号*这些英文半角字符，且该单号在每个商户下必须唯一<br>当申请单下发票状态status为‘ISSUE_FAILED’-发票开具已失败/‘REVERSED’-发票已冲红时，可以更换fapiao_id重新开票。1个fapiao_apply_id下最多支持5个fapiao_id |
 | fapiao_information.total_amount | integer | true | 【总价税合计】 总价税合计，所有发票行单行金额合计的累加，展示在发票的价税合计处，单位：分 注意：所有发票的总价税合计之和不能超过交易的总金额 |
 | fapiao_information.items | array[object] | true | 【发票行信息】 发票行信息 |
 | fapiao_information.items.tax_code | string(19) | true | 【税局侧规定的货物或应税劳务、服务税收分类编码】 税局侧规定的货物或应税劳务、服务税收分类编码。可自行指定符合税务部门规定的货物或应税劳务、服务编码。旅客运输业务仅支持301开头的税收分类编码 |
@@ -57,7 +59,7 @@
 | fapiao_information.items.total_amount | integer | true | 【单行金额合计】 单行金额和税费的和，折扣行的金额为负数，非折扣行的金额为正数，单位:分 |
 | fapiao_information.items.tax_rate | integer | true | 【税率】 税率，单位为万分之一，如1300代表13%。<br>现在支持的税率为0、1%、1.5%、3%、5%、6%、9%、10%、11%、13%、16%、17% |
 | fapiao_information.items.discount | boolean | true | 【是否折扣行】 指定该发票行是否折扣行，折扣行必须是被折扣行的下一行 |
-| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退 |
+| fapiao_information.items.preferential_policy_code | integer | false | 【优惠政策标识】 优惠政策标识。1:简易征收; 2:稀土产品; 3:免税; 4:不征税; 5:先征后退; 6:100%先征后退; 7:50%先征后退; 8:按3%简易征收; 9:按5%简易征收; 10:按5%简易征收减按1.5%计征; 11:即征即退30%; 12:即征即退50%; 13:即征即退70%; 14:即征即退100%; 15:超税负3%即征即退; 16:超税负8%即征即退; 17:超税负12%即征即退; 18:超税负6%即征即退; 19:按2%简易征收; 20:按3%简易征收减按1.5%计征 |
 | fapiao_information.items.passenger_information | object | false | 【出行人额外信息】 出行人额外信息 |
 | fapiao_information.items.passenger_information.name | string(20) | true | 【出行人名称】 出行人姓名 |
 | fapiao_information.items.passenger_information.certificate_type | string | true | 【出行人证件类型】 出行人使用的证件类型<br>可选取值<br><ul><li>`IDENTITY_CARD`:  居民身份证</li><li>`PASSPORT`:  护照</li><li>`HONG_KONG_PERMIT`:  中国香港居民-来往内地通行证</li><li>`MACAO_PERMIT`:  中国澳门居民-来往内地通行证</li><li>`TAIWAN_PERMIT`:  中国台湾居民-来往大陆通行证</li><li>`FOREIGNER_RESIDENCE_PERMIT`:  外国人居留证</li><li>`HONG_KONG_RESIDENT_CARD`:  香港居民证</li><li>`MACAO_RESIDENT_CARD`:  澳门居民证</li><li>`TAIWAN_RESIDENT_CARD`:  台湾居民证</li><li>`MILITARY_OFFICER_CARD`:  军官证</li><li>`ARMED_POLICE_OFFICER_CARD`:  武警警官证</li><li>`SOLDIER_CARD`:  士兵证</li><li>`HOMECOMING_CERT`:  港澳同胞回乡证</li><li>`TAIWAN_COMPATRIOT_CERT`:  台胞证</li></ul> |
@@ -70,7 +72,7 @@
 | fapiao_information.export_business_policy_code | integer | false | 【出口业务适用政策代码】 1:退税政策; 2:免税政策; 3:征税政策 |
 | fapiao_information.vat_refund_levy_code | integer | false | 【增值税即征即退代码】 1:软件产品; 2:资源综合利用产品; 3:管道运输服务; 4:有形动产融资租赁服务; 5:有形动产融资性售后回租服务; 6:新型墙体材料; 7:风力发电产品; 8:光伏发电产品; 9:动漫软件产品; 10:飞机维修劳务; 11:黄金; 12:铂金 |
 | fapiao_information.billing_person_id | string(64) | true | 【开票人ID】 税局乐企系统登记的开票人ID |
-| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的脱敏后开票人名称，格式为：除最后一个字外其它字用\*填充的姓名+空格+身份证后四位 |
+| fapiao_information.billing_person | string(64) | false | 【开票人名称】 税局乐企系统登记的脱敏后开票人名称，格式为：除最后一个字外其它字用*填充的姓名+空格+身份证后四位 |
 | fapiao_information.fapiao_bill_type | string | true | 【发票类型】 商户提交申请开票的发票类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | fapiao_information.transaction_information | array[object] | true | 【交易信息】 发票对应的交易信息，最大支持传入10条交易信息 |
 | fapiao_information.transaction_information.pay_channel | string | true | 【支付渠道】 发票对应交易所属的交易渠道<br>可选取值<br><ul><li>`WECHAT_PAY`:  微信支付</li></ul> |
@@ -78,6 +80,7 @@
 | fapiao_information.transaction_information.out_trade_no | string(64) | false | 【支付商户订单号】 发票对应交易的商户订单号，商户系统内部订单号。微信支付交易渠道时，支付订单号、支付商户订单号必须传递其中一个参数 |
 | fapiao_information.transaction_information.amount | integer | true | 【交易金额】 发票对应交易信息的下单金额，单位：分 |
 | fapiao_information.remark | string(255) | false | 【发票备注】 发票备注 |
+| fapiao_information.subtract_tax_levy_code | string | false | 【减按征税类型代码】 减按征税类型代码<br>可选取值<br><ul><li>`PRIOR_3_PERCENT_INVOICE_CORRECTION`:  前期已开具3%征收率的发票，发生销售折让、中止或者退回等情形需要开具3%征收率的红字发票，或者开票有误需要重新开具3%征收率的发票</li><li>`WAIVE_1_PERCENT_REDUCED_RATE`:  因为实际经营业务需要，放弃享受减按1%征收率征收增值税政策</li></ul> |
 ## 应答参数
 
 无应答包体
@@ -87,26 +90,26 @@
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 400 | RESOURCE\_ALREADY\_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
-| 400 | INVALID\_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
-| 400 | INVALID\_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
-| 400 | INVALID\_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
-| 400 | INVALID\_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
-| 403 | NO\_AUTH | 商户乐企不动产租赁发票能力未授权 | 确认商户是否发起不动产租赁发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限 |
-| 403 | RULE\_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
-| 403 | RULE\_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
-| 403 | RULE\_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
-| 403 | RULE\_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
-| 404 | RESOURCE\_NOT\_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 400 | RESOURCE_ALREADY_EXISTS | 发票申请单已存在 | 请稍后调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 当前发票开具中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 当前发票冲红中，不可申请重开发票 | 请在调用【查询电子发票】接口获取发票状态 |
+| 400 | INVALID_REQUEST | 申请开票次数，超过最大限制 | 请在调用【查询电子发票】接口获取当前发票已冲红后，换发票申请单号重试开票 |
+| 400 | INVALID_REQUEST | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 | 开票请求已被受理，请调用【查询电子发票】接口获取开票结果 |
+| 400 | INVALID_REQUEST | 交易单已申请开票，两次申请的交易金额不相同 | 修改交易单金额重试 |
+| 400 | INVALID_REQUEST | 交易可剩余开票金额不足 | 修改交易订单或者开票金额重试 |
+| 403 | NO_AUTH | 商户乐企不动产租赁发票能力未授权 | 确认商户是否发起不动产租赁发票能力邀请授权，以及电子税局确认操作。确认无误，请稍后重试 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限 |
+| 403 | RULE_LIMIT | 商户尚未配置电子发票卡券模板信息 | 请先调用【创建电子发票卡券模板】接口成功后再重新调用 |
+| 403 | RULE_LIMIT | 商户不可对该货物或应税劳务、服务编码开具发票 | 请检查参数中的货物或应税劳务、服务编码是否在【获取商品和服务税收分类对照表】接口返回的数据中 |
+| 403 | RULE_LIMIT | 商户提交的购买方信息与用户填写的发票抬头不一致 | 请检查参数中的购买方信息与【获取用户填写抬头信息】接口返回的发票抬头信息是否一致 |
+| 403 | RULE_LIMIT | 微信支付订单所属商户与当前商户不一致（仅微信支付场景） | 请检查微信支付订单号是否属于子商户 |
+| 404 | RESOURCE_NOT_EXISTS | 用户尚未完成发票抬头填写（仅非微信支付场景） | 请在调用【获取用户填写抬头信息】接口成功后再以相同发票申请单号重新调用 |
+| 429 | FREQUENCY_LIMITED | 频率超限，相同交易单号，一分钟内只能请求一次 | 请降低请求接口频率 |
 
 请求示例
 
```

## 附录：所有页面清单

<details>
<summary>点击查看全部 930 个页面</summary>

| 序号 | 标题（链接） | ID | 更新时间 | 完整路径 |
|------|-------------|----|----------|----------|
| 1 | [微信支付接入Skill](pages/4019636341.md) | `4019636341` | 2026-09-18 08:57:51 | Skills |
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
| 17 | [申请退款](pages/4012739034.md) | `4012739034` | 2025-01-16 07:08:56 | JSAPI支付 > API列表 |
| 18 | [查询单笔退款（按商户退款单号）](pages/4012739043.md) | `4012739043` | 2025-01-16 07:08:57 | JSAPI支付 > API列表 |
| 19 | [发起异常退款](pages/4013335389.md) | `4013335389` | 2025-01-16 07:08:52 | JSAPI支付 > API列表 |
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
| 38 | [申请退款](pages/4013080238.md) | `4013080238` | 2025-01-16 07:08:56 | APP支付 > API列表 |
| 39 | [查询单笔退款（按商户退款单号）](pages/4013080239.md) | `4013080239` | 2025-01-16 07:08:57 | APP支付 > API列表 |
| 40 | [发起异常退款](pages/4013080240.md) | `4013080240` | 2025-01-16 07:08:52 | APP支付 > API列表 |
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
| 59 | [申请退款](pages/4012759673.md) | `4012759673` | 2025-01-16 07:08:56 | H5支付 > API列表 |
| 60 | [查询单笔退款（通过商户退款单号）](pages/4012759680.md) | `4012759680` | 2025-01-16 07:08:57 | H5支付 > API列表 |
| 61 | [发起异常退款](pages/4013351901.md) | `4013351901` | 2025-01-16 07:08:52 | H5支付 > API列表 |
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
| 82 | [申请退款](pages/4012759727.md) | `4012759727` | 2025-01-16 07:08:56 | Native支付 > API列表 |
| 83 | [查询单笔退款（通过商户退款单号）](pages/4012759733.md) | `4012759733` | 2025-01-16 07:08:57 | Native支付 > API列表 |
| 84 | [发起异常退款](pages/4013352066.md) | `4013352066` | 2025-01-16 07:08:52 | Native支付 > API列表 |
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
| 102 | [申请退款](pages/4012760121.md) | `4012760121` | 2025-01-16 07:08:56 | 小程序支付 > API列表 |
| 103 | [查询单笔退款（通过商户退款单号）](pages/4012760128.md) | `4012760128` | 2025-01-16 07:08:57 | 小程序支付 > API列表 |
| 104 | [发起异常退款](pages/4013352278.md) | `4013352278` | 2025-01-16 07:08:52 | 小程序支付 > API列表 |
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
| 116 | [JSAPI合单下单](pages/4012757938.md) | `4012757938` | 2025-01-16 08:23:18 | JSAPI合单支付 > API列表 |
| 117 | [JSAPI调起支付](pages/4012166844.md) | `4012166844` | 2025-02-19 03:55:15 | JSAPI合单支付 > API列表 |
| 118 | [查询合单订单](pages/4013462164.md) | `4013462164` | 2025-01-17 07:39:30 | JSAPI合单支付 > API列表 |
| 119 | [关闭合单订单](pages/4013462171.md) | `4013462171` | 2025-01-16 08:23:11 | JSAPI合单支付 > API列表 |
| 120 | [合单订单支付成功回调通知](pages/4013462175.md) | `4013462175` | 2025-01-16 06:38:52 | JSAPI合单支付 > API列表 |
| 121 | [申请退款](pages/4013462183.md) | `4013462183` | 2025-01-16 07:08:56 | JSAPI合单支付 > API列表 |
| 122 | [查询单笔退款（按商户退款单号）](pages/4013462188.md) | `4013462188` | 2025-01-16 07:08:57 | JSAPI合单支付 > API列表 |
| 123 | [发起异常退款](pages/4013462191.md) | `4013462191` | 2025-01-16 07:08:52 | JSAPI合单支付 > API列表 |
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
| 134 | [APP合单下单](pages/4012758021.md) | `4012758021` | 2025-01-16 08:23:20 | APP合单支付 > API列表 |
| 135 | [APP调起支付](pages/4012166845.md) | `4012166845` | 2025-03-28 10:57:37 | APP合单支付 > API列表 |
| 136 | [查询合单订单](pages/4012761057.md) | `4012761057` | 2025-01-17 07:39:30 | APP合单支付 > API列表 |
| 137 | [关闭合单订单](pages/4012761079.md) | `4012761079` | 2025-01-16 08:23:11 | APP合单支付 > API列表 |
| 138 | [合单订单支付成功回调通知](pages/4012231898.md) | `4012231898` | 2025-01-14 09:59:26 | APP合单支付 > API列表 |
| 139 | [申请退款](pages/4012760207.md) | `4012760207` | 2025-01-16 07:08:56 | APP合单支付 > API列表 |
| 140 | [查询单笔退款（通过商户退款单号）](pages/4012760226.md) | `4012760226` | 2025-01-16 07:08:57 | APP合单支付 > API列表 |
| 141 | [发起异常退款](pages/4013461907.md) | `4013461907` | 2025-01-16 07:08:52 | APP合单支付 > API列表 |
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
| 155 | [申请退款](pages/4013462113.md) | `4013462113` | 2025-01-16 07:08:56 | H5合单支付 > API列表 |
| 156 | [查询单笔退款（按商户退款单号）](pages/4013462116.md) | `4013462116` | 2025-01-16 07:08:57 | H5合单支付 > API列表 |
| 157 | [发起异常退款](pages/4013462123.md) | `4013462123` | 2025-01-16 07:08:52 | H5合单支付 > API列表 |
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
| 171 | [申请退款](pages/4013462256.md) | `4013462256` | 2025-01-16 07:08:56 | Native合单支付 > API列表 |
| 172 | [查询单笔退款（按商户退款单号）](pages/4013462260.md) | `4013462260` | 2025-01-16 07:08:57 | Native合单支付 > API列表 |
| 173 | [发起异常退款](pages/4013462286.md) | `4013462286` | 2025-01-16 07:08:52 | Native合单支付 > API列表 |
| 174 | [退款结果回调通知](pages/4013462327.md) | `4013462327` | 2025-01-16 06:40:21 | Native合单支付 > API列表 |
| 175 | [申请所有/单个子商户交易账单](pages/4013462343.md) | `4013462343` | 2025-01-16 07:08:51 | Native合单支付 > API列表 |
| 176 | [申请服务商资金账单](pages/4013462358.md) | `4013462358` | 2025-01-16 07:08:50 | Native合单支付 > API列表 |
| 177 | [下载账单](pages/4013462389.md) | `4013462389` | 2025-01-16 06:40:18 | Native合单支付 > API列表 |
| 178 | [开发集成接入用例](pages/4061594128.md) | `4061594128` | 2026-12-01 08:47:17 | Native合单支付 > 附录 |
| 179 | [产品介绍](pages/4012079334.md) | `4012079334` | 2026-05-21 03:36:27 | 小程序合单支付 |
| 180 | [开发指引](pages/4012166836.md) | `4012166836` | 2026-06-09 09:45:44 | 小程序合单支付 |
| 181 | [接入易错点](pages/4054257721.md) | `4054257721` | 2026-10-30 13:26:03 | 小程序合单支付 |
| 182 | [常见问题](pages/4013462619.md) | `4013462619` | 2025-09-19 01:41:14 | 小程序合单支付 |
| 183 | [小程序合单下单](pages/4012758246.md) | `4012758246` | 2025-01-16 08:23:15 | 小程序合单支付 > API列表 |
| 184 | [小程序调起支付](pages/4012166847.md) | `4012166847` | 2025-01-16 06:40:11 | 小程序合单支付 > API列表 |
| 185 | [查询合单订单](pages/4013462520.md) | `4013462520` | 2025-01-17 07:39:30 | 小程序合单支付 > API列表 |
| 186 | [关闭合单订单](pages/4013462566.md) | `4013462566` | 2025-01-16 08:23:11 | 小程序合单支付 > API列表 |
| 187 | [合单订单支付成功回调通知](pages/4013462574.md) | `4013462574` | 2025-01-16 06:40:08 | 小程序合单支付 > API列表 |
| 188 | [申请退款](pages/4013462579.md) | `4013462579` | 2025-01-16 07:08:56 | 小程序合单支付 > API列表 |
| 189 | [查询单笔退款（按商户退款单号）](pages/4013462581.md) | `4013462581` | 2025-01-16 07:08:57 | 小程序合单支付 > API列表 |
| 190 | [发起异常退款](pages/4013462582.md) | `4013462582` | 2025-01-16 07:08:52 | 小程序合单支付 > API列表 |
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
| 245 | [申请退款](pages/4013080625.md) | `4013080625` | 2025-01-16 07:08:56 | 订单退款 > API列表 |
| 246 | [查询单笔退款（通过商户退款单号）](pages/4013080626.md) | `4013080626` | 2025-01-16 07:08:57 | 订单退款 > API列表 |
| 247 | [发起异常退款](pages/4013080627.md) | `4013080627` | 2025-01-16 07:08:52 | 订单退款 > API列表 |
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
| 300 | [产品介绍](pages/4012586132.md) | `4012586132` | 2026-05-26 09:26:57 | 微信支付分 |
| 301 | [开发接入准备](pages/4012586133.md) | `4012586133` | 2026-10-20 02:53:34 | 微信支付分 |
| 302 | [开发指引](pages/4012586134.md) | `4012586134` | 2026-10-20 02:54:40 | 微信支付分 |
| 303 | [接入易错点](pages/4054257731.md) | `4054257731` | 2026-10-30 13:22:44 | 微信支付分 |
| 304 | [常见问题](pages/4012586139.md) | `4012586139` | 2026-05-09 08:57:42 | 微信支付分 |
| 305 | [创建支付分订单](pages/4013138534.md) | `4013138534` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 306 | [查询支付分订单](pages/4013138559.md) | `4013138559` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 307 | [取消支付分订单](pages/4013138589.md) | `4013138589` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 308 | [确认订单回调通知](pages/4012586137.md) | `4012586137` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 309 | [完结支付分订单](pages/4013138598.md) | `4013138598` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 310 | [修改支付分订单金额](pages/4013138819.md) | `4013138819` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 311 | [同步支付分订单状态](pages/4013138975.md) | `4013138975` | 2024-12-06 08:29:39 | 微信支付分 > API列表 |
| 312 | [支付成功回调通知](pages/4012586136.md) | `4012586136` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 313 | [申请退款](pages/4013138987.md) | `4013138987` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 314 | [查询退款](pages/4013139077.md) | `4013139077` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 315 | [退款结果通知](pages/4012586138.md) | `4012586138` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 316 | [JSAPI调起支付分确认订单页](pages/4012607505.md) | `4012607505` | 2024-12-05 07:33:34 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 |
| 317 | [Android](pages/4012607507.md) | `4012607507` | 2024-12-05 07:31:51 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > APP调起支付分确认订单页 |
| 318 | [iOS](pages/4012607508.md) | `4012607508` | 2024-12-05 07:32:18 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > APP调起支付分确认订单页 |
| 319 | [鸿蒙](pages/4015271745.md) | `4015271745` | 2025-06-18 06:57:03 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > APP调起支付分确认订单页 |
| 320 | [wx.openBusinessView](pages/4012607510.md) | `4012607510` | 2024-12-05 07:32:49 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > 小程序调起支付分确认订单页 |
| 321 | [wx.navigateToMiniProgram（停止新增）](pages/4012607511.md) | `4012607511` | 2024-12-05 07:33:11 | 微信支付分 > API列表 > 拉起支付分小程序确认订单页 > 小程序调起支付分确认订单页 |
| 322 | [JSAPI调起支付分订单详情页](pages/4012607518.md) | `4012607518` | 2024-12-05 07:36:11 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 |
| 323 | [Android](pages/4012607513.md) | `4012607513` | 2024-12-05 07:34:23 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > APP调起支付分订单详情页 |
| 324 | [iOS](pages/4012607514.md) | `4012607514` | 2024-12-05 07:34:53 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > APP调起支付分订单详情页 |
| 325 | [鸿蒙](pages/4015271776.md) | `4015271776` | 2025-06-18 06:57:00 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > APP调起支付分订单详情页 |
| 326 | [wx.openBusinessView](pages/4012607516.md) | `4012607516` | 2024-12-05 07:35:16 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > 小程序调起支付分订单详情页 |
| 327 | [wx.navigateToMiniProgram（停止新增）](pages/4012607517.md) | `4012607517` | 2024-12-05 07:35:36 | 微信支付分 > API列表 > 拉起支付分小程序订单详情页 > 小程序调起支付分订单详情页 |
| 328 | [支付分合作品牌线上应用规范](pages/4012586152.md) | `4012586152` | 2025-03-20 07:09:22 | 微信支付分 > 附录 |
| 329 | [支付分权限申请邮件模板](pages/4012586142.md) | `4012586142` | 2024-12-09 02:47:16 | 微信支付分 > 附录 |
| 330 | [测试微信号配置指引](pages/4012586141.md) | `4012586141` | 2024-12-09 10:14:05 | 微信支付分 > 附录 |
| 331 | [服务ID新增绑定邮件流程](pages/4012624851.md) | `4012624851` | 2024-12-09 10:13:56 | 微信支付分 > 附录 |
| 332 | [开发集成接入用例](pages/4061594137.md) | `4061594137` | 2026-12-01 08:47:17 | 微信支付分 > 附录 |
| 333 | [总览](pages/4013163663.md) | `4013163663` | 2024-12-09 09:41:21 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 334 | [二轮电动车充电桩](pages/4012586150.md) | `4012586150` | 2024-12-09 09:41:03 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 335 | [充电宝](pages/4012586148.md) | `4012586148` | 2024-12-09 09:40:59 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 336 | [共享单车](pages/4012586145.md) | `4012586145` | 2024-12-09 09:40:55 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 337 | [快递行业](pages/4012586144.md) | `4012586144` | 2024-12-09 09:40:52 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 338 | [智慧零售(无人设备)](pages/4012586146.md) | `4012586146` | 2026-08-20 10:19:32 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 339 | [汽车充电桩](pages/4012586149.md) | `4012586149` | 2024-12-09 09:40:46 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 340 | [汽车租赁](pages/4012586151.md) | `4012586151` | 2024-12-09 09:40:42 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 341 | [酒店行业](pages/4012586147.md) | `4012586147` | 2024-12-09 10:14:02 | 微信支付分 > 附录 > post_payments(后付费项目)字段传参说明 |
| 342 | [产品介绍](pages/4012085549.md) | `4012085549` | 2026-06-12 09:58:58 | 微信支付分停车服务 |
| 343 | [开发接入准备](pages/4012085632.md) | `4012085632` | 2026-06-12 09:59:11 | 微信支付分停车服务 |
| 344 | [开发指引](pages/4012085711.md) | `4012085711` | 2026-10-19 08:12:08 | 微信支付分停车服务 |
| 345 | [接入易错点](pages/4054257732.md) | `4054257732` | 2026-10-30 13:22:03 | 微信支付分停车服务 |
| 346 | [常见问题](pages/4016183529.md) | `4016183529` | 2025-12-12 02:16:53 | 微信支付分停车服务 |
| 347 | [创建停车入场](pages/4012533994.md) | `4012533994` | 2025-02-21 08:25:44 | 微信支付分停车服务 > API列表 > 停车入场 |
| 348 | [停车入场状态变更通知](pages/4012085798.md) | `4012085798` | 2025-02-19 07:23:03 | 微信支付分停车服务 > API列表 > 停车入场 |
| 349 | [查询车牌服务开通信息](pages/4012534183.md) | `4012534183` | 2025-02-21 08:25:08 | 微信支付分停车服务 > API列表 > 服务 |
| 350 | [小程序调起微信支付分停车服务开通页](pages/4012085969.md) | `4012085969` | 2024-10-31 07:43:33 | 微信支付分停车服务 > API列表 > 服务 |
| 351 | [H5调起微信支付分停车服务开通页](pages/4012085997.md) | `4012085997` | 2024-10-31 07:46:05 | 微信支付分停车服务 > API列表 > 服务 |
| 352 | [App拉起微信支付分停车服务开通页](pages/4012086028.md) | `4012086028` | 2024-10-22 09:54:33 | 微信支付分停车服务 > API列表 > 服务 |
| 353 | [查询订单](pages/4012534441.md) | `4012534441` | 2025-02-21 08:26:35 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 354 | [扣费受理](pages/4012534427.md) | `4012534427` | 2025-03-11 03:03:56 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 355 | [订单支付结果通知](pages/4012086059.md) | `4012086059` | 2025-02-19 07:20:38 | 微信支付分停车服务 > API列表 > 扣费受理 |
| 356 | [微信垫资还款](pages/4012086207.md) | `4012086207` | 2024-11-04 02:10:45 | 微信支付分停车服务 > API列表 > 还款 |
| 357 | [退款申请](pages/4012760545.md) | `4012760545` | 2025-04-07 01:50:02 | 微信支付分停车服务 > API列表 > 退款 |
| 358 | [退款结果通知](pages/4012086319.md) | `4012086319` | 2025-02-20 03:14:52 | 微信支付分停车服务 > API列表 > 退款 |
| 359 | [查询单笔退款（通过商户退款单号）](pages/4012760554.md) | `4012760554` | 2025-04-07 01:49:56 | 微信支付分停车服务 > API列表 > 退款 |
| 360 | [开发集成接入用例](pages/4061594138.md) | `4061594138` | 2026-12-01 08:47:17 | 微信支付分停车服务 > 附录 |
| 361 | [现金红包（V2）](pages/4012851209.md) | `4012851209` | 2025-04-25 07:53:50 | 现金红包（V2） |
| 362 | [产品介绍](pages/4012087800.md) | `4012087800` | 2025-10-14 07:18:06 | 代金券 |
| 363 | [开发接入准备](pages/4012087801.md) | `4012087801` | 2026-05-19 08:44:06 | 代金券 |
| 364 | [开发指引](pages/4012087802.md) | `4012087802` | 2026-06-09 07:58:19 | 代金券 |
| 365 | [接入易错点](pages/4054257733.md) | `4054257733` | 2026-10-31 09:44:18 | 代金券 |
| 366 | [常见问题](pages/4015880931.md) | `4015880931` | 2025-12-19 02:28:02 | 代金券 |
| 367 | [核销事件回调通知](pages/4012285807.md) | `4012285807` | 2025-02-20 07:10:47 | 代金券 > API列表 |
| 368 | [图片上传（营销专用）](pages/4012759802.md) | `4012759802` | 2024-11-18 09:26:00 | 代金券 > API列表 |
| 369 | [创建代金券批次](pages/4012534537.md) | `4012534537` | 2024-11-18 09:25:53 | 代金券 > API列表 > 批次 |
| 370 | [激活代金券批次](pages/4012460237.md) | `4012460237` | 2024-11-18 09:26:00 | 代金券 > API列表 > 批次 |
| 371 | [暂停代金券批次](pages/4012460340.md) | `4012460340` | 2024-11-18 09:26:00 | 代金券 > API列表 > 批次 |
| 372 | [重启代金券批次](pages/4012460448.md) | `4012460448` | 2024-11-18 09:25:43 | 代金券 > API列表 > 批次 |
| 373 | [条件查询批次列表](pages/4012460518.md) | `4012460518` | 2025-03-25 08:44:52 | 代金券 > API列表 > 批次 |
| 374 | [查询批次详情](pages/4012460606.md) | `4012460606` | 2025-03-25 08:44:50 | 代金券 > API列表 > 批次 |
| 375 | [查询代金券可用商户](pages/4012463409.md) | `4012463409` | 2024-11-18 09:25:45 | 代金券 > API列表 > 批次 |
| 376 | [查询代金券可用单品](pages/4012463475.md) | `4012463475` | 2024-11-18 09:25:55 | 代金券 > API列表 > 批次 |
| 377 | [下载批次退款明细](pages/4012463548.md) | `4012463548` | 2024-11-18 09:25:43 | 代金券 > API列表 > 批次 |
| 378 | [下载批次核销明细](pages/4012463698.md) | `4012463698` | 2024-11-18 09:25:53 | 代金券 > API列表 > 批次 |
| 379 | [根据商户号查用户的券](pages/4012494237.md) | `4012494237` | 2024-11-18 09:25:43 | 代金券 > API列表 > 券 |
| 380 | [发放指定批次的代金券](pages/4012463807.md) | `4012463807` | 2024-11-18 09:25:41 | 代金券 > API列表 > 券 |
| 381 | [查询代金券详情](pages/4012492796.md) | `4012492796` | 2024-11-18 09:26:04 | 代金券 > API列表 > 券 |
| 382 | [查询代金券消息通知地址](pages/4012464155.md) | `4012464155` | 2026-10-14 10:37:21 | 代金券 > API列表 > 消息通知地址 |
| 383 | [设置代金券消息通知地址](pages/4012464176.md) | `4012464176` | 2026-10-14 10:37:20 | 代金券 > API列表 > 消息通知地址 |
| 384 | [产品介绍](pages/4012071996.md) | `4012071996` | 2024-07-23 08:00:45 | 委托营销 |
| 385 | [开发接入准备](pages/4012071997.md) | `4012071997` | 2026-05-19 08:45:58 | 委托营销 |
| 386 | [开发指引](pages/4012071998.md) | `4012071998` | 2026-10-19 08:26:53 | 委托营销 |
| 387 | [建立合作关系](pages/4012381469.md) | `4012381469` | 2026-10-16 01:54:44 | 委托营销 > API列表 |
| 388 | [查询合作关系列表](pages/4012381479.md) | `4012381479` | 2024-11-18 09:25:58 | 委托营销 > API列表 |
| 389 | [产品介绍](pages/4012072117.md) | `4012072117` | 2025-11-11 11:20:38 | 支付有礼 |
| 390 | [开发接入准备](pages/4012072118.md) | `4012072118` | 2026-05-19 08:46:11 | 支付有礼 |
| 391 | [开发指引](pages/4012072119.md) | `4012072119` | 2026-06-09 09:46:59 | 支付有礼 |
| 392 | [接入易错点](pages/4055251397.md) | `4055251397` | 2026-11-05 02:53:52 | 支付有礼 |
| 393 | [图片上传（营销专用）](pages/4012760270.md) | `4012760270` | 2024-11-18 09:26:00 | 支付有礼 > API列表 |
| 394 | [创建全场满额送活动](pages/4012492900.md) | `4012492900` | 2024-11-18 09:25:56 | 支付有礼 > API列表 > 支付有礼活动 |
| 395 | [获取活动详情接口](pages/4012492967.md) | `4012492967` | 2024-11-18 09:25:58 | 支付有礼 > API列表 > 支付有礼活动 |
| 396 | [获取活动发券商户号](pages/4012466191.md) | `4012466191` | 2024-11-18 09:25:52 | 支付有礼 > API列表 > 支付有礼活动 |
| 397 | [获取活动指定商品列表](pages/4012466492.md) | `4012466492` | 2024-11-18 09:25:51 | 支付有礼 > API列表 > 支付有礼活动 |
| 398 | [终止活动](pages/4012466633.md) | `4012466633` | 2024-11-18 09:25:39 | 支付有礼 > API列表 > 支付有礼活动 |
| 399 | [新增活动发券商户号](pages/4012466735.md) | `4012466735` | 2024-11-18 09:25:55 | 支付有礼 > API列表 > 支付有礼活动 |
| 400 | [获取支付有礼活动列表](pages/4012493214.md) | `4012493214` | 2024-11-18 09:25:51 | 支付有礼 > API列表 > 支付有礼活动 |
| 401 | [删除活动发券商户号](pages/4012466827.md) | `4012466827` | 2024-11-18 09:25:40 | 支付有礼 > API列表 > 支付有礼活动 |
| 402 | [产品介绍](pages/4012072233.md) | `4012072233` | 2025-03-21 10:25:07 | 小程序发券插件 |
| 403 | [开发接入准备](pages/4012072234.md) | `4012072234` | 2026-05-19 08:46:25 | 小程序发券插件 |
| 404 | [接入易错点](pages/4054257736.md) | `4054257736` | 2026-10-30 13:21:43 | 小程序发券插件 |
| 405 | [小程序发券插件](pages/4012285878.md) | `4012285878` | 2025-02-19 03:55:31 | 小程序发券插件 > API列表 |
| 406 | [产品介绍](pages/4012075048.md) | `4012075048` | 2025-03-21 07:41:31 | H5发券 |
| 407 | [开发接入准备](pages/4012075086.md) | `4012075086` | 2026-05-19 08:46:39 | H5发券 |
| 408 | [H5发券](pages/4012285900.md) | `4012285900` | 2025-03-21 07:39:58 | H5发券 > API列表 |
| 409 | [产品介绍](pages/4012075220.md) | `4012075220` | 2025-03-21 07:41:21 | 智慧商圈 |
| 410 | [开发接入准备](pages/4012075231.md) | `4012075231` | 2026-05-19 08:46:54 | 智慧商圈 |
| 411 | [开发指引](pages/4012075386.md) | `4012075386` | 2026-06-09 07:58:14 | 智慧商圈 |
| 412 | [接入易错点](pages/4054257737.md) | `4054257737` | 2026-10-30 13:19:25 | 智慧商圈 |
| 413 | [常见问题](pages/4016111726.md) | `4016111726` | 2026-08-07 08:09:47 | 智慧商圈 |
| 414 | [商圈会员积分服务授权结果通知](pages/4012076406.md) | `4012076406` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 415 | [商圈会员场内支付结果通知](pages/4012076414.md) | `4012076414` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 416 | [商圈会员积分同步](pages/4012474133.md) | `4012474133` | 2024-11-18 09:25:47 | 智慧商圈 > API列表 |
| 417 | [商圈会员场内退款结果通知](pages/4012076419.md) | `4012076419` | 2025-02-19 03:56:03 | 智慧商圈 > API列表 |
| 418 | [商圈会员积分服务授权查询](pages/4012474135.md) | `4012474135` | 2024-11-18 09:25:40 | 智慧商圈 > API列表 |
| 419 | [商圈会员待积分状态查询](pages/4012474129.md) | `4012474129` | 2024-11-28 06:23:32 | 智慧商圈 > API列表 |
| 420 | [商圈会员停车状态同步](pages/4012474127.md) | `4012474127` | 2024-11-28 06:23:40 | 智慧商圈 > API列表 |
| 421 | [开发集成接入用例](pages/4061594141.md) | `4061594141` | 2026-12-01 08:47:17 | 智慧商圈 > 附录 |
| 422 | [产品介绍](pages/4012076036.md) | `4012076036` | 2026-06-10 07:28:54 | 支付即服务 |
| 423 | [开发接入准备](pages/4012076037.md) | `4012076037` | 2026-05-19 08:47:09 | 支付即服务 |
| 424 | [开发指引](pages/4012076038.md) | `4012076038` | 2026-06-09 09:46:56 | 支付即服务 |
| 425 | [常见问题](pages/4016913657.md) | `4016913657` | 2025-12-19 02:14:14 | 支付即服务 |
| 426 | [服务人员查询](pages/4012688558.md) | `4012688558` | 2025-01-09 03:09:59 | 支付即服务 > API列表 |
| 427 | [服务人员注册](pages/4012688564.md) | `4012688564` | 2025-01-09 03:10:21 | 支付即服务 > API列表 |
| 428 | [服务人员更新](pages/4012688570.md) | `4012688570` | 2025-01-09 03:10:22 | 支付即服务 > API列表 |
| 429 | [服务人员分配](pages/4012474145.md) | `4012474145` | 2024-11-18 09:26:02 | 支付即服务 > API列表 |
| 430 | [服务人员称谓申请指引](pages/4012076039.md) | `4012076039` | 2024-07-24 02:26:28 | 支付即服务 > 附录 |
| 431 | [免开发版本操作指引](pages/4012076040.md) | `4012076040` | 2026-10-20 10:23:28 | 支付即服务 > 附录 |
| 432 | [个人微信服务人员注册](pages/4012076041.md) | `4012076041` | 2024-08-02 07:09:59 | 支付即服务 > 附录 |
| 433 | [产品介绍](pages/4012072130.md) | `4012072130` | 2025-09-04 06:45:36 | 点金计划 |
| 434 | [开发接入准备](pages/4012072158.md) | `4012072158` | 2026-10-20 10:23:07 | 点金计划 |
| 435 | [开发指引](pages/4012072262.md) | `4012072262` | 2026-06-09 09:46:53 | 点金计划 |
| 436 | [常见问题](pages/4016241762.md) | `4016241762` | 2026-01-23 03:27:42 | 点金计划 |
| 437 | [点金计划管理](pages/4012473796.md) | `4012473796` | 2024-11-18 09:26:00 | 点金计划 > API列表 |
| 438 | [商家小票管理](pages/4012473788.md) | `4012473788` | 2024-11-18 09:25:49 | 点金计划 > API列表 |
| 439 | [同业过滤标签管理](pages/4012473784.md) | `4012473784` | 2024-11-18 09:25:53 | 点金计划 > API列表 |
| 440 | [开通广告展示](pages/4012473794.md) | `4012473794` | 2024-11-18 09:25:55 | 点金计划 > API列表 |
| 441 | [关闭广告展示](pages/4012473781.md) | `4012473781` | 2024-11-18 09:25:47 | 点金计划 > API列表 |
| 442 | [小程序左上角返回键管理](pages/4012072514.md) | `4012072514` | 2025-02-19 07:20:53 | 点金计划 > API列表 |
| 443 | [产品介绍](pages/4016433410.md) | `4016433410` | 2026-11-06 09:13:06 | 品牌入驻 |
| 444 | [开发指引](pages/4016985537.md) | `4016985537` | 2026-10-20 08:20:32 | 品牌入驻 |
| 445 | [常见问题](pages/4017027854.md) | `4017027854` | 2026-01-04 03:49:11 | 品牌入驻 |
| 446 | [提交入驻申请](pages/4016249989.md) | `4016249989` | 2026-10-27 03:41:46 | 品牌入驻 > API列表 |
| 447 | [根据业务申请编号查询申请状态](pages/4016257694.md) | `4016257694` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 448 | [根据申请单ID查询申请状态](pages/4016257685.md) | `4016257685` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 449 | [撤销申请](pages/4016257700.md) | `4016257700` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 450 | [图片上传](pages/4016276333.md) | `4016276333` | 2025-10-23 06:29:49 | 品牌入驻 > API列表 |
| 451 | [品牌能力介绍](pages/4016433389.md) | `4016433389` | 2026-04-02 12:48:03 | 品牌入驻 > 附录 |
| 452 | [服务商申请品牌授权流程](pages/4016026183.md) | `4016026183` | 2026-03-11 09:48:51 | 品牌入驻 > 附录 |
| 453 | [产品介绍](pages/4016433952.md) | `4016433952` | 2025-11-12 07:52:53 | 商家名片 |
| 454 | [常见问题](pages/4017027862.md) | `4017027862` | 2026-01-04 03:49:05 | 商家名片 |
| 455 | [商家名片开发指引](pages/4016914463.md) | `4016914463` | 2026-06-10 07:28:50 | 商家名片 > 开发指引 |
| 456 | [交易连接名片开发指引](pages/4016985845.md) | `4016985845` | 2026-06-10 07:28:47 | 商家名片 > 开发指引 |
| 457 | [提交商家名片配置申请](pages/4016468440.md) | `4016468440` | 2025-11-13 06:54:09 | 商家名片 > API列表 > 商家名片配置 |
| 458 | [发布商家名片配置](pages/4016475176.md) | `4016475176` | 2025-11-13 06:54:27 | 商家名片 > API列表 > 商家名片配置 |
| 459 | [撤销商家名片配置申请](pages/4016475172.md) | `4016475172` | 2025-11-13 06:54:39 | 商家名片 > API列表 > 商家名片配置 |
| 460 | [查询商家名片配置申请状态](pages/4016475174.md) | `4016475174` | 2025-11-13 06:54:51 | 商家名片 > API列表 > 商家名片配置 |
| 461 | [获取商家名片预览二维码](pages/4016641998.md) | `4016641998` | 2025-11-20 07:20:12 | 商家名片 > API列表 > 商家名片配置 |
| 462 | [添加交易连接名片规则申请](pages/4016333302.md) | `4016333302` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 463 | [解除已生效交易连接名片场景](pages/4016366804.md) | `4016366804` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 464 | [撤销交易连接名片配置申请](pages/4016366797.md) | `4016366797` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 465 | [查询已生效交易连接名片规则](pages/4016366785.md) | `4016366785` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 466 | [根据业务申请编号查询添加申请状态](pages/4016366816.md) | `4016366816` | 2025-10-30 09:56:20 | 商家名片 > API列表 > 交易连接名片 |
| 467 | [商家名片&交易连接名片配置指引](pages/4016433970.md) | `4016433970` | 2026-04-02 12:57:33 | 商家名片 > 附录 |
| 468 | [产品介绍](pages/4015274636.md) | `4015274636` | 2026-11-05 07:18:49 | 商家名片会员 |
| 469 | [开发指引](pages/4015274639.md) | `4015274639` | 2026-10-12 03:08:03 | 商家名片会员 |
| 470 | [常见问题](pages/4017418554.md) | `4017418554` | 2026-01-30 07:18:54 | 商家名片会员 |
| 471 | [图片上传](pages/4015900513.md) | `4015900513` | 2025-11-14 07:32:05 | 商家名片会员 > API列表 |
| 472 | [创建会员卡模板](pages/4015336970.md) | `4015336970` | 2026-11-11 06:32:15 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 473 | [查询会员卡模板列表](pages/4015336976.md) | `4015336976` | 2026-11-11 06:30:44 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 474 | [查询会员卡模板信息](pages/4015336974.md) | `4015336974` | 2026-11-11 06:34:35 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 475 | [修改会员卡模板信息](pages/4015336977.md) | `4015336977` | 2026-11-11 06:35:06 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 476 | [作废会员卡模板](pages/4015336972.md) | `4015336972` | 2026-11-17 08:49:38 | 商家名片会员 > API列表 > 会员卡模板管理 |
| 477 | [查询用户会员卡信息](pages/4015336980.md) | `4015336980` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 478 | [查询用户在品牌下所有会员卡](pages/4015336984.md) | `4015336984` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 479 | [修改用户会员卡信息](pages/4015336985.md) | `4015336985` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 480 | [作废用户会员卡](pages/4015336983.md) | `4015336983` | 2025-07-25 03:00:22 | 商家名片会员 > API列表 > 用户会员卡管理 |
| 481 | [品牌会员入会组件预授权](pages/4015336986.md) | `4015336986` | 2025-11-19 04:10:23 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 482 | [小程序拉起品牌会员入会组件](pages/4015273633.md) | `4015273633` | 2026-11-17 08:50:18 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 483 | [H5拉起品牌会员入会组件](pages/4015331476.md) | `4015331476` | 2025-12-23 08:54:29 | 商家名片会员 > API列表 > 用户开通会员卡 |
| 484 | [根据OPENID导入用户会员卡](pages/4015336981.md) | `4015336981` | 2025-06-22 08:21:27 | 商家名片会员 > API列表 > 商家同步会员身份 |
| 485 | [同步会员开通结果](pages/4015336979.md) | `4015336979` | 2025-06-22 08:22:08 | 商家名片会员 > API列表 > 商家同步会员身份 |
| 486 | [会员卡事件通知](pages/4015283692.md) | `4015283692` | 2026-11-04 07:44:04 | 商家名片会员 > API列表 > 事件通知 |
| 487 | [下单同步用户实时动态](pages/4015534755.md) | `4015534755` | 2026-10-20 11:53:26 | 商家名片会员 > API列表 > 用户动态 |
| 488 | [产品介绍](pages/4015782374.md) | `4015782374` | 2026-03-11 10:24:02 | 摇一摇有优惠 |
| 489 | [开发接入准备](pages/4016060552.md) | `4016060552` | 2026-10-20 08:46:40 | 摇一摇有优惠 |
| 490 | [开发指引](pages/4016110225.md) | `4016110225` | 2026-11-24 02:43:08 | 摇一摇有优惠 |
| 491 | [常见问题](pages/4017418618.md) | `4017418618` | 2026-01-30 07:18:49 | 摇一摇有优惠 |
| 492 | [创建投放计划](pages/4016184554.md) | `4016184554` | 2025-12-31 07:07:29 | 摇一摇有优惠 > API列表 > 投放计划 |
| 493 | [分页查询投放计划列表](pages/4016184563.md) | `4016184563` | 2025-09-27 11:06:05 | 摇一摇有优惠 > API列表 > 投放计划 |
| 494 | [更新投放计划](pages/4016184594.md) | `4016184594` | 2025-09-27 11:06:26 | 摇一摇有优惠 > API列表 > 投放计划 |
| 495 | [终止投放计划](pages/4016184572.md) | `4016184572` | 2025-09-27 11:06:52 | 摇一摇有优惠 > API列表 > 投放计划 |
| 496 | [设置投放计划回调地址](pages/4016184598.md) | `4016184598` | 2025-09-27 11:07:12 | 摇一摇有优惠 > API列表 > 投放计划 |
| 497 | [投放计划状态变更通知](pages/4016168699.md) | `4016168699` | 2026-03-23 07:44:52 | 摇一摇有优惠 > API列表 > 投放计划 |
| 498 | [投放计划功能介绍](pages/4016402231.md) | `4016402231` | 2026-06-10 07:28:14 | 摇一摇有优惠 > 附录 |
| 499 | [投放计划配置指引](pages/4016111064.md) | `4016111064` | 2026-11-10 07:21:18 | 摇一摇有优惠 > 附录 |
| 500 | [品牌信息用户端展示规则](pages/4016110939.md) | `4016110939` | 2025-11-07 03:08:03 | 摇一摇有优惠 > 附录 |
| 501 | [权限申请](pages/4015788437.md) | `4015788437` | 2026-11-13 02:43:55 | 摇一摇有优惠 > 附录 |
| 502 | [运营规则](pages/4017294537.md) | `4017294537` | 2026-01-20 09:27:40 | 摇一摇有优惠 > 附录 |
| 503 | [产品介绍](pages/4015989376.md) | `4015989376` | 2026-11-26 06:36:42 | 商品券（单券） |
| 504 | [开发指引](pages/4015788446.md) | `4015788446` | 2026-07-08 12:14:11 | 商品券（单券） |
| 505 | [常见问题](pages/4016950421.md) | `4016950421` | 2025-12-23 02:29:29 | 商品券（单券） |
| 506 | [图片上传](pages/4015781275.md) | `4015781275` | 2025-11-07 03:39:13 | 商品券（单券） > API列表 |
| 507 | [创建商品券](pages/4015781289.md) | `4015781289` | 2025-12-31 07:51:19 | 商品券（单券） > API列表 > 商品券管理 |
| 508 | [修改商品券](pages/4015781296.md) | `4015781296` | 2025-08-20 03:37:14 | 商品券（单券） > API列表 > 商品券管理 |
| 509 | [查询商品券](pages/4015781292.md) | `4015781292` | 2025-08-20 03:37:35 | 商品券（单券） > API列表 > 商品券管理 |
| 510 | [失效商品券](pages/4015781290.md) | `4015781290` | 2025-08-20 03:38:31 | 商品券（单券） > API列表 > 商品券管理 |
| 511 | [添加商品券批次](pages/4015781304.md) | `4015781304` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 512 | [查询商品券批次列表](pages/4015781553.md) | `4015781553` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 513 | [查询商品券指定批次](pages/4015781542.md) | `4015781542` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 514 | [修改商品券批次](pages/4015781556.md) | `4015781556` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 515 | [修改商品券批次发放预算](pages/4015781561.md) | `4015781561` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 516 | [失效商品券批次](pages/4015781532.md) | `4015781532` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 517 | [批次关联门店](pages/4015781302.md) | `4015781302` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 518 | [查询批次关联门店列表](pages/4015781546.md) | `4015781546` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 519 | [批次取消关联门店](pages/4015781537.md) | `4015781537` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 520 | [预上传券Code](pages/4015781572.md) | `4015781572` | 2025-10-21 09:04:51 | 商品券（单券） > API列表 > 商品券批次管理 |
| 521 | [向用户发放商品券](pages/4015781605.md) | `4015781605` | 2025-11-07 03:28:05 | 商品券（单券） > API列表 > 商品券发放 |
| 522 | [确认发放用户商品券](pages/4015781575.md) | `4015781575` | 2025-11-07 03:28:05 | 商品券（单券） > API列表 > 商品券发放 |
| 523 | [向用户预发放商品券](pages/4016434365.md) | `4016434365` | 2026-12-02 07:49:31 | 商品券（单券） > API列表 > 商品券发放 > 小程序发券组件 |
| 524 | [调起小程序发券组件](pages/4016434346.md) | `4016434346` | 2025-12-23 09:05:06 | 商品券（单券） > API列表 > 商品券发放 > 小程序发券组件 |
| 525 | [核销用户商品券](pages/4015781608.md) | `4015781608` | 2025-10-21 09:05:48 | 商品券（单券） > API列表 > 商品券核销 |
| 526 | [调起小程序核销组件](pages/4016110739.md) | `4016110739` | 2025-11-07 08:58:44 | 商品券（单券） > API列表 > 商品券核销 |
| 527 | [查询用户商品券详情](pages/4015781582.md) | `4015781582` | 2025-10-21 09:05:48 | 商品券（单券） > API列表 > 商品券查询 |
| 528 | [指定券状态查询用户商品券列表](pages/4015781590.md) | `4015781590` | 2025-11-07 03:37:12 | 商品券（单券） > API列表 > 商品券查询 |
| 529 | [失效用户商品券](pages/4015781578.md) | `4015781578` | 2025-10-21 09:05:48 | 商品券（单券） > API列表 > 商品券失效与退券 |
| 530 | [退券](pages/4015781599.md) | `4015781599` | 2025-11-07 03:37:52 | 商品券（单券） > API列表 > 商品券失效与退券 |
| 531 | [获取商品券事件通知地址](pages/4015781284.md) | `4015781284` | 2025-08-28 02:02:45 | 商品券（单券） > API列表 > 商品券回调通知 |
| 532 | [设置商品券事件通知地址](pages/4015781286.md) | `4015781286` | 2025-08-28 02:02:45 | 商品券（单券） > API列表 > 商品券回调通知 |
| 533 | [商品券回调通知](pages/4015780862.md) | `4015780862` | 2026-10-30 02:24:56 | 商品券（单券） > API列表 > 商品券回调通知 |
| 534 | [提交图片生成任务](pages/4017327735.md) | `4017327735` | 2026-01-26 03:27:31 | 商品券（单券） > API列表 > 生成商品券头图 |
| 535 | [查询图片生成任务执行结果](pages/4017327739.md) | `4017327739` | 2026-01-26 03:27:31 | 商品券（单券） > API列表 > 生成商品券头图 |
| 536 | [图片生成回调通知](pages/4017327744.md) | `4017327744` | 2026-01-26 03:27:31 | 商品券（单券） > API列表 > 生成商品券头图 |
| 537 | [小程序发券组件开发指引](pages/4016434329.md) | `4016434329` | 2026-11-26 08:23:48 | 商品券（单券） > 附录 |
| 538 | [小程序核销组件开发指引](pages/4016110741.md) | `4016110741` | 2026-04-02 14:44:14 | 商品券（单券） > 附录 |
| 539 | [品牌、服务商、appid关联关系](pages/4018984107.md) | `4018984107` | 2026-03-26 06:44:08 | 商品券（单券） > 附录 |
| 540 | [商品券可核销时间规则说明（coupon_available_period）](pages/4016675999.md) | `4016675999` | 2025-11-25 03:05:19 | 商品券（单券） > 附录 |
| 541 | [商品券客户端消息推送页面](pages/4019005729.md) | `4019005729` | 2026-03-27 06:57:51 | 商品券（单券） > 附录 |
| 542 | [商品券结构及修改说明](pages/4018984452.md) | `4018984452` | 2026-03-27 02:47:11 | 商品券（单券） > 附录 |
| 543 | [品类券头图设计规范](pages/4043213639.md) | `4043213639` | 2026-09-21 09:21:27 | 商品券（单券） > 附录 |
| 544 | [券类型选型](pages/4043817598.md) | `4043817598` | 2026-09-23 02:56:41 | 商品券（单券） > 附录 |
| 545 | [【单券-全场-折扣券】API请求示例](pages/4016756270.md) | `4016756270` | 2025-12-02 13:12:50 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 546 | [【单券-全场-满减券】API请求示例](pages/4016756271.md) | `4016756271` | 2025-12-02 13:13:02 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 547 | [【单券-单品-折扣券】API请求示例](pages/4016756272.md) | `4016756272` | 2025-12-25 11:53:38 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 548 | [【单券-单品-满减券】API请求示例](pages/4016756273.md) | `4016756273` | 2025-12-25 11:54:13 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 549 | [【单券-单品-兑换券】API请求示例](pages/4016756274.md) | `4016756274` | 2025-12-25 11:55:51 | 商品券（单券） > 附录 > API请求示例-创建商品券 |
| 550 | [产品介绍](pages/4016438787.md) | `4016438787` | 2026-11-26 06:41:03 | 商品券（多次优惠） |
| 551 | [开发指引](pages/4016438816.md) | `4016438816` | 2026-06-10 07:28:08 | 商品券（多次优惠） |
| 552 | [常见问题](pages/4016950439.md) | `4016950439` | 2025-12-23 02:29:27 | 商品券（多次优惠） |
| 553 | [图片上传](pages/4016435731.md) | `4016435731` | 2025-11-07 06:33:45 | 商品券（多次优惠） > API列表 |
| 554 | [创建商品券](pages/4016434630.md) | `4016434630` | 2025-12-31 07:51:33 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 555 | [修改商品券](pages/4016434633.md) | `4016434633` | 2025-11-07 03:42:29 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 556 | [查询商品券](pages/4016434632.md) | `4016434632` | 2025-11-07 03:42:29 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 557 | [失效商品券](pages/4016434631.md) | `4016434631` | 2025-11-07 03:42:29 | 商品券（多次优惠） > API列表 > 商品券管理 |
| 558 | [添加商品券批次组](pages/4016280622.md) | `4016280622` | 2025-11-20 03:00:43 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 559 | [查询商品券批次列表](pages/4016434641.md) | `4016434641` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 560 | [查询商品券指定批次](pages/4016434649.md) | `4016434649` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 561 | [修改商品券批次组](pages/4016280633.md) | `4016280633` | 2025-11-20 03:00:41 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 562 | [修改商品券批次组发放预算](pages/4016280642.md) | `4016280642` | 2025-11-20 03:00:40 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 563 | [批次组批量关联门店](pages/4016280620.md) | `4016280620` | 2025-11-20 03:00:37 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 564 | [批次组批量取消关联门店](pages/4016280629.md) | `4016280629` | 2025-11-20 03:00:33 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 565 | [查询批次关联门店列表](pages/4016434665.md) | `4016434665` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 566 | [预上传券Code](pages/4016434668.md) | `4016434668` | 2025-11-07 03:50:02 | 商品券（多次优惠） > API列表 > 商品券批次管理 |
| 567 | [向用户发放商品券批次组](pages/4016280664.md) | `4016280664` | 2025-11-20 03:00:32 | 商品券（多次优惠） > API列表 > 商品券发放 |
| 568 | [确认发放用户商品券](pages/4016435562.md) | `4016435562` | 2025-11-07 06:25:22 | 商品券（多次优惠） > API列表 > 商品券发放 |
| 569 | [向用户预发放商品券批次组](pages/4016280670.md) | `4016280670` | 2026-12-02 07:49:33 | 商品券（多次优惠） > API列表 > 商品券发放 > 小程序发券组件 |
| 570 | [调起小程序发券组件](pages/4016435568.md) | `4016435568` | 2025-12-23 08:54:20 | 商品券（多次优惠） > API列表 > 商品券发放 > 小程序发券组件 |
| 571 | [核销用户商品券](pages/4016435636.md) | `4016435636` | 2025-11-07 06:28:01 | 商品券（多次优惠） > API列表 > 商品券核销 |
| 572 | [调起小程序核销组件](pages/4016435640.md) | `4016435640` | 2025-11-07 08:58:05 | 商品券（多次优惠） > API列表 > 商品券核销 |
| 573 | [查询用户商品券详情](pages/4016435702.md) | `4016435702` | 2025-11-07 06:31:39 | 商品券（多次优惠） > API列表 > 商品券查询 |
| 574 | [指定券状态查询用户商品券列表](pages/4016435703.md) | `4016435703` | 2025-11-07 06:31:39 | 商品券（多次优惠） > API列表 > 商品券查询 |
| 575 | [失效用户商品券组](pages/4016280658.md) | `4016280658` | 2025-11-20 03:00:30 | 商品券（多次优惠） > API列表 > 商品券失效与退券 |
| 576 | [退券](pages/4016435674.md) | `4016435674` | 2025-11-07 06:30:06 | 商品券（多次优惠） > API列表 > 商品券失效与退券 |
| 577 | [获取商品券事件通知地址](pages/4016435718.md) | `4016435718` | 2025-11-07 06:32:46 | 商品券（多次优惠） > API列表 > 商品券回调通知 |
| 578 | [设置商品券事件通知地址](pages/4016435719.md) | `4016435719` | 2025-11-07 06:32:46 | 商品券（多次优惠） > API列表 > 商品券回调通知 |
| 579 | [商品券回调通知](pages/4016435717.md) | `4016435717` | 2026-10-30 02:24:06 | 商品券（多次优惠） > API列表 > 商品券回调通知 |
| 580 | [提交图片生成任务](pages/4017327752.md) | `4017327752` | 2026-01-26 03:27:42 | 商品券（多次优惠） > API列表 > 生成商品券头图 |
| 581 | [查询图片生成任务执行结果](pages/4017327753.md) | `4017327753` | 2026-01-26 03:27:42 | 商品券（多次优惠） > API列表 > 生成商品券头图 |
| 582 | [图片生成回调通知](pages/4017327759.md) | `4017327759` | 2026-01-26 03:27:42 | 商品券（多次优惠） > API列表 > 生成商品券头图 |
| 583 | [小程序发券组件开发指引](pages/4016435566.md) | `4016435566` | 2026-11-26 08:24:20 | 商品券（多次优惠） > 附录 |
| 584 | [小程序核销组件开发指引](pages/4016435642.md) | `4016435642` | 2026-04-02 14:46:11 | 商品券（多次优惠） > 附录 |
| 585 | [品牌、服务商、appid关联关系](pages/4018984192.md) | `4018984192` | 2026-03-26 06:44:07 | 商品券（多次优惠） > 附录 |
| 586 | [商品券可核销时间规则说明（coupon_available_period）](pages/4016676012.md) | `4016676012` | 2025-11-25 11:47:16 | 商品券（多次优惠） > 附录 |
| 587 | [商品券客户端消息推送页面](pages/4019005741.md) | `4019005741` | 2026-03-27 06:57:49 | 商品券（多次优惠） > 附录 |
| 588 | [商品券结构及修改说明](pages/4018984437.md) | `4018984437` | 2026-03-27 02:47:05 | 商品券（多次优惠） > 附录 |
| 589 | [品类券头图设计规范](pages/4043213651.md) | `4043213651` | 2026-09-21 09:21:25 | 商品券（多次优惠） > 附录 |
| 590 | [【多次优惠-全场-折扣券】API请求示例](pages/4016756283.md) | `4016756283` | 2025-12-04 07:57:31 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 591 | [【多次优惠-全场-满减券】API请求示例](pages/4016756284.md) | `4016756284` | 2025-12-04 07:59:00 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 592 | [【多次优惠-单品-折扣券】API请求示例](pages/4016756285.md) | `4016756285` | 2025-12-04 08:00:48 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 593 | [【多次优惠-单品-满减券】API请求示例](pages/4016756286.md) | `4016756286` | 2025-12-04 08:01:18 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 594 | [【多次优惠-单品-兑换券】API请求示例](pages/4016756287.md) | `4016756287` | 2025-12-04 08:01:50 | 商品券（多次优惠） > 附录 > API请求示例-创建商品券 |
| 595 | [产品介绍](pages/4016628074.md) | `4016628074` | 2025-11-19 02:54:10 | 品牌门店 |
| 596 | [开发指引](pages/4016628135.md) | `4016628135` | 2026-11-11 03:58:05 | 品牌门店 |
| 597 | [常见问题](pages/4016705104.md) | `4016705104` | 2025-11-27 04:06:48 | 品牌门店 |
| 598 | [创建品牌门店](pages/4015783183.md) | `4015783183` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 599 | [查询品牌门店](pages/4015783153.md) | `4015783153` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 600 | [查询品牌门店列表](pages/4016756674.md) | `4016756674` | 2025-12-16 02:56:33 | 品牌门店 > API列表 |
| 601 | [更新品牌门店](pages/4015783158.md) | `4015783158` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 602 | [删除品牌门店](pages/4015783113.md) | `4015783113` | 2025-12-02 11:35:44 | 品牌门店 > API列表 |
| 603 | [暂停门店营业](pages/4016756671.md) | `4016756671` | 2025-12-16 02:56:33 | 品牌门店 > API列表 |
| 604 | [恢复门店营业](pages/4016756672.md) | `4016756672` | 2025-12-16 02:56:33 | 品牌门店 > API列表 |
| 605 | [品牌经营平台管理品牌门店](pages/4016689827.md) | `4016689827` | 2025-11-25 10:04:14 | 品牌门店 > 附录 |
| 606 | [获得品牌已授权且在生效中的产品权限信息](pages/4017410365.md) | `4017410365` | 2026-01-29 09:12:34 | 品牌服务商授权 > API列表 |
| 607 | [产品介绍](pages/4012072620.md) | `4012072620` | 2024-07-23 08:51:32 | 连锁品牌分账 |
| 608 | [开发接入准备](pages/4012072625.md) | `4012072625` | 2026-05-19 09:30:42 | 连锁品牌分账 |
| 609 | [开发指引](pages/4012072637.md) | `4012072637` | 2026-06-09 09:46:07 | 连锁品牌分账 |
| 610 | [业务示例代码](pages/4015871675.md) | `4015871675` | 2026-06-09 09:46:50 | 连锁品牌分账 |
| 611 | [常见问题](pages/4015981574.md) | `4015981574` | 2026-02-06 03:12:47 | 连锁品牌分账 |
| 612 | [请求分账](pages/4012692975.md) | `4012692975` | 2025-09-29 03:46:37 | 连锁品牌分账 > API列表 |
| 613 | [查询分账结果](pages/4012467002.md) | `4012467002` | 2025-09-29 03:45:52 | 连锁品牌分账 > API列表 |
| 614 | [请求分账回退](pages/4012467097.md) | `4012467097` | 2025-09-29 03:43:29 | 连锁品牌分账 > API列表 |
| 615 | [查询分账回退结果](pages/4012467011.md) | `4012467011` | 2025-09-29 03:43:57 | 连锁品牌分账 > API列表 |
| 616 | [解冻剩余资金](pages/4012467016.md) | `4012467016` | 2025-09-29 03:43:07 | 连锁品牌分账 > API列表 |
| 617 | [查询订单剩余待分金额](pages/4012467021.md) | `4012467021` | 2025-09-29 03:42:34 | 连锁品牌分账 > API列表 |
| 618 | [查询最大分账比例](pages/4012467022.md) | `4012467022` | 2025-09-29 03:42:11 | 连锁品牌分账 > API列表 |
| 619 | [添加分账接收方](pages/4012467100.md) | `4012467100` | 2025-09-29 03:41:51 | 连锁品牌分账 > API列表 |
| 620 | [删除分账接收方](pages/4012467103.md) | `4012467103` | 2025-09-29 02:38:34 | 连锁品牌分账 > API列表 |
| 621 | [分账动账通知](pages/4012075400.md) | `4012075400` | 2025-02-19 03:56:03 | 连锁品牌分账 > API列表 |
| 622 | [申请分账账单](pages/4012715572.md) | `4012715572` | 2025-09-29 02:37:48 | 连锁品牌分账 > API列表 |
| 623 | [下载账单](pages/4012076073.md) | `4012076073` | 2024-10-30 06:42:53 | 连锁品牌分账 > API列表 |
| 624 | [分账失败处理指引](pages/4015504918.md) | `4015504918` | 2025-07-04 03:08:09 | 连锁品牌分账 > 附录 |
| 625 | [清关报关（V2）](pages/4012851220.md) | `4012851220` | 2025-04-25 07:53:42 | 清关报关（V2） |
| 626 | [产品介绍](pages/4012072827.md) | `4012072827` | 2025-08-25 10:00:14 | 消费者投诉2.0 |
| 627 | [开发接入准备](pages/4012072844.md) | `4012072844` | 2026-05-19 09:30:57 | 消费者投诉2.0 |
| 628 | [开发指引](pages/4012072858.md) | `4012072858` | 2026-10-20 03:51:53 | 消费者投诉2.0 |
| 629 | [业务示例代码](pages/4015933338.md) | `4015933338` | 2026-06-09 09:46:01 | 消费者投诉2.0 |
| 630 | [接入易错点](pages/4054257738.md) | `4054257738` | 2026-10-30 14:13:17 | 消费者投诉2.0 |
| 631 | [常见问题](pages/4016111688.md) | `4016111688` | 2026-11-05 09:31:00 | 消费者投诉2.0 |
| 632 | [查询投诉单列表](pages/4012691285.md) | `4012691285` | 2025-09-02 02:28:31 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 633 | [查询投诉单详情](pages/4012691648.md) | `4012691648` | 2025-08-28 02:43:42 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 634 | [查询投诉单协商历史](pages/4012691802.md) | `4012691802` | 2025-08-28 02:43:30 | 消费者投诉2.0 > API列表 > 主动查询投诉信息 |
| 635 | [投诉通知回调](pages/4012076174.md) | `4012076174` | 2025-02-19 03:56:03 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 636 | [创建投诉通知回调地址](pages/4012458106.md) | `4012458106` | 2025-08-28 02:43:28 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 637 | [查询投诉通知回调地址](pages/4012459065.md) | `4012459065` | 2025-08-28 02:43:23 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 638 | [更新投诉通知回调地址](pages/4012459287.md) | `4012459287` | 2025-08-28 02:43:25 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 639 | [删除投诉通知回调地址](pages/4012460474.md) | `4012460474` | 2025-08-28 02:43:21 | 消费者投诉2.0 > API列表 > 实时获取投诉信息 |
| 640 | [回复用户](pages/4012467213.md) | `4012467213` | 2025-09-01 02:27:29 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 641 | [反馈处理完成](pages/4012467217.md) | `4012467217` | 2025-09-01 02:25:00 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 642 | [更新退款审批结果](pages/4012467218.md) | `4012467218` | 2025-09-01 02:24:26 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 643 | [回复需要即时服务的投诉单](pages/4017151726.md) | `4017151726` | 2026-01-22 08:02:14 | 消费者投诉2.0 > API列表 > 商户处理用户投诉 |
| 644 | [图片上传接口](pages/4012467222.md) | `4012467222` | 2025-09-01 02:10:00 | 消费者投诉2.0 > API列表 > 商户反馈图片 |
| 645 | [图片请求接口](pages/4012467223.md) | `4012467223` | 2025-09-02 02:43:19 | 消费者投诉2.0 > API列表 > 商户反馈图片 |
| 646 | [产品介绍](pages/4015792553.md) | `4015792553` | 2025-11-28 08:19:11 | 微信电子发票 |
| 647 | [开发接入准备](pages/4015792554.md) | `4015792554` | 2026-10-20 10:23:12 | 微信电子发票 |
| 648 | [开发指引](pages/4015792556.md) | `4015792556` | 2026-07-27 08:21:58 | 微信电子发票 |
| 649 | [业务示例代码](pages/4016078358.md) | `4016078358` | 2026-06-10 07:28:02 | 微信电子发票 |
| 650 | [常见问题](pages/4016960715.md) | `4016960715` | 2026-08-05 06:11:58 | 微信电子发票 |
| 651 | [获取开通服务商电子发票能力邀请链接](pages/4015941495.md) | `4015941495` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 652 | [获取邀请开通的商户信息](pages/4015941524.md) | `4015941524` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 653 | [检查子商户开票功能状态](pages/4015792561.md) | `4015792561` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 654 | [创建电子发票卡券模板](pages/4015792562.md) | `4015792562` | 2026-12-07 06:26:29 | 微信电子发票 > API列表 |
| 655 | [配置开发选项](pages/4015792563.md) | `4015792563` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 656 | [获取用户抬头填写链接](pages/4015770776.md) | `4015770776` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 657 | [获取用户填写抬头信息](pages/4015784260.md) | `4015784260` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 658 | [开具通用行业电子发票](pages/4015792574.md) | `4015792574` | 2026-12-02 07:06:06 | 微信电子发票 > API列表 |
| 659 | [开具不动产租赁行业电子发票](pages/4015941740.md) | `4015941740` | 2026-12-02 07:06:04 | 微信电子发票 > API列表 |
| 660 | [开具成品油行业电子发票](pages/4016760559.md) | `4016760559` | 2026-12-02 07:06:06 | 微信电子发票 > API列表 |
| 661 | [开具旅客运输行业电子发票](pages/4025863376.md) | `4025863376` | 2026-12-02 07:06:07 | 微信电子发票 > API列表 |
| 662 | [冲红电子发票](pages/4015792575.md) | `4015792575` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 663 | [查询电子发票](pages/4015792567.md) | `4015792567` | 2026-11-05 12:26:55 | 微信电子发票 > API列表 |
| 664 | [获取发票下载信息](pages/4015792576.md) | `4015792576` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 665 | [下载发票文件](pages/4015792569.md) | `4015792569` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 666 | [上传电子发票文件](pages/4015792580.md) | `4015792580` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 667 | [将电子发票插入微信用户卡包](pages/4015792579.md) | `4015792579` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 668 | [用户发票抬头填写完成通知](pages/4015792559.md) | `4015792559` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 669 | [发票开具成功通知](pages/4015792570.md) | `4015792570` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 670 | [发票插入用户卡包成功通知](pages/4015792578.md) | `4015792578` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 671 | [发票冲红成功通知](pages/4015792571.md) | `4015792571` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 672 | [发票卡券作废通知](pages/4015792560.md) | `4015792560` | 2025-12-03 02:09:53 | 微信电子发票 > API列表 |
| 673 | [成品油单位转换公式](pages/4016730844.md) | `4016730844` | 2026-07-27 06:19:53 | 微信电子发票 > 附录 |
| 674 | [产品介绍](pages/4012062365.md) | `4012062365` | 2024-10-16 07:11:49 | 特约商户进件 |
| 675 | [开发接入准备](pages/4012062375.md) | `4012062375` | 2026-10-20 10:21:17 | 特约商户进件 |
| 676 | [开发指引](pages/4012062379.md) | `4012062379` | 2026-06-09 09:45:48 | 特约商户进件 |
| 677 | [常见问题](pages/4016058480.md) | `4016058480` | 2026-08-05 06:17:02 | 特约商户进件 |
| 678 | [提交申请单](pages/4012719997.md) | `4012719997` | 2025-03-26 06:58:27 | 特约商户进件 > API列表 |
| 679 | [申请单号查询申请状态](pages/4012697052.md) | `4012697052` | 2025-03-24 04:07:15 | 特约商户进件 > API列表 |
| 680 | [业务申请编号查询申请状态](pages/4012697168.md) | `4012697168` | 2025-03-24 04:07:17 | 特约商户进件 > API列表 |
| 681 | [修改结算账户](pages/4012761102.md) | `4012761102` | 2025-01-22 01:35:52 | 特约商户进件 > API列表 |
| 682 | [查询结算账户](pages/4012761113.md) | `4012761113` | 2025-01-21 03:41:29 | 特约商户进件 > API列表 |
| 683 | [查询结算账户修改申请状态](pages/4012761120.md) | `4012761120` | 2025-01-21 03:41:31 | 特约商户进件 > API列表 |
| 684 | [文件上传](pages/4012760490.md) | `4012760490` | 2026-05-09 07:01:44 | 特约商户进件 > API列表 |
| 685 | [视频上传](pages/4012761084.md) | `4012761084` | 2024-11-18 09:25:56 | 特约商户进件 > API列表 |
| 686 | [产品介绍](pages/4012064820.md) | `4012064820` | 2024-10-24 08:22:24 | 商户开户意愿确认 |
| 687 | [开发接入准备](pages/4012064824.md) | `4012064824` | 2026-10-22 11:09:03 | 商户开户意愿确认 |
| 688 | [开发指引](pages/4012064832.md) | `4012064832` | 2026-10-20 07:56:31 | 商户开户意愿确认 |
| 689 | [常见问题](pages/4016644196.md) | `4016644196` | 2026-01-16 03:48:52 | 商户开户意愿确认 |
| 690 | [提交申请单](pages/4012722388.md) | `4012722388` | 2025-01-09 03:10:33 | 商户开户意愿确认 > API列表 |
| 691 | [撤销申请单](pages/4012697627.md) | `4012697627` | 2024-12-04 02:03:31 | 商户开户意愿确认 > API列表 |
| 692 | [查询申请单审核结果](pages/4012697715.md) | `4012697715` | 2024-11-04 07:59:30 | 商户开户意愿确认 > API列表 |
| 693 | [获取商户开户意愿确认状态](pages/4012467549.md) | `4012467549` | 2024-10-24 09:20:46 | 商户开户意愿确认 > API列表 |
| 694 | [图片上传](pages/4012760509.md) | `4012760509` | 2024-11-18 09:25:43 | 商户开户意愿确认 > API列表 |
| 695 | [产品介绍](pages/4016022264.md) | `4016022264` | 2025-09-17 04:03:07 | 合作伙伴订阅 |
| 696 | [开发指引](pages/4016022266.md) | `4016022266` | 2025-09-16 03:35:57 | 合作伙伴订阅 |
| 697 | [常见问题](pages/4016550707.md) | `4016550707` | 2026-08-05 06:17:27 | 合作伙伴订阅 |
| 698 | [产品介绍](pages/4012165270.md) | `4012165270` | 2026-10-20 08:13:40 | 商户被管控能力及原因查询 |
| 699 | [查询子商户管控情况](pages/4012803072.md) | `4012803072` | 2026-11-30 09:27:52 | 商户被管控能力及原因查询 > API列表 |
| 700 | [产品介绍](pages/4012064898.md) | `4012064898` | 2026-05-25 07:06:33 | 不活跃商户身份核实 |
| 701 | [开发接入准备](pages/4012064902.md) | `4012064902` | 2026-05-19 09:33:57 | 不活跃商户身份核实 |
| 702 | [开发指引](pages/4012064909.md) | `4012064909` | 2026-06-09 09:45:41 | 不活跃商户身份核实 |
| 703 | [常见问题](pages/4012064915.md) | `4012064915` | 2024-07-24 08:05:05 | 不活跃商户身份核实 |
| 704 | [发起不活跃商户身份核实](pages/4012471357.md) | `4012471357` | 2025-08-08 07:33:04 | 不活跃商户身份核实 > API列表 |
| 705 | [查询不活跃商户身份核实结果](pages/4012471359.md) | `4012471359` | 2025-08-08 08:00:48 | 不活跃商户身份核实 > API列表 |
| 706 | [关键概念](pages/4012064904.md) | `4012064904` | 2024-10-25 02:37:34 | 不活跃商户身份核实 > 附录 |
| 707 | [产品介绍](pages/4012064844.md) | `4012064844` | 2026-03-10 07:23:55 | 商户平台处置通知（下线中） |
| 708 | [开发接入准备](pages/4012064851.md) | `4012064851` | 2026-05-19 09:33:15 | 商户平台处置通知（下线中） |
| 709 | [开发指引](pages/4012064853.md) | `4012064853` | 2026-10-20 08:03:31 | 商户平台处置通知（下线中） |
| 710 | [业务示例代码](pages/4015949382.md) | `4015949382` | 2025-09-03 03:01:42 | 商户平台处置通知（下线中） |
| 711 | [查询商户违规通知回调地址](pages/4012471327.md) | `4012471327` | 2025-08-28 09:27:26 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 712 | [修改商户违规通知回调地址](pages/4012471330.md) | `4012471330` | 2026-11-30 02:50:55 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 713 | [创建商户违规通知回调地址](pages/4012471333.md) | `4012471333` | 2026-11-30 02:50:56 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 714 | [删除商户违规通知回调地址](pages/4012471334.md) | `4012471334` | 2025-08-28 09:27:05 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 715 | [商户平台处置记录回调通知](pages/4012079216.md) | `4012079216` | 2025-02-19 03:56:03 | 商户平台处置通知（下线中） > API列表 > 商户违规通知回调 |
| 716 | [证书密钥概览](pages/4025464285.md) | `4025464285` | 2026-07-21 04:03:55 | 证书密钥概览 |
| 717 | [产品介绍](pages/4057926576.md) | `4057926576` | 2026-11-09 10:05:28 | 商户API证书 |
| 718 | [常见问题](pages/4058384718.md) | `4058384718` | 2026-11-10 03:03:30 | 商户API证书 |
| 719 | [产品介绍](pages/4012925323.md) | `4012925323` | 2026-05-20 03:21:30 | 微信支付公钥 |
| 720 | [接入易错点](pages/4054257740.md) | `4054257740` | 2026-10-30 13:18:21 | 微信支付公钥 |
| 721 | [常见问题](pages/4013038589.md) | `4013038589` | 2025-03-04 07:15:22 | 微信支付公钥 |
| 722 | [商户签名验签／加解密测试](pages/4015139289.md) | `4015139289` | 2026-04-08 03:50:21 | 微信支付公钥 > API列表 |
| 723 | [回调接口](pages/4019605946.md) | `4019605946` | 2026-04-10 08:15:23 | 微信支付公钥 > API列表 |
| 724 | [如何从平台证书切换成微信支付公钥](pages/4012925289.md) | `4012925289` | 2024-12-12 02:59:29 | 微信支付公钥 > 附录 |
| 725 | [如何从微信支付公钥切换成平台证书](pages/4015419376.md) | `4015419376` | 2026-03-17 09:45:27 | 微信支付公钥 > 附录 |
| 726 | [产品介绍](pages/4012073044.md) | `4012073044` | 2026-05-21 07:25:38 | 平台证书 |
| 727 | [接入易错点](pages/4054257739.md) | `4054257739` | 2026-11-05 08:10:05 | 平台证书 |
| 728 | [常见问题](pages/4012073263.md) | `4012073263` | 2024-11-29 09:45:35 | 平台证书 |
| 729 | [下载平台证书](pages/4012715700.md) | `4012715700` | 2024-10-15 08:45:31 | 平台证书 > API列表 |
| 730 | [平台证书更换操作指引](pages/4012073146.md) | `4012073146` | 2024-12-04 06:35:09 | 平台证书 > 附录 |
| 731 | [产品介绍](pages/4057926638.md) | `4057926638` | 2026-11-09 10:05:53 | APIv3密钥 |
| 732 | [产品介绍](pages/4012086891.md) | `4012086891` | 2026-10-20 10:21:01 | 平台收付通-电商交易解决方案 |
| 733 | [开发接入准备](pages/4012086921.md) | `4012086921` | 2026-10-20 10:20:57 | 平台收付通-电商交易解决方案 |
| 734 | [消费者投诉2.0](pages/4016312079.md) | `4016312079` | 2026-07-16 03:40:54 | 平台收付通-电商交易解决方案 |
| 735 | [开发指引](pages/4012087137.md) | `4012087137` | 2026-06-16 07:46:00 | 平台收付通-电商交易解决方案 > 商户进件 |
| 736 | [常见问题](pages/4012525423.md) | `4012525423` | 2026-05-26 08:53:06 | 平台收付通-电商交易解决方案 > 商户进件 |
| 737 | [提交申请单](pages/4012713017.md) | `4012713017` | 2025-02-28 12:07:34 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 738 | [通过业务申请编号查询申请状态](pages/4012691376.md) | `4012691376` | 2024-11-28 06:22:29 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 739 | [通过申请单ID查询申请状态](pages/4012691469.md) | `4012691469` | 2024-11-28 06:22:27 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 740 | [撤销申请单-使用业务申请编号](pages/4015616721.md) | `4015616721` | 2026-11-30 08:12:33 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 741 | [撤销申请单-使用申请单号](pages/4015616720.md) | `4015616720` | 2026-11-30 08:12:33 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 742 | [修改结算账户](pages/4012761138.md) | `4012761138` | 2026-01-14 06:27:19 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 743 | [查询结算账户](pages/4012761142.md) | `4012761142` | 2026-01-14 06:27:41 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 744 | [查询结算账户修改申请状态](pages/4012761169.md) | `4012761169` | 2025-01-21 03:41:31 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 745 | [文件上传](pages/4012760432.md) | `4012760432` | 2026-05-09 07:02:14 | 平台收付通-电商交易解决方案 > 商户进件 > API列表 |
| 746 | [产品介绍](pages/4018153750.md) | `4018153750` | 2026-06-11 07:25:17 | 平台收付通-电商交易解决方案 > 商户注销 |
| 747 | [商户注销资格校验](pages/4016420099.md) | `4016420099` | 2025-11-05 09:41:04 | 平台收付通-电商交易解决方案 > 商户注销 > 注销预校验 > API列表 |
| 748 | [提交注销提现申请](pages/4013892756.md) | `4013892756` | 2025-03-13 04:54:44 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 749 | [商户申请单号查询申请单状态](pages/4013892759.md) | `4013892759` | 2025-09-26 02:25:46 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 750 | [微信支付申请单号查询申请单状态](pages/4013892765.md) | `4013892765` | 2025-09-26 02:25:56 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 751 | [常见问题](pages/4015943239.md) | `4015943239` | 2025-11-07 06:48:10 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） |
| 752 | [提交注销申请单](pages/4012476217.md) | `4012476217` | 2025-02-17 10:16:34 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 753 | [查询注销单状态](pages/4012476223.md) | `4012476223` | 2024-11-05 02:04:20 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 754 | [图片上传](pages/4012691710.md) | `4012691710` | 2024-11-05 02:05:52 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 图片上传 |
| 755 | [提交已注销商户号可用余额提现申请单](pages/4012488950.md) | `4012488950` | 2025-01-09 03:10:34 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 756 | [商户提现申请单号查询提现申请单状态](pages/4012476164.md) | `4012476164` | 2024-11-05 02:15:27 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 757 | [微信支付提现申请单号查询提现申请单状态](pages/4012778400.md) | `4012778400` | 2024-11-05 02:16:19 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 758 | [查询指定主体子商户列表](pages/4033742105.md) | `4033742105` | 2026-08-19 02:04:07 | 平台收付通-电商交易解决方案 > 商户注销 > 商户查询 > API列表 |
| 759 | [开发指引](pages/4012088031.md) | `4012088031` | 2026-06-10 07:28:44 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 760 | [常见问题](pages/4012525474.md) | `4012525474` | 2026-05-09 08:54:23 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 761 | [APP下单](pages/4012714669.md) | `4012714669` | 2024-10-24 03:39:28 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 762 | [APP调起支付](pages/4012090168.md) | `4012090168` | 2025-02-20 03:00:52 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 763 | [JSAPI下单](pages/4012714678.md) | `4012714678` | 2024-10-24 03:49:34 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 764 | [JSAPI调起支付](pages/4012090156.md) | `4012090156` | 2025-02-26 07:08:25 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 765 | [Native下单](pages/4012714902.md) | `4012714902` | 2024-10-24 06:18:18 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 766 | [Native调起支付](pages/4012090180.md) | `4012090180` | 2025-03-21 07:41:33 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 767 | [小程序下单](pages/4012714911.md) | `4012714911` | 2024-10-24 03:49:34 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 768 | [小程序调起支付](pages/4012090181.md) | `4012090181` | 2025-02-26 07:10:30 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 769 | [H5下单](pages/4012714759.md) | `4012714759` | 2024-10-24 06:27:02 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 770 | [H5调起支付](pages/4012090177.md) | `4012090177` | 2024-12-23 02:14:31 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 771 | [微信支付订单号查询订单](pages/4012760565.md) | `4012760565` | 2025-04-07 01:51:41 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 772 | [微信支付商户订单号查询订单](pages/4012760568.md) | `4012760568` | 2025-04-07 01:51:51 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 773 | [关闭订单](pages/4012760574.md) | `4012760574` | 2025-04-07 01:51:49 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 774 | [支付结果通知](pages/4012090195.md) | `4012090195` | 2025-04-07 01:52:18 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 775 | [开发指引](pages/4012089542.md) | `4012089542` | 2026-06-10 07:28:43 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 776 | [常见问题](pages/4012525491.md) | `4012525491` | 2026-05-09 08:54:07 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 777 | [合单下单-JSAPI](pages/4012760615.md) | `4012760615` | 2024-11-14 08:12:09 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 778 | [JSAPI调起支付](pages/4012090843.md) | `4012090843` | 2025-02-19 03:55:15 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 779 | [合单下单-APP](pages/4012760622.md) | `4012760622` | 2024-11-14 08:12:11 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 780 | [APP调起支付](pages/4012090949.md) | `4012090949` | 2025-03-28 10:57:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 781 | [合单下单-H5](pages/4012760626.md) | `4012760626` | 2024-11-14 08:12:10 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 782 | [H5调起支付](pages/4012091014.md) | `4012091014` | 2024-10-28 02:58:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 783 | [合单下单-NATIVE](pages/4012760629.md) | `4012760629` | 2024-11-14 08:12:12 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 784 | [Native调起支付](pages/4012091224.md) | `4012091224` | 2024-10-28 02:54:47 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 785 | [合单下单-小程序](pages/4012760633.md) | `4012760633` | 2024-11-14 08:12:09 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
| 786 | [小程序调起支付](pages/4012091236.md) | `4012091236` | 2025-02-18 11:41:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
| 787 | [合单查询订单](pages/4012761049.md) | `4012761049` | 2024-10-24 07:08:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 788 | [合单关闭订单](pages/4012761093.md) | `4012761093` | 2024-10-24 07:09:52 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 789 | [支付通知](pages/4012237246.md) | `4012237246` | 2024-11-18 09:25:58 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 公共API |
| 790 | [开发指引](pages/4012087888.md) | `4012087888` | 2026-06-10 07:27:51 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 791 | [业务示例代码](pages/4015870957.md) | `4015870957` | 2026-06-09 09:46:47 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 792 | [常见问题](pages/4012525463.md) | `4012525463` | 2026-05-21 07:43:02 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 |
| 793 | [请求分账](pages/4012691594.md) | `4012691594` | 2025-09-29 06:45:52 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 794 | [查询分账结果](pages/4012477734.md) | `4012477734` | 2025-09-29 02:09:30 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 795 | [请求分账回退](pages/4012477737.md) | `4012477737` | 2025-09-29 02:06:15 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 796 | [查询分账回退结果](pages/4012477740.md) | `4012477740` | 2025-09-29 02:04:34 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 797 | [解冻剩余资金](pages/4012477745.md) | `4012477745` | 2025-09-29 02:03:23 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 798 | [查询订单剩余待分金额](pages/4012477751.md) | `4012477751` | 2025-09-29 02:02:25 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 799 | [添加分账接收方](pages/4012477758.md) | `4012477758` | 2025-09-29 02:01:53 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 800 | [删除分账接收方](pages/4012477759.md) | `4012477759` | 2025-09-29 02:00:58 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 801 | [分账动账通知](pages/4012116672.md) | `4012116672` | 2025-02-19 03:56:03 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > API列表 |
| 802 | [分账失败处理指引](pages/4015504955.md) | `4015504955` | 2025-07-04 03:08:08 | 平台收付通-电商交易解决方案 > 补差与分账 > 分账 > 附录 |
| 803 | [业务示例代码](pages/4015593692.md) | `4015593692` | 2026-06-10 07:27:50 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 |
| 804 | [常见问题](pages/4015942503.md) | `4015942503` | 2026-01-22 06:48:53 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 |
| 805 | [请求补差](pages/4012477631.md) | `4012477631` | 2024-11-04 11:30:10 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 806 | [请求补差回退](pages/4012477636.md) | `4012477636` | 2024-11-04 11:30:36 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 807 | [取消补差](pages/4012477639.md) | `4012477639` | 2024-10-24 08:47:04 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
| 808 | [业务示例代码](pages/4015217874.md) | `4015217874` | 2026-06-10 07:27:49 | 平台收付通-电商交易解决方案 > 交易退款 |
| 809 | [申请退款](pages/4012476892.md) | `4012476892` | 2024-11-04 11:33:40 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 810 | [查询单笔退款（按微信支付退款单号）](pages/4012476908.md) | `4012476908` | 2024-11-04 11:36:44 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 811 | [查询单笔退款（按商户退款单号）](pages/4012476911.md) | `4012476911` | 2024-11-04 11:36:11 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 812 | [退款结果通知](pages/4012124635.md) | `4012124635` | 2024-11-18 09:25:58 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 813 | [查询垫付回补结果](pages/4012476916.md) | `4012476916` | 2024-11-04 11:40:17 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 814 | [垫付退款回补](pages/4012476927.md) | `4012476927` | 2024-11-04 11:41:31 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 815 | [发起异常退款](pages/4015181616.md) | `4015181616` | 2025-06-06 08:23:46 | 平台收付通-电商交易解决方案 > 交易退款 > API列表 |
| 816 | [开发集成接入用例](pages/4061594120.md) | `4061594120` | 2026-12-01 08:47:17 | 平台收付通-电商交易解决方案 > 交易退款 > 附录 |
| 817 | [常见问题](pages/4016644075.md) | `4016644075` | 2025-11-21 03:07:14 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 |
| 818 | [查询二级商户账户实时余额](pages/4012476690.md) | `4012476690` | 2024-11-04 11:47:34 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 819 | [查询二级商户账户日终余额](pages/4012476693.md) | `4012476693` | 2024-11-04 11:47:25 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 820 | [查询平台账户实时余额](pages/4012476700.md) | `4012476700` | 2024-11-04 11:46:09 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 821 | [查询平台账户日终余额](pages/4012476702.md) | `4012476702` | 2024-11-04 11:46:15 | 平台收付通-电商交易解决方案 > 账户资金管理 > 余额查询 > API列表 |
| 822 | [业务示例代码](pages/4019899593.md) | `4019899593` | 2026-06-10 07:27:45 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 |
| 823 | [常见问题](pages/4014075940.md) | `4014075940` | 2026-06-29 01:57:55 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 |
| 824 | [二级商户预约提现](pages/4012476652.md) | `4012476652` | 2024-12-19 07:33:30 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 825 | [二级商户查询预约提现状态（根据商户预约提现单号查询）](pages/4012476656.md) | `4012476656` | 2024-12-19 07:33:26 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 826 | [二级商户查询预约提现状态（根据微信支付预约提现单号查询）](pages/4012476665.md) | `4012476665` | 2024-12-19 07:33:24 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 827 | [平台预约提现](pages/4012476670.md) | `4012476670` | 2024-12-19 07:33:21 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 828 | [平台查询预约提现状态（根据商户预约提现单号查询）](pages/4012476672.md) | `4012476672` | 2024-12-19 07:33:18 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 829 | [平台查询预约提现状态（根据微信支付预约提现单号查询）](pages/4012476674.md) | `4012476674` | 2024-12-19 07:33:16 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 830 | [二级商户按日终余额预约提现](pages/4013328143.md) | `4013328143` | 2024-12-19 08:08:05 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 831 | [查询二级商户按日终余额预约提现状态](pages/4013328163.md) | `4013328163` | 2024-12-19 08:08:05 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 832 | [按日下载提现异常文件](pages/4012476678.md) | `4012476678` | 2024-12-19 07:11:13 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 833 | [商户提现状态变更通知](pages/4013049135.md) | `4013049135` | 2025-02-24 09:49:47 | 平台收付通-电商交易解决方案 > 账户资金管理 > 商户提现 > API列表 |
| 834 | [业务示例代码](pages/4016062108.md) | `4016062108` | 2025-12-04 01:55:05 | 平台收付通-电商交易解决方案 > 账单下载 |
| 835 | [申请交易账单](pages/4012760667.md) | `4012760667` | 2025-04-07 01:51:03 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 836 | [申请资金账单](pages/4012760672.md) | `4012760672` | 2025-04-07 01:50:55 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 837 | [申请分账账单](pages/4012761131.md) | `4012761131` | 2025-01-20 08:06:16 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 838 | [下载账单](pages/4012124894.md) | `4012124894` | 2025-04-16 09:44:14 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 839 | [申请二级商户资金账单](pages/4012760697.md) | `4012760697` | 2024-10-23 08:14:36 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 840 | [下载单个子商户/二级商户资金账单](pages/4014314390.md) | `4014314390` | 2025-04-16 03:21:56 | 平台收付通-电商交易解决方案 > 账单下载 > API列表 |
| 841 | [开发集成接入用例](pages/4061594121.md) | `4061594121` | 2026-12-01 08:47:17 | 平台收付通-电商交易解决方案 > 账单下载 > 附录 |
| 842 | [业务示例代码](pages/4015593257.md) | `4015593257` | 2026-06-10 07:27:44 | 平台收付通-电商交易解决方案 > 跨境付款 |
| 843 | [查询订单剩余可出境余额](pages/4012476109.md) | `4012476109` | 2024-11-05 02:17:34 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 844 | [申请资金出境](pages/4012476113.md) | `4012476113` | 2024-11-05 02:22:26 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 845 | [查询出境结果](pages/4012476127.md) | `4012476127` | 2024-11-05 02:23:59 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 846 | [获取购付汇账单文件下载链接](pages/4012476132.md) | `4012476132` | 2024-11-05 02:32:27 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 847 | [提交申请单](pages/4014090649.md) | `4014090649` | 2025-03-31 06:45:54 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 848 | [撤销申请单](pages/4014090672.md) | `4014090672` | 2025-03-31 06:45:49 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 849 | [查询申请单状态-使用业务单号](pages/4014090667.md) | `4014090667` | 2025-03-31 06:45:50 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 850 | [查询申请单状态-使用申请单号](pages/4014090655.md) | `4014090655` | 2025-03-31 06:45:51 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
| 851 | [APIv3概述](pages/4012081673.md) | `4012081673` | 2024-11-21 08:19:57 | Optional > 开发须知 |
| 852 | [总述-APIv3如何签名和验签](pages/4012365870.md) | `4012365870` | 2024-11-21 10:50:08 | Optional > 开发须知 |
| 853 | [基本规则](pages/4012081726.md) | `4012081726` | 2024-07-25 02:06:07 | Optional > 开发须知 > 接口规则说明 |
| 854 | [HTTP状态码](pages/4012081727.md) | `4012081727` | 2024-07-25 02:07:36 | Optional > 开发须知 > 接口规则说明 |
| 855 | [开发必要参数说明](pages/4013080340.md) | `4013080340` | 2026-10-13 03:52:59 | Optional > 开发须知 > 开发参数申请和配置 |
| 856 | [mchid与appid申请](pages/4012081990.md) | `4012081990` | 2025-10-28 03:00:48 | Optional > 开发须知 > 开发参数申请和配置 |
| 857 | [管理商户号绑定的APPID账号](pages/4016329059.md) | `4016329059` | 2026-11-20 02:33:32 | Optional > 开发须知 > 开发参数申请和配置 |
| 858 | [配置APIv3密钥](pages/4012081991.md) | `4012081991` | 2025-10-28 03:00:48 | Optional > 开发须知 > 开发参数申请和配置 |
| 859 | [品牌经营API开发必要参数说明](pages/4015981654.md) | `4015981654` | 2025-12-15 01:50:19 | Optional > 开发须知 > 开发参数申请和配置 |
| 860 | [平台员工权限管理](pages/4013080349.md) | `4013080349` | 2025-09-19 01:36:32 | Optional > 开发须知 > 开发参数申请和配置 |
| 861 | [申请商户API证书](pages/4012081992.md) | `4012081992` | 2025-10-28 03:01:36 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 862 | [如何更换商户API证书？](pages/4013058943.md) | `4013058943` | 2024-11-20 03:18:41 | Optional > 开发须知 > 开发参数申请和配置 > 商户API证书管理 |
| 863 | [请求参数里带Path参数（路径参数），如何计算签名](pages/4012365862.md) | `4012365862` | 2025-02-18 08:09:32 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 864 | [请求参数里带Body参数(包体参数），如何计算签名](pages/4012365864.md) | `4012365864` | 2025-02-18 09:53:43 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 865 | [请求参数里有Query（查询参数），如何计算签名](pages/4012365865.md) | `4012365865` | 2025-02-18 09:53:41 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 866 | [图片上传接口，如何计算签名](pages/4012365863.md) | `4012365863` | 2025-03-25 03:03:49 | Optional > 开发须知 > 如何签名 > 如何构造接口请求签名 |
| 867 | [APP调起支付签名](pages/4012365868.md) | `4012365868` | 2025-03-26 09:28:08 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 868 | [JSAPI调起支付签名](pages/4012365867.md) | `4012365867` | 2025-03-26 09:28:07 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 869 | [小程序调起支付签名](pages/4012365869.md) | `4012365869` | 2025-03-26 09:28:05 | Optional > 开发须知 > 如何签名 > 如何构造调起支付签名 |
| 870 | [如何使用微信支付公钥验签](pages/4013059017.md) | `4013059017` | 2024-11-20 06:55:05 | Optional > 开发须知 > 如何验签 |
| 871 | [如何使用平台证书验签名](pages/4013059030.md) | `4013059030` | 2024-11-29 09:43:48 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 872 | [如何使用签名/验签工具](pages/4012365880.md) | `4012365880` | 2024-12-27 04:05:13 | Optional > 开发须知 > 如何验签 > 如何使用平台证书验签 |
| 873 | [如何使用微信支付公钥加密敏感字段](pages/4013059044.md) | `4013059044` | 2025-03-19 08:49:11 | Optional > 开发须知 > 如何加解密敏感字段 |
| 874 | [如何使用平台证书加密敏感字段](pages/4013059053.md) | `4013059053` | 2025-03-19 08:49:03 | Optional > 开发须知 > 如何加解密敏感字段 |
| 875 | [如何使用API证书解密敏感字段](pages/4013059060.md) | `4013059060` | 2024-11-20 03:29:55 | Optional > 开发须知 > 如何加解密敏感字段 |
| 876 | [如何解密回调报文和平台证书](pages/4012082320.md) | `4012082320` | 2024-11-29 08:22:52 | Optional > 开发须知 > 如何解密微信支付回调报文 |
| 877 | [报错：HTTP header缺少微信支付平台证书序列号(Wechatpay-Serial)](pages/4012365874.md) | `4012365874` | 2024-11-19 09:07:14 | Optional > 开发须知 > 常见问题 |
| 878 | [报错：Http头Authorization值格式错误，请参考《微信支付商户REST API签名规则》或者“Authorization不合法”](pages/4012365872.md) | `4012365872` | 2026-01-23 03:31:55 | Optional > 开发须知 > 常见问题 |
| 879 | [报错：商户证书序列号有误。请使用签名私钥匹配的证书序列号](pages/4012365873.md) | `4012365873` | 2024-12-12 03:12:16 | Optional > 开发须知 > 常见问题 |
| 880 | [报错：状态码401或者“错误的签名，验签失败”或者“签名错误，请检查后再试”](pages/4012365875.md) | `4012365875` | 2024-12-12 03:12:14 | Optional > 开发须知 > 常见问题 |
| 881 | [调起支付报错：支付验证签名失败](pages/4012365876.md) | `4012365876` | 2025-03-26 09:28:04 | Optional > 开发须知 > 常见问题 |
| 882 | [使用Java加载密钥时，抛出异常InvalidKeyException: Illegal key size](pages/4013059103.md) | `4013059103` | 2024-11-20 03:37:11 | Optional > 开发须知 > 常见问题 |
| 883 | [使用Java解密时，抛出异常AEADBadTagException: Tag mismatch](pages/4013059153.md) | `4013059153` | 2024-11-20 03:38:02 | Optional > 开发须知 > 常见问题 |
| 884 | [请求返回{"code":"PARAM_ERROR","message":"平台证书序列号Wechatpay-Serial错误"}](pages/4013059161.md) | `4013059161` | 2024-11-20 03:38:49 | Optional > 开发须知 > 常见问题 |
| 885 | [为什么微信支付的回调缺少签名的几个HTTP头？](pages/4013059166.md) | `4013059166` | 2024-11-20 03:39:20 | Optional > 开发须知 > 常见问题 |
| 886 | [如何在程序中加载商户API证书私钥](pages/4013059175.md) | `4013059175` | 2025-12-25 06:37:41 | Optional > 开发须知 > 常见问题 |
| 887 | [为什么请求返回401 Unauthorized？](pages/4012082324.md) | `4012082324` | 2024-11-25 08:53:06 | Optional > 开发须知 > 常见问题 |
| 888 | [验证微信支付响应的签名报错：签名验证失败](pages/4016241895.md) | `4016241895` | 2025-10-14 06:39:36 | Optional > 开发须知 > 常见问题 |
| 889 | [调用接口报错：“平台私钥解密失败”](pages/4016913182.md) | `4016913182` | 2025-12-19 02:59:24 | Optional > 开发须知 > 常见问题 |
| 890 | [跨城冗灾升级指引](pages/4012082567.md) | `4012082567` | 2025-03-21 07:37:49 | Optional > 最佳实践 |
| 891 | [支付回调和查单实现指引](pages/4012082568.md) | `4012082568` | 2026-10-13 09:08:37 | Optional > 最佳实践 |
| 892 | [专线商户Notify升级指引](pages/4012082569.md) | `4012082569` | 2024-07-25 03:04:49 | Optional > 最佳实践 |
| 893 | [回调通知注意事项](pages/4012082570.md) | `4012082570` | 2024-07-25 03:04:49 | Optional > 最佳实践 |
| 894 | [最佳安全实践](pages/4012082456.md) | `4012082456` | 2024-11-27 09:15:00 | Optional > 最佳实践 > API安全最佳实践 |
| 895 | [安全漏洞checklist](pages/4013059657.md) | `4013059657` | 2024-11-27 09:14:52 | Optional > 最佳实践 > API安全最佳实践 |
| 896 | [系统漏洞检测及修复](pages/4013059668.md) | `4013059668` | 2025-03-21 07:40:38 | Optional > 最佳实践 > API安全最佳实践 |
| 897 | [Web漏洞检测及修复](pages/4013059740.md) | `4013059740` | 2025-03-21 08:53:52 | Optional > 最佳实践 > API安全最佳实践 |
| 898 | [最新安全漏洞及修复](pages/4013059970.md) | `4013059970` | 2024-11-27 09:14:33 | Optional > 最佳实践 > API安全最佳实践 |
| 899 | [密钥泄漏修复指引](pages/4012082455.md) | `4012082455` | 2024-12-24 01:54:38 | Optional > 最佳实践 > API安全最佳实践 |
| 900 | [国家商用密码简介](pages/4012082627.md) | `4012082627` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 901 | [获取国家商用密码证书和密钥](pages/4012082628.md) | `4012082628` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 902 | [APIv3接口使用国家商用密码指引](pages/4012082629.md) | `4012082629` | 2024-07-25 03:09:50 | Optional > 国家商用密码接入指南 |
| 903 | [开户银行全称对照表](pages/4012082812.md) | `4012082812` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 904 | [开户银行对照表](pages/4012082813.md) | `4012082813` | 2025-02-19 07:30:19 | Optional > 对照表 |
| 905 | [银行类型对照表](pages/4012082814.md) | `4012082814` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 906 | [省市区编号对照表](pages/4012082815.md) | `4012082815` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 907 | [优惠费率活动对照表](pages/4012082816.md) | `4012082816` | 2024-12-26 08:48:22 | Optional > 对照表 |
| 908 | [跨境电商二级商户费率对照表](pages/4012082817.md) | `4012082817` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 909 | [商户行业编码](pages/4012082818.md) | `4012082818` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 910 | [特殊行业ID对照表](pages/4012082819.md) | `4012082819` | 2024-07-25 03:24:06 | Optional > 对照表 |
| 911 | [接入模式](pages/4012081931.md) | `4012081931` | 2026-06-01 06:16:40 | Optional > 名词表 |
| 912 | [支付产品](pages/4012081932.md) | `4012081932` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 913 | [业务平台](pages/4012081933.md) | `4012081933` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 914 | [业务系统](pages/4012081934.md) | `4012081934` | 2024-07-25 02:23:51 | Optional > 名词表 |
| 915 | [参数说明](pages/4012081935.md) | `4012081935` | 2026-10-13 09:47:01 | Optional > 名词表 |
| 916 | [常见问题](pages/4016183684.md) | `4016183684` | 2026-08-05 06:15:10 | Optional > 名词表 |
| 917 | [微信支付链路界面与交互规范](pages/4020527499.md) | `4020527499` | 2026-05-19 02:15:32 | Optional > 服务运营规范 |
| 918 | [Postman调试工具](pages/4012083114.md) | `4012083114` | 2024-11-29 09:45:15 | Optional > 开发工具 |
| 919 | [平台证书下载工具](pages/4012083115.md) | `4012083115` | 2024-11-27 09:13:57 | Optional > 开发工具 |
| 920 | [验签工具](pages/4012083116.md) | `4012083116` | 2025-01-03 07:02:48 | Optional > 开发工具 |
| 921 | [产品介绍](pages/4012083118.md) | `4012083118` | 2025-03-21 07:39:41 | Optional > 网络云排查 |
| 922 | [网络问题排查指南](pages/4012083119.md) | `4012083119` | 2025-03-21 07:39:03 | Optional > 网络云排查 |
| 923 | [常见问题](pages/4012083120.md) | `4012083120` | 2024-07-25 03:43:58 | Optional > 网络云排查 |
| 924 | [产品介绍](pages/4012083122.md) | `4012083122` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 925 | [诊断链接绑定指引](pages/4012083123.md) | `4012083123` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 926 | [安全联系人设置指引](pages/4012083124.md) | `4012083124` | 2024-07-25 03:43:58 | Optional > 安全医生 |
| 927 | [SDK概述](pages/4012083109.md) | `4012083109` | 2026-04-24 09:22:07 | Optional > SDK |
| 928 | [使用 Java SDK](pages/4012083111.md) | `4012083111` | 2025-05-29 03:32:06 | Optional > SDK |
| 929 | [使用 PHP SDK](pages/4012083112.md) | `4012083112` | 2025-05-29 03:32:04 | Optional > SDK |
| 930 | [使用 Go SDK](pages/4012083113.md) | `4012083113` | 2025-05-29 03:36:58 | Optional > SDK |

</details>