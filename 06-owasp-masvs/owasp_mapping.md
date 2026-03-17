# Tache 7 — Correspondance OWASP MASVS

## Norme de Reference : OWASP Mobile Application Security Verification Standard (MASVS v2.0)

---

## Tableau de Correspondance

| ID Constat | Description | ID MASVS | Exigence MASVS | Test MASTG | Gravite |
|---|---|---|---|---|---|
| HC-02 | Identifiants codes en dur dans le code source | MASVS-STORAGE-1 | Donnees sensibles absentes du binaire | MASTG-TEST-0001 | CRITIQUE |
| IDS-01 | SharedPreferences en clair (mode monde-lisible) | MASVS-STORAGE-1 | Donnees sensibles chiffrees au repos | MASTG-TEST-0003 | ELEVE |
| IDS-02 | Base de donnees SQLite non chiffree | MASVS-STORAGE-2 | Pas de donnees sensibles dans les journaux | MASTG-TEST-0005 | ELEVE |
| IDS-03 | Donnees sensibles sur stockage externe | MASVS-STORAGE-1 | Stockage dans des emplacements non securises | MASTG-TEST-0010 | MOYEN |
| NET-01 | Trafic HTTP non chiffre autorise | MASVS-NETWORK-1 | TLS utilise pour toutes les communications | MASTG-TEST-0020 | ELEVE |
| NET-02 | Absence d'epinglage de certificat | MASVS-NETWORK-2 | Validation des certificats respectee | MASTG-TEST-0021 | ELEVE |
| SQLi-01 | Injection SQL via entree non validee | MASVS-CODE-4 | Requetes SQL parametrees uniquement | MASTG-TEST-0030 | CRITIQUE |
| IV-01 | Traversee de repertoire via chemin non valide | MASVS-CODE-4 | Validation des entrees respectee | MASTG-TEST-0031 | ELEVE |
| MAN-01 | `android:debuggable="true"` | MASVS-RESILIENCE-2 | Application non deboguable en production | MASTG-TEST-0040 | ELEVE |
| MAN-02 | `android:allowBackup="true"` | MASVS-STORAGE-1 | Sauvegarde desactivee | MASTG-TEST-0004 | MOYEN |
| MAN-03 | Activites exportees sans protection | MASVS-PLATFORM-1 | Composants non exportes inutilement | MASTG-TEST-0035 | ELEVE |
| HC-01 | Cle API codee en dur | MASVS-STORAGE-1 | Pas de cles integrees | MASTG-TEST-0001 | ELEVE |

---

## Couverture par Categorie MASVS

### MASVS-STORAGE (Stockage de Donnees)
- V1 : Bonnes pratiques de stockage de donnees — NON CONFORME (multiples problemes de stockage en clair)
- V2 : Pas de donnees sensibles dans les journaux — CONFORME (aucune journalisation de donnees sensibles)

### MASVS-NETWORK (Communication Reseau)
- V1 : Communication reseau securisee — NON CONFORME (HTTP clair, pas d'epinglage)

### MASVS-PLATFORM (Interaction Plateforme)
- V1 : Permissions applicatives — NON CONFORME (permissions dangereuses excessives)

### MASVS-CODE (Qualite du Code)
- V4 : Validation des entrees — NON CONFORME (injection SQL, traversee de repertoire)

### MASVS-RESILIENCE (Protection contre la Manipulation)
- V2 : Anti-debogage — NON CONFORME (debuggable=true)

---

## Tests MASTG Complementaires Recommandes

| Test MASTG | Description | Constats Applicables |
|---|---|---|
| MASTG-TEST-0001 | Test de donnees sensibles dans le stockage local | HC-01, HC-02 |
| MASTG-TEST-0003 | Test de partage de donnees avec des tiers | IDS-01 |
| MASTG-TEST-0005 | Test du stockage local pour donnees sensibles | IDS-02 |
| MASTG-TEST-0020 | Test du trafic non chiffre | NET-01 |
| MASTG-TEST-0021 | Test de la configuration TLS | NET-02 |
| MASTG-TEST-0030 | Test d'injection SQL | SQLi-01 |
| MASTG-TEST-0040 | Test de debogage de l'application | MAN-01 |

---

## Bilan de Conformite MASVS

| Niveau | Statut |
|---|---|
| MASVS-L1 (Standard) | NON CONFORME |
| MASVS-L2 (Haute Securite) | NON CONFORME |
| MASVS-R (Resilience) | NON CONFORME |
