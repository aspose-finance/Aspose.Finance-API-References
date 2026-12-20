---
title: "Document"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Le Document représente l'intégralité du document xbrl en ligne. Conceptuellement, il constitue la racine de l'arbre du document et fournit l'accès principal aux données du document."
type: docs
weight: 6690
url: /fr/net/aspose.finance.xbrl.dom/document/
---
## Document class

Le Document représente l'intégralité du document xbrl en ligne. Conceptuellement, il constitue la racine de l'arbre du document et fournit l'accès principal aux données du document.

```csharp
public class Document : Node
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Document](document)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtient l'URI de base absolue de ce nœud ou null si l'implémentation n'a pas pu obtenir une URI absolue. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Obtient le codage du document. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Obtient les éléments enfants. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtient les nœuds enfants. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Obtient le type de contenu du document. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Il s'agit d'un attribut de commodité qui permet un accès direct au nœud enfant qui est l'élément du document. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Obtient l'URI du document. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtient le premier enfant de ce nœud. S'il n'existe pas, cela renvoie null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtient si ce nœud a des enfants. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtient le dernier enfant de ce nœud. S'il n'existe pas, cela renvoie null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Obtient la partie locale du nom qualifié de ce nœud. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Obtient l'URI de l'espace de noms de ce nœud. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtient le nœud immédiatement suivant ce nœud. S'il n'existe pas, cela renvoie null. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Obtient le nom du nœud du document. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Obtient le type du nœud. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Obtient ou définit la valeur de ce nœud, selon son type. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Obtient l'objet document associé à ce nœud. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Obtient le nœud parent. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Obtient ou définit le préfixe d'espace de noms de ce nœud. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Obtient le nœud immédiatement précédant ce nœud. S'il n'existe pas de tel nœud, cela renvoie null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Obtient ou définit le contenu texte de ce nœud et de ses descendants. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Ajoute le nœud newChild à la fin de la liste des enfants de ce nœud. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Supprime le nœud enfant indiqué par old child de la liste des enfants. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Remplace le nœud enfant old child par new child dans la liste des enfants, et renvoie le nœud enfant old child. |

### Voir aussi

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
