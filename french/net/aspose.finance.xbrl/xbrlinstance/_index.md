---
title: "XbrlInstance"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Une instance XBRL est un fragment XML dont l'élément racine possède une balise xbrl. L'instance XBRL contient des faits de rapport d'affaires, chaque fait correspondant à un Concept./concept défini dans leur DTS de support. L'instance XBRL contient également des contextes et des unités qui fournissent des informations supplémentaires nécessaires à l'interprétation des faits dans l'instance."
type: docs
weight: 8250
url: /fr/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

Une instance XBRL est un fragment XML dont l'élément racine possède une balise xbrl. L'instance XBRL contient des faits de rapport d'affaires, chaque fait correspondant à un [`Concept`](../concept) défini dans leur DTS de support. L'instance XBRL contient également des contextes et des unités qui fournissent des informations supplémentaires nécessaires à l'interprétation des faits dans l'instance.

```csharp
public class XbrlInstance
```

## Propriétés

| Nom | Description |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Obtient ou définit la collection d'objets [`ArcroleReference`](../arcrolereference) dans l'instance XBRL. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Obtient ou définit la collection d'objets [`Context`](../context) dans l'instance XBRL. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Obtient la collection d'objets [`Fact`](../fact) dans l'instance XBRL. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Obtient ou définit la collection d'objets [`FootnoteLink`](../footnotelink) dans l'instance XBRL. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Obtient la collection d'objets [`Item`](../item) dans l'instance XBRL. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Obtient le [`LinkbaseRefCollection`](./linkbaserefcollection) dans le [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Obtient ou définit la collection d'objets [`RoleReference`](../rolereference) dans l'instance XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Obtient ou définit l'emplacement du schéma |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Obtient la collection SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Obtient ou définit la collection d'objets [`Unit`](../unit) dans l'instance XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Obtient la collection d'erreur de validation. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Obtient le [`XbrlDocument`](./xbrldocument) qui contient cette instance. |

## Méthodes

| Nom | Description |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Crée un nouvel élément. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Obtient toutes les collections de références de lien de base dans l'instance xbrl et les références de schéma. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Obtient le ArcroleType qui possède l'uri spécifié. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Obtient le concept qui possède l'identifiant spécifié. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Obtient le concept par le localisateur. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Obtient le concept qui a le nom spécifié. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Obtient le concept qui possède l'URI et le nom spécifiés. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Obtient le contexte qui possède l'identifiant spécifié. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Obtient les liens de présentation dans l'instance xbrl. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Obtient le RoleType qui a l'uri spécifié. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Obtient l'unité qui a l'ID spécifié. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Vérifie si cette instance XBRL est valide. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Valide cette instance XBRL. |

### Voir aussi

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
