---
title: "HTMLInputElement"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "La classe rappresenta un controllo di modulo. A seconda dell'ambiente in cui la pagina viene visualizzata, la proprietà value può essere di sola lettura per il tipo di input di caricamento file. Per il tipo di input password, il valore effettivo restituito può essere mascherato per impedire un uso non autorizzato. Vedi la definizione dell'elemento INPUT in HTML 4.01."
type: docs
weight: 6980
url: /it/net/aspose.finance.xbrl.dom.html/htmlinputelement/
---
## HTMLInputElement class

La classe rappresenta un controllo di modulo. A seconda dell'ambiente in cui la pagina viene visualizzata, la proprietà value può essere di sola lettura per il tipo di input di caricamento file. Per il tipo di input "password", il valore effettivo restituito può essere mascherato per prevenire usi non autorizzati. Vedi la definizione dell'elemento INPUT in HTML 4.01.

```csharp
public class HTMLInputElement : HTMLElement
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Ottiene gli attributi dell'elemento. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Ottiene l'URI di base assoluto di questo nodo o null se l'implementazione non è riuscita a ottenere un URI assoluto. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Ottiene gli elementi figli dell'elemento. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Ottiene i nodi figli. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Ottiene o imposta l'attributo class dell'elemento. Questo attributo è stato rinominato a causa di conflitti con la parola chiave "class" esposta da molti linguaggi. Vedi la definizione dell'attributo class in HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Ottiene o imposta la direzione di base del testo neutro dal punto di vista della direzione e la direzionalità delle tabelle. Vedi la definizione dell'attributo dir in HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Ottiene il primo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Ottiene se questo nodo ha dei figli. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Ottiene o imposta l'identificatore dell'elemento. Vedi la definizione dell'attributo id in HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Ottiene o imposta il codice lingua definito in RFC 1766. Vedi la definizione dell'attributo lang in HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Ottiene l'ultimo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Ottiene il nome locale dell'elemento. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Ottiene l'URI dello spazio dei nomi dell'elemento. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Ottiene il nodo immediatamente successivo a questo nodo. Se non esiste tale nodo, restituisce null. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Ottiene il nome del nodo dell'elemento. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Ottiene il tipo di nodo. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Ottiene o imposta il valore di questo nodo, a seconda del suo tipo. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Ottiene l'oggetto documento associato a questo nodo. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Ottiene l'elemento genitore dell'elemento. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Ottiene il nodo genitore. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Ottiene il prefisso dell'elemento. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Ottiene il nodo immediatamente precedente a questo nodo. Se non esiste un tale nodo, restituisce null. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Ottiene il contenuto testuale dell'elemento. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Ottiene o imposta il titolo descrittivo dell'elemento. Vedi la definizione dell'attributo title in HTML 4.01. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Aggiunge il nodo newChild alla fine dell'elenco dei figli di questo nodo. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Ottiene il valore di un attributo per nome. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Ottiene il valore di un attributo per nome locale e URI dello spazio dei nomi. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Restituisce true quando un attributo con un determinato nome è specificato su questo elemento o ha un valore predefinito, false altrimenti. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Restituisce true quando un attributo con un determinato nome locale e URI dello spazio dei nomi è specificato su questo elemento o ha un valore predefinito, false altrimenti. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Rimuove un attributo per nome. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Rimuove un attributo per nome locale e URI dello spazio dei nomi. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Rimuove il nodo figlio indicato da old child dall'elenco dei figli. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Sostituisce il nodo figlio old child con new child nell'elenco dei figli e restituisce il nodo figlio old child. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Aggiunge un nuovo attributo. Se un attributo con quel nome è già presente nell'elemento, il suo valore viene modificato per corrispondere al valore del parametro value. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Aggiunge un nuovo attributo. Se un attributo con lo stesso nome locale e URI dello spazio dei nomi è già presente sull'elemento, il suo prefisso viene modificato per corrispondere alla parte prefisso di qualifiedName, e il suo valore viene modificato per corrispondere al parametro value. |

### Vedi anche

* class [HTMLElement](../htmlelement)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
