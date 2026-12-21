---
title: "ValidationErrorCode"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "सत्यापन त्रुटि कोड enum।"
type: docs
weight: 8210
url: /hi/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

सत्यापन त्रुटि कोड enum।

```csharp
public enum ValidationErrorCode
```

### Values

| नाम | Value | विवरण |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef प्रकार अवश्य होना चाहिए और अवश्य स्थिर सामग्री "simple" रखनी चाहिए। |
| SchemaRefNoHref | `1` | SchemaRef अवश्य href गुणधर्म होना चाहिए। |
| ContextNoId | `2` | Context id अवश्य id गुणधर्म शामिल करना चाहिए। |
| ContextNoEntity | `3` | entity element संदर्भ तत्व की आवश्यक सामग्री है। |
| ContextEntityNoIdentifier | `4` | entity element अवश्य identifier element शामिल करना चाहिए। |
| ContextPeriodNoStartTime | `5` | Context peroid प्रकार अवधि है, लेकिन प्रारंभ तिथि नहीं है। |
| ContextPeriodNoEndTime | `6` | Context peroid प्रकार अवधि है, लेकिन समाप्ति तिथि नहीं है। |
| ContextPeriodStartAfterEnd | `7` | Context peroid प्रकार अवधि है, लेकिन समाप्ति तिथि प्रारंभ तिथि से पहले है। |
| ContextInstantNoTime | `8` | Context peroid प्रकार त्वरित है, लेकिन त्वरित तिथि नहीं है। |
| ContextScenarioXbrlNamespace | `9` | Context scenario में xbrl namespace नोड नहीं हो सकता। |
| ContextScenarioXbrlSubstitutionGroup | `10` | Context scenario में xbrl namespace में परिभाषित तत्वों के प्रतिस्थापन समूह में तत्व नहीं हो सकता। |
| ContextScenarioEmpty | `11` | Context scenario खाली नहीं हो सकता\" |
| ContextSegmentXbrlNamespace | `12` | Context segment में xbrl namespace नोड नहीं हो सकता। |
| ContextSegmentXbrlSubstitutionGroup | `13` | संदर्भ खंड में xbrl नेमस्पेस में परिभाषित तत्वों के प्रतिस्थापन समूह में तत्व नहीं हो सकता। |
| ContextSegmentEmpty | `14` | संदर्भ खंड खाली नहीं हो सकता। |
| ItemNoContext | `15` | आइटम के पास एक संदर्भ होना चाहिए। |
| ItemPeroidTypeConflictWithContext | `16` | आइटम का अवधि प्रकार संदर्भ के साथ टकराव करता है। |
| ItemNumericNoUnit | `17` | आइटम संख्यात्मक है और इसका एक इकाई होना चाहिए। |
| MonetaryItemNoSingleUnitMeasure | `18` | आइटम मौद्रिक प्रकार का है और इसका एकल इकाई माप होना चाहिए। |
| MonetaryItemNoISO4217 | `19` | आइटम मौद्रिक प्रकार का है और इसका Iso 4217 शैली की इकाई माप होना चाहिए। |
| ShareItemNoSingleUnitMeasure | `20` | आइटम शेयर प्रकार का है और इसका एकल इकाई माप होना चाहिए। |
| ShareItemNoShareUnitMeasure | `21` | आइटम शेयर प्रकार का है और इसका xbrli:shares इकाई माप होना चाहिए। |
| NillItemWithPrecisionOrDecimals | `22` | आइटम शून्य है और इसमें सटीकता या दशमलव नहीं होना चाहिए। |
| FractionItemWithPrecisionOrDecimals | `23` | आइटम भिन्न प्रकार का है और इसमें सटीकता या दशमलव नहीं होना चाहिए। |
| NumericItemWithBothPrecisionAndDecimals | `24` | आइटम संख्यात्मक प्रकार का है और इसमें सटीकता और दशमलव दोनों नहीं हो सकते। |
| NumericItemWithoutPrecisionOrDecimals | `25` | आइटम संख्यात्मक प्रकार का है और इसमें सटीकता या दशमलव में से कोई एक होना चाहिए। |
| NonNumericItemWithPrecisionOrDecimals | `26` | आइटम संख्यात्मक प्रकार नहीं है और इसमें सटीकता या दशमलव नहीं होना चाहिए। |
| FootnoteArcFromNotFound | `27` | फ़ुटनोट आर्क को Loc से नहीं मिल सका। |
| FootnoteArcToNotFound | `28` | फ़ुटनोट आर्क को फुटनोट तक नहीं मिल सका। |
| DefinitionArcFromNotFound | `29` | परिभाषा आर्क को Loc से नहीं मिल सका। |
| DefinitionArcToNotFound | `30` | परिभाषा आर्क को Loc तक नहीं मिल सका। |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias परिभाषा आर्क के प्रकार अलग हैं। |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias परिभाषा आर्क के periodTypes अलग हैं। |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias परिभाषा आर्क के बैलेंस अलग हैं। |
| CalculationArcFromNotFound | `34` | गणना आर्क को Loc से नहीं मिल सका। |
| CalculationArcToNotFound | `35` | गणना आर्क को Loc तक नहीं मिल सका। |
| CalculationArcZeroWeight | `36` | गणना आर्क का वजन शून्य है। |
| CalculationArcSummationItemNonNumeric | `37` | समिश्रण आइटम गणना आर्क में गैर-संख्यात्मक अवधारणा है। |
| CalculationArcIllegalBalancecWeight | `38` | समिश्रण आइटम गणना आर्क में गैर-संख्यात्मक अवधारणा है। |
| LabelArcFromNotFound | `39` | Label arc को Loc से नहीं मिला. |
| LabelArcToNotFound | `40` | Label arc को Label तक नहीं मिला. |
| PresentationArcFromNotFound | `41` | Presentation arc को Loc से नहीं मिला. |
| PresentationArcToNotFound | `42` | Presentation arc को Loc तक नहीं मिला. |
| PresentationArcPreferredLabelNotFound | `43` | Presentation arc को preferredLabel नहीं मिला. |
| ReferenceArcFromNotFound | `44` | Reference arc को Loc से नहीं मिला. |
| ReferenceArcToNotFound | `45` | Reference arc को Reference तक नहीं मिला. |
| InlineFactMissContext | `46` | Inline Fact को संदर्भ नहीं मिला. |
| InlineFactMissUnit | `47` | Inline Fact को इकाई नहीं मिली. |
| InlineDuplicatedId | `48` | Inline Xbrl दस्तावेज़ में दोहराया गया id है. |
| InlineRelationshipMissFromRef | `49` | Inline relationship को ref से नहीं मिला. |
| InlineRelationshipMissToRef | `50` | Inline relationship को ref तक नहीं मिला. |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship में अवैध from ref है. |
| InlineRelationshipIllegalToRef | `52` | Inline relationship में अवैध to ref है. |
| InlineContinuationNotMatch | `53` | Inline Continuation में अवैध to match है. |
| InlineFootnoteNotlang | `54` | Inline Footnote में भाषा नहीं है. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction में अवैध चाइल्डएलिमेंट है. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction में अवैध attrbuites है. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction में अवैध Ancestor है. |
| InlineFractionTermNegative | `58` | Inline Fraction में Term Negative है. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction में अवैध टैग है. |
| InlineHeaderDisplayNone | `60` | Inline header पिता div नोड में "display:none" शैली नहीं है. |
| InlineHeaderIllegalChildElement | `61` | Inline header में एक से अधिक "hidden" तत्व या एक से अधिक "resources" तत्व हैं. |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction में अवैध Ancestor है. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction में अवैध Child Elemnt है. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction में अवैध गुण हैं। |
| InlineNonFractionTermNegative | `65` | Inline nonFraction में Term Negative है। |
| InlineTupleIllegalChildElement | `66` | Inline tuple में अवैध तत्व है। |
| InlineContinuationNoId | `67` | ix:continuation तत्व में एक id विशेषता होनी चाहिए। |
| InlineContinuationIllegalAncestor | `68` | ix:continuation तत्व को ix:hidden तत्व का वंशज नहीं होना चाहिए। |
| InlineExcludeIllegalAncestor | `69` | ix:exclude तत्व को कम से कम एक ix:continuation, ix:footnote या ix:nonNumeric तत्व का वंशज होना चाहिए। |

### साथ ही देखें

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
