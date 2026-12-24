# EduManager DZ — Téléchargements

Gestion des écoles privées, groupes scolaires et centres de formation : élèves et familles, classes, appel, notes et bulletins,
mensualités et caisse, personnel et paie, transport, messages aux parents. Poste Windows, serveur de l'établissement et téléphone Android.

Chaque version se trouve dans **[Releases](../../releases)**.

| Fichier | Pour qui |
|---|---|
| `EduManager-Starter-<version>-Setup.exe` | La gestion courante d'une école (élèves, classes, appel, notes, mensualités, documents, messages) |
| `EduManager-Business-<version>-Setup.exe` | L'école organisée (+ emplois du temps, examens nationaux, vie scolaire, caisse, personnel et paie, transport) |
| `EduManager-Enterprise-<version>-Setup.exe` | Le groupe scolaire (+ espace parents sur téléphone, assistant, rôles avancés) |
| `EduManager-Android-<version>.apk` | Le téléphone et la tablette (enseignants, parents, direction), à installer directement |

Chaque édition fonctionne **14 jours en essai**, puis demande une **licence** (activation en ligne, ou sans Internet par code).

## Vérifier un fichier

Chaque fichier a son empreinte `.sha256`. Sous Windows (PowerShell) :

```
Get-FileHash .\EduManager-Business-0.1.0-Setup.exe -Algorithm SHA256
```

L'empreinte affichée doit être identique à celle du fichier `.sha256` correspondant.
