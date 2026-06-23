# 产品需求文档 (PRD) — 小微业务系统基础认证合规升级

> **版本：** V1.0 | **日期：** 2026-06-05  
> **合规依据：** 工业和信息化部电子认证监管新规（第22/23/24条）  
> **证书等级：** 基础证书（非金融/医疗场景）  
> **涉及系统：** PC端（ifincar）、小程序、微小宝

---

## 📋 文档信息

| 字段 | 内容 |
|------|------|
| **文档名称** | 小微业务系统基础认证合规升级 - 产品需求文档 |
| **版本** | V1.0 |
| **日期** | 2026-06-05 |
| **状态** | 草稿 — 待评审 |
| **适用范围** | 基础证书场景（本次仅改造基础认证，高级认证不纳入） |

---

## 1. 产品概述

### 1.1 产品愿景

> **完成小微业务系统基础认证合规升级，满足工信部电子认证新规"一证三有"原则要求。实现证书有效期管理、CA协议阅读、身份核验闭环。**

### 1.2 合规背景

**工信部新规核心要求（一证三有原则）：**

| 原则 | 法规依据 | 含义 |
|------|----------|------|
| 有充分告知 | 新规第23条 | 用户必须被告知并同意电子认证服务协议 |
| 有身份核验 | 新规第22条 | 用户必须通过法定身份审核方式验证真实身份 |
| 有协议签订 | 新规第24条 | 用户与CA机构之间必须签订认证服务协议 |

**证书分级：** 工信部将证书分为基础证书和高级证书。涉及金融、医疗等关系人民生命财产安全的场景禁止使用基础证书。

**证书过期：** 证书过期不再自动续期，需重新申请。重新申请前需重新阅读协议并进行身份核验。

### 1.3 认证方式

**个人认证（三选一）：**

| 编号 | 认证方式 | authType | willType | 说明 |
|------|----------|----------|----------|------|
| P1 | 带短信校验的手机号三要素 | 2 | 1 | 姓名+身份证+手机号+短信验证码 |
| P2 | 带短信校验的银行卡四要素 | 3 | 1 | 姓名+身份证+银行卡+手机号+短信验证码 |
| P3 | 刷脸认证 | 1 | 2 | 姓名+身份证+刷脸 |

**企业认证（五选一）：**

| 编号 | 认证方式 | authType | willType | 说明 |
|------|----------|----------|----------|------|
| E1 | 企业四要素 + 法人手机号三要素+短信验证码 | 4 | 1 | 企业四要素校验+法人手机号验证码 |
| E2 | 企业四要素 + 法人银行卡四要素+短信验证码 | 4 | 1 | 企业四要素校验+法人银行卡验证码 |
| E3 | 企业四要素 + 法人刷脸 | 4 | 2 | 企业四要素校验+法人刷脸 |
| E4 | 企业三要素 + 经办人手机号三要素+短信验证码 + 授权书 | 5 | 1 | 企业三要素+经办人认证+授权书 |
| E5 | 企业三要素 + 经办人二要素+刷脸 + 授权书 | 5 | 2 | 企业三要素+经办人刷脸+授权书 |

---

## 2. 接口变更总览

### 2.1 新增/修改接口清单

**基础认证改造涉及：新增4个接口 + 修改1个接口**

| 序号 | 接口 | 类型 | 说明 |
|------|------|------|------|
| N1 | `/user/cert/info/` | 新增 | 查询证书详细信息（含有效期） |
| N2 | `/user/getCa/` | 新增 | 查询CA机构及其电子认证服务协议 |
| N3 | `/user/getCaAgreeResult/` | 新增 | 协议阅读结果查询 |
| N4 | `/user/integApplyCert/` | 新增 | 实名并申请证书（合并接口） |
| N5 | `/user/integApplyCert/verify/issue/` | 新增 | 核验并颁发证书 |
| M1 | `/user/reg/` | 修改 | applyCert=0注册 / applyCert=1申请证书 两阶段调用 |

### 2.2 新老流程对比

