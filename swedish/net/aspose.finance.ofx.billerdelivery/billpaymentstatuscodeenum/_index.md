---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance för .NET API-referens"
description: "Enum för fakturabetalningsstatuskod."
type: docs
weight: 1440
url: /sv/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Enum för fakturabetalningsstatuskod.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | En betalning har initierats för denna faktura via en mekanism som inte rapporterar status via OFX. Denna status är avsedd att indikera att kunden har betalat fakturautgivarens direkt med kontanter eller en check, eller har initierat en elektronisk betalning genom en mekanism som inte rapporterar betalningsstatus via OFX. |
| AUTOPAY | `1` | Fakturautgivaren eller tjänsteleverantören kommer att initiera betalningen baserat på en förhandsauktorisation från kunden, vanligtvis en ”giltig tills den annulleras” instruktion utan ett bestämt slutdatum. I USA implementeras detta ofta med en återkommande förhandsauktoriserad ACH-debet, även om vissa fakturautgivare erbjuder förhandsauktoriserad automatisk betalning via kreditkort. Exempel inkluderar månatliga avdrag för att täcka ett hypotekslån, regelbundna betalningar från ett lönekonto till ett kreditkort, och Automatic Payment Service (APS) som erbjuds av många elbolag. Liksom NONE kan detta vara den initiala betalningsstatusen för fakturan. |
| CANCELLED | `2` | Kunden avbröt den betalning som tidigare schemalagts. |
| UNPAYABLE | `3` | Ingen av de betalningsinstrument som är tillåtna för denna faktura stöds av betalningsleverantören. Detta är avsett att användas när fakturan begränsar betalning till en delmängd av de betalningsinstrument som är tillåtna i fakturautgivarens katalogpost. Detta kan inträffa om betalningsleverantören eller fakturautgivaren ändrade sina stödde betalningsinstrumenttyper efter registrering och kontaktivering. |
| NONE | `4` | Det finns varken en schemalagd betalning eller så har ingen betalning gjorts mot denna faktura. Detta kan vara den initiala betalningsstatusen för en faktura. |
| SCHEDULED | `5` | En betalning har schemalagts, men har ännu inte behandlats mot denna faktura. |
| PROCESSED | `6` | Betalningen har behandlats mot denna faktura och kan inte längre avbrytas. |
| POSTED | `7` | Fakturautgivaren har bokfört betalningen mot denna faktura. |

### Se även

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
