---
title: "Aspose.Finance.Xbrl"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: 
type: docs
weight: 210
url: /fr/net/aspose.finance.xbrl/
---


## Classes

| Classe | Description |
| --- | --- |
| [Arc](./arc) | La classe abstraite de base de Xlink avec le type Arc. |
| [ArcroleReference](./arcrolereference) | Cette classe est utilisée pour résoudre les valeurs d'arcrole personnalisées utilisées dans un Linkbase ou une instance XBRL. |
| [ArcroleType](./arcroletype) | Cette classe est utilisée pour définir un type d'arc role personnalisé. |
| [CalculationArc](./calculationarc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) avec le type Arc. Elle définit comment les Concepts se rapportent les uns aux autres à des fins de calcul. |
| [CalculationLink](./calculationlink) | Cette classe décrit les relations de calcul entre les Concepts dans les taxonomies. |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | Cette classe est utilisée pour calculer la référence du linkbase. |
| [Concept](./concept) | Les Concepts sont définis de deux manières équivalentes. Dans un sens syntaxique, un concept est une définition d'élément XML Schema, définissant l'élément comme appartenant au groupe de substitution d'élément item ou au groupe de substitution d'élément tuple. Au niveau sémantique, un concept est une définition d'un type de fait qui peut être rapporté concernant les activités ou la nature d'une activité commerciale. |
| [Context](./context) | Cette classe contient l'entité, la période et le scénario qui, ensemble, fournissent le contexte approprié pour comprendre les valeurs des éléments. |
| [ContextEntity](./contextentity) | L'entité du [`Context`](../aspose.finance.xbrl/context). |
| [ContextPeriod](./contextperiod) | La période du [`Context`](../aspose.finance.xbrl/context). |
| [ContextSenario](./contextsenario) | Le scénario du [`Context`](../aspose.finance.xbrl/context). |
| [DefinitionArc](./definitionarc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) avec le type Arc. Elle définit divers types de relations entre les Concepts. |
| [DefinitionLink](./definitionlink) | Cette classe est destinée à contenir une variété de relations diverses entre les Concepts dans les taxonomies. |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | Cette classe est utilisée pour définir la référence du linkbase. |
| [DimensionMember](./dimensionmember) | La classe représente un membre de dimension. Elle est définie dans https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html. |
| [Fact](./fact) | Un fait peut être simple, auquel cas ses valeurs doivent être exprimées comme du contenu simple, et les faits peuvent être composés, auquel cas leur valeur est constituée d'autres faits simples et/ou composés. Les faits simples sont exprimés à l'aide de [`Item`](../aspose.finance.xbrl/item). Les faits composés sont exprimés à l'aide de [`Tuple`](../aspose.finance.xbrl/tuple)tuple. |
| [Footnote](./footnote) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Ressource. C'est la seule ressource autorisée dans [`FootnoteLink`](../aspose.finance.xbrl/footnotelink). |
| [FootnoteArc](./footnotearc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Arc. Elle est contenue dans FootnoteLink. |
| [FootnoteLink](./footnotelink) | Cette classe contient des Localisateurs, des ressources et des arcs qui décrivent des relations irrégulières entre les faits dans une instance XBRL. |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | Un item est un élément du groupe de substitution pour l'élément item XBRL. Il contient la valeur du fait simple et une référence au contexte (et à l'unité pour les items numériques) nécessaires pour interpréter correctement ce fait. |
| [Label](./label) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Ressource. Bien que chaque taxonomie définisse un ensemble unique d'éléments représentant un ensemble de Concepts de reporting métier, la documentation XBRL lisible par l'homme pour ces concepts, y compris les libellés (chaînes utilisées comme noms lisibles pour chaque concept) et d'autres documentations explicatives, est contenue dans un élément ressource du Linkbase de libellés. |
| [LabelArc](./labelarc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Arc. Elle connecte les Concepts avec des ressources [`Label`](../aspose.finance.xbrl/label). |
| [LabelLink](./labellink) | Cette classe est destinée à contenir des relations entre les Concepts et la documentation textuelle ainsi que les libellés pour ces concepts. |
| [LabelLinkbaseRef](./labellinkbaseref) | Cette classe est utilisée pour la référence du linkbase d'étiquettes. |
| [LinkbaseRef](./linkbaseref) | Cette classe est utilisée pour la référence du linkbase. |
| [LinkbaseRefCollection](./linkbaserefcollection) | Collection de références de linkbase de schéma. |
| [LoadOptions](./loadoptions) | La classe de base pour configurer les options de chargement de fichiers pour différents types. |
| [Loc](./loc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Localisateur. |
| [LocalCacheService](./localcacheservice) | Cette classe est un service de cache local pour les fichiers externes de schéma et de linkbase. |
| [Locator](./locator) | La classe abstraite de base de Xlink de type Localisateur. |
| [PresentationArc](./presentationarc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Arc. Elle définit comment les Concepts se rapportent les uns aux autres pour la présentation. |
| [PresentationLink](./presentationlink) | Cette classe est destinée à décrire les relations de présentation entre les Concepts dans les taxonomies. |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | Cette classe est utilisée pour la référence du linkbase de présentation. |
| [QualifiedName](./qualifiedname) | Type de schéma XML "QName" tel que défini dans l'espace de noms http://www.w3.org/2001/XMLSchema. |
| [Reference](./reference) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Ressource. Elle permet aux taxonomies XBRL d'ancrer les définitions des Concepts dans des déclarations autoritaires publiées dans la littérature commerciale, financière et comptable. |
| [ReferenceArc](./referencearc) | Cette classe est un [`Xlink`](../aspose.finance.xbrl/xlink) de type Arc. Elle connecte les Concepts avec des ressources de référence. |
| [ReferenceLink](./referencelink) | Cette classe est destinée à contenir des relations entre les Concepts et des références à des déclarations autoritaires dans la littérature commerciale, financière et comptable publiée qui donnent un sens aux concepts. |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | Cette classe est utilisée pour la référence du linkbase de référence. |
| [ReferencePart](./referencepart) | Le membre enfant de [`Reference`](../aspose.finance.xbrl/reference). |
| [Resource](./resource) | La classe abstraite de base de Xlink avec le type Resource. |
| [RoleReference](./rolereference) | Cette classe est utilisée dans l'instance XBRL pour référencer les définitions de toutes les valeurs d'attribut de rôle personnalisé utilisées dans les liens de notes de bas de page de l'instance XBRL. |
| [RoleType](./roletype) | Cette classe est utilisée pour définir le type de rôle personnalisé. |
| [SaveOptions](./saveoptions) | Représente les options d’enregistrement. |
| [SchemaRef](./schemaref) | Cette classe est une référence à un schéma de taxonomie qui devient partie du DTS prenant en charge l'instance XBRL. |
| [SchemaRefCollection](./schemarefcollection) | Collection de références de schéma. |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | Représente les options pour enregistrer le rapport HTML sec. |
| [SimpleLink](./simplelink) | Type simple Xlink. |
| [Tuple](./tuple) | Un tuple est un élément du groupe de substitution pour l'élément tuple XBRL. Les tuples sont utilisés pour lier ensemble les parties d'un fait composé. Ces parties constituantes sont elles‑mêmes des faits, mais elles doivent être interprétées à la lumière les unes des autres. Par exemple, le nom, l'âge et la rémunération d'un directeur d'une entreprise doivent être regroupés pour être correctement compris. |
| [Unit](./unit) | Cette classe est utilisée pour spécifier les unités dans lesquelles un élément numérique a été mesuré. |
| [XbrlDocument](./xbrldocument) | Un document XBRL qui contient une ou plusieurs instances XBRL. |
| [XbrlException](./xbrlexception) | L'exception qui est levée lorsque l'erreur spécifiée Aspose.Finance.Xbrl se produit. |
| [XbrlInstance](./xbrlinstance) | Une instance XBRL est un fragment XML dont l'élément racine possède une balise xbrl. L'instance XBRL contient des faits de rapport d'affaires, chaque fait correspondant à un [`Concept`](../aspose.finance.xbrl/concept) défini dans son DTS de support. L'instance XBRL contient également des contextes et des unités qui fournissent des informations supplémentaires nécessaires pour interpréter les faits de l'instance. |
| [XbrlInstanceCollection](./xbrlinstancecollection) | Collection d'instances XBRL. |
| [Xlink](./xlink) | Classe abstraite pour tous les types de liens dans XBRL, tels que le lien simple, le lien étendu, etc. |
## Énumération

| Énumération | Description |
| --- | --- |
| [ArcUse](./arcuse) | L'énumération d'utilisation d'arc. |
| [ContextPeriodType](./contextperiodtype) | Énumération du type [`ContextPeriod`](../aspose.finance.xbrl/contextperiod). |
| [ElementBalanceType](./elementbalancetype) | Énumération du type de solde [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementPeriodType](./elementperiodtype) | Énumération du type de période [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | Énumération du type de substitution [`Concept`](../aspose.finance.xbrl/concept). |
| [ReferenceRole](./referencerole) | Énumération du rôle de référence. |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | L'énumération du type d'unité. |
| [XbrlExceptionType](./xbrlexceptiontype) | Représente le code du type d'exception personnalisée. |
| [XlinkType](./xlinktype) | Énumération du type Xlink. |

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