```
【老接口流程】
注册 → CA协议 → 协议结果 → 分开的实名认证API → 申请证书(/user/reg/) → 状态查询
       ↑ 新接口           ↑ 新接口                     ↑ 合并为一个接口

【新基础认证流程（使用上上签二合一）】
证书查询 → 注册(/user/reg/) → CA协议(/user/getCa/) → 协议结果(/user/getCaAgreeResult/)
  → 实名并申请证书(/user/integApplyCert/) → 核验并颁发证书(/user/integApplyCert/verify/issue/) → 完成
```

### 2.3 接口参数速查表

#### `/user/integApplyCert/` — 实名并申请证书

| 参数 | 说明 | 个人值 | 企业值 |
|------|------|--------|--------|
| authType | 基础信息校验类型 | 1=二要素, 2=手机号三要素, 3=银行卡四要素 | 4=企业四要素, 5=企业三要素+经办人 |
| willType | 意愿性校验类型 | 1=短信验证码, 2=刷脸 | 1=法人短信, 2=法人刷脸 |
| agreementId | CA协议阅读ID | 必填 | 必填 |
| personCredential | 个人信息(个人认证时) | name, identity, identityType, mobile | — |
| enterpriseCredential | 企业信息(企业认证时) | — | name, identity, legalPerson, legalPersonIdentity |
| handlerInfo | 经办人信息(E4/E5时) | — | handlerName, handlerIdentity, handlerMobile |

---

## 3. 功能需求

### 3.1 改造范围总览

基于Excel `实名认证及签署功能` 表，基础认证改造涉及：

| 序号 | 改造点 | 涉及系统 | 接口 |
|------|--------|----------|------|
| 1 | 证书有效期管理 | 全部 | `/user/cert/info/` `/user/getCert/` |
| 2 | CA协议阅读流程 | 全部 | `/user/getCa/` `/user/getCaAgreeResult/` |
| 3 | 注册用户流程变更 | 全部 | `/user/reg/`（两阶段调用） |
| 4 | 实名并申请证书（二合一） | 全部 | `/user/integApplyCert/` `/user/integApplyCert/verify/issue/` |
| 5 | 企业实名认证改造 | PC端 | 法人/经办人实名校验 |
| 6 | 经办人授权书上传 | PC端 | `/complianceFile/upload/` |
| 7 | 认证状态管理 | 全部 | 根据证书有效期动态判断 |
| 8 | 合同签约前校验 | 全部 | 证书有效期校验 |
| 9 | 批量运维工具 | 后台 | 批量更新证书有效时间 |

---

### F-01：证书有效期管理 ⭐ 核心

**改造范围：** PC端、小程序、微小宝 — 全部  
**涉及接口：** `/user/getCert/` `/user/cert/info/`

**需求描述：** 证书过期不再自动续期，系统需要管理证书有效期，并在证书过期时引导用户重新认证。

**新规要求：** 证书过期后需重新阅读CA协议 + 重新身份核验才能申请新证书。

**接口详情：**

查询证书编号：
```
POST /user/getCert/
Request:  {"account": "user@b.cn"}
Response: {"errno":0, "data":{"certId":"CFCA-33-..."}}
```

查询证书有效期：
```
POST /user/cert/info/
Request:  {"account":"user@b.cn", "certId":"CFCA-33-..."}
Response: {"data":{"startTime":"2024-04-06 14:21:40", "stopTime":"2025-04-06 14:21:40", "status":1}}
```

**验收标准：**
- [ ] AC-1：系统存储每个用户的 certId、startTime、stopTime
- [ ] AC-2：页面根据 stopTime 与当前时间比较，动态展示认证状态（有效/即将过期/已过期）
- [ ] AC-3：证书过期后，实名认证状态自动变更为"已过期"
- [ ] AC-4：合同生成和合同签约时，调用 `/user/cert/info/` 校验证书有效期
- [ ] AC-5：证书过期时提示"您的数字证书已过期，请重新认证后再操作"
- [ ] AC-6：支持批量查询和更新存量用户证书有效时间

---

