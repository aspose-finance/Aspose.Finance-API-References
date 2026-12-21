---
title: "Άδεια"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Παρέχει μεθόδους για την αδειοδότηση του στοιχείου."
type: docs
weight: 10
url: /el/net/aspose.finance/license/
---
## License class

Παρέχει μεθόδους για την αδειοδότηση του στοιχείου.

```csharp
public class License
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [License](license)() | Αρχικοποιεί ένα νέο αντικείμενο αυτής της κλάσης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense)(Stream) | Αδειοδοτεί το στοιχείο. |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense_1)(string) | Αδειοδοτεί το στοιχείο. |

### Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο άδειας με όνομα MyLicense.lic στον φάκελο που περιέχει το στοιχείο, στον φάκελο που περιέχει το καλούντα σύνολο, στον φάκελο του κύριου συνόλου και, στη συνέχεια, στους ενσωματωμένους πόρους του καλούντα συνόλου.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

το αρχείο jar του στοιχείου:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Δείτε επίσης

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
