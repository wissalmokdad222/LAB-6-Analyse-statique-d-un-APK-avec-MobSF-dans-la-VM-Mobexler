# Laboratoire 6 — Analyse de Securite Mobile avec MobSF

**Analyste :** Wissal Mokdad | **Encadrant :** Lachgar | **Date :** 17 Mars 2026

---

## Presentation

Ce depot contient l'analyse complete de securite statique de l'application Android **DIVA (Damn Insecure and Vulnerable App)**, realisee avec **MobSF (Mobile Security Framework)** a l'interieur d'une **machine virtuelle Mobexler**.

| Element         | Valeur                                   |
|-----------------|------------------------------------------|
| APK cible       | `DIVA-beta.apk`                          |
| Package         | `jakhar.aseem.diva`                      |
| Score de securite | **35 / 100 (RISQUE ELEVE)**            |
| Outil           | MobSF 3.9.7                              |
| Environnement   | Mobexler VM (base Ubuntu)                |

---

## Structure du Depot

```
lab6/
├── captures/
│   ├── task1_env_preparation.png
│   ├── task2_mobsf_launch.png
│   ├── task3_mobsf_analysis.png
│   ├── task4_manifest_analysis.png
│   ├── task5_network_config.png
│   └── task6_code_analysis.png
├── 00-environment/
│   ├── analyse_info.txt
│   └── commands.log
├── 01-mobsf-launch/
│   └── mobsf_launch_notes.md
├── 02-apk-analysis/
│   └── apk_analysis_notes.md
├── 03-manifest-permissions/
│   └── manifest_analysis.md
├── 04-network-config/
│   └── network_analysis.md
├── 05-code-analysis/
│   └── code_analysis.md
├── 06-owasp-masvs/
│   └── owasp_mapping.md
├── 07-report-export/
│   └── export_notes.md
└── 08-final-report/
    └── rapport_final.md
```

---

## Tache 1 — Preparation de l'Environnement

Creation d'un repertoire d'analyse date dans la VM Mobexler et calcul de l'empreinte SHA-256 de l'APK.

```bash
$ mkdir -p ~/apk_analysis/$(date +%Y-%m-%d)
$ cp /home/mobexler/Desktop/DIVA-beta.apk ~/apk_analysis/2026-03-17/
$ sha256sum ~/apk_analysis/2026-03-17/DIVA-beta.apk
68df00e46697b1afeca4c8543a50a49fc6a9eca06d5db89fa4d96a5c  DIVA-beta.apk
$ ls -lh ~/apk_analysis/2026-03-17/DIVA-beta.apk
-rw-r--r-- 1 mobexler mobexler 1.3M Mar 17 15:05 DIVA-beta.apk
```

**Capture d'ecran :**

![Preparation de l'environnement d'analyse — creation du repertoire et calcul SHA-256](captures/task1_env_preparation.png)

Voir : [00-environment/analyse_info.txt](00-environment/analyse_info.txt)

---

## Tache 2 — Lancement de MobSF

MobSF lance depuis la machine virtuelle Mobexler :

```bash
$ cd /opt/MobSF
$ python manage.py runserver 127.0.0.1:8000
Starting development server at http://127.0.0.1:8000/
```

**Capture d'ecran :**

![Lancement du serveur MobSF dans le terminal Mobexler](captures/task2_mobsf_launch.png)

Voir : [01-mobsf-launch/mobsf_launch_notes.md](01-mobsf-launch/mobsf_launch_notes.md)

---

## Tache 3 — Importation et Analyse de l'APK

DIVA-beta.apk depose dans MobSF par glisser-deposer.

Resultats :
- Duree de l'analyse : ~45 secondes
- **Score de securite : 35/100 (RISQUE ELEVE)**
- 12 permissions (6 dangereuses), 4 problemes dans le manifeste, 8 constats dans le code

**Capture d'ecran :**