### F-02：CA认证服务协议阅读 ⭐ 核心

**改造范围：** 全部系统（所有个人实名认证场景）  
**涉及接口：** `/user/getCa/` `/user/getCaAgreeResult/`

**需求描述：** 新规第23条、第24条要求用户在申请证书前阅读并同意CA电子认证服务协议。

**接口详情：**

查询CA和协议：
```
POST /user/getCa/
Request:  {"account":"user@b.cn", "userType":"1", "cerType":"RSA", "returnUrl":"回调地址"}
Response: {"data":{"orderNo":3815..., "caAgreementUrl":"https://...", "ca":"BSTESTCA"}}
```
> ⚠️ 必须让用户打开 caAgreementUrl 页面。用户点击同意后，系统收到异步通知。

查询协议阅读结果：
```
POST /user/getCaAgreeResult/
Request:  {"orderNo":"422..."}
Response: {"data":{"agreeResult":1, "agreementId":4039..., "ca":"BSTESTCA"}}
```

**异步通知（推荐）：**
```json
{"action":"caAgreementAgree", "params":{"agreementId":4039..., "account":"user@b.cn", "ca":"BSTESTCA"}}
```

**验收标准：**
- [ ] AC-1：实名认证H5页面增加"阅读认证服务协议"按钮
- [ ] AC-2：调用 `/user/getCa/` 获取CA协议链接
- [ ] AC-3：用户点击按钮后打开CA协议页面
- [ ] AC-4：用户同意后系统接收异步通知或主动查询 `/user/getCaAgreeResult/`
- [ ] AC-5：获取 agreementId 后进入下一步身份核验
- [ ] AC-6：未完成协议阅读时，"申请证书"按钮不可用

---

### F-03：注册用户流程变更 ⭐

**改造范围：** RealNameVerifiedDao — `/user/reg/` 调用方式变更  
**涉及接口：** `/user/reg/`（修改）

**需求描述：** 注册用户接口需分两阶段调用。

**第一阶段 — 仅注册（applyCert=0）：**
```
POST /user/reg/
{
  "account":"user@b.cn", "name":"张三", "userType":"1",
  "credential":{"identity":"110101199001011234", "identityType":"0", ...},
  "applyCert":"0"  // 仅注册，不申请证书
}
```

**第二阶段 — 申请证书（applyCert=1）：**
```
POST /user/reg/
{
  ...同上...,
  "applyCert":"1",  // 申请证书
  "flowId":"3995...",       // 身份核验步骤返回的flowId
  "orderNo":"3995...",      // 身份核验步骤返回的orderNo
  "agreementId":"4039..."   // CA协议阅读返回的agreementId
}
Response: {"data":{"taskId":"1770..."}}
```

**注意：企业申请证书时 flowId 可以是多个，用英文逗号分隔：**
```
"flowId":"企业四要素flowId,法人认证flowId"
```

**验收标准：**
- [ ] AC-1：第一次调用 `/user/reg/` 传递 applyCert=0，仅注册用户
- [ ] AC-2：第二次调用 `/user/reg/` 传递 applyCert=1 + flowId + orderNo + agreementId
- [ ] AC-3：成功后返回 taskId（异步申请证书任务ID）
- [ ] AC-4：通过 `/user/async/applyCert/status/` 查询证书申请状态
- [ ] AC-5：status=5 时表示证书申请成功，记录 certId

---

### F-04：实名并申请证书（二合一接口）⭐

**改造范围：** 全部系统（推荐使用新二合一接口）  
**涉及接口：** `/user/integApplyCert/` `/user/integApplyCert/verify/issue/`

**需求描述：** 上上签提供新的二合一接口，将实名认证和证书申请合并为一个步骤。这是基础证书服务的推荐方式。

**二合一接口详情：**

