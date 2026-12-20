---
title: "HTMLInputElement"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "La classe représente un contrôle de formulaire. Selon l'environnement dans lequel la page est affichée, la propriété value peut être en lecture seule pour le type d'entrée de téléchargement de fichier. Pour le type d'entrée de mot de passe, la valeur réelle renvoyée peut être masquée afin d'empêcher une utilisation non autorisée. Voir la définition de l'élément INPUT dans HTML 4.01."
type: docs
weight: 6980
url: /fr/net/aspose.finance.xbrl.dom.html/htmlinputelement/
---
## HTMLInputElement class

La classe représente un contrôle de formulaire. Selon l'environnement dans lequel la page est affichée, la propriété value peut être en lecture seule pour le type d'entrée de téléchargement de fichier. Pour le type d'entrée "password", la valeur réelle renvoyée peut être masquée afin d'empêcher une utilisation non autorisée. Voir la définition de l'élément INPUT dans HTML 4.01.

```csharp
public class HTMLInputElement : HTMLElement
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Obtient les attributs de l'élément. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtient l'URI de base absolue de ce nœud ou null si l'implémentation n'a pas pu obtenir une URI absolue. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Obtient les éléments enfants de l'élément. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtient les nœuds enfants. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Obtient ou définit l'attribut class de l'élément. Cet attribut a été renommé en raison de conflits avec le mot-clé "class" exposé par de nombreux langages. Voir la définition de l'attribut class dans HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Obtient ou définit la direction de base du texte neutre directionnellement et la directionnalité des tableaux. Voir la définition de l'attribut dir dans HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtient le premier enfant de ce nœud. S'il n'existe pas, cela renvoie null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtient si ce nœud a des enfants. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Obtient ou définit l'identifiant de l'élément. Voir la définition de l'attribut id dans HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Obtient ou définit le code de langue défini dans la RFC 1766. Voir la définition de l'attribut lang dans HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtient le dernier enfant de ce nœud. S'il n'existe pas, cela renvoie null. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Obtient le nom local de l'élément. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Obtient l'URI de l'espace de noms de l'élément. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtient le nœud immédiatement suivant ce nœud. S'il n'existe pas, cela renvoie null. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Obtient le nom du nœud de l'élément. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Obtient le type du nœud. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Obtient ou définit la valeur de ce nœud, selon son type. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Obtient l'objet document associé à ce nœud. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Obtient l'élément parent de l'élément. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Obtient le nœud parent. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Obtient le préfixe de l'élément. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Obtient le nœud immédiatement précédant ce nœud. S'il n'existe pas de tel nœud, cela renvoie null. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Obtient le contenu texte de l'élément. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Obtient ou définit le titre consultatif de l'élément. Voir la définition de l'attribut title dans HTML 4.01. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Ajoute le nœud newChild à la fin de la liste des enfants de ce nœud. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Obtient la valeur d'un attribut par son nom. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Obtient la valeur d'un attribut par son nom local et l'URI de l'espace de noms. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Renvoie true lorsqu'un attribut avec le nom donné est spécifié sur cet élément ou possède une valeur par défaut, sinon false. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Renvoie true lorsqu'un attribut avec le nom local et l'URI d'espace de noms donnés est spécifié sur cet élément ou possède une valeur par défaut, sinon false. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Supprime un attribut par son nom. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Supprime un attribut par son nom local et l'URI de l'espace de noms. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Supprime le nœud enfant indiqué par old child de la liste des enfants. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Remplace le nœud enfant old child par new child dans la liste des enfants, et renvoie le nœud enfant old child. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Ajoute un nouvel attribut. Si un attribut portant ce nom est déjà présent dans l'élément, sa valeur est remplacée par celle du paramètre value. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Ajoute un nouvel attribut. Si un attribut avec le même nom local et l'URI d'espace de noms est déjà présent sur l'élément, son préfixe est remplacé par la partie préfixe de qualifiedName, et sa valeur est remplacée par le paramètre value. |

### Voir aussi

* class [HTMLElement](../htmlelement)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
