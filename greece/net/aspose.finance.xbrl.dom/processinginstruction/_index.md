---
title: "ProcessingInstruction"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Η κλάση αντιπροσωπεύει μια οδηγία επεξεργασίας που χρησιμοποιείται στο XML ως τρόπος διατήρησης πληροφοριών ειδικών για τον επεξεργαστή στο κείμενο του εγγράφου."
type: docs
weight: 7480
url: /el/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

Η κλάση αντιπροσωπεύει μια \"εντολή επεξεργασίας\", η οποία χρησιμοποιείται στο XML ως τρόπος διατήρησης πληροφοριών ειδικών για τον επεξεργαστή στο κείμενο του εγγράφου.

```csharp
public class ProcessingInstruction : CharacterData
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Λαμβάνει το απόλυτο βασικό URI αυτού του κόμβου ή null εάν η υλοποίηση δεν μπόρεσε να αποκτήσει ένα απόλυτο URI. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Λαμβάνει τους θυγατρικούς κόμβους. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Λαμβάνει ή ορίζει τα δεδομένα χαρακτήρων του κόμβου που υλοποιεί αυτή τη διεπαφή. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Λαμβάνει το πρώτο παιδί αυτού του κόμβου. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Λαμβάνει αν αυτός ο κόμβος έχει παιδιά. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Λαμβάνει το τελευταίο παιδί αυτού του κόμβου. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Λαμβάνει τον αριθμό των 16-bit μονάδων που είναι διαθέσιμες μέσω των δεδομένων. Αυτό μπορεί να έχει τιμή μηδέν, δηλαδή οι κόμβοι CharacterData μπορεί να είναι κενά. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Λαμβάνει το τοπικό μέρος του πλήρους ονόματος αυτού του κόμβου. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Λαμβάνει το URI του χώρου ονομάτων αυτού του κόμβου. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Λαμβάνει τον κόμβο που ακολουθεί αμέσως αυτόν τον κόμβο. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Λαμβάνει το όνομα αυτής της οδηγίας επεξεργασίας. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Λαμβάνει τον τύπο του κόμβου. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Λαμβάνει ή ορίζει την τιμή αυτού του κόμβου, ανάλογα με τον τύπο του. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Λαμβάνει το αντικείμενο εγγράφου που συνδέεται με αυτόν τον κόμβο. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Λαμβάνει τον γονικό κόμβο. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Λαμβάνει ή ορίζει το πρόθεμα του χώρου ονομάτων αυτού του κόμβου. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Λαμβάνει τον κόμβο που προηγείται αμέσως αυτού του κόμβου. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Λαμβάνει ή ορίζει το κείμενο περιεχομένου αυτού του κόμβου και των απογόνων του. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Προσθέτει τον κόμβο newChild στο τέλος της λίστας παιδιών αυτού του κόμβου. |
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Προσθέτει τη συμβολοσειρά στο τέλος των δεδομένων χαρακτήρων του κόμβου. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Αφαιρεί μια περιοχή περιεχομένου από τον κόμβο. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Εισάγει μια συμβολοσειρά στην καθορισμένη μετατόπιση. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Αφαιρεί τον κόμβο παιδί που υποδεικνύεται από old child από τη λίστα παιδιών. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Αντικαθιστά τον κόμβο παιδί old child με new child στη λίστα παιδιών και επιστρέφει τον κόμβο old child. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Αντικαθιστά τους χαρακτήρες που ξεκινούν στην καθορισμένη μετατόπιση με την καθορισμένη συμβολοσειρά. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Εξάγει μια περιοχή δεδομένων από τον κόμβο. |

### Δείτε επίσης

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
