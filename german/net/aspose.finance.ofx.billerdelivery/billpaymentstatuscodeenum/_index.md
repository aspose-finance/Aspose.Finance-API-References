---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Bill payment status code enum."
type: docs
weight: 1440
url: /de/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Bill payment status code enum.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | Eine Zahlung wurde für diese Rechnung über einen Mechanismus initiiert, der den Status nicht über OFX meldet. Dieser Status soll anzeigen, dass der Kunde den Rechnungssteller direkt mit Bargeld oder Scheck bezahlt hat oder eine elektronische Zahlung über einen Mechanismus initiiert hat, der den Zahlungsstatus nicht über OFX meldet. |
| AUTOPAY | `1` | Der Rechnungssteller oder Dienstanbieter wird die Zahlung basierend auf einer Vorautorisierung durch den Kunden initiieren, typischerweise eine „gültig bis zur Stornierung“ Anweisung ohne festgelegtes Enddatum. In den USA wird dies häufig mittels einer wiederkehrenden vorab autorisierten ACH-Lastschrift umgesetzt, obwohl einige Rechnungssteller vorab autorisierte automatische Zahlungen per Kreditkarte anbieten. Beispiele sind monatliche Abbuchungen zur Deckung einer Hypothek, regelmäßige Zahlungen von einem Girokonto zu einer Kreditkarte und der Automatic Payment Service (APS), der von vielen Versorgungsunternehmen angeboten wird. Wie NONE kann dies der anfängliche Zahlungsstatus der Rechnung sein. |
| CANCELLED | `2` | Der Kunde hat die zuvor geplante Zahlung storniert. |
| UNPAYABLE | `3` | Keines der für diese Rechnung zulässigen Zahlungsinstrumente wird vom Zahlungsanbieter unterstützt. Dies ist für Fälle vorgesehen, in denen die Rechnung die Zahlung auf einen Teil der im Rechnungssteller‑Verzeichnis zulässigen Zahlungsinstrumente beschränkt. Dies könnte auftreten, wenn der Zahlungsanbieter oder der Rechnungssteller nach der Anmeldung und Kontoaktivierung ihre unterstützten Zahlungsinstrumenttypen geändert haben. |
| NONE | `4` | Es ist weder eine Zahlung geplant, noch wurde eine Zahlung für diese Rechnung vorgenommen. Dies kann der anfängliche Zahlungsstatus einer Rechnung sein. |
| SCHEDULED | `5` | Eine Zahlung wurde geplant, aber noch nicht für diese Rechnung verarbeitet. |
| PROCESSED | `6` | Die Zahlung wurde für diese Rechnung verarbeitet und kann nicht mehr storniert werden. |
| POSTED | `7` | Der Rechnungssteller hat die Zahlung für diese Rechnung verbucht. |

### Siehe auch

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