实名并申请证书：
```
POST /user/integApplyCert/
{
  "account":"user@b.cn", "userType":"1",
  "agreementId":"4039...",
  "authType":"2",    // 个人:1=二要素 2=手机号三要素 3=银行卡四要素 | 企业:4=企业四要素 5=企业三要素+经办人
  "willType":"1",    // 1=短信验证码 2=刷脸
  "personCredential":{"name":"张三","identity":"110101...","identityType":"0","mobile":"13000000001"},
  "returnUrl":"...", "pushUrl":"..."
}
Response: {"data":{"identityKey":"e0db...", "url":"刷脸链接", "orderNo":"4096..."}}
```

核验并颁发证书（验证码模式）：
```
POST /user/integApplyCert/verify/issue/
{
  "account":"user@b.cn",
  "identityKey":"e0db...",
  "vcode":"123456"  // 验证码模式必填
}
Response: {"data":{"certId":"BSCA-12-...", "sid":"sid-00001"}}
```

核验并颁发证书（刷脸模式）：
```
POST /user/integApplyCert/verify/issue/
{
  "account":"user@b.cn",
  "identityKey":"e0db...",
  "orderNo":"4096..."  // 刷脸模式必填（刷脸通过后的orderNo）
}
Response: {"data":{"certId":"BSCA-12-...", "sid":"sid-00001"}}
```

**authType 与 willType 组合速查：**

| 场景 | authType | willType | 说明 |
|------|----------|----------|------|
| 个人刷脸 | 1 | 2 | 个人二要素+刷脸 |
| 个人手机号验证码 | 2 | 1 | 手机号三要素+短信验证码 |
| 个人银行卡验证码 | 3 | 1 | 银行卡四要素+短信验证码 |
| 企业四要素+法人刷脸 | 4 | 2 | 企业四要素+法人刷脸 |
| 企业四要素+法人手机号 | 4 | 1 | 企业四要素+法人短信验证码 |
| 企业三要素+经办人手机号 | 5 | 1 | 企业三要素+经办人+授权书 |
| 企业三要素+经办人刷脸 | 5 | 2 | 企业三要素+经办人刷脸+授权书 |

**验收标准：**
- [ ] AC-1：二合一接口支持全部7种认证场景组合
- [ ] AC-2：刷脸模式下异步接收刷脸结果通知（action=h5FaceAuth）
- [ ] AC-3：验证码模式下用户输入验证码后调用 verify/issue 接口
- [ ] AC-4：证书颁发成功后直接返回 certId
- [ ] AC-5：个人认证时必须使用 personCredential 参数
- [ ] AC-6：企业认证时必须使用 enterpriseCredential 参数

---

### F-05：企业实名认证改造

**改造范围：** PC端 — 项目立项、供应商准入、合同变更等全流程  
**优先级：** P0

**需求描述：** 在企业实名认证流程中，增加法人或经办人是否已实名的校验。

**业务规则（来自Excel基础认证改造方案）：**

| 场景 | 规则 |
|------|------|
| 法人模式 | 企业实名认证时校验法人是否已通过个人实名认证 |
| 经办人模式 | is经办人="是"时，校验经办人是否已通过个人实名认证 |
| 经办人授权书 | is经办人="是"时，页面增加"上传授权书"按钮，调用 `/complianceFile/upload/` |

**验收标准：**
- [ ] AC-1：企业实名信息页面增加"是否经办人"选项（是/否）
- [ ] AC-2：选择"是"时，页面展示经办人认证信息 + 上传授权书按钮
- [ ] AC-3：经办人未实名时阻止后续流程
- [ ] AC-4：法人未实名时阻止后续流程
- [ ] AC-5：授权书上传成功后展示文件名和上传时间
- [ ] AC-6：授权书未上传时阻止合同生成和签约

---

### F-06：认证状态管理

**改造范围：** 全部系统  
**优先级：** P0

**需求描述：** 实名认证状态不再仅基于认证记录，需结合证书有效期动态判断。

**状态判断规则：**

| 条件 | 状态展示 | 颜色 |
|------|----------|------|
| 已认证 + 证书有效期内 | 🟢 已认证 | 绿色 |
| 已认证 + 证书30天内到期 | 🟡 即将过期 | 黄色 |
| 已认证 + 证书已过期 | 🔴 已过期 | 红色 |
| 未认证 | ⚪ 未认证 | 灰色 |

