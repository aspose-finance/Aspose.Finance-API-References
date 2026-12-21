---
title: "Aspose.Finance.Xbrl"
second_title: "Aspose.Finance для .NET справочник API"
description: 
type: docs
weight: 210
url: /ru/net/aspose.finance.xbrl/
---


## Классы

| Класс | Описание |
| --- | --- |
| [Arc](./arc) | Базовый абстрактный класс Xlink с типом Arc. |
| [ArcroleReference](./arcrolereference) | Этот класс используется для разрешения пользовательских значений arcrole, которые используются в Linkbase или экземпляре XBRL. |
| [ArcroleType](./arcroletype) | Этот класс используется для определения пользовательского типа arc role. |
| [CalculationArc](./calculationarc) | Этот класс представляет собой [`Xlink`](../aspose.finance.xbrl/xlink) с типом Arc. Он определяет, как Концепции взаимосвязаны друг с другом для целей расчётов. |
| [CalculationLink](./calculationlink) | Этот класс описывает расчётные отношения между Концепциями в таксономиях. |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | Этот класс используется для расчёта ссылок linkbase. |
| [Concept](./concept) | Концепции определяются двумя эквивалентными способами. В синтаксическом смысле концепция — это определение элемента XML Schema, определяющее, что элемент находится в группе подстановки элементов item или в группе подстановки элементов tuple. На семантическом уровне концепция — это определение типа факта, который может быть отражён в деятельности или природе бизнес‑деятельности. |
| [Context](./context) | Этот класс содержит субъект, период и сценарий, которые совместно предоставляют соответствующий контекст для понимания значений элементов. |
| [ContextEntity](./contextentity) | Субъект [`Context`](../aspose.finance.xbrl/context). |
| [ContextPeriod](./contextperiod) | Период [`Context`](../aspose.finance.xbrl/context). |
| [ContextSenario](./contextsenario) | Сценарий [`Context`](../aspose.finance.xbrl/context). |
| [DefinitionArc](./definitionarc) | Этот класс представляет собой [`Xlink`](../aspose.finance.xbrl/xlink) с типом Arc. Он определяет различные виды отношений между Концепциями. |
| [DefinitionLink](./definitionlink) | Этот класс предназначен для хранения разнообразных разнородных отношений между Концепциями в таксономиях. |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | Этот класс используется для определения ссылки на linkbase. |
| [DimensionMember](./dimensionmember) | Класс представляет член измерения. Он определён в https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html. |
| [Fact](./fact) | Факт может быть простым, в этом случае его значение должно быть выражено как простое содержимое, а факты могут быть составными, в этом случае их значение состоит из других простых и/или составных фактов. Простые факты выражаются с помощью [`Item`](../aspose.finance.xbrl/item). Составные факты выражаются с помощью [`Tuple`](../aspose.finance.xbrl/tuple)tuple. |
| [Footnote](./footnote) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Resource. Он является единственным ресурсом, разрешённым в [`FootnoteLink`](../aspose.finance.xbrl/footnotelink). |
| [FootnoteArc](./footnotearc) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Arc. Он содержится в FootnoteLink. |
| [FootnoteLink](./footnotelink) | Этот класс содержит локаторы, ресурсы и арки, описывающие нерегулярные отношения между фактами в экземпляре XBRL. |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | Элемент item является элементом в группе замещения для элемента XBRL item. Он содержит значение простого факта и ссылку на контекст (и единицу измерения для числовых элементов), необходимые для корректной интерпретации этого факта. |
| [Label](./label) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Resource. Хотя каждая таксономия определяет единственный набор элементов, представляющих набор бизнес‑отчётных Концепций, человекочитаемая документация XBRL для этих концепций, включая метки (строки, используемые как человекочитаемые имена для каждой концепции) и другую пояснительную документацию, содержится в элементе ресурса в label Linkbase. |
| [LabelArc](./labelarc) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Arc. Он соединяет Концепции с ресурсами [`Label`](../aspose.finance.xbrl/label). |
| [LabelLink](./labellink) | Этот класс предназначен для хранения отношений между Концепциями и текстовой документацией, а также меток для этих концепций. |
| [LabelLinkbaseRef](./labellinkbaseref) | Этот класс используется для ссылки на label linkbase. |
| [LinkbaseRef](./linkbaseref) | Этот класс используется для ссылки на linkbase. |
| [LinkbaseRefCollection](./linkbaserefcollection) | Коллекция ссылок на linkbase схем. |
| [LoadOptions](./loadoptions) | Базовый класс для настройки параметров загрузки файлов для разных типов |
| [Loc](./loc) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Locator. |
| [LocalCacheService](./localcacheservice) | Этот класс представляет локальную службу кэширования для внешних файлов схем и linkbase. |
| [Locator](./locator) | Базовый абстрактный класс Xlink с типом Locator. |
| [PresentationArc](./presentationarc) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Arc. Он определяет, как Концепции взаимосвязаны для представления. |
| [PresentationLink](./presentationlink) | Этот класс предназначен для описания презентационных отношений между Концепциями в таксономиях. |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | Этот класс используется для ссылки на presentation linkbase. |
| [QualifiedName](./qualifiedname) | Тип XML‑схемы "QName", определённый в пространстве имён http://www.w3.org/2001/XMLSchema. |
| [Reference](./reference) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Resource. Он позволяет таксономиям XBRL основывать определения Концепций на авторитетных заявлениях в опубликованной бизнес‑, финансовой и бухгалтерской литературе. |
| [ReferenceArc](./referencearc) | Этот класс является [`Xlink`](../aspose.finance.xbrl/xlink) с типом Arc. Он соединяет Концепции с ресурсами‑ссылками. |
| [ReferenceLink](./referencelink) | Этот класс предназначен для хранения отношений между Концепциями и ссылками на авторитетные заявления в опубликованной бизнес‑, финансовой и бухгалтерской литературе, которые придают смысл концепциям. |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | Этот класс используется для ссылки на reference linkbase. |
| [ReferencePart](./referencepart) | Дочерний элемент [`Reference`](../aspose.finance.xbrl/reference). |
| [Resource](./resource) | Базовый абстрактный класс Xlink с типом Resource. |
| [RoleReference](./rolereference) | Этот класс используется в экземпляре XBRL для ссылки на определения любых пользовательских значений атрибутов роли, используемых в сносках ссылок в экземпляре XBRL. |
| [RoleType](./roletype) | Этот класс используется для определения пользовательского типа роли. |
| [SaveOptions](./saveoptions) | Представляет параметры сохранения. |
| [SchemaRef](./schemaref) | Этот класс представляет собой ссылку на схему таксономии, которая становится частью DTS, поддерживающей экземпляр XBRL. |
| [SchemaRefCollection](./schemarefcollection) | Коллекция ссылок на схемы. |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | Представляет параметры сохранения отчёта sec html. |
| [SimpleLink](./simplelink) | Простой тип Xlink. |
| [Tuple](./tuple) | Кортеж — это элемент в группе замещения для элемента кортежа XBRL. Кортежи используются для объединения частей составного факта. Эти составные части сами являются фактами, но их необходимо интерпретировать с учётом друг друга. Например, имя, возраст и вознаграждение директора компании должны быть сгруппированы вместе, чтобы их правильно понять. |
| [Unit](./unit) | Этот класс используется для указания единиц измерения, в которых измеряется числовой элемент. |
| [XbrlDocument](./xbrldocument) | Документ XBRL, содержащий один или несколько экземпляров XBRL. |
| [XbrlException](./xbrlexception) | Исключение, которое выбрасывается при возникновении указанной ошибки Aspose.Finance.Xbrl. |
| [XbrlInstance](./xbrlinstance) | Экземпляр XBRL — это фрагмент XML с корневым элементом, имеющим тег xbrl. Экземпляр XBRL содержит факты бизнес‑отчёта, каждый из которых соответствует [`Concept`](../aspose.finance.xbrl/concept), определённому в их поддерживающем DTS. Экземпляр XBRL также содержит контексты и единицы, предоставляющие дополнительную информацию, необходимую для интерпретации фактов в экземпляре. |
| [XbrlInstanceCollection](./xbrlinstancecollection) | Коллекция экземпляров XBRL. |
| [Xlink](./xlink) | Абстрактный класс для всех видов ссылок в XBRL, таких как простая ссылка, расширенная ссылка и т.д. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [ArcUse](./arcuse) | Перечисление использования дуги. |
| [ContextPeriodType](./contextperiodtype) | Перечисление типа [`ContextPeriod`](../aspose.finance.xbrl/contextperiod). |
| [ElementBalanceType](./elementbalancetype) | Перечисление типа баланса [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementPeriodType](./elementperiodtype) | Перечисление типа периода [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | Перечисление типа замещения [`Concept`](../aspose.finance.xbrl/concept). |
| [ReferenceRole](./referencerole) | Перечисление роли ссылки. |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | Перечисление типа единицы. |
| [XbrlExceptionType](./xbrlexceptiontype) | Представляет код пользовательского типа исключения. |
| [XlinkType](./xlinktype) | Перечисление типа Xlink. |

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
