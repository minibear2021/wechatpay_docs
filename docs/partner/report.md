# 微信支付文档更新报告 - 合作伙伴

**文档类型**: 合作伙伴 (partner)
**生成时间**: 20261225_070917
**文档总数**: 949
**数据来源**: https://pay.weixin.qq.com/doc/v3/partner/llms.txt

## 变更概览

- 新增: 4 个页面
- 删除: 2 个页面
- 修改: 7 个页面
- 成功拉取: 11 个页面
- 拉取失败: 0 个页面
- llms.txt 变更: 是

## llms.txt 变更

```diff
--- llms_old.txt
+++ llms.txt
@@ -1,4 +1,4 @@
->更新时间：2026.12.24
+>更新时间：2026.12.25
 
 # 微信支付合作伙伴平台文档中心
 
@@ -772,6 +772,7 @@
 - [商品券结构及修改说明](https://pay.weixin.qq.com/doc/v3/partner/4018984452.md)
 - [品类券头图设计规范](https://pay.weixin.qq.com/doc/v3/partner/4043213639.md)
 - [券类型选型](https://pay.weixin.qq.com/doc/v3/partner/4043817598.md)
+- [商品券单券字段梳理](https://pay.weixin.qq.com/doc/v3/partner/4071876424.md)
 #### API请求示例-创建商品券
 - [【单券-全场-折扣券】API请求示例](https://pay.weixin.qq.com/doc/v3/partner/4016756270.md)
 - [【单券-全场-满减券】API请求示例](https://pay.weixin.qq.com/doc/v3/partner/4016756271.md)
@@ -832,6 +833,7 @@
 - [商品券客户端消息推送页面](https://pay.weixin.qq.com/doc/v3/partner/4019005741.md)
 - [商品券结构及修改说明](https://pay.weixin.qq.com/doc/v3/partner/4018984437.md)
 - [品类券头图设计规范](https://pay.weixin.qq.com/doc/v3/partner/4043213651.md)
+- [商品券多次优惠字段梳理](https://pay.weixin.qq.com/doc/v3/partner/4071876469.md)
 #### API请求示例-创建商品券
 - [【多次优惠-全场-折扣券】API请求示例](https://pay.weixin.qq.com/doc/v3/partner/4016756283.md)
 - [【多次优惠-全场-满减券】API请求示例](https://pay.weixin.qq.com/doc/v3/partner/4016756284.md)
@@ -938,8 +940,6 @@
 - [查询电子发票](https://pay.weixin.qq.com/doc/v3/partner/4015792567.md)
 - [获取发票下载信息](https://pay.weixin.qq.com/doc/v3/partner/4015792576.md)
 - [下载发票文件](https://pay.weixin.qq.com/doc/v3/partner/4015792569.md)
-- [上传电子发票文件](https://pay.weixin.qq.com/doc/v3/partner/4015792580.md)
-- [将电子发票插入微信用户卡包](https://pay.weixin.qq.com/doc/v3/partner/4015792579.md)
 - [用户发票抬头填写完成通知](https://pay.weixin.qq.com/doc/v3/partner/4015792559.md)
 - [发票开具结果通知](https://pay.weixin.qq.com/doc/v3/partner/4015792570.md)
 - [发票插入用户卡包成功通知](https://pay.weixin.qq.com/doc/v3/partner/4015792578.md)
@@ -947,6 +947,7 @@
 - [发票卡券作废通知](https://pay.weixin.qq.com/doc/v3/partner/4015792560.md)
 ### 附录
 - [成品油单位转换公式](https://pay.weixin.qq.com/doc/v3/partner/4016730844.md)
+- [错误信息目录](https://pay.weixin.qq.com/doc/v3/partner/4071389955.md)
 ## 特约商户进件
 > 面向普通服务商的高效进件接口，支持个体户、企业、机关事业单位及其他组织快速接入，可对接自有系统提升效率，入驻后自动绑定 AppID 快速交易，支持优惠费率与快捷验证，还可协助修改结算账户，大幅降低人工录入成本，规范商户准入流程。
 
@@ -1239,6 +1240,7 @@
 - [开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4013080340.md)
 - [mchid与appid申请](https://pay.weixin.qq.com/doc/v3/partner/4012081990.md)
 - [管理商户号绑定的APPID账号](https://pay.weixin.qq.com/doc/v3/partner/4016329059.md)
+- [管理经营场景](https://pay.weixin.qq.com/doc/v3/partner/4058535594.md)
 - [配置APIv3密钥](https://pay.weixin.qq.com/doc/v3/partner/4012081991.md)
 - [品牌经营API开发必要参数说明](https://pay.weixin.qq.com/doc/v3/partner/4015981654.md)
 - [平台员工权限管理](https://pay.weixin.qq.com/doc/v3/partner/4013080349.md)
```

## 新增页面

### 商品券单券字段梳理
- ID: `4071876424`
- 路径: 商品券（单券） > 附录
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071876424.md
- 更新时间: 2026-12-25 02:29:56
- 本地文件: `pages/4071876424.md`

### 商品券多次优惠字段梳理
- ID: `4071876469`
- 路径: 商品券（多次优惠） > 附录
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071876469.md
- 更新时间: 2026-12-25 02:32:16
- 本地文件: `pages/4071876469.md`

### 错误信息目录
- ID: `4071389955`
- 路径: 微信电子发票 > 附录
- URL: https://pay.weixin.qq.com/doc/v3/partner/4071389955.md
- 更新时间: 2026-12-23 03:18:02
- 本地文件: `pages/4071389955.md`

### 管理经营场景
- ID: `4058535594`
- 路径: Optional > 开发须知 > 开发参数申请和配置
- URL: https://pay.weixin.qq.com/doc/v3/partner/4058535594.md
- 更新时间: 2026-12-25 02:32:04
- 本地文件: `pages/4058535594.md`

## 删除页面

- **上传电子发票文件** (`4015792580`)
  - 原路径: 微信电子发票 > API列表
  - 原 URL: https://pay.weixin.qq.com/doc/v3/partner/4015792580.md
  - 原更新时间: 2025-12-03 02:09:53

- **将电子发票插入微信用户卡包** (`4015792579`)
  - 原路径: 微信电子发票 > API列表
  - 原 URL: https://pay.weixin.qq.com/doc/v3/partner/4015792579.md
  - 原更新时间: 2025-12-03 02:09:53

## 修改页面

### 微信支付接入Skill
- ID: `4019636341`
- 路径: Skills
- URL: https://pay.weixin.qq.com/doc/v3/partner/4019636341.md
- 更新时间变更: 2026-09-18 08:57:51 -> 2026-12-24 08:30:23
- 本地文件: `pages/4019636341.md`

```diff
--- old.md
+++ new.md
@@ -1,17 +1,17 @@
->更新时间：2026.09.18
+>更新时间：2026.12.24
 
 快速安装
 
 通过npx命令安装：
 
 ```
-npx skills add https://github.com/wechatpay-apiv3/wechatpay-skills --yes
+npx skills add https://pay.weixin.qq.com --yes
 ```
 
 通过Agent对话形式安装：
 
 ```
-使用 npx skills add --yes 安装https://github.com/wechatpay-apiv3/wechatpay-skills，加载 wechatpay-payment-integration 技能
+使用 npx skills add --yes 安装 https://pay.weixin.qq.com，加载 wechatpay-payment-integration 技能
 ```
 
 
```

### 开发指引
- ID: `4015792556`
- 路径: 微信电子发票
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015792556.md
- 更新时间变更: 2026-07-27 08:21:58 -> 2026-12-24 07:01:07
- 本地文件: `pages/4015792556.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.07.27
+>更新时间：2026.12.24
 
 本开发指引对微信支付电子发票的标准流程、关键场景的开发思路和最佳实践展开介绍。你可以阅读开发指引，并结合【API文档】完成微信支付电子发票的接入流程。
 
@@ -21,80 +21,55 @@
 
 ```mermaid
 sequenceDiagram
