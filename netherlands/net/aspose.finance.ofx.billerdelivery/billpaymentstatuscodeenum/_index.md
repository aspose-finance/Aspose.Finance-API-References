---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Factuurbetalingsstatuscode enum."
type: docs
weight: 1440
url: /nl/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Factuurbetalingsstatuscode enum.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Values

| Naam | Value | Beschrijving |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | Een betaling is geïnitieerd voor deze factuur via een mechanisme dat de status niet rapporteert via OFX. Deze status is bedoeld om aan te geven dat de klant de factuurdirect heeft betaald met contant geld of een cheque, of dat een elektronische betaling is gestart via een mechanisme dat de betalingsstatus niet via OFX rapporteert. |
| AUTOPAY | `1` | De facturist of serviceprovider zal de betaling initiëren op basis van een pre‑autorisatie door de klant, doorgaans een “goed tot annulering” instructie zonder einddatum. In de VS wordt dit vaak geïmplementeerd met een terugkerende vooraf geautoriseerde ACH‑incasso, hoewel sommige facturisten vooraf geautoriseerde automatische betalingen via creditcard aanbieden. Voorbeelden zijn maandelijkse afschrijvingen om een hypotheek te dekken, reguliere betalingen van een betaalrekening naar een creditcard, en de Automatic Payment Service (APS) die door veel nutsbedrijven wordt aangeboden. Net als NONE kan dit de initiële betalingsstatus van de factuur zijn. |
| CANCELLED | `2` | De klant heeft de eerder geplande betaling geannuleerd. |
| UNPAYABLE | `3` | Geen van de voor deze factuur toegestane betaalinstrumenten wordt ondersteund door de betalingsprovider. Dit is bedoeld voor situaties waarin de factuur de betaling beperkt tot een subset van de betaalinstrumenten die zijn toegestaan in de facturistdirectory. Dit kan zich voordoen als de betalingsprovider of de facturist hun ondersteunde betaalinstrumenttypen heeft gewijzigd na inschrijving en activering van het account. |
| NONE | `4` | Er is geen betaling gepland, noch is er een betaling gedaan op deze factuur. Dit kan de initiële betalingsstatus van een factuur zijn. |
| SCHEDULED | `5` | Er is een betaling gepland, maar nog niet verwerkt voor deze factuur. |
| PROCESSED | `6` | De betaling is verwerkt voor deze factuur en kan niet meer worden geannuleerd. |
| POSTED | `7` | De facturist heeft de betaling op deze factuur geboekt. |

### Zie ook

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
