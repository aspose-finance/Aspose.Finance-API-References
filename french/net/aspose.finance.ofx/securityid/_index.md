---
title: "SecurityId"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Les titres doivent être identifiés de manière cohérente afin de permettre aux applications clientes de préparer des rapports d'investissement précis pour tous les comptes d'investissement des utilisateurs, même dans plusieurs institutions financières. À ce jour, ni le nom d'un titre ni son symbole ne sont normalisés. Par conséquent, OFX utilise les numéros CUSIP, un identifiant alphanumérique unique de 9 caractères, pour identifier les titres. Les numéros CUSIP sont disponibles pour la grande majorité des titres négociés aujourd'hui, y compris ceux qui n'ont pas de symbole comme les obligations. Pour un titre qui ne possède pas de CUSIP, une institution financière doit suivre la procédure standard consistant à attribuer un CUSIP en s'utilisant comme émetteur afin d'éviter tout conflit avec un autre CUSIP."
type: docs
weight: 5230
url: /fr/net/aspose.finance.ofx/securityid/
---
## SecurityId class

Les titres doivent être identifiés de manière cohérente afin de permettre aux applications clientes de préparer des rapports d'investissement précis pour tous les comptes d'investissement des utilisateurs, même dans plusieurs institutions financières. À ce jour, ni le nom d’un titre ni son symbole ne sont standardisés. Par conséquent, OFX utilise les numéros CUSIP (un identifiant alphanumérique unique à 9 caractères) pour identifier les titres. Les numéros CUSIP sont disponibles pour la grande majorité des titres négociés aujourd'hui, y compris ceux qui n'ont pas de symbole comme les obligations. Pour un titre qui ne possède pas de CUSIP, une institution financière doit suivre la procédure standard consistant à attribuer un CUSIP en s'utilisant comme émetteur afin d'éviter tout conflit avec un autre CUSIP.

```csharp
public class SecurityId
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [SecurityId](securityid)() | Initialise une nouvelle instance de la classe [`SecurityId`](../securityid). |

## Propriétés

| Nom | Description |
| --- | --- |
| [UniqueId](../../aspose.finance.ofx/securityid/uniqueid) { get; set; } | Obtient ou définit l'identifiant unique du titre. CUSIP pour les institutions financières américaines. |
| [UniqueIdType](../../aspose.finance.ofx/securityid/uniqueidtype) { get; set; } | Obtient ou définit le nom de la norme utilisée pour identifier le titre, c’est‑à‑dire « CUSIP » pour les institutions financières aux États‑Unis. |

### Voir aussi

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