-    rect rgb(255,255,255)
-    autonumber ea
-    actor 用户
-    actor 商户超管/法人
-    actor 服务商人员
-    participant 服务商业务系统
-    participant 微信支付发票系统
-
-    %% 配置流程
-    服务商人员->>服务商业务系统: 邀请商户开通
-    服务商业务系统->>微信支付发票系统: 获取开通服务商电子发票能力邀请链接
-    商户超管/法人->>微信支付发票系统: 授权开通服务商电子发票
-
-    服务商人员->>服务商业务系统: 查询邀请商户信息
-    服务商业务系统->>微信支付发票系统: 批量查询邀请商户信息
-    服务商业务系统->>微信支付发票系统: 检查子商户开通状态
-
-    服务商人员->>服务商业务系统: 创建卡券模板
-    服务商业务系统->>微信支付发票系统: 创建卡券模板
-
-    服务商人员->>服务商业务系统: 配置开发选项
-    服务商业务系统->>微信支付发票系统: 配置开发选项
-
-    %% 开票场景分支
-    opt 开票场景
-    	alt 支付账单开票
-          用户->>微信支付发票系统: 通过支付账单页点击开发票
-          微信支付发票系统->>微信支付发票系统: 用户填写开票申请
-          用户->>微信支付发票系统: 填写抬头信息
-          微信支付发票系统->>服务商业务系统: 用户填写抬头完成通知
-          服务商业务系统->>微信支付发票系统: 获取用户填写抬头信息
-        else 扫码/小程序开票
-          用户->>服务商业务系统: 用户申请开票
-          服务商业务系统->>微信支付发票系统: 获取用户填写抬头链接
-          微信支付发票系统->>服务商业务系统: 用户填写抬头完成通知
-          服务商业务系统->>微信支付发票系统: 获取用户填写抬头信息
-        end
+  autonumber
+  actor p0 as 用户
+  actor p1 as 商户超管/法人
+  actor p2 as 服务商人员
+  participant p3 as 服务商业务系统
+  participant p4 as 微信支付发票系统
+  p2->>p3: 邀请商户开通
+  p3->>p4: 获取开通服务商电子发票能力邀请链接
+  p1->>p4: 授权开通服务商电子发票
+  p2->>p3: 查询邀请商户信息
+  p3->>p4: 批量查询邀请商户信息
+  p3->>p4: 检查子商户开通状态
+  p2->>p3: 创建卡券模板
+  p3->>p4: 创建卡券模板
+  p2->>p3: 配置开发选项
+  p3->>p4: 配置开发选项
+  opt 开票场景
+    alt 开票： 支付账单开票
+      p0->>p4: 通过支付账单页点击开发票
+      p4->>p4: 用户填写开票申请
+      p0->>p4: 填写抬头信息
+      p4->>p3: 用户填写抬头完成通知
+      p3->>p4: 获取用户填写抬头信息
+    else 扫码/小程序开票
+      p0->>p3: 用户申请开票
+      p3->>p4: 获取用户填写抬头链接
+      p4->>p3: 用户填写抬头完成通知
+      p3->>p4: 获取用户填写抬头信息
     end
-
-    服务商业务系统->>服务商业务系统: 匹配订单并填写开票信息
-
-    %% 开票模式分支
-    alt 开票模式（腾讯数电发票模式）
-
-        服务商业务系统->>微信支付发票系统: 开具电子发票
-        微信支付发票系统->>用户: 发票插入卡包通知
-        微信支付发票系统->>服务商业务系统: 发票插入用户卡包成功通知
-
-        opt 冲红发票
-            服务商人员->>服务商业务系统: 冲红发票
-            服务商业务系统->>微信支付发票系统: 冲红电子发票
-            微信支付发票系统->>用户: 通知用户发票被冲红
-            微信支付发票系统->>服务商业务系统: 发票核销成功通知
-        end
-
-        opt 查询下载发票信息
-            服务商人员->>服务商业务系统: 查询电子发票信息
-            服务商业务系统->>微信支付发票系统: 查询电子发票信息
-
-            服务商人员->>服务商业务系统: 下载电子发票
-            服务商业务系统->>微信支付发票系统: 获取发票下载信息
-            服务商业务系统->>微信支付发票系统: 下载发票文件
-        end
-
-        else（自建/第三方模式）
-
-        服务商业务系统->>服务商业务系统: 自行开具发票
-        服务商业务系统->>微信支付发票系统: 上传电子发票文件
-        服务商业务系统->>微信支付发票系统: 将电子发票插入微信用户卡包
-        微信支付发票系统->>用户: 发票插入卡包通知
-        微信支付发票系统->>服务商业务系统: 发票插入用户卡包成功通知
-        服务商业务系统->>微信支付发票系统: 查询电子发票信息
+  end
+  p3->>p3: 匹配订单并填写开票信息
+  alt 开票模式：腾讯数电发票模式
+    p3->>p4: 开具电子发票
+    p4->>p0: 发票插入卡包通知
+    p4->>p3: 发票插入用户卡包成功通知
+    opt 冲红发票
+      p2->>p3: 冲红发票
+      p3->>p4: 冲红电子发票
+      p4->>p0: 通知用户发票被冲红
+      p4->>p3: 发票核销成功通知
     end
+    opt 查询下载发票信息
+      p2->>p3: 查询电子发票信息
+      p3->>p4: 查询电子发票信息
+      p2->>p3: 下载电子发票
+      p3->>p4: 获取发票下载信息
+      p3->>p4: 下载发票文件
     end
+  end
 ```
 
 ### 步骤一 邀请商户开通
@@ -131,10 +106,6 @@
 
 ### 步骤四 开具发票
 
-可根据自身情况，选择以下模式之一进行开票：
-
-#### 模式一【腾讯数电发票模式】
-
 为了便于服务商开发，腾讯提供了全国数电发票能力，可实现发票的开具生成、查询、下载等（腾讯生成电子发票文件）；
 
 1、开具发票：根据订单号匹配相关订单信息，然后调用《[开具通用行业电子发票](https://pay.weixin.qq.com/doc/v3/partner/4015792574.md)》/《[开具不动产租赁行业电子发票](https://pay.weixin.qq.com/doc/v3/partner/4015941740.md)》/《[开具成品油行业电子发票](https://pay.weixin.qq.com/doc/v3/partner/4016760559.md)》/[《开具旅客运输电子发票》](https://pay.weixin.qq.com/doc/v3/partner/4025863376.md)为用户开具电子发票，会收到[发票开具成功通知](https://pay.weixin.qq.com/doc/v3/partner/4015792570.md)。
@@ -149,22 +120,10 @@
 
 4、下载发票：如需下载电子发票，可先通过《[查询电子发票](https://pay.weixin.qq.com/doc/v3/partner/4015792567.md)》获取电子发票相关参数信息，然后通过《[获取发票下载信息](https://pay.weixin.qq.com/doc/v3/partner/4015792576.md)》，获取发票信息，调用《[下载发票文件](https://pay.weixin.qq.com/doc/v3/partner/4015792569.md)》，下载发票版式文件。
 
-#### 模式二【自建/第三方平台模式】
-
-如果商户/服务商已经自建或者选择了其他发票平台，且具备发票的开具、生成等能力，通过此模式将发票插入微信卡包等；
-
-1、开具发票：获取用户提交的开票信息后，根据订单号匹配相关订单信息，然后调用自建/第三方开票平台发起开票申请；
-
-2、发票插卡：开票完成后，调用《[上传电子发票文件](https://pay.weixin.qq.com/doc/v3/partner/4015792580.md)》接口和《[将电子发票插入微信用户卡包](https://pay.weixin.qq.com/doc/v3/partner/4015792579.md)》（非微信支付交易单号且未通过《[获取用户抬头填写链接](https://pay.weixin.qq.com/doc/v3/partner/4015770776.md)》提交信息的无法插卡），交付消费者卡包，并收到[发票插入用户卡包成功通知](https://pay.weixin.qq.com/doc/v3/partner/4015792578.md)；
-
-3、查询插卡：可调用《[查询电子发票](https://pay.weixin.qq.com/doc/v3/partner/4015792567.md)》接口，获取发票的插卡信息。
-
 名词解释：
 
 1、【腾讯数电发票模式】：为了便于服务商开发，腾讯提供了数电发票能力，可实现发票的开具生成、查询、下载等（腾讯生成电子发票文件）；
 
-2、【自建/第三方模式】：如果商户/服务商已经自建或者选择了其他发票平台，且具备发票的开具、生成等能力，可通过「自建/第三方平台模式」自行开具发票，并通过微信卡包交付发票等；
-
-3、【电子发票插卡】：即将电子发票插入用户微信卡包，可在我-小店与卡包-卡包-票证-发票中查看，也可搜索【微信发票助手】小程序查看；
+2、【电子发票插卡】：即将电子发票插入用户微信卡包，可在我-小店与卡包-卡包-票证-发票中查看，也可搜索【微信发票助手】小程序查看；
 
 其他问题详见[常见问题](https://pay.weixin.qq.com/doc/v3/partner/4016960715.md)。
```

### 业务示例代码
- ID: `4016078358`
- 路径: 微信电子发票
- URL: https://pay.weixin.qq.com/doc/v3/partner/4016078358.md
- 更新时间变更: 2026-06-10 07:28:02 -> 2026-12-23 06:38:16
- 本地文件: `pages/4016078358.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.06.10
+>更新时间：2026.12.23
 
 ## 1. 目标
 
@@ -11,8 +11,6 @@
 - 让用户通过该商户的支付凭证开具微信支付电子发票
 
 - 通过用户主动授权，使商户开具微信支付电子发票
-
-- 将自建/第三方电子发票平台的发票，通过卡包交付给用户电子发票
 
 - 开具或冲红数电发票，并下载微信支付电子发票文件
 
@@ -239,40 +237,35 @@
 数电发票接入状态状态机：
 
 ```mermaid
-%%{init: {'themeVariables':{'edgeLabelBackground':'#ffffff'}}}%%
 stateDiagram-v2
