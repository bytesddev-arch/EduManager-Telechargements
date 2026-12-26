# EduManager DZ — Téléchargements

Gestion des écoles privées, groupes scolaires et centres de formation : élèves et familles, classes, appel, notes et bulletins,
examens nationaux, mensualités, factures et caisse, comptabilité, personnel et paie, transport, messages aux parents.
Poste Windows, serveur de l'établissement et téléphone Android.

Chaque version se trouve dans **[Releases](../../releases)**.

| Fichier | Pour qui |
|---|---|
| `EduManager-<version>-Setup.exe` | **L'édition complète** : tous les modules (une seule édition) |
| `EduManager-Android-<version>.apk` | Le téléphone et la tablette (direction, secrétariat, caisse, enseignants, chauffeurs, parents), à installer directement |

L'édition fonctionne **14 jours en essai**, puis demande une **licence** (activation en ligne, ou sans Internet par code).

## Vérifier un fichier

Chaque fichier a son empreinte `.sha256`. Sous Windows (PowerShell) :

```
Get-FileHash .\EduManager-0.5.0-Setup.exe -Algorithm SHA256
```

L'empreinte affichée doit être identique à celle du fichier `.sha256` correspondant.