**验收标准：**
- [ ] AC-1：页面实名认证状态根据证书有效期动态渲染
- [ ] AC-2：证书过期后所有相关角色的认证状态同步变更为"已过期"
- [ ] AC-3：合同生成和签约接口调用前校验证书有效期
- [ ] AC-4：证书过期时返回明确提示

---

### F-07：合同签约前置校验

**改造范围：** QuerySigningStatus.java — 所有case分支  
**优先级：** P0

**需求描述：** 在合同签约关键节点，新增证书有效期校验。

**现有15个case + 新增校验项：**

| Case | 场景 | 原有校验 | 新增基础认证校验 |
|------|------|----------|-----------------|
| 1 | 承租人企业 | 四要素+status=5 | + 证书有效期 |
| 2/666 | 承租人法人代表 | 三/四要素+刷脸 | + 证书有效期 |
| 3 | 个人担保人 | 三/四要素+刷脸 | + 证书有效期 |
| 4 | 企业担保人 | 企业四要素 | + 证书有效期 |
| 5 | 企业担保人法人 | 三/四要素+刷脸 | + 证书有效期 |
| 6/8 | 授权签约人 | 三/四要素+刷脸 | + 证书有效期 |
| 10 | 合同下载电子签 | htqyfs=1判断 | + 证书有效期 |
| 11 | 合同下载全部校验 | 全角色实名 | + 全角色证书有效期 |
| 15 | 供应商 | 企业四要素 | + 证书有效期 |
| 60 | 实际控制人 | 三/四要素+刷脸 | + 证书有效期 |
| 98 | 综合签约校验 | 全角色 | + 全角色证书有效期 |

**验收标准：**
- [ ] AC-1：所有case新增证书有效期校验步骤
- [ ] AC-2：证书过期时返回明确错误提示（含哪个角色证书过期）
- [ ] AC-3：原有 status 返回值和提示保持不变，新增校验不破坏向下兼容
- [ ] AC-4：认证未通过时阻止签约，返回具体原因

---

### F-08：批量运维工具

**改造范围：** 后台运维  
**优先级：** P1

**需求描述：** 上线时需要批量同步存量用户的证书信息。后续运维中需要批量更新证书有效时间。

**验收标准：**
- [ ] AC-1：批量查询所有用户证书编号和有效期
- [ ] AC-2：批量更新证书有效时间（调用 `/user/cert/info/`）
- [ ] AC-3：按用户类型/认证状态筛选
- [ ] AC-4：操作日志记录

---

## 4. 完整接口调用流程

### 4.1 新用户首次认证（推荐二合一流程）

```
Step 1: POST /user/getCert/          查询证书编号（判断用户是否存在）
         └→ 用户不存在
Step 2: POST /user/reg/              注册用户（applyCert=0）
Step 3: POST /user/getCa/            获取CA协议链接
         └→ 用户打开链接，阅读并同意协议
Step 4: POST /user/getCaAgreeResult/  查询协议阅读结果（获取agreementId）
Step 5: POST /user/integApplyCert/    实名并申请证书（二合一）
         ├─ 刷脸模式 → 用户刷脸 → 异步通知/查询刷脸结果
         └─ 验证码模式 → 发送验证码 → 用户输入验证码
Step 6: POST /user/integApplyCert/verify/issue/  核验并颁发证书
         └→ 成功 → 获得 certId
```

### 4.2 证书过期续期流程

```
Step 1: POST /user/getCert/          查询证书编号
Step 2: POST /user/cert/info/        查询证书有效期
         └→ stopTime < 当前时间 → 证书已过期
Step 3: POST /user/getCa/            重新获取CA协议（重新阅读并同意）
Step 4: POST /user/getCaAgreeResult/  重新查询协议阅读结果
Step 5: POST /user/integApplyCert/    重新身份核验（刷脸或验证码）
Step 6: POST /user/integApplyCert/verify/issue/  重新颁发证书
```

### 4.3 证书有效期内直接使用

