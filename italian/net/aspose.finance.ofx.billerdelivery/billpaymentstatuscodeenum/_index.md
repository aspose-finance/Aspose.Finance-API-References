---
title: "BillPaymentStatusCodeEnum"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Enum dei codici di stato del pagamento della fattura."
type: docs
weight: 1440
url: /it/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Enum dei codici di stato del pagamento della fattura.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | È stato avviato un pagamento per questa fattura tramite un meccanismo che non riporta lo stato tramite OFX. Questo stato è inteso a indicare che il cliente ha pagato il fornitore direttamente in contanti o con un assegno, o ha avviato un pagamento elettronico tramite un meccanismo che non riporta lo stato del pagamento attraverso OFX. |
| AUTOPAY | `1` | Il fornitore o il provider di servizi avvierà il pagamento basandosi su una pre‑autorizzazione da parte del cliente, tipicamente un'istruzione “valida fino alla cancellazione” senza data di fine definita. Negli Stati Uniti ciò è spesso implementato tramite un addebito ACH ricorrente pre‑autorizzato, sebbene alcuni fornitori offrano pagamenti automatici preautorizzati tramite carta di credito. Esempi includono detrazioni mensili per coprire un mutuo, pagamenti regolari da un conto corrente a una carta di credito e il Servizio di Pagamento Automatico (APS) offerto da molte utility. Come NONE, questo può essere lo stato di pagamento iniziale della fattura. |
| CANCELLED | `2` | Il cliente ha annullato il pagamento precedentemente programmato. |
| UNPAYABLE | `3` | Nessuno degli strumenti di pagamento consentiti per questa fattura è supportato dal fornitore di pagamento. Questo è destinato a essere utilizzato quando la fattura limita il pagamento a un sottoinsieme degli strumenti di pagamento consentiti nella voce della directory del fornitore. Ciò potrebbe verificarsi se il fornitore di pagamento o il fornitore ha modificato i tipi di strumenti di pagamento supportati dopo l'iscrizione e l'attivazione dell'account. |
| NONE | `4` | Non è programmato alcun pagamento, né ne è stato effettuato uno per questa fattura. Questo può essere lo stato di pagamento iniziale di una fattura. |
| SCHEDULED | `5` | È stato programmato un pagamento, ma non è ancora stato elaborato per questa fattura. |
| PROCESSED | `6` | Il pagamento è stato elaborato per questa fattura e non può più essere annullato. |
| POSTED | `7` | Il fornitore ha registrato il pagamento per questa fattura. |

### Vedi anche

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
