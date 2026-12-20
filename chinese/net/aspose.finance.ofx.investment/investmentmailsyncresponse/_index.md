---
title: "InvestmentMailSyncResponse"
second_title: "Aspose.Finance 适用于 .NET API 参考"
description: "Investment email Synchronization response 类。"
type: docs
weight: 3010
url: /zh/net/aspose.finance.ofx.investment/investmentmailsyncresponse/
---
## InvestmentMailSyncResponse class

Investment email Synchronization response 类。

```csharp
public class InvestmentMailSyncResponse : AbstractSyncResponse
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [InvestmentMailSyncResponse](investmentmailsyncresponse)() | 初始化 [`InvestmentMailSyncResponse`](../investmentmailsyncresponse) 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [InvestmentAccountFrom](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentaccountfrom) { get; set; } | 获取或设置 [`InvestmentAccount`](../../aspose.finance.ofx/investmentaccount) 的来源。 |
| [InvestmentMailTransactionResponses](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentmailtransactionresponses) { get; set; } | 获取或设置 [`InvestmentMailTransactionResponse`](../investmentmailtransactionresponse) 的集合。 |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 如果同步请求中的令牌早于服务器历史表中的最早条目，则为是。在这种情况下，某些响应已丢失。如果同步请求中的令牌晚于或等于服务器历史表中的令牌，则为否。 |
| [OfxExtension](../../aspose.finance.ofx.investment/investmentmailsyncresponse/ofxextension) { get; set; } | 获取或设置 [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype)。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 获取或设置新的同步令牌。 |

### 另请参见

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- 请勿编辑：由 xmldocmd 为 Aspose.Finance.dll 生成 -->