```
Step 1: POST /user/getCert/          查询证书编号
Step 2: POST /user/cert/info/        查询证书有效期
         └→ stopTime > 当前时间 → 在有效期内 → 直接进入签署流程
```

---

## 5. 涉及角色与认证矩阵

数据来源：Excel `实名认证模块梳理` 表

### 5.1 PC端 — 项目立项流程

| 功能模块 | 角色 | 认证类型 | 基础认证方式 |
|----------|------|----------|-------------|
| 客户基本信息 | 承租人 | 企业 | 企业四要素+法人认证 |
| | 承租人法人 | 个人 | 手机号验证码/刷脸 |
| 授权签约人 | 承租人授权签约人 | 个人 | 手机号验证码/刷脸 |
| 实控人 | 个人实控人 | 个人 | 手机号验证码/刷脸 |
| 担保人 | 企业担保人 | 企业 | 企业四要素+法人认证 |
| | 企业担保人法人 | 个人 | 手机号验证码/刷脸 |
| | 企业担保人授权签约人 | 个人 | 手机号验证码/刷脸 |
| | 个人担保人 | 个人 | 手机号验证码/刷脸 |
| 代付人 | 企业代付人 | 企业 | 企业四要素+法人认证 |
| | 企业代付人法人 | 个人 | 手机号验证码/刷脸 |
| | 企业代付人授权签约人 | 个人 | 手机号验证码/刷脸 |
| | 个人代付人 | 个人 | 手机号验证码/刷脸 |

### 5.2 PC端 — 供应商准入

| 功能模块 | 角色 | 认证类型 |
|----------|------|----------|
| 基本信息 | 企业供应商 | 企业 |
| 授权签约人 | 企业供应商授权签约人 | 个人 |

### 5.3 PC端 — 合同变更流程

| 功能模块 | 角色 | 认证类型 |
|----------|------|----------|
| 客户基本信息 | 承租人+法人 | 企业+个人 |
| 实控人 | 个人实控人 | 个人 |
| 担保人 | 企业担保人+法人+授权签约人+个人担保人 | 企业+个人 |

### 5.4 小程序 — 工作台

| 功能 | 角色 |
|------|------|
| 用户认证 | 法人、租后联系人 |

### 5.5 微小宝

| 功能 | 角色 |
|------|------|
| 客户准入 | 承租人(企业)+法人+企业担保人+法人+个人担保人 |
| 实名及授权委托书签署 | 承租人+法人+授权签约人+实控人+企业担保人+法人+授权签约人+个人担保人 |
| 授权管理 | 同上全部 |
| 供应商详情 | 供应商+法人+授权签约人+实控人 |
| 供应商实名签署 | 供应商+法人+授权签约人+实控人 |

---

## 6. 代码改造清单

### 6.1 后端改造

| 文件 | 改造内容 | 新增接口 |
|------|----------|----------|
| `RealNameVerifiedDao.java` | 新增5个新接口方法 + 修改 `/user/reg/` 方法 | N1-N5, M1 |
| `RealNameVerifiedService.java` | 新增接口签名 | getCertInfo, getCa, getCaAgreeResult, integApplyCert, verifyAndIssue |
| `RealNameVerifiedServiceImp.java` | 新增实现（委托DAO） | 同上 |
| `QuerySigningStatus.java` | 所有case分支新增证书有效期校验 | — |

### 6.2 前端改造

| 系统 | 页面 | 改造内容 |
|------|------|----------|
| PC端 | 项目立项-客户信息 | 法人/经办人实名校验 + 授权书上传 |
| PC端 | 项目立项-担保人 | 同上 |
| PC端 | 供应商准入 | 同上 |
| PC端 | 合同变更 | 同上 |
| PC端 | 实名认证H5页面 | 新增CA协议阅读按钮 |
| PC端 | 实名状态展示 | 新增证书有效期状态 |
| 小程序 | 工作台-用户认证 | 新增CA协议阅读流程 |
| 微小宝 | 客户管理-客户准入 | 适配新认证流程 |

### 6.3 数据库改动

