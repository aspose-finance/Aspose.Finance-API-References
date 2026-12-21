---
title: "ImageRefTypeEnum"
second_title: "Aspose.Finance для .NET справочник API"
description: "Перечисление типа ссылки на изображение."
type: docs
weight: 2320
url: /ru/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Перечисление типа ссылки на изображение.

```csharp
public enum ImageRefTypeEnum
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| OPAQUE | `0` | Изображение доступно через явный запрос OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest), после которого следуют данные изображения. |
| URL | `1` | Изображение доступно напрямую по указанному URL. Изображение нельзя получить через запрос OFX изображения. Ожидается, что клиент не будет предоставлять аутентификацию и просто перейдет по указанному URL. |
| FORMURL | `2` | Изображение доступно напрямую по закодированному URL. Изображение нельзя получить через запрос OFX изображения. Ожидается, что клиент отправит аутентификацию на сервер. |

### См. также

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
