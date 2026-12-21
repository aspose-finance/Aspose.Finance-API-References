---
title: "Измеряемый"
second_title: "Aspose.Finance для .NET справочник API"
description: "Предоставляет методы установки измеряемого ключа."
type: docs
weight: 20
url: /ru/net/aspose.finance/metered/
---
## Metered class

Предоставляет методы установки измеряемого ключа.

```csharp
public class Metered
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metered](metered)() | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [SetMeteredKey](../../aspose.finance/metered/setmeteredkey)(string, string) | Устанавливает измеряемый публичный и приватный ключ |
| static [GetConsumptionCredit](../../aspose.finance/metered/getconsumptioncredit)() | Получает кредит потребления |
| static [GetConsumptionQuantity](../../aspose.finance/metered/getconsumptionquantity)() | Получает размер файла потребления |

### Примеры

В этом примере будет предпринята попытка установить измеряемый публичный и приватный ключ

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

файл jar компонента:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### См. также

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