| 表 | 改动 | 说明 |
|------|------|------|
| `RealNameVerified` | 新增 certId | 证书编号 |
| | 新增 certStartTime | 证书生效时间 |
| | 新增 certStopTime | 证书过期时间 |
| | 新增 isHandler | 是否经办人 |
| | 新增 complianceFileId | 授权书文件编号 |
| 新增 `CertAgreementLog` | — | CA协议阅读记录（agreementId, account, agreeTime, ca） |

---

## 7. 非功能需求

| 指标 | 目标值 |
|------|--------|
| 证书有效期查询 | < 2秒 |
| CA协议链接获取 | < 3秒 |
| 实名并申请证书 | < 5秒 |
| 核验并颁发证书 | < 3秒 |
| 批量证书更新 | 100条/分钟 |

---

## 8. 里程碑

| 阶段 | 内容 | 周期 |
|------|------|------|
| 需求评审 | PRD评审确认 | 第1周 |
| 接口联调 | 5个新接口+1个修改接口联调 | 第2-3周 |
| 后端开发 | DAO→Service→QuerySigningStatus改造 | 第3-5周 |
| 前端开发 | PC端+小程序+微小宝页面改造 | 第4-6周 |
| 测试 | 功能测试+回归测试 | 第6-7周 |
| 上线 | 灰度→全量+批量数据初始化 | 第8周 |

---

## 9. 附录

### 9.1 需求来源

| 来源 | 内容 |
|------|------|
| `基础证书申请流程-Markdown格式.zip` | 11份基础认证流程文档（新旧两种模式） |
| `小微电子签接口列表说明-20260519.xlsx` | 29个API列表 + 认证角色矩阵（81行）+ 基础/高级改造方案 |
| `小微业务系统上上签相关代码/` | 现有4个Java文件实现 |
| `申请证书合规升级流程（老接口）-个人.pdf` | 现有个人认证流程 |
| `申请证书合规升级流程（老接口）-企业.pdf` | 现有企业认证流程 |

### 9.2 关键接口对照

| 老接口（分开） | 新基础认证接口（二合一） | 对应替换 |
|----------------|------------------------|----------|
| `/realName/personal/identity3/vcode/sender` + `/realName/personal/identity3/vcode/verify` | `/user/integApplyCert/` (authType=2, willType=1) + `/user/integApplyCert/verify/issue/` | 个人手机号验证码 |
| `/realName/personal/identity4/vcode/sender` + `/realName/personal/identity4/vcode/verify` | `/user/integApplyCert/` (authType=3, willType=1) + `/user/integApplyCert/verify/issue/` | 个人银行卡验证码 |
| `/realName/personal/identity2/face` | `/user/integApplyCert/` (authType=1, willType=2) + `/user/integApplyCert/verify/issue/` | 个人刷脸 |
| `/credentialVerify/enterprise/identity4` + `/realName/personal/identity2/face` | `/user/integApplyCert/` (authType=4, willType=2) + `/user/integApplyCert/verify/issue/` | 企业四要素+法人刷脸 |
| `/credentialVerify/enterprise/identity4` + `/realName/personal/identity3/vcode/verify` | `/user/integApplyCert/` (authType=4, willType=1) + `/user/integApplyCert/verify/issue/` | 企业四要素+法人验证码 |
| `/credentialVerify/enterprise/identity3` + 经办人认证 | `/user/integApplyCert/` (authType=5, willType=1/2) + `/user/integApplyCert/verify/issue/` | 企业三要素+经办人 |

### 9.3 术语表

| 术语 | 说明 |
|------|------|
| 一证三有 | 有充分告知、有身份核验、有协议签订 |
| 基础证书 | 工信部标准证书，适用于非金融/医疗场景 |
| 二合一接口 | 实名认证+证书申请合并为一个接口 |
| CA | Certificate Authority，数字证书认证机构 |
| authType | 基础信息校验类型 (1-5) |
| willType | 意愿性校验类型 (1=短信, 2=刷脸) |
| identityKey | 二合一接口返回的验证凭证 |
