---
title: "Item"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Un item est un élément du groupe de substitution pour l'élément item XBRL. Il contient la valeur du fait simple et une référence au contexte et à l'unité pour les items numériques nécessaires à l'interprétation correcte de ce fait."
type: docs
weight: 7800
url: /fr/net/aspose.finance.xbrl/item/
---
## Item class

Un item est un élément du groupe de substitution pour l'élément item XBRL. Il contient la valeur du fait simple et une référence au contexte (et à l'unité pour les items numériques) nécessaires pour interpréter correctement ce fait.

```csharp
public class Item : Fact
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Item](item)(Concept) | Initialise une nouvelle instance de la classe [`Item`](../item). |

## Propriétés

| Nom | Description |
| --- | --- |
| [ContextRef](../../aspose.finance.xbrl/item/contextref) { get; set; } | Obtient ou définit la référence au [`Context`](../context). |
| [Decimals](../../aspose.finance.xbrl/item/decimals) { get; set; } | Obtient ou définit le décimal. |
| [Id](../../aspose.finance.xbrl/fact/id) { get; set; } | Obtient ou définit l'ID du fait. |
| [InfiniteDecimals](../../aspose.finance.xbrl/item/infinitedecimals) { get; set; } | Obtient ou définit si cet item possède une décimale infinie. |
| [InfinitePrecision](../../aspose.finance.xbrl/item/infiniteprecision) { get; set; } | Obtient ou définit si cet item possède une précision infinie. |
| [Name](../../aspose.finance.xbrl/fact/name) { get; set; } | Obtient ou définit le nom qualifié du fait. |
| [NilSpecified](../../aspose.finance.xbrl/item/nilspecified) { get; set; } | Obtient ou définit si cet item est nul. |
| [Precision](../../aspose.finance.xbrl/item/precision) { get; set; } | Obtient ou définit la précision. |
| [SchemaConcept](../../aspose.finance.xbrl/item/schemaconcept) { get; } | Obtient le concept. |
| [UnitRef](../../aspose.finance.xbrl/item/unitref) { get; set; } | Obtient ou définit la référence au [`Unit`](../unit). |
| [Value](../../aspose.finance.xbrl/item/value) { get; set; } | Obtient ou définit la valeur. |

## Méthodes

| Nom | Description |
| --- | --- |
| [IsTextBlock](../../aspose.finance.xbrl/item/istextblock)() | Vérifie si cet élément est un bloc de texte. |

### Voir aussi

* class [Fact](../fact)
* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
