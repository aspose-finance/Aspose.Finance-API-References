---
title: "Aspose.Finance.Xbrl"
second_title: "Aspose.Finance för .NET API-referens"
description: 
type: docs
weight: 210
url: /sv/net/aspose.finance.xbrl/
---


## Klasser

| Klass | Beskrivning |
| --- | --- |
| [Arc](./arc) | Den abstrakta basklassen för Xlink med Arc-typ. |
| [ArcroleReference](./arcrolereference) | Denna klass används för att lösa anpassade arcrole-värden som används i en Linkbase eller en XBRL-instans. |
| [ArcroleType](./arcroletype) | Denna klass används för att definiera anpassad arc roll-typ. |
| [CalculationArc](./calculationarc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Arc-typ. Den definierar hur Concepts relaterar till varandra för beräkningsändamål. |
| [CalculationLink](./calculationlink) | Denna klass beskriver beräkningsrelationer mellan Concepts i taxonomier. |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | Denna klass används för att beräkna linkbase-referens. |
| [Concept](./concept) | Concepts definieras på två motsvarande sätt. I en syntaktisk mening är ett koncept en XML Schema-elementdefinition som definierar att elementet ska vara i item-elementets substitutionsgrupp eller i tuple-elementets substitutionsgrupp. På en semantisk nivå är ett koncept en definition av en typ av faktum som kan rapporteras om verksamhetens aktiviteter eller natur. |
| [Context](./context) | Denna klass innehåller entiteten, perioden och scenariot som tillsammans ger rätt kontext för att förstå värdena på objekt. |
| [ContextEntity](./contextentity) | Entiteten för [`Context`](../aspose.finance.xbrl/context). |
| [ContextPeriod](./contextperiod) | Perioden för [`Context`](../aspose.finance.xbrl/context). |
| [ContextSenario](./contextsenario) | Scenariot för [`Context`](../aspose.finance.xbrl/context). |
| [DefinitionArc](./definitionarc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Arc-typ. Den definierar olika typer av relationer mellan Concepts. |
| [DefinitionLink](./definitionlink) | Denna klass är avsedd att innehålla en mängd olika diverse relationer mellan Concepts i taxonomier. |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | Denna klass används för definition av linkbase-referens. |
| [DimensionMember](./dimensionmember) | Klassen representerar dimensionselement. Den är definierad i https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html. |
| [Fact](./fact) | Faktum kan vara enkelt, i så fall måste deras värden uttryckas som enkelt innehåll, och faktum kan vara sammansatt, i så fall är deras värde sammansatt av andra enkla och/eller sammansatta faktum. Enkla faktum uttrycks med [`Item`](../aspose.finance.xbrl/item). Sammansatta faktum uttrycks med [`Tuple`](../aspose.finance.xbrl/tuple)tuple. |
| [Footnote](./footnote) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med resurstyp. Det är den enda resursen som tillåts i [`FootnoteLink`](../aspose.finance.xbrl/footnotelink). |
| [FootnoteArc](./footnotearc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Arc-typ. Den finns i FootnoteLink. |
| [FootnoteLink](./footnotelink) | Denna klass innehåller Locatorer, resurser och bågar som beskriver oregelbundna relationer mellan faktum i en XBRL-instans. |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | Ett item är ett element i substitutionsgruppen för XBRL-itemelementet. Det innehåller värdet av det enkla faktumet och en referens till kontexten (och enhet för numeriska items) som behövs för att korrekt tolka det faktumet. |
| [Label](./label) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med resurstyp. Även om varje taxonomi definierar en enda uppsättning element som representerar en uppsättning affärsrapporterings-Concepts, så finns den mänskligt läsbara XBRL-dokumentationen för dessa concepts, inklusive etiketter (strängar som används som mänskligt läsbara namn för varje concept) och annan förklarande dokumentation, i ett resurselement i label‑Linkbase. |
| [LabelArc](./labelarc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Arc-typ. Den kopplar Concepts till [`Label`](../aspose.finance.xbrl/label)-resurser. |
| [LabelLink](./labellink) | Denna klass är avsedd att innehålla relationer mellan Concepts och textuell dokumentation samt etiketter för dessa concepts. |
| [LabelLinkbaseRef](./labellinkbaseref) | Denna klass används för label‑linkbase-referens. |
| [LinkbaseRef](./linkbaseref) | Denna klass används för linkbase‑referens. |
| [LinkbaseRefCollection](./linkbaserefcollection) | Samling av schema‑linkbase‑referenser. |
| [LoadOptions](./loadoptions) | Bas-klassen för att konfigurera alternativ vid filladdning för olika typer |
| [Loc](./loc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Locator-typ. |
| [LocalCacheService](./localcacheservice) | Denna klass är en lokal cache‑tjänst för externa schema‑ och linkbase‑filer. |
| [Locator](./locator) | Den grundläggande abstrakta klassen för Xlink med Locator-typ. |
| [PresentationArc](./presentationarc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Arc-typ. Den definierar hur Concepts förhåller sig till varandra för presentation. |
| [PresentationLink](./presentationlink) | Denna klass är avsedd att beskriva presentationsrelationer mellan Concepts i taxonomier. |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | Denna klass används för presentations‑linkbase‑referens. |
| [QualifiedName](./qualifiedname) | XML-schematypen "QName" enligt definitionen i http://www.w3.org/2001/XMLSchema‑namnutrymmet. |
| [Reference](./reference) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med resurstyp. Den möjliggör att XBRL‑taxonomier förankrar definitionerna av Concepts i auktoritativa uttalanden i publicerad affärs-, finans- och redovisningslitteratur. |
| [ReferenceArc](./referencearc) | Denna klass är en [`Xlink`](../aspose.finance.xbrl/xlink) med Arc-typ. Den kopplar Concepts till referensresurser. |
| [ReferenceLink](./referencelink) | Denna klass är avsedd att innehålla relationer mellan koncept och referenser till auktoritativa uttalanden i den publicerade affärs-, finans- och redovisningslitteraturen som ger betydelse åt koncepten. |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | Denna klass används för att referera till länkbassreferens. |
| [ReferencePart](./referencepart) | Det underordnade medlemmet till [`Reference`](../aspose.finance.xbrl/reference). |
| [Resource](./resource) | Den grundläggande abstrakta klassen för Xlink med Resource-typ. |
| [RoleReference](./rolereference) | Denna klass används i XBRL-instans för att referera till definitionerna av eventuella anpassade rollattributvärden som används i fotnotslänkar i XBRL-instansen. |
| [RoleType](./roletype) | Denna klass används för att definiera en anpassad rolltyp. |
| [SaveOptions](./saveoptions) | Representerar sparalternativ. |
| [SchemaRef](./schemaref) | Denna klass är en referens till ett taxonomisk schema som blir en del av DTS som stödjer XBRL-instansen. |
| [SchemaRefCollection](./schemarefcollection) | Samling av schemareferenser. |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | Representerar alternativen för att spara SEC HTML-rapport. |
| [SimpleLink](./simplelink) | Enkel typ Xlink. |
| [Tuple](./tuple) | En tuple är ett element i substitutionsgruppen för XBRL-tupleelementet. Tupler används för att binda samman delarna av ett sammansatt faktum. Dessa beståndsdelar är själva fakta, men de måste tolkas i förhållande till varandra. Till exempel måste namn, ålder och ersättning för en företagsdirektör grupperas tillsammans för att förstås korrekt. |
| [Unit](./unit) | Denna klass används för att ange de enheter i vilka ett numeriskt objekt har mätts. |
| [XbrlDocument](./xbrldocument) | Ett XBRL-dokument som innehåller en eller flera XBRL-instans. |
| [XbrlException](./xbrlexception) | Undantaget som kastas när ett specificerat fel i Aspose.Finance.Xbrl inträffar. |
| [XbrlInstance](./xbrlinstance) | XBRL-instans är ett XML-fragment med rot-element som har en xbrl-tagg. XBRL-instans innehåller affärsrapportfakta, där varje faktum motsvarar ett [`Concept`](../aspose.finance.xbrl/concept) definierat i deras stödjande DTS. XBRL-instans innehåller också kontexter och enheter som ger ytterligare information som behövs för att tolka faktumen i instansen. |
| [XbrlInstanceCollection](./xbrlinstancecollection) | Samling av XBRL-instansers. |
| [Xlink](./xlink) | Abstrakt klass för alla typer av länkar i XBRL, såsom enkel länk, utökad länk och så vidare. |
## Uppräkning

| Uppräkning | Beskrivning |
| --- | --- |
| [ArcUse](./arcuse) | Enum för arc-användning. |
| [ContextPeriodType](./contextperiodtype) | Enum för typ [`ContextPeriod`](../aspose.finance.xbrl/contextperiod). |
| [ElementBalanceType](./elementbalancetype) | Enum för balans-typ för [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementPeriodType](./elementperiodtype) | Enum för period-typ för [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | Enum för substitutions-typ för [`Concept`](../aspose.finance.xbrl/concept). |
| [ReferenceRole](./referencerole) | Enum för referensroll. |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | Enum för enhetstyp. |
| [XbrlExceptionType](./xbrlexceptiontype) | Representerar anpassad undantagstypkod. |
| [XlinkType](./xlinktype) | Xlink-typ enum. |

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
