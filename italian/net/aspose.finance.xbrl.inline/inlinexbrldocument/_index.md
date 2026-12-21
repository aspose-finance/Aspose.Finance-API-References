---
title: "InlineXbrlDocument"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Un documento XBRL inline."
type: docs
weight: 7790
url: /it/net/aspose.finance.xbrl.inline/inlinexbrldocument/
---
## InlineXbrlDocument class

Un documento XBRL inline.

```csharp
public class InlineXbrlDocument : Document
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [InlineXbrlDocument](inlinexbrldocument#constructor)(string) | Inizializza una nuova istanza della classe [`InlineXbrlDocument`](../inlinexbrldocument) e apre un file. |
| [InlineXbrlDocument](inlinexbrldocument#constructor_1)(string, LoadOptions) | Inizializza una nuova istanza della classe [`InlineXbrlDocument`](../inlinexbrldocument) e apre un file. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/arcrolereferences) { get; } | Restituisce la raccolta di [`ArcroleReference`](../../aspose.finance.xbrl/arcrolereference) nel documento XBRL inline. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Ottiene l'URI di base assoluto di questo nodo o null se l'implementazione non è riuscita a ottenere un URI assoluto. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Ottiene la codifica del documento. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Ottiene gli elementi figlio. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Ottiene i nodi figli. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Ottiene il tipo di contenuto del documento. |
| [Contexts](../../aspose.finance.xbrl.inline/inlinexbrldocument/contexts) { get; } | Restituisce la raccolta di [`Context`](../../aspose.finance.xbrl/context) nel documento XBRL inline. |
| [Continuations](../../aspose.finance.xbrl.inline/inlinexbrldocument/continuations) { get; } | Restituisce la raccolta di [`InlineContinuation`](../inlinecontinuation) nel documento XBRL inline. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Questo è un attributo di convenienza che consente l'accesso diretto al nodo figlio che è l'elemento documento del documento. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Ottiene l'URI del documento. |
| [Facts](../../aspose.finance.xbrl.inline/inlinexbrldocument/facts) { get; } | Restituisce la raccolta di [`InlineFact`](../inlinefact) nel documento XBRL inline. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Ottiene il primo figlio di questo nodo. Se non esiste tale nodo, restituisce null. |
| [Footnotes](../../aspose.finance.xbrl.inline/inlinexbrldocument/footnotes) { get; } | Restituisce la raccolta di [`InlineFootnote`](../inlinefootnote) nel documento XBRL inline. |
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
| [References](../../aspose.finance.xbrl.inline/inlinexbrldocument/references) { get; } | Restituisce il [`InlineReferences`](../inlinereferences) nel documento XBRL inline. |
| [Relationships](../../aspose.finance.xbrl.inline/inlinexbrldocument/relationships) { get; } | Restituisce la raccolta di [`InlineRelationship`](../inlinerelationship) nel documento XBRL inline. |
| [RoleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/rolereferences) { get; } | Restituisce la raccolta di [`RoleReference`](../../aspose.finance.xbrl/rolereference) nel documento XBRL inline. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Ottiene o imposta il contenuto testuale di questo nodo e dei suoi discendenti. |
| [Units](../../aspose.finance.xbrl.inline/inlinexbrldocument/units) { get; } | Restituisce la raccolta di [`Unit`](../../aspose.finance.xbrl/unit) nel documento XBRL inline. |
| [ValidationErrors](../../aspose.finance.xbrl.inline/inlinexbrldocument/validationerrors) { get; set; } | Restituisce la raccolta di [`ValidationError`](../../aspose.finance.xbrl.validator/validationerror) nel documento XBRL inline. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Aggiunge il nodo newChild alla fine dell'elenco dei figli di questo nodo. |
| [CreateHtmlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createhtmlelement)(string, string) | Crea un elemento Html. |
| [CreateInlineXbrlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createinlinexbrlelement)(string, string) | Crea un elemento xbrl inline. |
| [CreateXbrlInstanceElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrlinstanceelement)(string, string) | Crea un elemento di istanza xbrl. |
| [CreateXbrlLinkbaseElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrllinkbaseelement)(string, string) | Crea un elemento linkbase xbrl. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl)() | Esporta in un oggetto XbrlDocument. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_1)(Stream) | Esporta in uno stream xbrl. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_2)(string) | Esporta in un file xbrl. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getarcroletypebyuri)(string) | Restituisce l'ArcroleType che ha l'uri specificato. |
| [GetConceptById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyid)(string) | Restituisce il contesto che ha l'id specificato. |
| [GetConceptByLoc](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyloc)(Loc) | Ottiene il concetto tramite il localizzatore. |
| [GetConceptByName](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyname)(string) | Ottiene il concetto che ha il nome specificato. |
| [GetContextById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontextbyid)(string) | Restituisce il contesto che ha l'id specificato. |
| [GetContinuationChainByContinuationReference](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontinuationchainbycontinuationreference)(string) | Ottiene la catena di continuazione secondo il riferimento di continuazione. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getroletypebyuri)(string) | Ottiene il RoleType che ha l'uri specificato. |
| [GetUnitById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getunitbyid)(string) | Ottiene l'unità che ha l'id specificato. |
| [IsValid](../../aspose.finance.xbrl.inline/inlinexbrldocument/isvalid)() | Verifica se questo documento XBRL inlince è valido. |
| [RefreshInlineXbrlObjects](../../aspose.finance.xbrl.inline/inlinexbrldocument/refreshinlinexbrlobjects)() | Se si aggiungono, aggiornano o rimuovono elementi Inline Xbrl nell'albero DOM, questo metodo dovrebbe essere chiamato per aggiornare gli oggetti inline xbrl. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Rimuove il nodo figlio indicato da old child dall'elenco dei figli. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Sostituisce il nodo figlio old child con new child nell'elenco dei figli e restituisce il nodo figlio old child. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save)(Stream) | Crea e salva il file inline xbrl nello stream. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_2)(string) | Crea e salva il file inline xbrl sul disco. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_1)(Stream, SaveOptions) | Crea e salva il file inline xbrl nello stream. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_3)(string, SaveOptions) | Crea e salva il file inline xbrl sul disco. |
| [Validate](../../aspose.finance.xbrl.inline/inlinexbrldocument/validate)() | Convalida questo documento inline XBRL. |

### Vedi anche

* class [Document](../../aspose.finance.xbrl.dom/document)
* namespace [Aspose.Finance.Xbrl.Inline](../../aspose.finance.xbrl.inline)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
