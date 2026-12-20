---
title: "ImageRefTypeEnum"
second_title: "Aspose.Finance 适用于 .NET API 参考"
description: "图像引用类型枚举。"
type: docs
weight: 2320
url: /zh/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

图像引用类型枚举。

```csharp
public enum ImageRefTypeEnum
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| OPAQUE | `0` | 图像通过显式的 OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest) 请求访问，随后将返回图像数据。 |
| URL | `1` | 图像直接通过提供的 URL 访问。图像无法通过 OFX 图像请求检索。预期客户端不会提供身份验证，只需直接访问提供的 URL。 |
| FORMURL | `2` | 图像通过已编码的 URL 直接访问。图像无法通过 OFX 图像请求检索。预期客户端会向服务器发送身份验证。 |

### 另请参见

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- 请勿编辑：由 xmldocmd 为 Aspose.Finance.dll 生成 -->
