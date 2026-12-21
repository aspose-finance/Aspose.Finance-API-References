---
title: "ImageRefTypeEnum"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "画像参照タイプ列挙体です。"
type: docs
weight: 2320
url: /ja/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

画像参照タイプ列挙体です。

```csharp
public enum ImageRefTypeEnum
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| OPAQUE | `0` | 画像は明示的な OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest) リクエストを介してアクセスされ、その後に画像データが続きます。 |
| URL | `1` | 画像は提供された URL を直接介してアクセスされます。画像は OFX 画像リクエストでは取得できません。クライアントは認証を提供せず、単に提供された URL に従うことが期待されています。 |
| FORMURL | `2` | 画像はエンコードされた URL を直接介してアクセスされます。画像は OFX 画像リクエストでは取得できません。クライアントがサーバーに認証情報を送信することが期待されています。 |

### 参照

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
