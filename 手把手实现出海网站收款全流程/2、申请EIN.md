# 2. 申请 EIN 税号

## 0. 本章简介

EIN (Employer Identification Number)，即“雇主识别号”，是美国国税局 (IRS) 发放的 9 位数字识别码。你可以把它理解为美国公司的“身份证号”或“税务身份证”。

EIN 的主要用途包括：

- **开设银行账户**：绝大多数美国商业银行（如 Mercury, Wise）要求必须提供 EIN 才能开户。
- **激活 Stripe**：Stripe 验证商家身份时，EIN 是核心材料。
- **税务合规**：用于每年的联邦税务申报。

---

## 1. 申请方式选择 (电话申请最快)
对于非美国居民，申请 EIN 主要有三种方式：

1. **邮寄/传真**：极其漫长，可能需要 4-8 周。
2. **找代理 (Fiverr)**：花费约 50-100 美金，省事但有一定个人信息泄露风险（同样需要提供你的联系地址给对方）。
3. **电话申请 (最快且免费)**：如果你在美国有亲戚、朋友，可以通过 **授权代理人 (Third Party Designee)** 的方式，让他们代拨电话。通常打完电话现场就能拿到号码。

本教程重点推荐**第三种方式**：

> [!TIP]
> **真实体验**：由于我有熟人在美国工作生活，所以我选择了直接让他帮忙代拨电话的方式，这是目前最稳妥且快速的方案（通常打完电话现场就能拿到号码）。如果你没有美国联系人，可以考虑 Fiverr 代办。

> [!NOTE]
> **截至 2026-05-07 校验**：IRS 官方页面说明，如果主要经营地点在美国境外，可以通过电话 `+1 267-941-1099` 申请 EIN，时间为美国东部时间周一至周五 6:00-23:00；电话申请仅适用于 international applicants。

**官方参考**：[IRS Employer Identification Number](https://www.irs.gov/businesses/employer-identification-number)、[Instructions for Form SS-4](https://www.irs.gov/instructions/iss4)

---

## 2. 准备阶段：填写并签署 SS-4 表格
在拨打电话前，你必须先填好 **SS-4 表格**。这是申请 EIN 的正式申请表。

**下载地址**：[IRS SS-4 Form (PDF)](https://www.irs.gov/pub/irs-pdf/fss4.pdf)

### SS-4 逐行填写保姆级手册 (针对非美居民 LLC)

- **第 1 行 (Legal name of entity)**：填写 `[您的公司名称] LLC`。
- **第 2、3 行**：留空。
- **第 4a-4b 行 (Mailing address)**：填写你美国联系人（如亲友）的收信地址。
- **第 5a-5b 行 (Street address)**：填写你本人的**国内真实联系地址**（不能填美国的注册地址或虚拟地址，IRS 需要知道你的实际居住/办公地）。
- **第 6 行 (County and state)**：填写你居住所在的**城市和国家**，例如 `Beijing, China`。
- **第 7a 行 (Name of responsible party)**：填写 `[您的姓名拼音] (Member)`。
- **第 7b 行 (SSN, ITIN, or EIN)**：填写大写的 **`FOREIGN`**。
- **第 8a 行 (Is this an LLC?)**：勾选 **`Yes`**。
- **第 8b 行 (Number of LLC members)**：填写 **`1`**（单成员公司）。
- **第 8c 行 (LLC organized in the US?)**：勾选 **`Yes`**。
- **第 9a 行 (Type of entity)**：勾选 **`Other (specify)`**，并在横线上写：**`Foreign-owned U.S. disregarded entity-Form 5472`**。
- **第 9b 行 (State where incorporated)**：填写 `Wyoming`。
- **第 10 行 (Reason for applying)**：建议勾选 **`Other`**，并填写 **`Foreign-owned U.S. disregarded entity filing Form 5472`**；如果 IRS 官员追问业务用途，再说明 `Started new business / Software Development / SaaS`。
- **第 11 行 (Date business started)**：填写你公司成立的日期。
- **第 12 行 (Closing month of accounting year)**：填写 **`December`**。
- **第 13-15 行**：按实际情况填写（通常填 0 且留空）。
- **第 16-17 行**：描述主营业务，例如 **`Software Development and SaaS services`**。
- **第 18 行 (Has ever applied for EIN?)**：勾选 **`No`**。

### 授权代理人部分 (Third Party Designee)
如果你是让在美国的联系人代打电话，必须填好表格最下方的这一栏：

- **Designee's Name**：请填写你这位联系人的姓名。
- **Designee Address**：联系人的美国地址。
- **Designee's Telephone/Fax**：联系人的美国电话。
- **签名与日期**：这里由**您本人**亲笔签名（姓名拼音，后面加 Member），并写上日期。

---

## 3. 执行阶段：拨打电话

1. **打印并签名**：将填好的 PDF 打印，手动签名（不能电子签），然后扫描成 PDF 发给你的美国联系人。
2. **拨打电话**：让你在那边的联系人拨打 IRS 电话：**+1 267-941-1099**。
3. **时间窗口**：美国东部时间 (ET) 周一至周五，早上 6:00 到晚上 11:00。
4. **过程**：IRS 官员会询问 SS-4 表格上的信息。如果官员要求核对签名，联系人需要随时准备好通过传真将那份签名的 PDF 发给他们。
5. **即刻获取**：如果官员核对无误，会当场告知 EIN 号码，请务必记录。几天后你也会收到纸质的确认信。

---

## 4. 特别提醒

1. **保存副本**：IRS 官方建议你永远保留一份 SS-4 的签名副本作为记录。
2. **等待数据同步**：拿到 EIN 之后，建议等待 **3-4 个工作日** 再去开立银行账户（如 Mercury）。因为银行系统从 IRS 数据库同步最新的 EIN 信息需要一定的时间，如果同步未完成，开户申请可能会被拒绝。
3. **年度税务申报**：如果你的 LLC 是外籍个人 100% 持有的美国 disregarded entity，拿到 EIN 不代表税务事项结束。通常还需要按年提交 **Form 5472**，并附一份 **pro forma Form 1120**；建议找熟悉跨境税务的 CPA 确认你的具体申报义务。

<img src="../images/02_ein/00.png" width="350px" alt="申请 EIN 成功">

---

## 5. 下一步行动

拿到 EIN 后，你的公司已经拥有了完整的基础身份。接下来可以准备一个稳定的美国手机号，用于银行、Stripe 和 IRS 的通知与验证。

**下一章**：[3. 美国手机号申请](./3、美国手机号申请.md)