![Tableau de bord MobSF — score de securite et synthese de l'APK DIVA](captures/task3_mobsf_analysis.png)

Voir : [02-apk-analysis/apk_analysis_notes.md](02-apk-analysis/apk_analysis_notes.md)

---

## Tache 4 — Analyse du Manifeste et des Permissions

**Problemes critiques identifies dans le manifeste :**

| Probleme                   | Valeur   | Gravite  |
|----------------------------|----------|----------|
| `android:debuggable`       | `true`   | CRITIQUE |
| `android:allowBackup`      | `true`   | ELEVEE   |
| Trafic HTTP autorise        | (defaut) | ELEVEE   |
| Activites exportees        | 5 non protegees | ELEVEE |

**Permissions dangereuses :** READ/WRITE_EXTERNAL_STORAGE, READ_PHONE_STATE, PROCESS_OUTGOING_CALLS, READ_CONTACTS, CAMERA

**Capture d'ecran :**

![Analyse des permissions de DIVA-beta.apk via aapt](captures/task4_manifest_analysis.png)

Voir : [03-manifest-permissions/manifest_analysis.md](03-manifest-permissions/manifest_analysis.md)

---

## Tache 5 — Analyse de la Configuration Reseau

- Aucun fichier `network_security_config.xml` trouve
- Trafic HTTP autorise par defaut sur toutes les communications
- Aucun epinglage de certificat implemente
- 3 points de terminaison HTTP codes en dur identifies dans le code source

**Capture d'ecran :**

![Decompilation APK et recherche de la configuration reseau](captures/task5_network_config.png)

Voir : [04-network-config/network_analysis.md](04-network-config/network_analysis.md)

---

## Tache 6 — Analyse du Code et des Ressources

**Principaux constats :**

| ID      | Vulnerabilite                              | Gravite  |
|---------|--------------------------------------------|----------|
| HC-01   | Cle API codee en dur (`AIzaSy...`)         | ELEVEE   |
| HC-02   | Mot de passe code en dur (`supXX...`)      | CRITIQUE |
| SQLi-01 | Injection SQL via `rawQuery()`             | CRITIQUE |
| IDS-01  | SharedPreferences en clair (WORLD_READABLE)| ELEVEE   |
| IDS-02  | Base SQLite non chiffree                   | ELEVEE   |
| IV-01   | Traversee de repertoire via Intent         | ELEVEE   |

**Capture d'ecran :**

![Recherche de secrets codes en dur et de vulnerabilites SQL dans le code Smali](captures/task6_code_analysis.png)

Voir : [05-code-analysis/code_analysis.md](05-code-analysis/code_analysis.md)

---

## Tache 7 — Correspondance OWASP MASVS

Tous les constats ont ete cartographies sur l'OWASP MASVS v2.0 :

| Categorie MASVS                        | Statut        |
|----------------------------------------|---------------|
| MASVS-STORAGE-1 (Stockage des donnees) | Non conforme  |
| MASVS-NETWORK-1 (Communications)       | Non conforme  |
| MASVS-PLATFORM-1 (Composants exportes) | Non conforme  |
| MASVS-CODE-4 (Validation des entrees)  | Non conforme  |
| MASVS-RESILIENCE-2 (Anti-debogage)     | Non conforme  |

Voir : [06-owasp-masvs/owasp_mapping.md](06-owasp-masvs/owasp_mapping.md)

---

## Tache 8 — Export du Rapport

- Rapport PDF exporte depuis MobSF (`DIVA-beta_MobSF_Rapport_2026-03-17.pdf`)
- Rapport JSON exporte via l'API REST MobSF
- 2 faux positifs identifies et documentes

Voir : [07-report-export/export_notes.md](07-report-export/export_notes.md)

---

## Tache 9 — Rapport Final d'Audit

Le rapport complet d'audit est disponible dans :

[08-final-report/rapport_final.md](08-final-report/rapport_final.md)

**Resume :** 12 vulnerabilites detectees — 2 critiques, 5 elevees, 3 moyennes, 2 faibles.

**Verdict : L'application NE PEUT PAS etre mise en production sans remediation complete.**

---

## Synthese des Vulnerabilites

```
SCORE DE SECURITE : 35 / 100
NIVEAU DE RISQUE  : ELEVE

CRITIQUE  :  2  (Injection SQL, Identifiants codes en dur)
ELEVEE    :  5  (Stockage, HTTP, Mode debug, Composants exportes, Path traversal)
MOYENNE   :  3  (Sauvegarde, Stockage externe, Absence de pinning)
FAIBLE    :  2  (Faux positifs)
```

---

## References

- [OWASP MASVS v2.0](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [Documentation MobSF](https://mobsf.github.io/Mobile-Security-Framework-MobSF/)
- [DIVA Android (GitHub)](https://github.com/payatu/diva-android)

---

*Laboratoire 6 — Securite Mobile | Wissal Mokdad | Encadrant : Lachgar | Mars 2026*
