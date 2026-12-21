---
title: "Aspose.Finance.Xbrl"
second_title: "Riferimento API Aspose.Finance per .NET"
description: 
type: docs
weight: 210
url: /it/net/aspose.finance.xbrl/
---


## Classi

| Classe | Descrizione |
| --- | --- |
| [Arc](./arc) | La classe astratta base di Xlink con tipo Arc. |
| [ArcroleReference](./arcrolereference) | Questa classe è usata per risolvere i valori personalizzati di arcrole che sono usati in un Linkbase o in un'istanza XBRL. |
| [ArcroleType](./arcroletype) | Questa classe è usata per definire il tipo di ruolo di arco personalizzato. |
| [CalculationArc](./calculationarc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arc. Definisce come i Concetti si relazionano tra loro a fini di calcolo. |
| [CalculationLink](./calculationlink) | Questa classe descrive le relazioni di calcolo tra i Concetti nelle tassonomie. |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | Questa classe è usata per il riferimento al linkbase di calcolo. |
| [Concept](./concept) | I Concetti sono definiti in due modi equivalenti. In senso sintattico, un concetto è una definizione di elemento XML Schema, che definisce l'elemento come appartenente al gruppo di sostituzione dell'elemento item o al gruppo di sostituzione dell'elemento tupla. A livello semantico, un concetto è una definizione di un tipo di fatto che può essere riportato sulle attività o sulla natura di un'attività commerciale. |
| [Context](./context) | Questa classe contiene l'entità, il periodo e lo scenario che collettivamente forniscono il contesto appropriato per comprendere i valori degli elementi. |
| [ContextEntity](./contextentity) | L'entità del [`Context`](../aspose.finance.xbrl/context). |
| [ContextPeriod](./contextperiod) | Il periodo del [`Context`](../aspose.finance.xbrl/context). |
| [ContextSenario](./contextsenario) | Lo scenario del [`Context`](../aspose.finance.xbrl/context). |
| [DefinitionArc](./definitionarc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arc. Definisce vari tipi di relazioni tra i Concetti. |
| [DefinitionLink](./definitionlink) | Questa classe è destinata a contenere una varietà di relazioni varie tra i Concetti nelle tassonomie. |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | Questa classe è usata per definire il riferimento al linkbase. |
| [DimensionMember](./dimensionmember) | La classe rappresenta un membro della dimensione. È definita in https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html. |
| [Fact](./fact) | Un fatto può essere semplice, nel qual caso i suoi valori devono essere espressi come contenuto semplice, e i fatti possono essere composti, nel qual caso il loro valore è costituito da altri fatti semplici e/o composti. I fatti semplici sono espressi usando [`Item`](../aspose.finance.xbrl/item). I fatti composti sono espressi usando [`Tuple`](../aspose.finance.xbrl/tuple)tuple. |
| [Footnote](./footnote) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Resource. È la sola risorsa consentita in [`FootnoteLink`](../aspose.finance.xbrl/footnotelink). |
| [FootnoteArc](./footnotearc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Arc. È contenuta in FootnoteLink. |
| [FootnoteLink](./footnotelink) | Questa classe contiene Locator, risorse e archi che descrivono relazioni irregolari tra i fatti in un'istanza XBRL. |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | Un item è un elemento nel gruppo di sostituzione per l'elemento item XBRL. Contiene il valore del fatto semplice e un riferimento al contesto (e all'unità per gli item numerici) necessario per interpretare correttamente quel fatto. |
| [Label](./label) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Resource. Sebbene ogni tassonomia definisca un unico insieme di elementi che rappresentano un insieme di Concetti di reporting aziendale, la documentazione XBRL leggibile dall'uomo per tali concetti, incluse le etichette (stringhe usate come nomi leggibili per ogni concetto) e altra documentazione esplicativa, è contenuta in un elemento risorsa nel label Linkbase. |
| [LabelArc](./labelarc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Arc. Connette i Concetti con risorse [`Label`](../aspose.finance.xbrl/label). |
| [LabelLink](./labellink) | Questa classe è destinata a contenere relazioni tra Concetti e documentazione testuale e etichette per tali concetti. |
| [LabelLinkbaseRef](./labellinkbaseref) | Questa classe è usata per il riferimento al linkbase di etichette. |
| [LinkbaseRef](./linkbaseref) | Questa classe è usata per il riferimento al linkbase. |
| [LinkbaseRefCollection](./linkbaserefcollection) | Collezione di riferimenti al linkbase dello schema. |
| [LoadOptions](./loadoptions) | La classe base per configurare le opzioni nel caricamento dei file per diversi tipi |
| [Loc](./loc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Locator. |
| [LocalCacheService](./localcacheservice) | Questa classe è un servizio di cache locale per file esterni di schema e linkbase. |
| [Locator](./locator) | La classe astratta base di Xlink di tipo Locator. |
| [PresentationArc](./presentationarc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Arc. Definisce come i Concetti si relazionano tra loro per la presentazione. |
| [PresentationLink](./presentationlink) | Questa classe è destinata a descrivere le relazioni di presentazione tra Concetti nelle tassonomie. |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | Questa classe è usata per il riferimento al linkbase di presentazione. |
| [QualifiedName](./qualifiedname) | Tipo di schema XML "QName" come definito nello spazio dei nomi http://www.w3.org/2001/XMLSchema. |
| [Reference](./reference) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Resource. Consente alle tassonomie XBRL di ancorare le definizioni dei Concetti a dichiarazioni autorevoli nella letteratura aziendale, finanziaria e contabile pubblicata. |
| [ReferenceArc](./referencearc) | Questa classe è un [`Xlink`](../aspose.finance.xbrl/xlink) di tipo Arc. Connette i Concetti con risorse di riferimento. |
| [ReferenceLink](./referencelink) | Questa classe è destinata a contenere relazioni tra Concetti e riferimenti a dichiarazioni autorevoli nella letteratura aziendale, finanziaria e contabile pubblicata che danno significato ai concetti. |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | Questa classe è usata per il riferimento al linkbase di riferimento. |
| [ReferencePart](./referencepart) | Il membro figlio di [`Reference`](../aspose.finance.xbrl/reference). |
| [Resource](./resource) | La classe astratta base di Xlink con tipo Resource. |
| [RoleReference](./rolereference) | Questa classe è usata nell'istanza XBRL per fare riferimento alle definizioni di eventuali valori di attributi di ruolo personalizzati utilizzati nei collegamenti a piè di pagina nell'istanza XBRL. |
| [RoleType](./roletype) | Questa classe è usata per definire il tipo di ruolo personalizzato. |
| [SaveOptions](./saveoptions) | Rappresenta le opzioni di salvataggio. |
| [SchemaRef](./schemaref) | Questa classe è un riferimento a uno Schema di Tassonomia che diventa parte del DTS che supporta l'istanza XBRL. |
| [SchemaRefCollection](./schemarefcollection) | Collezione di riferimenti allo schema. |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | Rappresenta le opzioni per salvare il report sec html. |
| [SimpleLink](./simplelink) | Tipo semplice Xlink. |
| [Tuple](./tuple) | Una tupla è un elemento nel gruppo di sostituzione per l'elemento tupla XBRL. Le tuple sono usate per collegare insieme le parti di un fatto composto. Quelle parti costitutive sono esse stesse fatti, ma devono essere interpretate alla luce l'una dell'altra. Ad esempio, il nome, l'età e la retribuzione di un direttore di un'azienda devono essere raggruppati insieme per essere compresi correttamente. |
| [Unit](./unit) | Questa classe è usata per specificare le unità in cui è stato misurato un elemento numerico. |
| [XbrlDocument](./xbrldocument) | Un documento XBRL che contiene una o più istanze XBRL. |
| [XbrlException](./xbrlexception) | L'eccezione che viene sollevata quando si verifica un errore specificato da Aspose.Finance.Xbrl. |
| [XbrlInstance](./xbrlinstance) | L'istanza XBRL è un frammento XML con elemento radice che ha un tag xbrl. L'istanza XBRL contiene fatti di report aziendali, con ogni fatto corrispondente a un [`Concept`](../aspose.finance.xbrl/concept) definito nel loro DTS di supporto. L'istanza XBRL contiene anche contesti e unità che forniscono informazioni aggiuntive necessarie per interpretare i fatti nell'istanza. |
| [XbrlInstanceCollection](./xbrlinstancecollection) | Collezione di istanze XBRL. |
| [Xlink](./xlink) | Classe astratta per tutti i tipi di collegamenti in XBRL, come link semplice, link esteso e così via. |
## Enumerazione

| Enumerazione | Descrizione |
| --- | --- |
| [ArcUse](./arcuse) | L'enumerazione di utilizzo dell'arco. |
| [ContextPeriodType](./contextperiodtype) | Enum del tipo [`ContextPeriod`](../aspose.finance.xbrl/contextperiod). |
| [ElementBalanceType](./elementbalancetype) | Enum del tipo di bilancio [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementPeriodType](./elementperiodtype) | Enum del tipo di periodo [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | Enum del tipo di sostituzione [`Concept`](../aspose.finance.xbrl/concept). |
| [ReferenceRole](./referencerole) | Enum del ruolo di riferimento. |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | Enum del tipo di unità. |
| [XbrlExceptionType](./xbrlexceptiontype) | Rappresenta il codice del tipo di eccezione personalizzata. |
| [XlinkType](./xlinktype) | Enum del tipo Xlink. |

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
