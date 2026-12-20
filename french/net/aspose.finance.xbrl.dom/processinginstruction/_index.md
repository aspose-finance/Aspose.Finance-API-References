---
title: "ProcessingInstruction"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "La classe représente une instruction de traitement utilisée dans XML afin de conserver des informations spécifiques au processeur dans le texte du document."
type: docs
weight: 7480
url: /fr/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

La classe représente une « instruction de traitement », utilisée en XML comme moyen de conserver des informations spécifiques au processeur dans le texte du document.

```csharp
public class ProcessingInstruction : CharacterData
```

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtient l'URI de base absolue de ce nœud ou null si l'implémentation n'a pas pu obtenir une URI absolue. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtient les nœuds enfants. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Obtient ou définit les données de caractères du nœud qui implémente cette interface. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtient le premier enfant de ce nœud. S'il n'existe pas, cela renvoie null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtient si ce nœud a des enfants. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtient le dernier enfant de ce nœud. S'il n'existe pas, cela renvoie null. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Obtient le nombre d'unités de 16 bits disponibles via les données. Cela peut être zéro, c'est‑à‑dire que les nœuds CharacterData peuvent être vides. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Obtient la partie locale du nom qualifié de ce nœud. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Obtient l'URI de l'espace de noms de ce nœud. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtient le nœud immédiatement suivant ce nœud. S'il n'existe pas, cela renvoie null. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Obtient le nom de cette instruction de traitement. |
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
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Ajoute la chaîne à la fin des données de caractères du nœud. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Supprime une plage de contenu du nœud. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Insère une chaîne à l'offset spécifié. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Supprime le nœud enfant indiqué par old child de la liste des enfants. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Remplace le nœud enfant old child par new child dans la liste des enfants, et renvoie le nœud enfant old child. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Remplace les caractères à partir de l'offset spécifié par la chaîne spécifiée. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Extrait une plage de données du nœud. |

### Voir aussi

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
