---
title: "SignonInfo"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс информации о входе."
type: docs
weight: 4790
url: /ru/net/aspose.finance.ofx.profile/signoninfo/
---
## SignonInfo class

Класс информации о входе.

```csharp
public class SignonInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SignonInfo](signoninfo)() | Инициализирует новый экземпляр класса [`SignonInfo`](../signoninfo). |

## Свойства

| Имя | Описание |
| --- | --- |
| [AccessTokenRequire](../../aspose.finance.ofx.profile/signoninfo/accesstokenrequire) { get; set; } | Получает или задает, требуется ли серверу ACCESSTOKEN для всех запросов, кроме профиля. |
| [AuthTokenFirst](../../aspose.finance.ofx.profile/signoninfo/authtokenfirst) { get; set; } | Получает или задает, требуется ли серверу, чтобы клиенты отправляли AUTHTOKEN в рамках первого входа. |
| [AuthTokenInfoUrl](../../aspose.finance.ofx.profile/signoninfo/authtokeninfourl) { get; set; } | Получает или задает URL, где информация AUTHTOKEN предоставляется учреждением, эксплуатирующим сервер OFX. |
| [AuthTokenLabel](../../aspose.finance.ofx.profile/signoninfo/authtokenlabel) { get; set; } | Получает или задает текстовую метку для AUTHTOKEN. |
| [CaseSensitive](../../aspose.finance.ofx.profile/signoninfo/casesensitive) { get; set; } | Получает или задает, чувствителен ли пароль к регистру. |
| [ChangePinFirst](../../aspose.finance.ofx.profile/signoninfo/changepinfirst) { get; set; } | Получает или задает, требуется ли серверу, чтобы клиенты изменили пароль пользователя в рамках первого входа. |
| [CharType](../../aspose.finance.ofx.profile/signoninfo/chartype) { get; set; } | Получает или задает тип символов, разрешённых в пароле. |
| [ClientuidRequire](../../aspose.finance.ofx.profile/signoninfo/clientuidrequire) { get; set; } | Получает или задает, требуется ли CLIENTUID. |
| [Max](../../aspose.finance.ofx.profile/signoninfo/max) { get; set; } | Получает или задает максимальное количество символов пароля |
| [MFAChallengeFirst](../../aspose.finance.ofx.profile/signoninfo/mfachallengefirst) { get; set; } | Получает или задает, требуется ли клиенту отправлять MFACHALLENGERQ в рамках первого входа, до отправки любых других запросов. |
| [MFAChallengeSupport](../../aspose.finance.ofx.profile/signoninfo/mfachallengesupport) { get; set; } | Получает или задает, поддерживает ли сервер функциональность MFACHALLENGE. |
| [Min](../../aspose.finance.ofx.profile/signoninfo/min) { get; set; } | Получает или задает минимальное количество символов пароля. |
| [Pinch](../../aspose.finance.ofx.profile/signoninfo/pinch) { get; set; } | Получает или задает, поддерживает ли сервер запросы на изменение PIN. |
| [SignonRealm](../../aspose.finance.ofx.profile/signoninfo/signonrealm) { get; set; } | Получает или задает идентификатор этой области. |
| [Spaces](../../aspose.finance.ofx.profile/signoninfo/spaces) { get; set; } | Получает или задает, разрешены ли пробелы помимо указанных символов. |
| [Special](../../aspose.finance.ofx.profile/signoninfo/special) { get; set; } | Получает или задает, разрешены ли специальные символы помимо указанных символов. |
| [UserCredential1Label](../../aspose.finance.ofx.profile/signoninfo/usercredential1label) { get; set; } | Получает или задает текстовый запрос для учётных данных пользователя. Если он присутствует, требуется третье учётное данные (USERCRED1) в дополнение к USERID и USERPASS. |
| [UserCredential2Label](../../aspose.finance.ofx.profile/signoninfo/usercredential2label) { get; set; } | Получает или задает текстовый запрос для учётных данных пользователя. Если он присутствует, требуется четвёртое учётное данные (USERCRED2) в дополнение к USERID, USERPASS и USERCRED1. Если присутствует, также должно быть указано UserCredential1Label. |

### См. также

* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
