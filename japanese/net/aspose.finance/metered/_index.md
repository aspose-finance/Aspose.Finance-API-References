---
title: "計測済み"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "メータリングキーを設定するメソッドを提供します。"
type: docs
weight: 20
url: /ja/net/aspose.finance/metered/
---
## Metered class

メータリングキーを設定するメソッドを提供します。

```csharp
public class Metered
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Metered](metered)() | このクラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [SetMeteredKey](../../aspose.finance/metered/setmeteredkey)(string, string) | 計測された公開鍵と秘密鍵を設定します |
| static [GetConsumptionCredit](../../aspose.finance/metered/getconsumptioncredit)() | 消費クレジットを取得します |
| static [GetConsumptionQuantity](../../aspose.finance/metered/getconsumptionquantity)() | 消費ファイルサイズを取得します |

### 例

この例では、計測された公開鍵と秘密鍵を設定しようとします

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

コンポーネントの jar ファイル:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 参照

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
