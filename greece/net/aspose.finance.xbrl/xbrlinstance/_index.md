---
title: "XbrlInstance"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Το XBRL instance είναι ένα τμήμα XML με στοιχείο ρίζας που έχει ετικέτα xbrl. Το XBRL instance περιέχει στοιχεία επιχειρηματικών αναφορών, με κάθε στοιχείο να αντιστοιχεί σε Concept./concept που ορίζεται στο υποστηρικτικό DTS τους. Το XBRL instance περιέχει επίσης συμφραζόμενα και μονάδες που παρέχουν πρόσθετες πληροφορίες που απαιτούνται για την ερμηνεία των στοιχείων στην περίπτωση."
type: docs
weight: 8250
url: /el/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

Το XBRL instance είναι ένα τμήμα XML με στοιχείο ρίζας που έχει ετικέτα xbrl. Το XBRL instance περιέχει στοιχεία επιχειρηματικών αναφορών, με κάθε στοιχείο να αντιστοιχεί σε [`Concept`](../concept) που ορίζεται στο υποστηρικτικό DTS τους. Το XBRL instance περιέχει επίσης συμφραζόμενα και μονάδες που παρέχουν πρόσθετες πληροφορίες που απαιτούνται για την ερμηνεία των στοιχείων στην περίπτωση.

```csharp
public class XbrlInstance
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των αντικειμένων [`ArcroleReference`](../arcrolereference) στο XBRL instance. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των αντικειμένων [`Context`](../context) στο XBRL instance. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Λαμβάνει τη συλλογή των αντικειμένων [`Fact`](../fact) στο XBRL instance. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των αντικειμένων [`FootnoteLink`](../footnotelink) στο XBRL instance. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Λαμβάνει τη συλλογή των αντικειμένων [`Item`](../item) στο XBRL instance. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Λαμβάνει το [`LinkbaseRefCollection`](./linkbaserefcollection) στο [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των αντικειμένων [`RoleReference`](../rolereference) στο στιγμιότυπο XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Λαμβάνει ή ορίζει τη θέση του σχήματος |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Λαμβάνει τη συλλογή SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των αντικειμένων [`Unit`](../unit) στο στιγμιότυπο XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Λαμβάνει τη συλλογή των σφαλμάτων επικύρωσης. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Λαμβάνει το [`XbrlDocument`](./xbrldocument) που περιέχει αυτό το στιγμιότυπο. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Δημιουργεί ένα νέο στοιχείο. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Λαμβάνει όλες τις συλλογές αναφορών linkbase στο στιγμιότυπο XBRL και τις αναφορές σχήματος. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Λαμβάνει το ArcroleType που έχει το συγκεκριμένο uri. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Λαμβάνει την έννοια που έχει το καθορισμένο αναγνωριστικό. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Λαμβάνει την έννοια με βάση τον εντοπιστή. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Λαμβάνει την έννοια που έχει το καθορισμένο όνομα. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Λαμβάνει την έννοια που έχει το καθορισμένο uri και όνομα. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Λαμβάνει το context που έχει το συγκεκριμένο id. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Λαμβάνει τους συνδέσμους παρουσίασης στο στιγμιότυπο XBRL. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Λαμβάνει το RoleType που έχει το καθορισμένο uri. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Λαμβάνει τη μονάδα που έχει το καθορισμένο id. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Ελέγχει εάν αυτό το στιγμιότυπο XBRL είναι έγκυρο. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Επικυρώνει αυτό το στιγμιότυπο XBRL. |

### Δείτε επίσης

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
