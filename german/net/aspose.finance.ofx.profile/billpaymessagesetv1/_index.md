---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Version 1 des Nachrichtensatzes für die Rechnungszahlung."
type: docs
weight: 4420
url: /de/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Version 1 des Nachrichtensatzes für die Rechnungszahlung.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Initialisiert eine neue Instanz der Klasse [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Liest oder setzt, ob der Zahlungsanbieter Informationen zum Rechnungsvorlage-Kontext in Zahlungsoperationen unterstützt. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Liest oder setzt, ob der Benutzer Zahlungsempfänger hinzufügen kann. Wenn false, ist der Benutzer auf Zahlungsempfänger beschränkt, die vom Zahlungssystem zur Zahlungsempfänger-Liste des Benutzers hinzugefügt wurden. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Liest oder setzt, ob Änderungen an Modellen zulässig sind. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Liest oder setzt, ob Änderungen an Zahlungen zulässig sind. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Liest oder setzt den Versatz zum Auszahlungsdatum. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Liest oder setzt die Standardanzahl von Tagen für die Zahlung per Scheck (außer per Überweisung). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Liest oder setzt, ob die Angabe eines anderen Betrags für die erste von einem Modell erzeugte Zahlung unterstützt wird |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Liest oder setzt, ob die Angabe eines anderen Betrags für die letzte von einem Modell erzeugte Zahlung unterstützt wird |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Liest oder setzt, ob die !:ExtendedPayment-Geschäftszahlung unterstützt wird. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Liest oder legt fest das [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Liest oder setzt das Modellfenster; die Anzahl der Tage, bevor eine wiederkehrende Transaktion zur Verarbeitung geplant ist, an denen sie im System instanziiert wird. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Liest oder setzt, ob Zahlungen an Zahlungsempfänger, die über die Rechnungsadresse identifiziert werden, unterstützt werden, das heißt, das [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Liest oder setzt, ob Zahlungen an Zahlungsempfänger, die über eine vom Server bereitgestellte Zahlungsempfänger-ID identifiziert werden, unterstützt werden. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Liest oder setzt, ob Zahlungen an Zahlungsempfänger, die über das Zielkonto identifiziert werden |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Liest oder setzt die Anzahl der Tage, nach denen eine Transaktion verarbeitet wurde, in denen sie für Statusabfragen zugänglich ist. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Liest oder setzt die Wochentage, an denen keine Verarbeitung erfolgt. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Liest oder setzt die Tageszeit, zu der die Verarbeitung des Tages endet. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Wenn true, unterstützt der Server die Kommunikation von serverseitig initiierten Zahlungsstatusänderungen mittels der !:PaymentModResponse-Nachricht. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Liest oder setzt die Anzahl der Tage vor dem Verarbeitungsdatum, an denen Mittel für die Zahlung per Überweisung abgebucht werden. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Liest oder setzt die Standardanzahl von Tagen für die Zahlung per Überweisung. |

### Siehe auch

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
