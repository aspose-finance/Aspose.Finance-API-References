---
title: "Document"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Il Documento rappresenta l'intero documento xbrl inline. Concettualmente è la radice dell'albero del documento e fornisce l'accesso principale ai dati del documento."
type: docs
weight: 6690
url: /it/net/aspose.finance.xbrl.dom/document/
---
## Document class

Il Document rappresenta l'intero documento xbrl inline. Concettualmente, è la radice dell'albero del documento e fornisce l'accesso principale ai dati del documento.

```csharp
public class Document : Node
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Document](document)() | Il costruttore predefinito. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Ottiene l'URI di base assoluto di questo nodo o null se l'implementazione non è riuscita a ottenere un URI assoluto. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Ottiene la codifica del documento. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Ottiene gli elementi figlio. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Ottiene i nodi figli. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Ottiene il tipo di contenuto del documento. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Questo è un attributo di convenienza che consente l'accesso diretto al nodo figlio che è l'elemento documento del documento. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Ottiene l'URI del documento. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Ottiene il primo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Ottiene se questo nodo ha dei figli. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Ottiene l'ultimo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Ottiene la parte locale del nome qualificato di questo nodo. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Ottiene l'URI dello spazio dei nomi di questo nodo. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Ottiene il nodo immediatamente successivo a questo nodo. Se non esiste tale nodo, restituisce null. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Ottiene il nome del nodo del documento. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Ottiene il tipo di nodo. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Ottiene o imposta il valore di questo nodo, a seconda del suo tipo. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Ottiene l'oggetto documento associato a questo nodo. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Ottiene il nodo genitore. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Ottiene o imposta il prefisso dello spazio dei nomi di questo nodo. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Ottiene il nodo immediatamente precedente a questo nodo. Se non esiste un tale nodo, restituisce null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Ottiene o imposta il contenuto testuale di questo nodo e dei suoi discendenti. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Aggiunge il nodo newChild alla fine dell'elenco dei figli di questo nodo. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Rimuove il nodo figlio indicato da old child dall'elenco dei figli. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Sostituisce il nodo figlio old child con new child nell'elenco dei figli e restituisce il nodo figlio old child. |

### Vedi anche

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
