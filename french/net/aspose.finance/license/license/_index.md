---
title: "Licence"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Initialise une nouvelle instance de cette classe."
type: docs
weight: 10
url: /fr/net/aspose.finance/license/license/
---
## License constructor

Initialise une nouvelle instance de cette classe.

```csharp
public License()
```

### Exemples

Dans cet exemple, une tentative sera faite pour trouver un fichier de licence nommé MyLicense.lic dans le dossier contenant le composant, dans le dossier contenant l'assembly appelant, dans le dossier de l'assembly d'entrée et enfin dans les ressources intégrées de l'assembly appelant.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

le fichier jar du composant:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Voir aussi

* class [License](../../license)
* namespace [Aspose.Finance](../../license)
* assembly [Aspose.Finance](../../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