-    direction LR
-    state "state:ACCESS_CONFIRMED_PENDING(请商户法定代表人/财务负责人登陆电子税局或者国家税务总局乐企数字开放平台进行确认)" as S2
-    state "state:ABILITY_ CONFIRMED_PENDING(请商户法定代表人/财务负责人登录电子税局进行能力授权确认)" as S3
-    state "State:BILLING_PERSON_ CONFIRMED_PENDING(请<br/>开票员登陆电子税局-乐企进行授权)" as S4
-    state "State:BILLING_PERSON_REGISTER_PENDING(请商户法定代表人/财务负责人登陆电子税局进行开票员设置)" as S5
-    state "state:SECURITY_SETTING_PENDING(请商户法定代表人/财务负责人登陆电子税局进行设置开票安全验证有效期)" as S6
-    state "state:ENABLED(商户数电开票能力，税局接入完成)" as S7
-    state "state:RESOURCE_EXPIRED(商户使用的数电服务商资源过期，请联系数电服务商)" as S8
-    state "state:DISABLED(未接入或商户解除授权，请重新发起力邀请商户确认授权)" as S9
-    state "state:APPROVAL_PENDING(请等待当地税务机关审批)" as S10
-    state "state:APPLY_FAILED(税局申请不通过，请查看接入失败原因)" as S11
-
-    [*] --> S2: 邀请成功税局校验通过
-    [*] --> S10: 邀请成功税局校验不通过
-    S2 --> S3: 商户税局乐企确认
-    S10 --> S2: 税局审批通过
-    S10 --> S11: 税局审批不通过
-    S3 --> S4: 能力授权确认
-    S3 --> S9: 超时未完成
-    S11 --> S10: 重新邀请
-    S4 --> S9: 超时未完成
-    S4 --> S5: 开票员设置完成
-    S9 --> S7: 商户重新申请接入
-    S5 --> S9: 超时未完成
-    S5 --> S6: 开票员确认
-
-    S7 --> S9: 商户税局乐企解除授权
-    S7 --> S8: 资源过期
-    S6 --> S9: 超时未完成
-
-    S8 --> S7: 付费续期
-    S6 --> S7: 安全过期时间设置
+  state "state:ACCESS_CONFIRMED_PENDING (请商户法定代表人/财务负责人登陆电子税局 或者国家税务总局乐企数字开放平台进行确认)" as S0
+  state "state:ABILITY_ CONFIRMED_PENDING (请商户法定代表人/财务负责人登录电子税局进行能力授权确认)" as S1
+  state "State:BILLING_PERSON_ CONFIRMED_PENDING (请开票员登陆电子税局-乐企进行授权)" as S2
+  state "State:BILLING_PERSON_REGISTER_PENDING (请商户法定代表人/财务负责人登陆电子税局进行开票员设置)" as S3
+  state "state:SECURITY_SETTING_PENDING (请商户法定代表人/财务负责人登陆电子税局进行设置开票安全验证有效期)" as S4
+  state "state:ENABLED (商户数电开票能力，税局接入完成)" as S5
+  state "state:RESOURCE_EXPIRED (商户使用的数电服务商资源过期，请联系数电服务商)" as S6
+  state "state:DISABLED (未接入或商户解除授权，请重新发起力邀请商户确认授权)" as S7
+  state "state:APPROVAL_PENDING (请等待当地税务机关审批)" as S8
+  state "state:APPLY_FAILED (税局申请不通过，请查看接入失败原因)" as S9
+  S0 --> S1 : 商户税局乐企确认
+  S1 --> S2 : 能力授权确认
+  S2 --> S3 : 开票员设置完成
+  S3 --> S4 : 开票员确认
+  S4 --> S5 : 安全过期时间设置
+  S5 --> S6 : 资源过期
+  S5 --> S7 : 商户税局乐企解除授权
+  S8 --> S9 : 税局审批不通过
+  S9 --> S8 : 重新邀请
+  S6 --> S5 : 付费续期
+  [*] --> S0 : 邀请成功税局校验不通过
+  S8 --> S0 : 税局审批通过
+  S7 --> S5 : 商户重新申请接入
+  S4 --> S7 : 超时未完成
+  S3 --> S7 : 超时未完成
+  S2 --> S7 : 超时未完成
+  S0 --> S8
+  S1 --> S7 : 超时未完成
 ```
 
 ### 2.2 设置商户开票配置
@@ -409,28 +402,24 @@
 ### 2.3 电子发票状态状态机
 
 ```mermaid
-%%{init: {'themeVariables':{'edgeLabelBackground':'#ffffff'}}}%%
 stateDiagram-v2
