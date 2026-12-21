---
title: "Item"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Un item è un elemento nel gruppo di sostituzione per l'elemento item XBRL. Contiene il valore del fatto semplice e un riferimento al contesto e all'unità per gli item numerici necessari per interpretare correttamente tale fatto."
type: docs
weight: 7800
url: /it/net/aspose.finance.xbrl/item/
---
## Item class

Un item è un elemento nel gruppo di sostituzione per l'elemento item XBRL. Contiene il valore del fatto semplice e un riferimento al contesto (e all'unità per gli item numerici) necessario per interpretare correttamente quel fatto.

```csharp
public class Item : Fact
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Item](item)(Concept) | Inizializza una nuova istanza della classe [`Item`](../item). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [ContextRef](../../aspose.finance.xbrl/item/contextref) { get; set; } | Ottiene o imposta il riferimento al [`Context`](../context). |
| [Decimals](../../aspose.finance.xbrl/item/decimals) { get; set; } | Ottiene o imposta il decimale. |
| [Id](../../aspose.finance.xbrl/fact/id) { get; set; } | Ottiene o imposta l'id del fatto. |
| [InfiniteDecimals](../../aspose.finance.xbrl/item/infinitedecimals) { get; set; } | Ottiene o imposta se questo item ha un decimale infinito. |
| [InfinitePrecision](../../aspose.finance.xbrl/item/infiniteprecision) { get; set; } | Ottiene o imposta se questo item ha una precisione infinita. |
| [Name](../../aspose.finance.xbrl/fact/name) { get; set; } | Ottiene o imposta il nome qualificato del fatto. |
| [NilSpecified](../../aspose.finance.xbrl/item/nilspecified) { get; set; } | Ottiene o imposta se questo item è nullo. |
| [Precision](../../aspose.finance.xbrl/item/precision) { get; set; } | Ottiene o imposta la precisione. |
| [SchemaConcept](../../aspose.finance.xbrl/item/schemaconcept) { get; } | Ottiene il concetto. |
| [UnitRef](../../aspose.finance.xbrl/item/unitref) { get; set; } | Ottiene o imposta il riferimento a [`Unit`](../unit). |
| [Value](../../aspose.finance.xbrl/item/value) { get; set; } | Ottiene o imposta il valore. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [IsTextBlock](../../aspose.finance.xbrl/item/istextblock)() | Verifica se questo elemento è un blocco di testo. |

### Vedi anche

* class [Fact](../fact)
* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
