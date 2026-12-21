---
title: "ValidationErrorCode"
second_title: "Aspose.Finance для .NET справочник API"
description: "Перечисление кодов ошибок проверки."
type: docs
weight: 8210
url: /ru/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Перечисление кодов ошибок проверки.

```csharp
public enum ValidationErrorCode
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | Тип SchemaRef ДОЛЖЕН присутствовать и ДОЛЖЕН иметь фиксированное содержимое "simple". |
| SchemaRefNoHref | `1` | SchemaRef ДОЛЖЕН иметь атрибут href. |
| ContextNoId | `2` | Контекст id ДОЛЖЕН включать атрибут id. |
| ContextNoEntity | `3` | Элемент entity является обязательным содержимым элемента context. |
| ContextEntityNoIdentifier | `4` | Элемент entity ДОЛЖЕН содержать элемент identifier. |
| ContextPeriodNoStartTime | `5` | Тип периода контекста — duration, но отсутствует дата начала. |
| ContextPeriodNoEndTime | `6` | Тип периода контекста — duration, но отсутствует дата окончания. |
| ContextPeriodStartAfterEnd | `7` | Тип периода контекста — duration, но дата окончания предшествует дате начала. |
| ContextInstantNoTime | `8` | Тип периода контекста — instant, но отсутствует дата мгновения. |
| ContextScenarioXbrlNamespace | `9` | Сценарий контекста не может содержать узел пространства имен xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Сценарий контекста не может содержать элемент в группе подстановки для элементов, определённых в пространстве имен xbrl. |
| ContextScenarioEmpty | `11` | Сценарий контекста не может быть пустым" |
| ContextSegmentXbrlNamespace | `12` | Сегмент контекста не может содержать узел пространства имен xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Сегмент контекста не может содержать элемент в группе подстановки для элементов, определённых в пространстве имён xbrl. |
| ContextSegmentEmpty | `14` | Сегмент контекста не может быть пустым |
| ItemNoContext | `15` | Элемент должен иметь контекст. |
| ItemPeroidTypeConflictWithContext | `16` | У элемента конфликт типа периода с контекстом. |
| ItemNumericNoUnit | `17` | Элемент является числовым и должен иметь единицу измерения. |
| MonetaryItemNoSingleUnitMeasure | `18` | Элемент имеет денежный тип и должен иметь одну единицу измерения. |
| MonetaryItemNoISO4217 | `19` | Элемент имеет денежный тип и должен иметь единицу измерения в стиле ISO 4217. |
| ShareItemNoSingleUnitMeasure | `20` | Элемент имеет тип акций и должен иметь одну единицу измерения. |
| ShareItemNoShareUnitMeasure | `21` | Элемент имеет тип акций и должен иметь единицу измерения xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | Элемент имеет значение nil и не должен иметь ни точности, ни десятичных знаков. |
| FractionItemWithPrecisionOrDecimals | `23` | Элемент имеет тип дроби и не должен иметь ни точности, ни десятичных знаков. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Элемент имеет числовой тип и не должен иметь одновременно точность и десятичные знаки. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Элемент имеет числовой тип и должен иметь либо точность, либо десятичные знаки. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Элемент не является числовым типом и не должен иметь ни точности, ни десятичных знаков. |
| FootnoteArcFromNotFound | `27` | Не удалось найти дугу сноски от Loc. |
| FootnoteArcToNotFound | `28` | Не удалось найти дугу сноски к сноске. |
| DefinitionArcFromNotFound | `29` | Не удалось найти дугу определения от Loc. |
| DefinitionArcToNotFound | `30` | Не удалось найти дугу определения к Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | Дуга определения Essence-alias имеет разные типы. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Дуга определения Essence-alias имеет разные типы периодов. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Дуга определения Essence-alias имеет разные балансы. |
| CalculationArcFromNotFound | `34` | Не удалось найти вычислительную дугу от Loc. |
| CalculationArcToNotFound | `35` | Не удалось найти вычислительную дугу к Loc. |
| CalculationArcZeroWeight | `36` | Вычислительная дуга имеет нулевой вес. |
| CalculationArcSummationItemNonNumeric | `37` | Вычислительная дуга суммирующего элемента имеет нечисловую концепцию. |
| CalculationArcIllegalBalancecWeight | `38` | Вычислительная дуга суммирующего элемента имеет нечисловую концепцию. |
| LabelArcFromNotFound | `39` | Не удалось найти дугу метки от Loc. |
| LabelArcToNotFound | `40` | Не удалось найти дугу метки к Label. |
| PresentationArcFromNotFound | `41` | Не удалось найти дугу презентации от Loc. |
| PresentationArcToNotFound | `42` | Не удалось найти дугу презентации к Loc. |
| PresentationArcPreferredLabelNotFound | `43` | Не удалось найти дугу презентации для preferredLabel. |
| ReferenceArcFromNotFound | `44` | Не удалось найти дугу ссылки от Loc. |
| ReferenceArcToNotFound | `45` | Не удалось найти дугу ссылки к Reference. |
| InlineFactMissContext | `46` | Не удалось найти контекст для Inline Fact. |
| InlineFactMissUnit | `47` | Не удалось найти единицу измерения для Inline Fact. |
| InlineDuplicatedId | `48` | В документе Inline Xbrl обнаружен дублированный id. |
| InlineRelationshipMissFromRef | `49` | Не удалось найти связь Inline от ref. |
| InlineRelationshipMissToRef | `50` | Не удалось найти связь Inline к ref. |
| InlineRelationshipIllegalFromRef | `51` | Связь Inline имеет недопустимый от ref. |
| InlineRelationshipIllegalToRef | `52` | Связь Inline имеет недопустимый к ref. |
| InlineContinuationNotMatch | `53` | Продолжение Inline имеет недопустимое соответствие. |
| InlineFootnoteNotlang | `54` | Сноска Inline не содержит lang. |
| InlineFractionIllegalChildElement | `55` | Дробь Inline имеет недопустимый дочерний элемент. |
| InlineFractionIllegalAttrbuites | `56` | Дробь Inline имеет недопустимые атрибуты. |
| InlineFractionIllegalAncestor | `57` | Дробь Inline имеет недопустимого предка. |
| InlineFractionTermNegative | `58` | Дробь Inline имеет отрицательный термин. |
| InlineHeaderIllegalAncestor | `59` | Дробь Inline имеет недопустимый тег. |
| InlineHeaderDisplayNone | `60` | У родительского div узла заголовка Inline отсутствует стиль "display:none". |
| InlineHeaderIllegalChildElement | `61` | Заголовок Inline содержит более одного элемента "hidden" или более одного элемента "resources". |
| InlineNonFractionIllegalAncestor | `62` | Элемент Inline nonFraction имеет недопустимого предка. |
| InlineNonFractionIllegalChildElement | `63` | Элемент Inline nonFraction имеет недопустимый дочерний элемент. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction имеет недопустимые свойства. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction имеет отрицательный термин. |
| InlineTupleIllegalChildElement | `66` | Inline tuple имеет недопустимый элемент. |
| InlineContinuationNoId | `67` | Элемент ix:continuation ДОЛЖЕН иметь атрибут id.. |
| InlineContinuationIllegalAncestor | `68` | Элемент ix:continuation ДОЛЖЕН НЕ быть потомком элемента ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | Элемент ix:exclude ДОЛЖЕН быть потомком по крайней мере одного элемента ix:continuation, ix:footnote или ix:nonNumeric. |

### См. также

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