-    direction LR
-    state "state:ISSUE_ACCEPTED(发票开具中)" as S2
-    state "state:lSSUED(发票开具成功)" as S3
-    state "state:REVERSE_ACCEPTED(冲红申请中)" as S4
-    state "state:REVERSED(冲红成功)" as S5
-    state "state:ISSUE_FAILED(发票开具失败)" as S7
-    state "state:REVERSED_FAILED(冲红失败)" as S8
-
-    [*] --> S2: 申请开具发票
-    S2 --> S3: 发票开具成功
-    S2 --> S7: 发票开具失败
-    S3 --> S4: 申请红冲发票
-    S7 --> S3: 换fapiao_id开票成功
-
-
-
-    S4 --> S5: 发票冲红成功
-    S4 --> S8: 冲红失败
-    S5 --> [*]
-    S8 --> S5: 重试成功
+  state "state:ISSUE_ACCEPTED(发票开具中)" as S0
+  state "state:lSSUED(发票开具成功)" as S1
+  state "state:REVERSE_ACCEPTED(冲红申请中)" as S2
+  state "state:REVERSED(冲红成功)" as S3
+  state "state:ISSUE_FAILED(发票开具失败)" as S4
+  state "state:REVERSED_FAILED(冲红失败)" as S5
+  [*] --> S0 : 申请开具发票
+  S0 --> S1 : 发票开具成功
+  S1 --> S2 : 申请红冲发票
+  S2 --> S3 : 发票冲红成功
+  S3 --> [*]
+  S0 --> S4 : 发票开具失败
+  S2 --> S5 : 冲红失败
+  S4 --> S4 : 换fapiao_id重试失败
+  S4 --> S1 : 换fapiao_id开票成功
+  S5 --> S5 : 重试失败
+  S5 --> S3 : 重试成功
 ```
 
 ### 2.4 通过微信支付交易凭证开票
@@ -1262,317 +1251,13 @@
 
 用户完成操作后，即可通过2.3.3处理用户填写抬头完成通知，然后获取到用户填写的对应的抬头信息。
 
-### 2.6 第三方/自建模式插卡
+### 2.6 开具/冲红电子发票
 
 #### 2.6.1 业务描述
 
-商户通过【[获取用户填写抬头链接](https://pay.weixin.qq.com/doc/v3/partner/4015770776.md)】的方式或者通过自建发票系统收集用户抬头信息，在第三方、自建的发票平台上，成功开具发票。可以通过微信支付，将该发票交付到用户的微信卡包中。如果是微信支付的交易订单开票场景，无需用户授权，即可插卡。
+申请对商户在微信支付电子发票系统申请开具并且已经开具成功的电子发票进行冲红，然后自动作废已经插入用户卡包的发票。
 
 #### 2.6.2 业务示例代码
-
-```
-package com.java.partner;
-
-import com.java.demo.InsertCards;  // https://pay.weixin.qq.com/doc/v3/partner/4015792579
-import com.java.demo.InsertCards.BuyerType;
-import com.java.demo.InsertCards.ExtraInfo;
-import com.java.demo.InsertCards.FapiaoCardInfo;
-import com.java.demo.InsertCards.FapiaoItem;
-import com.java.demo.InsertCards.InsertCardsRequest;
-import com.java.demo.InsertCards.Scene;
-import com.java.demo.InsertCards.SellerInfo;
-import com.java.demo.InsertCards.TaxPreferMark;
-import com.java.demo.InsertCards.UserTitleEntity;
-import com.java.demo.UploadFapiaoFile;  // https://pay.weixin.qq.com/doc/v3/partner/4015792580
-import com.java.demo.UploadFapiaoFile.DigestType;
-import com.java.demo.UploadFapiaoFile.FapiaoFileType;
-import com.java.demo.UploadFapiaoFile.FileMeta;
-import com.java.demo.UploadFapiaoFile.UploadFapiaoFileRequest;
-import com.java.demo.UploadFapiaoFile.UploadFapiaoFileResponse;
-import com.java.utils.WXPayUtility;
-import java.util.ArrayList;
-
-public class InsertInvoiceCardDemo {
-
-    public static void main(String[] args) {
-        // TODO: 请准备商户开发必要参数，参考：https://pay.weixin.qq.com/doc/v3/partner/4013080340
-        UploadFapiaoFile uploadFapiaoFile = new UploadFapiaoFile(
-                "19xxxxxxxx",
-                // 商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式参考 https://pay.weixin.qq.com/doc/v3/partner/4013080340
-                "1DDE55AD98Exxxxxxxxxx",
-                // 商户API证书序列号，如何获取请参考 https://pay.weixin.qq.com/doc/v3/partner/4013058924
-                "/path/to/apiclient_key.pem",     // 商户API证书私钥文件路径，本地文件路径
-                "PUB_KEY_ID_xxxxxxxxxxxxx",      // 微信支付公钥ID，如何获取请参考 https://pay.weixin.qq.com/doc/v3/partner/4013038589
-                "/path/to/wxp_pub.pem"           // 微信支付公钥文件路径，本地文件路径
-        );
-
-        InsertCards insertCards = new InsertCards(
-                "19xxxxxxxx",
-                // 商户号，是由微信支付系统生成并分配给每个商户的唯一标识符，商户号获取方式参考 https://pay.weixin.qq.com/doc/v3/partner/4013080340
-                "1DDE55AD98Exxxxxxxxxx",
-                // 商户API证书序列号，如何获取请参考 https://pay.weixin.qq.com/doc/v3/partner/4013058924
-                "/path/to/apiclient_key.pem",     // 商户API证书私钥文件路径，本地文件路径
-                "PUB_KEY_ID_xxxxxxxxxxxxx",      // 微信支付公钥ID，如何获取请参考 https://pay.weixin.qq.com/doc/v3/partner/4013038589
-                "/path/to/wxp_pub.pem"           // 微信支付公钥文件路径，本地文件路径
-        );
-
-        UploadFapiaoFileRequest uploadFapiaoFileRequest = new UploadFapiaoFileRequest();
-        uploadFapiaoFileRequest.file = "file_bytes".getBytes();
-        uploadFapiaoFileRequest.meta = new FileMeta();
-        uploadFapiaoFileRequest.meta.subMchid = "1900000109";
-        uploadFapiaoFileRequest.meta.fileType = FapiaoFileType.PDF;
-        uploadFapiaoFileRequest.meta.digestAlogrithm = DigestType.SM3;
-        uploadFapiaoFileRequest.meta.digest = "addca90a6a290b9642dbaccffdf01e8c22aa348940b2e96754169ba08c19e5db";
-
... 已截断其余 270 行 diff
```

### 获取开通服务商电子发票能力邀请链接
- ID: `4015941495`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015941495.md
- 更新时间变更: 2025-12-03 02:09:53 -> 2026-12-24 09:39:17
- 本地文件: `pages/4015941495.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2025.12.03
+>更新时间：2026.12.24
 
 服务商可通过此接口创建并获取开通服务商电子发票邀请链接，商户使用微信扫码/点击链接进行授权开通。
 
@@ -27,11 +27,11 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | operation_type | string | true | 【操作类型】 商户接受请求后的操作类型<br>可选取值<br><ul><li>`AUTH_BINDING`:  授权绑定</li></ul> |
-| fapiao_mode | array[string] | true | 【开票模式】 邀请商户开通服务商电子发票的可选开票模式<br>可选取值<br><ul><li>`THIRD_OR_SELF_FAPIAO`:  第三方/自建发票，即使用自有或其他第三方发票系统生成发票</li><li>`TENCENT_DIGITAL_TAX`:  腾讯数电发票，即使用腾讯数电发票系统生成发票</li></ul> |
-| fapiao_ability_type_list | array[string] | false | 【发票能力类型】 邀请商户开通的腾讯数电发票能力类型，可以选择多个。当开票模式为TENCENT\_DIGITAL\_TAX时必填<br>可选取值<br><ul><li>`BASE_ABILITY`:  基础开票能力（适合餐饮、酒店等）</li><li>`REAL_ESTATE_ABILITY`:  不动产租赁能力（适合停车场等）</li><li>`PASSENGER_TRANSPORT_ABILITY`:  旅客运输能力（适合公共交通等行业）</li><li>`REFINED_OIL_ABILITY`:  成品油能力（适合石油石化等行业）</li></ul> |
+| fapiao_mode | array[string] | true | 【开票模式】 邀请商户开通服务商电子发票的可选开票模式<br>可选取值<br><ul><li>`TENCENT_DIGITAL_TAX`:  腾讯数电发票，即使用腾讯数电发票系统生成发票</li></ul> |
+| fapiao_ability_type_list | array[string] | false | 【发票能力类型】 邀请商户开通的腾讯数电发票能力类型，可以选择多个。当开票模式为TENCENT_DIGITAL_TAX时必填<br>可选取值<br><ul><li>`BASE_ABILITY`:  基础开票能力（适合餐饮、酒店等）</li><li>`REAL_ESTATE_ABILITY`:  不动产租赁能力（适合停车场等）</li><li>`PASSENGER_TRANSPORT_ABILITY`:  旅客运输能力（适合公共交通等行业）</li><li>`REFINED_OIL_ABILITY`:  成品油能力（适合石油石化等行业）</li></ul> |
 | invite_channel | string(128) | false | 【服务商邀请渠道】 服务商自定义的渠道信息，用于标识该邀请从哪个渠道发起 |
 | operate_user | string | false | 【操作人员】 服务商邀请操作人员信息，用于标识该邀请是哪个人员发起。<br>注意：该字段为密文字段，需要使用微信支付公钥加密（推荐），参考[获取微信支付公钥ID说明](https://pay.weixin.qq.com/doc/v3/merchant/4013038816.md#Q:-%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%85%AC%E9%92%A5ID?)以及[微信支付公钥加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053257.md)；也可以使用微信支付平台证书公钥加密，参考[获取平台证书序列号](https://pay.weixin.qq.com/doc/v3/merchant/4013053294.md)、[平台证书加密敏感信息指引](https://pay.weixin.qq.com/doc/v3/merchant/4013053264.md) |
-| invite_code | string(128) | true | 【服务商邀请code】 服务商邀请的唯一标识，由服务商生成，可根据邀请code查询邀请开通情况 |
+| invite_code | string(64) | true | 【服务商邀请code】 服务商邀请的唯一标识，由服务商生成，可根据邀请code查询邀请开通情况 |
 | sub_mchid | string(32) | false | 【受邀请商户号】 受服务商邀请开通电子发票能力的商户号，受邀商户号和受邀税号不能同时填 |
 | taxpayer_id | string(20) | false | 【受邀请商户税号】 受服务商邀请开通电子发票能力的税号，保证受邀请商户提交的商户信息与提交邀请的税号保持一致，受邀商户号和受邀税号不能同时填 |
 ## 应答参数
@@ -41,21 +41,21 @@
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
 | invite_url | string(1024) | true | 【邀请开通二维码链接】 用于生成邀请二维码，商户使用微信扫描二维码进行授权开通电子发票能力 |
-| miniprogram_appid | string(32) | true | 【开通小程序AppID】 商户授权的小程序 AppID。与miniprogram\_path 共同作为小程序跳转插件的参数，用于商户点击跳转授权小程序，开通服务商电子发票发票能力。参考： [wx.navigateToMiniProgram](https://developers.weixin.qq.com/miniprogram/dev/api/navigate/wx.navigateToMiniProgram.html) |
-| miniprogram_path | string(1024) | true | 【开通小程序跳转路径】 商户开通服务商电子发票小程序的页面路径，与 miniprogram\_appid 共同作为小程序跳转插件的参数，用于商户点击跳转授权小程序，开通服务商电子发票发票能力。参考： [wx.navigateToMiniProgram](https://developers.weixin.qq.com/miniprogram/dev/api/navigate/wx.navigateToMiniProgram.html) |
+| miniprogram_appid | string(32) | true | 【开通小程序AppID】 商户授权的小程序 AppID。与miniprogram_path 共同作为小程序跳转插件的参数，用于商户点击跳转授权小程序，开通服务商电子发票发票能力。参考： [wx.navigateToMiniProgram](https://developers.weixin.qq.com/miniprogram/dev/api/navigate/wx.navigateToMiniProgram.html) |
+| miniprogram_path | string(1024) | true | 【开通小程序跳转路径】 商户开通服务商电子发票小程序的页面路径，与 miniprogram_appid 共同作为小程序跳转插件的参数，用于商户点击跳转授权小程序，开通服务商电子发票发票能力。参考： [wx.navigateToMiniProgram](https://developers.weixin.qq.com/miniprogram/dev/api/navigate/wx.navigateToMiniProgram.html) |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 
 请求示例
 
```

### 查询电子发票
- ID: `4015792567`
- 路径: 微信电子发票 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4015792567.md
- 更新时间变更: 2026-11-05 12:26:55 -> 2026-12-24 09:39:16
- 本地文件: `pages/4015792567.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2026.11.05
+>更新时间：2026.12.24
 
 商户调用[【开具电子发票】](https://pay.weixin.qq.com/doc/v3/partner/4015792574.md)接口或[【冲红电子发票】](https://pay.weixin.qq.com/doc/v3/partner/4015792575.md)接口或[【将电子发票插入微信用户卡包】](https://pay.weixin.qq.com/doc/v3/partner/4015792579.md)接口成功后，应调用本接口查询电子发票开具/冲红/插卡结果，并获取已开具/冲红/插卡的电子发票信息。
 
@@ -41,7 +41,7 @@
 | fapiao_information | array[object] | false | 【发票信息】 发票信息 |
 | fapiao_information.fapiao_id | string(32) | true | 【商户发票单号】 商户发票单号，唯一标识一张发票 |
 | fapiao_information.status | string | true | 【发票状态】 发票状态<br>可选取值<br><ul><li>`ISSUE_ACCEPTED`:  开票申请已受理</li><li>`ISSUED`:  发票已开具</li><li>`REVERSE_ACCEPTED`:  冲红申请已受理</li><li>`REVERSED`:  发票已冲红</li><li>`ISSUE_FAILED`:  发票开具已失败，数电发票模式特有字段</li><li>`REVERSE_FAILED`:  发票冲红已失败，数电发票模式特有字段</li></ul> |
-| fapiao_information.blue_fapiao | object | false | 【蓝字发票信息】 蓝字发票信息，当发票状态不为ISSUE\_ACCEPTED时存在 |
+| fapiao_information.blue_fapiao | object | false | 【蓝字发票信息】 蓝字发票信息，当发票状态不为ISSUE_ACCEPTED时存在 |
 | fapiao_information.blue_fapiao.fapiao_code | string(12) | false | 【发票代码】 发票代码，非数电发票必填 |
 | fapiao_information.blue_fapiao.fapiao_number | string(20) | true | 【发票号码】 发票号码 |
 | fapiao_information.blue_fapiao.check_code | string(20) | false | 【校验码】 校验码，非数电发票必填 |
@@ -56,8 +56,8 @@
 | fapiao_information.card_information | object | false | 【电子发票卡券信息】 电子发票卡券信息，蓝字发票插入用户卡包成功时返回 |
 | fapiao_information.card_information.card_appid | string(32) | true | 【插卡公众号AppID】 插入用户卡包的公众号AppID |
 | fapiao_information.card_information.card_openid | string(32) | true | 【用户在插卡公众号下的OpenID】 接收发票的用户在插卡公众号下的OpenID |
-| fapiao_information.card_information.card_id | string(32) | false | 【电子发票卡券模板ID】 电子发票卡券模板ID，当发票卡券状态不为INSERT\_ACCEPTED时存在 |
-| fapiao_information.card_information.card_code | string(32) | false | 【电子发票在卡包中的编码】 电子发票在卡包中的编码，当发票卡券状态不为INSERT\_ACCEPTED时存在 |
+| fapiao_information.card_information.card_id | string(32) | false | 【电子发票卡券模板ID】 电子发票卡券模板ID，当发票卡券状态不为INSERT_ACCEPTED时存在 |
+| fapiao_information.card_information.card_code | string(32) | false | 【电子发票在卡包中的编码】 电子发票在卡包中的编码，当发票卡券状态不为INSERT_ACCEPTED时存在 |
 | fapiao_information.card_information.card_status | string | true | 【发票卡券状态】 发票卡券状态<br>可选取值<br><ul><li>`INSERT_ACCEPTED`:  插卡申请已受理</li><li>`INSERTED`:  已插入用户卡包</li><li>`DISCARD_ACCEPTED`:  作废申请已受理</li><li>`DISCARDED`:  发票卡券已作废</li></ul> |
 | fapiao_information.total_amount | integer | true | 【总价税合计】 总价税合计，所有发票行单行金额合计的累加，单位：分 |
 | fapiao_information.tax_amount | integer | true | 【总税额】 总税额，所有发票行单行税额的累加，单位：分 |
@@ -84,7 +84,7 @@
 | fapiao_information.buyer_information.fapiao_bill_type | string | false | 【开具的发票类型】 用户选择提交开具发票的类型<br>可选取值<br><ul><li>`COMM_FAPIAO`:  增值税普通发票</li><li>`VAT_FAPIAO`:  增值税专用发票</li></ul> |
 | fapiao_information.buyer_information.user_apply_message | string(100) | false | 【留言信息】 用户申请开票时提交的留言信息 |
 | fapiao_information.extra_information | object | true | 【附加信息】 附加信息 |
-| fapiao_information.extra_information.drawer | string | true | 【开票人】 数电发票模式下，为脱敏后的开票人名称，格式为：除最后一个字外其它字用\*填充的姓名+空格+身份证后四位 |
+| fapiao_information.extra_information.drawer | string | true | 【开票人】 数电发票模式下，为脱敏后的开票人名称，格式为：除最后一个字外其它字用*填充的姓名+空格+身份证后四位 |
 | fapiao_information.items | array[object] | false | 【发票行信息】 发票行信息 |
 | fapiao_information.items.tax_code | string(32) | true | 【税局侧规定的货物或应税劳务、服务税收分类编码】 税局侧规定的货物或应税劳务、服务税收分类编码 |
 | fapiao_information.items.goods_name | string(128) | true | 【货物或应税劳务、服务名称】 由商户自定义的货物或应税劳务、服务名称 |
@@ -99,24 +99,24 @@
 | fapiao_information.items.tax_prefer_mark | string | false | 【税收优惠政策标识】 税收优惠政策标识<br>可选取值<br><ul><li>`NO_FAVORABLE`:  无优惠</li><li>`OUTSIDE_VAT`:  不征税</li><li>`VAT_EXEMPT`:  免税</li><li>`NORMAL_ZERO_RATED`:  普通零税率</li><li>`EXPORT_ZERO_RATED`:  出口零税率</li></ul> |
 | fapiao_information.items.discount | boolean | true | 【是否折扣行】 指定该发票行是否折扣行，折扣行必须是被折扣行的下一行 |
 | fapiao_information.remark | string | false | 【备注信息】 备注信息 |
-| fapiao_information.fapiao_error_code | string(32) | false | 【开票失败错误码】 开票失败时存在：<br>业务异常(BIZ\_ERROR) - 需要根据错误提示解决处理后，重新申请开票<br>参数异常(PARAM\_ERROR) - 需要根据错误提示修改请求参数后，重新申请开票 |
-| fapiao_information.fapiao_error_message | string(256) | false | 【开票失败原因】 开票失败时存在 |
+| fapiao_information.fapiao_error_code | string(32) | false | 【开票失败错误码】 开票失败时存在：<br>业务异常(BIZ_ERROR) - 需要根据错误提示解决处理后，重新申请开票<br>参数异常(PARAM_ERROR) - 需要根据错误提示修改请求参数后，重新申请开票 |
+| fapiao_information.fapiao_error_message | string(256) | false | 【开票失败原因】 开票失败时存在。常见错误信息以及解决方案指引请参考 [错误信息目录](https://iwiki.woa.com/approval/detail/244992) |
 ## 错误码
 
 以下是本接口返回的错误码列表。详细错误码规则，请参考[微信支付接口规则-错误码和错误提示](https://pay.weixin.qq.com/doc/v3/partner/4012081726.md#%E9%94%99%E8%AF%AF%E7%A0%81%E5%92%8C%E9%94%99%E8%AF%AF%E6%8F%90%E7%A4%BA)
 
 | 状态码 | 错误码 | 描述 | 解决方案 |
 | --- | --- | --- | --- |
-| 400 | PARAM\_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
-| 400 | INVALID\_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
-| 401 | SIGN\_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
-| 500 | SYSTEM\_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
-| 400 | INVALID\_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
-| 403 | NO\_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
-| 403 | NO\_AUTH | 服务商无权限 | 请检查发票申请单是否属于服务商 |
-| 404 | RESOURCE\_NOT\_EXISTS | 发票申请单不存在 | 请检查发票申请单号是否正确 |
-| 404 | RESOURCE\_NOT\_EXISTS | 商户发票单号对应的发票不存在 | 请检查商户发票单号是否正确 |
-| 429 | FREQUENCY\_LIMITED | 频率超限 | 请降低请求接口频率 |
+| 400 | PARAM_ERROR | 参数错误 | 请根据错误提示正确传入参数 |
+| 400 | INVALID_REQUEST | HTTP 请求不符合微信支付 APIv3 接口规则 | 请参阅 [接口规则](https://pay.weixin.qq.com/doc/v3/merchant/4012081709.md) |
+| 401 | SIGN_ERROR | 验证不通过 | 请参阅 [签名常见问题](https://pay.weixin.qq.com/doc/v3/merchant/4012072670.md) |
+| 500 | SYSTEM_ERROR | 系统异常，请稍后重试 | 请稍后重试 |
+| 400 | INVALID_REQUEST | 请求参数符合参数格式，但不符合业务规则 | 请使用正确的参数重新调用 |
+| 403 | NO_AUTH | 商户无权限 | 请检查是否已经开通电子发票产品相关功能权限，并检查子商户是否接受了服务商的邀请 |
+| 403 | NO_AUTH | 服务商无权限 | 请检查发票申请单是否属于服务商 |
+| 404 | RESOURCE_NOT_EXISTS | 发票申请单不存在 | 请检查发票申请单号是否正确 |
+| 404 | RESOURCE_NOT_EXISTS | 商户发票单号对应的发票不存在 | 请检查商户发票单号是否正确 |
+| 429 | FREQUENCY_LIMITED | 频率超限 | 请降低请求接口频率 |
 
 请求示例
 
@@ -204,7 +204,7 @@
       ],
       "remark" : "备注",
       "fapiao_error_code" : "BIZ_ERROR",
-      "fapiao_error_message" : "企业不适用此税收分类编码[ 1030201000000000000 ]。请更换为与企业行业性质相符合的税收分类编码后重新开票。"
+      "fapiao_error_message" : "开票预扣成品油库存失败"
     }
   ]
 }
```

### 通过业务申请编号查询申请状态
- ID: `4012691376`
- 路径: 平台收付通-电商交易解决方案 > 商户进件 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012691376.md
- 更新时间变更: 2024-11-28 06:22:29 -> 2026-12-25 06:31:10
- 本地文件: `pages/4012691376.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.28
+>更新时间：2026.12.25
 
 接口适用场景：当服务商提交申请单后，需要定期调用此接口查询申请单的审核状态。
 
@@ -32,13 +32,13 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| applyment_state | string(32) | true | 【申请状态】枚举值：<br>CHECKING：资料校验中<br>ACCOUNT\_NEED\_VERIFY：待账户验证<br>AUDITING：审核中<br>REJECTED：已驳回<br>NEED\_SIGN：待签约<br>FINISH：完成<br>FROZEN：已冻结<br>CANCELED：已作废 |
+| applyment_state | string(32) | true | 【申请状态】枚举值：<br>CHECKING：资料校验中<br>ACCOUNT_NEED_VERIFY：待账户验证<br>AUDITING：审核中<br>REJECTED：已驳回<br>NEED_SIGN：待签约<br>FINISH：完成<br>FROZEN：已冻结<br>CANCELED：已作废 |
 | applyment_state_desc | string(1024) | true | 【申请状态描述】申请状态描述, 示例："审核中" |
-| sign_url | string(256) | false | 【签约链接】1、当申请状态为NEED\_SIGN时才返回（特殊情况说明：平台代理签约模式下进件，当申请状态为REJECTED时也有可能返回，具体操作说明见字段“是否要求走微信支付签约模式”的描述）。<br>2、建议将链接转为二维码展示，需让申请单的管理员用微信扫码打开，完成签约。 |
-| sub_mchid | string(32) | false | 【电商平台二级商户号】当申请状态为NEED\_SIGN或FINISH时才返回。 |
-| account_validation | object | false | 【汇款账户验证信息】当申请状态为ACCOUNT\_NEED\_VERIFY 时有返回，可根据指引汇款，完成账户验证 |
+| sign_url | string(256) | false | 【签约链接】1、当申请状态为NEED_SIGN时才返回（特殊情况说明：平台代理签约模式下进件，当申请状态为REJECTED时也有可能返回，具体操作说明见字段“是否要求走微信支付签约模式”的描述）。<br>2、建议将链接转为二维码展示，需让申请单的管理员用微信扫码打开，完成签约。 |
+| sub_mchid | string(32) | false | 【电商平台二级商户号】当申请状态为NEED_SIGN或FINISH时才返回。 |
+| account_validation | object | false | 【汇款账户验证信息】当申请状态为ACCOUNT_NEED_VERIFY 时有返回，可根据指引汇款，完成账户验证 |
 | account_validation.account_name | string(1024) | true | 【付款户名】需商户使用该户名的账户进行汇款。<br>该字段需进行解密处理，解密方法详见[如何使用API证书解密敏感字段](https://pay.weixin.qq.com/doc/v3/partner/4013059060.md)。 |
-| account_validation.account_no | string(1024) | false | 【付款卡号】结算账户为对私时会返回，商户需使用该付款卡号进行汇款。<br>该字段需进行解密处理，解密方法详见[如何使用API证书解密敏感字段](https://pay.weixin.qq.com/doc/v3/partner/4013059060.md)。 |
+| account_validation.account_no | string(1024) | false | 【付款卡号】商户汇款时需使用的卡号，如返回该字段，请使用该卡号完成汇款。<br>该字段需进行解密处理，解密方法详见[如何使用API证书解密敏感字段](https://pay.weixin.qq.com/doc/v3/partner/4013059060.md)。 |
 | account_validation.pay_amount | integer | true | 【汇款金额】需要汇款的金额(单位：分)。 |
 | account_validation.destination_account_number | string(128) | true | 【收款卡号】收款账户的卡号 |
 | account_validation.destination_account_name | string(128) | true | 【收款户名】收款账户名 |
@@ -49,10 +49,10 @@
 | audit_detail | array[object] | false | 【驳回原因详情】各项资料的审核情况。当申请状态为REJECTED或 FROZEN时才返回。 |
 | audit_detail.param_name | string(32) | true | 【参数名称】提交申请单的资料项名称。 |
 | audit_detail.reject_reason | string(1024) | true | 【驳回原因】提交资料项被驳回原因。 |
-| legal_validation_url | string(256) | false | 【法人验证链接】1、当申请状态为<br>ACCOUNT\_NEED\_VERIFY，且通过系统校验的申请单，将返回链接。<br>2、建议将链接转为二维码展示，让商户法人用微信扫码打开，完成账户验证。 |
+| legal_validation_url | string(256) | false | 【法人验证链接】1、当申请状态为<br>ACCOUNT_NEED_VERIFY，且通过系统校验的申请单，将返回链接。<br>2、建议将链接转为二维码展示，让商户法人用微信扫码打开，完成账户验证。 |
 | out_request_no | string(128) | true | 【业务申请编号】提交接口填写的业务申请编号 |
 | applyment_id | integer | true | 【微信支付申请单号】微信支付分配的申请单号 |
-| sign_state | string(32) | false | 【签约状态】1、未签约-UNSIGNED：该状态下，电商平台可查询获取签约链接，引导二级商户的超级管理员完成签约；<br>2、已签约-SIGNED ：指二级商户的超级管理员已完成签约。注意：若申请单被驳回，商户修改了商户主体名称、法人名称、超级管理员信息、主体类型等信息，则需重新签约。<br>3、不可签约-NOT\_SIGNABLE：该状态下，暂不支持超级管理员签约。一般为申请单处于已驳回、已冻结、机器校验中状态，无法签约。 |
+| sign_state | string(32) | false | 【签约状态】1、未签约-UNSIGNED：该状态下，电商平台可查询获取签约链接，引导二级商户的超级管理员完成签约；<br>2、已签约-SIGNED ：指二级商户的超级管理员已完成签约。注意：若申请单被驳回，商户修改了商户主体名称、法人名称、超级管理员信息、主体类型等信息，则需重新签约。<br>3、不可签约-NOT_SIGNABLE：该状态下，暂不支持超级管理员签约。一般为申请单处于已驳回、已冻结、机器校验中状态，无法签约。 |
 | wxpay_sign_required | boolean | false | 【是否要求走微信支付签约模式】 1、平台代理签约模式下提交入驻申请资料后，微信支付会基于监管要求和业务风险判断情况，明确当前商户的申请单是否需要强制走微信支付签约模式，判断结果会通过本字段返回<br>2、该字段仅在申请状态为REJECTED时返回，如该字段返回TRUE时，请平台获取对应的签约链接，让申请单的管理员用微信扫码打开，完成签约。 |
 ## 错误码
 
@@ -60,19 +60,19 @@
 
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
-| 500 | RATELIMIT\_EXCEEDED | 系统错误 | 系统异常，请使用相同参数稍后重新调用 |
+| 400 | RESOURCE_ALREADY_EXISTS | 存在流程进行中的申请单，请检查是否重入 | 可通过查询申请状态查看此申请单的申请状态，或更换out_request_no提交新的申请单 |
+| 403 | NO_AUTH | 商户权限异常 | 请确认是否已经开通相关权限 |
+| 404 | RESOURCE_NOT_EXISTS | 申请单不存在 | 确认入参，传入正确的申请单编号 |
+| 500 | RATELIMIT_EXCEEDED | 系统错误 | 系统异常，请使用相同参数稍后重新调用 |
 
 请求示例
 
```

### 通过申请单ID查询申请状态
- ID: `4012691469`
- 路径: 平台收付通-电商交易解决方案 > 商户进件 > API列表
- URL: https://pay.weixin.qq.com/doc/v3/partner/4012691469.md
- 更新时间变更: 2024-11-28 06:22:27 -> 2026-12-25 06:31:10
- 本地文件: `pages/4012691469.md`

```diff
--- old.md
+++ new.md
@@ -1,4 +1,4 @@
->更新时间：2024.11.28
+>更新时间：2026.12.25
 
 接口适用场景：电商平台通过查询申请状态API查询二级商户入驻申请结果。
 
@@ -32,13 +32,13 @@
 
 | 参数名 | 类型 | 必填 | 描述 |
 | --- |  --- | --- | --- |
-| applyment_state | string(32) | true | 【申请状态】枚举值：<br>CHECKING：资料校验中<br>ACCOUNT\_NEED\_VERIFY：待账户验证<br>AUDITING：审核中<br>REJECTED：已驳回<br>NEED\_SIGN：待签约<br>FINISH：完成<br>FROZEN：已冻结<br>CANCELED：已作废 |
+| applyment_state | string(32) | true | 【申请状态】枚举值：<br>CHECKING：资料校验中<br>ACCOUNT_NEED_VERIFY：待账户验证<br>AUDITING：审核中<br>REJECTED：已驳回<br>NEED_SIGN：待签约<br>FINISH：完成<br>FROZEN：已冻结<br>CANCELED：已作废 |
 | applyment_state_desc | string(1024) | true | 【申请状态描述】申请状态描述, 示例："审核中" |
-| sign_url | string(256) | false | 【签约链接】1、当申请状态为NEED\_SIGN时才返回（特殊情况说明：平台代理签约模式下进件，当申请状态为REJECTED时也有可能返回，具体操作说明见字段“是否要求走微信支付签约模式”的描述）。<br>2、建议将链接转为二维码展示，需让申请单的管理员用微信扫码打开，完成签约。 |
-| sub_mchid | string(32) | false | 【电商平台二级商户号】当申请状态为NEED\_SIGN或FINISH时才返回。 |
-| account_validation | object | false | 【汇款账户验证信息】当申请状态为ACCOUNT\_NEED\_VERIFY 时有返回，可根据指引汇款，完成账户验证 |
+| sign_url | string(256) | false | 【签约链接】1、当申请状态为NEED_SIGN时才返回（特殊情况说明：平台代理签约模式下进件，当申请状态为REJECTED时也有可能返回，具体操作说明见字段“是否要求走微信支付签约模式”的描述）。<br>2、建议将链接转为二维码展示，需让申请单的管理员用微信扫码打开，完成签约。 |
+| sub_mchid | string(32) | false | 【电商平台二级商户号】当申请状态为NEED_SIGN或FINISH时才返回。 |
+| account_validation | object | false | 【汇款账户验证信息】当申请状态为ACCOUNT_NEED_VERIFY 时有返回，可根据指引汇款，完成账户验证 |
 | account_validation.account_name | string(1024) | true | 【付款户名】需商户使用该户名的账户进行汇款。<br>该字段需进行解密处理，解密方法详见[如何使用API证书解密敏感字段](https://pay.weixin.qq.com/doc/v3/partner/4013059060.md)。 |
-| account_validation.account_no | string(1024) | false | 【付款卡号】结算账户为对私时会返回，商户需使用该付款卡号进行汇款。<br>该字段需进行解密处理，解密方法详见[如何使用API证书解密敏感字段](https://pay.weixin.qq.com/doc/v3/partner/4013059060.md)。 |
+| account_validation.account_no | string(1024) | false | 【付款卡号】商户汇款时需使用的卡号，如返回该字段，请使用该卡号完成汇款。<br>该字段需进行解密处理，解密方法详见[如何使用API证书解密敏感字段](https://pay.weixin.qq.com/doc/v3/partner/4013059060.md)。 |
 | account_validation.pay_amount | integer | true | 【汇款金额】需要汇款的金额(单位：分)。 |
 | account_validation.destination_account_number | string(128) | true | 【收款卡号】收款账户的卡号 |
 | account_validation.destination_account_name | string(128) | true | 【收款户名】收款账户名 |
@@ -49,10 +49,10 @@
 | audit_detail | array[object] | false | 【驳回原因详情】各项资料的审核情况。当申请状态为REJECTED或 FROZEN时才返回。 |
 | audit_detail.param_name | string(32) | true | 【参数名称】提交申请单的资料项名称。 |
 | audit_detail.reject_reason | string(1024) | true | 【驳回原因】提交资料项被驳回原因。 |
-| legal_validation_url | string(256) | false | 【法人验证链接】1、当申请状态为<br>ACCOUNT\_NEED\_VERIFY，且通过系统校验的申请单，将返回链接。<br>2、建议将链接转为二维码展示，让商户法人用微信扫码打开，完成账户验证。 |
+| legal_validation_url | string(256) | false | 【法人验证链接】1、当申请状态为<br>ACCOUNT_NEED_VERIFY，且通过系统校验的申请单，将返回链接。<br>2、建议将链接转为二维码展示，让商户法人用微信扫码打开，完成账户验证。 |
 | out_request_no | string(128) | true | 【业务申请编号】提交接口填写的业务申请编号 |
 | applyment_id | integer | true | 【微信支付申请单号】微信支付分配的申请单号 |
-| sign_state | string(32) | false | 【签约状态】1、未签约-UNSIGNED：该状态下，电商平台可查询获取签约链接，引导二级商户的超级管理员完成签约；<br>2、已签约-SIGNED ：指二级商户的超级管理员已完成签约。注意：若申请单被驳回，商户修改了商户主体名称、法人名称、超级管理员信息、主体类型等信息，则需重新签约。<br>3、不可签约-NOT\_SIGNABLE：该状态下，暂不支持超级管理员签约。一般为申请单处于已驳回、已冻结、机器校验中状态，无法签约。 |
+| sign_state | string(32) | false | 【签约状态】1、未签约-UNSIGNED：该状态下，电商平台可查询获取签约链接，引导二级商户的超级管理员完成签约；<br>2、已签约-SIGNED ：指二级商户的超级管理员已完成签约。注意：若申请单被驳回，商户修改了商户主体名称、法人名称、超级管理员信息、主体类型等信息，则需重新签约。<br>3、不可签约-NOT_SIGNABLE：该状态下，暂不支持超级管理员签约。一般为申请单处于已驳回、已冻结、机器校验中状态，无法签约。 |
 | wxpay_sign_required | boolean | false | 【是否要求走微信支付签约模式】 1、平台代理签约模式下提交入驻申请资料后，微信支付会基于监管要求和业务风险判断情况，明确当前商户的申请单是否需要强制走微信支付签约模式，判断结果会通过本字段返回<br>2、该字段仅在申请状态为REJECTED时返回，如该字段返回TRUE时，请平台获取对应的签约链接，让申请单的管理员用微信扫码打开，完成签约。 |
 ## 错误码
 
@@ -60,19 +60,19 @@
 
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
-| 500 | RATELIMIT\_EXCEEDED | 系统错误 | 系统异常，请使用相同参数稍后重新调用 |
+| 400 | RESOURCE_ALREADY_EXISTS | 存在流程进行中的申请单，请检查是否重入 | 可通过查询申请状态查看此申请单的申请状态，或更换out_request_no提交新的申请单 |
+| 403 | NO_AUTH | 商户权限异常 | 请确认是否已经开通相关权限 |
+| 404 | RESOURCE_NOT_EXISTS | 申请单不存在 | 确认入参，传入正确的申请单编号 |
+| 500 | RATELIMIT_EXCEEDED | 系统错误 | 系统异常，请使用相同参数稍后重新调用 |
 
 请求示例
 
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
| 17 | [申请退款](pages/4012739034.md) | `4012739034` | 2026-12-23 08:08:17 | JSAPI支付 > API列表 |
| 18 | [查询单笔退款（按商户退款单号）](pages/4012739043.md) | `4012739043` | 2026-12-24 02:46:41 | JSAPI支付 > API列表 |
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
| 38 | [申请退款](pages/4013080238.md) | `4013080238` | 2026-12-23 08:08:17 | APP支付 > API列表 |
| 39 | [查询单笔退款（按商户退款单号）](pages/4013080239.md) | `4013080239` | 2026-12-24 02:46:41 | APP支付 > API列表 |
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
| 59 | [申请退款](pages/4012759673.md) | `4012759673` | 2026-12-23 08:08:17 | H5支付 > API列表 |
| 60 | [查询单笔退款（通过商户退款单号）](pages/4012759680.md) | `4012759680` | 2026-12-24 02:46:41 | H5支付 > API列表 |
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
| 82 | [申请退款](pages/4012759727.md) | `4012759727` | 2026-12-23 08:08:17 | Native支付 > API列表 |
| 83 | [查询单笔退款（通过商户退款单号）](pages/4012759733.md) | `4012759733` | 2026-12-24 02:46:41 | Native支付 > API列表 |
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
| 102 | [申请退款](pages/4012760121.md) | `4012760121` | 2026-12-23 08:08:17 | 小程序支付 > API列表 |
| 103 | [查询单笔退款（通过商户退款单号）](pages/4012760128.md) | `4012760128` | 2026-12-24 02:46:41 | 小程序支付 > API列表 |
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
| 121 | [申请退款](pages/4013462183.md) | `4013462183` | 2026-12-23 08:08:17 | JSAPI合单支付 > API列表 |
| 122 | [查询单笔退款（按商户退款单号）](pages/4013462188.md) | `4013462188` | 2026-12-24 02:46:41 | JSAPI合单支付 > API列表 |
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
| 139 | [申请退款](pages/4012760207.md) | `4012760207` | 2026-12-23 08:08:17 | APP合单支付 > API列表 |
| 140 | [查询单笔退款（通过商户退款单号）](pages/4012760226.md) | `4012760226` | 2026-12-24 02:46:41 | APP合单支付 > API列表 |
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
| 155 | [申请退款](pages/4013462113.md) | `4013462113` | 2026-12-23 08:08:17 | H5合单支付 > API列表 |
| 156 | [查询单笔退款（按商户退款单号）](pages/4013462116.md) | `4013462116` | 2026-12-24 02:46:41 | H5合单支付 > API列表 |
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
| 171 | [申请退款](pages/4013462256.md) | `4013462256` | 2026-12-23 08:08:17 | Native合单支付 > API列表 |
| 172 | [查询单笔退款（按商户退款单号）](pages/4013462260.md) | `4013462260` | 2026-12-24 02:46:41 | Native合单支付 > API列表 |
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
| 188 | [申请退款](pages/4013462579.md) | `4013462579` | 2026-12-23 08:08:17 | 小程序合单支付 > API列表 |
| 189 | [查询单笔退款（按商户退款单号）](pages/4013462581.md) | `4013462581` | 2026-12-24 02:46:41 | 小程序合单支付 > API列表 |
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
| 245 | [申请退款](pages/4013080625.md) | `4013080625` | 2026-12-23 08:08:17 | 订单退款 > API列表 |
| 246 | [查询单笔退款（通过商户退款单号）](pages/4013080626.md) | `4013080626` | 2026-12-24 02:46:41 | 订单退款 > API列表 |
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
| 312 | [申请退款](pages/4071039590.md) | `4071039590` | 2026-12-23 08:08:17 | 高速手机+免密支付 > API列表 |
| 313 | [查询退款](pages/4071039633.md) | `4071039633` | 2026-12-24 02:46:41 | 高速手机+免密支付 > API列表 |
| 314 | [退款回调](pages/4071041118.md) | `4071041118` | 2026-12-10 02:26:46 | 高速手机+免密支付 > API列表 |
| 315 | [产品介绍](pages/4012586132.md) | `4012586132` | 2026-05-26 09:26:57 | 微信支付分 |
| 316 | [开发接入准备](pages/4012586133.md) | `4012586133` | 2026-10-20 02:53:34 | 微信支付分 |
| 317 | [开发指引](pages/4012586134.md) | `4012586134` | 2026-10-20 02:54:40 | 微信支付分 |
| 318 | [接入易错点](pages/4054257731.md) | `4054257731` | 2026-10-30 13:22:44 | 微信支付分 |
| 319 | [常见问题](pages/4012586139.md) | `4012586139` | 2026-05-09 08:57:42 | 微信支付分 |
| 320 | [创建支付分订单](pages/4013138534.md) | `4013138534` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 321 | [查询支付分订单](pages/4013138559.md) | `4013138559` | 2026-12-23 07:12:19 | 微信支付分 > API列表 |
| 322 | [取消支付分订单](pages/4013138589.md) | `4013138589` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 323 | [确认订单回调通知](pages/4012586137.md) | `4012586137` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 324 | [完结支付分订单](pages/4013138598.md) | `4013138598` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 325 | [修改支付分订单金额](pages/4013138819.md) | `4013138819` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 326 | [同步支付分订单状态](pages/4013138975.md) | `4013138975` | 2024-12-06 08:29:39 | 微信支付分 > API列表 |
| 327 | [支付成功回调通知](pages/4012586136.md) | `4012586136` | 2024-12-06 08:29:26 | 微信支付分 > API列表 |
| 328 | [申请退款](pages/4013138987.md) | `4013138987` | 2026-12-23 08:17:59 | 微信支付分 > API列表 |
| 329 | [查询退款](pages/4013139077.md) | `4013139077` | 2026-12-23 08:22:28 | 微信支付分 > API列表 |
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
| 372 | [退款申请](pages/4012760545.md) | `4012760545` | 2026-12-23 08:08:17 | 微信支付分停车服务 > API列表 > 退款 |
| 373 | [退款结果通知](pages/4012086319.md) | `4012086319` | 2025-02-20 03:14:52 | 微信支付分停车服务 > API列表 > 退款 |
| 374 | [查询单笔退款（通过商户退款单号）](pages/4012760554.md) | `4012760554` | 2026-12-24 02:46:41 | 微信支付分停车服务 > API列表 > 退款 |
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
| 454 | [同业过滤标签管理](pages/4012473784.md) | `4012473784` | 2024-11-18 09:25:53 | 点金计划 > API列表 |
| 455 | [开通广告展示](pages/4012473794.md) | `4012473794` | 2024-11-18 09:25:55 | 点金计划 > API列表 |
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
| 572 | [创建商品券](pages/4016434630.md) | `4016434630` | 2026-12-23 09:29:39 | 商品券（多次优惠） > API列表 > 商品券管理 |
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
| 682 | [查询电子发票](pages/4015792567.md) | `4015792567` | 2026-12-24 09:39:16 | 微信电子发票 > API列表 |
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
| 708 | [提交申请单](pages/4012722388.md) | `4012722388` | 2026-12-24 03:27:40 | 商户开户意愿确认 > API列表 |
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
| 766 | [提交注销提现申请](pages/4013892756.md) | `4013892756` | 2026-12-14 02:10:11 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 767 | [商户申请单号查询申请单状态](pages/4013892759.md) | `4013892759` | 2025-09-26 02:25:46 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 768 | [微信支付申请单号查询申请单状态](pages/4013892765.md) | `4013892765` | 2025-09-26 02:25:56 | 平台收付通-电商交易解决方案 > 商户注销 > 注销提现（新流程） > API列表 |
| 769 | [常见问题](pages/4015943239.md) | `4015943239` | 2025-11-07 06:48:10 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） |
| 770 | [提交注销申请单](pages/4012476217.md) | `4012476217` | 2025-02-17 10:16:34 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 771 | [查询注销单状态](pages/4012476223.md) | `4012476223` | 2024-11-05 02:04:20 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 注销申请单 |
| 772 | [图片上传](pages/4012691710.md) | `4012691710` | 2024-11-05 02:05:52 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销申请 > 图片上传 |
| 773 | [提交已注销商户号可用余额提现申请单](pages/4012488950.md) | `4012488950` | 2026-12-23 03:39:16 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 774 | [商户提现申请单号查询提现申请单状态](pages/4012476164.md) | `4012476164` | 2024-11-05 02:15:27 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 775 | [微信支付提现申请单号查询提现申请单状态](pages/4012778400.md) | `4012778400` | 2024-11-05 02:16:19 | 平台收付通-电商交易解决方案 > 商户注销 > 注销申请与提现（旧流程） > 注销后提现 > API列表 |
| 776 | [查询指定主体子商户列表](pages/4033742105.md) | `4033742105` | 2026-08-19 02:04:07 | 平台收付通-电商交易解决方案 > 商户注销 > 商户查询 > API列表 |
| 777 | [开发指引](pages/4012088031.md) | `4012088031` | 2026-06-10 07:28:44 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 778 | [常见问题](pages/4012525474.md) | `4012525474` | 2026-05-09 08:54:23 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 |
| 779 | [APP下单](pages/4012714669.md) | `4012714669` | 2024-10-24 03:39:28 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 780 | [APP调起支付](pages/4012090168.md) | `4012090168` | 2025-02-20 03:00:52 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > APP支付 |
| 781 | [JSAPI下单](pages/4012714678.md) | `4012714678` | 2024-10-24 03:49:34 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 782 | [JSAPI调起支付](pages/4012090156.md) | `4012090156` | 2025-02-26 07:08:25 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > JSAPI支付 |
| 783 | [Native下单](pages/4012714902.md) | `4012714902` | 2024-10-24 06:18:18 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 784 | [Native调起支付](pages/4012090180.md) | `4012090180` | 2025-03-21 07:41:33 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > Native支付 |
| 785 | [小程序下单](pages/4012714911.md) | `4012714911` | 2024-10-24 03:49:34 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 786 | [小程序调起支付](pages/4012090181.md) | `4012090181` | 2025-02-26 07:10:30 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 小程序支付 |
| 787 | [H5下单](pages/4012714759.md) | `4012714759` | 2024-10-24 06:27:02 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 788 | [H5调起支付](pages/4012090177.md) | `4012090177` | 2024-12-23 02:14:31 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > H5支付 |
| 789 | [微信支付订单号查询订单](pages/4012760565.md) | `4012760565` | 2025-04-07 01:51:41 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 790 | [微信支付商户订单号查询订单](pages/4012760568.md) | `4012760568` | 2025-04-07 01:51:51 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 791 | [关闭订单](pages/4012760574.md) | `4012760574` | 2025-04-07 01:51:49 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 792 | [支付结果通知](pages/4012090195.md) | `4012090195` | 2025-04-07 01:52:18 | 平台收付通-电商交易解决方案 > 支付下单 > 普通支付 > API列表 > 公共API |
| 793 | [开发指引](pages/4012089542.md) | `4012089542` | 2026-06-10 07:28:43 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 794 | [常见问题](pages/4012525491.md) | `4012525491` | 2026-05-09 08:54:07 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 |
| 795 | [合单下单-JSAPI](pages/4012760615.md) | `4012760615` | 2024-11-14 08:12:09 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 796 | [JSAPI调起支付](pages/4012090843.md) | `4012090843` | 2025-02-19 03:55:15 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > JSAPI合单支付 |
| 797 | [合单下单-APP](pages/4012760622.md) | `4012760622` | 2024-11-14 08:12:11 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 798 | [APP调起支付](pages/4012090949.md) | `4012090949` | 2025-03-28 10:57:37 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > APP合单支付 |
| 799 | [合单下单-H5](pages/4012760626.md) | `4012760626` | 2024-11-14 08:12:10 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 800 | [H5调起支付](pages/4012091014.md) | `4012091014` | 2024-10-28 02:58:30 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > H5合单支付 |
| 801 | [合单下单-NATIVE](pages/4012760629.md) | `4012760629` | 2024-11-14 08:12:12 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 802 | [Native调起支付](pages/4012091224.md) | `4012091224` | 2024-10-28 02:54:47 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > Native合单支付 |
| 803 | [合单下单-小程序](pages/4012760633.md) | `4012760633` | 2024-11-14 08:12:09 | 平台收付通-电商交易解决方案 > 支付下单 > 合单支付 > API列表 > 小程序合单支付 |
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
| 824 | [请求补差回退](pages/4012477636.md) | `4012477636` | 2024-11-04 11:30:36 | 平台收付通-电商交易解决方案 > 补差与分账 > 补差 > API列表 |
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
| 862 | [申请资金出境](pages/4012476113.md) | `4012476113` | 2024-11-05 02:22:26 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 863 | [查询出境结果](pages/4012476127.md) | `4012476127` | 2024-11-05 02:23:59 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 864 | [获取购付汇账单文件下载链接](pages/4012476132.md) | `4012476132` | 2024-11-05 02:32:27 | 平台收付通-电商交易解决方案 > 跨境付款 > API列表 |
| 865 | [提交申请单](pages/4014090649.md) | `4014090649` | 2026-12-11 07:57:11 | 平台收付通-电商交易解决方案 > 修改主体信息 > API列表 |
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