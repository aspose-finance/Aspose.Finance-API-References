---
title: "ProcessingInstruction"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "De klasse vertegenwoordigt een verwerkingsinstructie die in XML wordt gebruikt als een manier om processor-specifieke informatie in de tekst van het document te behouden."
type: docs
weight: 7480
url: /nl/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

De klasse vertegenwoordigt een "processing instruction", gebruikt in XML als een manier om processor‑specifieke informatie in de tekst van het document te bewaren.

```csharp
public class ProcessingInstruction : CharacterData
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Haalt de absolute basis-URI van dit knooppunt op of null als de implementatie geen absolute URI kon verkrijgen. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Haalt de onderliggende knooppunten op. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Haalt op of stelt de tekengegevens van het knooppunt dat deze interface implementeert in. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Haalt het eerste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Haalt op of dit knooppunt onderliggende knooppunten heeft. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Haalt het laatste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Haalt het aantal 16-bit eenheden op dat beschikbaar is via data. Dit kan de waarde nul hebben, d.w.z. CharacterData-knooppunten kunnen leeg zijn. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Haalt het lokale deel van de gekwalificeerde naam van dit knooppunt op. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Haalt de namespace-URI van dit knooppunt op. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Haalt het knooppunt dat direct volgt op dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Haalt de naam van deze verwerkingsinstructie op. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Haalt het knooppunttype op. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Haalt op of stelt de waarde van dit knooppunt in, afhankelijk van het type. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Haalt het documentobject op dat aan dit knooppunt is gekoppeld. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Haalt het bovenliggende knooppunt op. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Haalt op of stelt het namespace-voorvoegsel van dit knooppunt in. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Haalt het knooppunt op dat direct voorafgaat aan dit knooppunt. Als er geen dergelijk knooppunt bestaat, retourneert dit null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Haalt op of stelt de tekstinhoud van dit knooppunt en zijn afstammelingen in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Voegt het knooppunt newChild toe aan het einde van de lijst met kinderen van dit knooppunt. |
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Voegt de tekenreeks toe aan het einde van de character data van het knooppunt. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Verwijdert een bereik van inhoud van het knooppunt. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Voegt een tekenreeks in op de opgegeven offset. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Verwijdert het kindknooppunt aangeduid door old child uit de lijst met kinderen. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Vervangt het kindknooppunt old child door new child in de lijst met kinderen, en retourneert het oude kindknooppunt. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Vervangt de tekens beginnend op de opgegeven offset door de opgegeven tekenreeks. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Haalt een bereik van gegevens uit het knooppunt. |

### Zie ook

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
