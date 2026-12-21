---
title: "Node"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Η κλάση Node είναι ο κύριος τύπος δεδομένων για ολόκληρο το μοντέλο αντικειμένου Document. Αντιπροσωπεύει έναν μοναδικό κόμβο στο δέντρο του εγγράφου."
type: docs
weight: 7460
url: /el/net/aspose.finance.xbrl.dom/node/
---
## Node class

Η κλάση Node είναι ο κύριος τύπος δεδομένων για ολόκληρο το μοντέλο αντικειμένου Document. Αντιπροσωπεύει έναν μοναδικό κόμβο στο δέντρο του εγγράφου.

```csharp
public abstract class Node
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Λαμβάνει το απόλυτο βασικό URI αυτού του κόμβου ή null εάν η υλοποίηση δεν μπόρεσε να αποκτήσει ένα απόλυτο URI. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Λαμβάνει τους θυγατρικούς κόμβους. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Λαμβάνει το πρώτο παιδί αυτού του κόμβου. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Λαμβάνει αν αυτός ο κόμβος έχει παιδιά. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Λαμβάνει το τελευταίο παιδί αυτού του κόμβου. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Λαμβάνει το τοπικό μέρος του πλήρους ονόματος αυτού του κόμβου. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Λαμβάνει το URI του χώρου ονομάτων αυτού του κόμβου. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Λαμβάνει τον κόμβο που ακολουθεί αμέσως αυτόν τον κόμβο. Εάν δεν υπάρχει τέτοιος κόμβος, επιστρέφει null. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Λαμβάνει το όνομα του κόμβου, ανάλογα με τον τύπο του. |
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
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Αφαιρεί τον κόμβο παιδί που υποδεικνύεται από old child από τη λίστα παιδιών. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Αντικαθιστά τον κόμβο παιδί old child με new child στη λίστα παιδιών και επιστρέφει τον κόμβο old child. |

## Fields

| Όνομα | Περιγραφή |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Τύπος κόμβου σχολίου. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Τύπος κόμβου εγγράφου. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Τύπος κόμβου τύπου εγγράφου. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Τύπος κόμβου στοιχείου. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Τύπος κόμβου οδηγίας επεξεργασίας. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Τύπος κόμβου κειμένου. |

### Δείτε επίσης

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
