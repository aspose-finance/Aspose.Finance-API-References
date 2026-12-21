---
title: "Node"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "La classe Node è il tipo di dato principale per l'intero modello a oggetti Document. Rappresenta un singolo nodo nell'albero del documento."
type: docs
weight: 7460
url: /it/net/aspose.finance.xbrl.dom/node/
---
## Node class

La classe Node è il tipo di dato principale per l'intero modello a oggetti Document. Rappresenta un singolo nodo nell'albero del documento.

```csharp
public abstract class Node
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Ottiene l'URI di base assoluto di questo nodo o null se l'implementazione non è riuscita a ottenere un URI assoluto. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Ottiene i nodi figli. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Ottiene il primo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Ottiene se questo nodo ha dei figli. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Ottiene l'ultimo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Ottiene la parte locale del nome qualificato di questo nodo. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Ottiene l'URI dello spazio dei nomi di questo nodo. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Ottiene il nodo immediatamente successivo a questo nodo. Se non esiste tale nodo, restituisce null. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Ottiene il nome del nodo, a seconda del suo tipo. |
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

## Campi

| Nome | Descrizione |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Tipo di nodo commento. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Tipo di nodo documento. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Tipo di nodo di tipo documento. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Tipo di nodo elemento. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Tipo di nodo istruzione di elaborazione. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Tipo di nodo testo. |

### Vedi anche

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
