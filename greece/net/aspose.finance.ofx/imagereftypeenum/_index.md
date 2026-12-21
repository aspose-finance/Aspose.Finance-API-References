---
title: "ImageRefTypeEnum"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Απαριθμός τύπου αναφοράς εικόνας."
type: docs
weight: 2320
url: /el/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Απαριθμός τύπου αναφοράς εικόνας.

```csharp
public enum ImageRefTypeEnum
```

### Values

| Όνομα | Value | Περιγραφή |
| --- | --- | --- |
| OPAQUE | `0` | Η εικόνα προσπελάζεται μέσω ενός ρητού OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest) αιτήματος, το οποίο θα ακολουθηθεί από τα δεδομένα της εικόνας. |
| URL | `1` | Η εικόνα προσπελάζεται άμεσα μέσω του παρεχόμενου URL. Η εικόνα δεν μπορεί να ανακτηθεί μέσω ενός OFX αιτήματος εικόνας. Η προσδοκία είναι ότι ο πελάτης δεν θα παρέχει έλεγχο ταυτότητας και θα ακολουθήσει απλώς το παρεχόμενο URL. |
| FORMURL | `2` | Η εικόνα προσπελάζεται άμεσα μέσω ενός κωδικοποιημένου URL. Η εικόνα δεν μπορεί να ανακτηθεί μέσω ενός OFX αιτήματος εικόνας. Η προσδοκία είναι ότι ο πελάτης θα στείλει έλεγχο ταυτότητας στον διακομιστή. |

### Δείτε επίσης

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
