# Rapport Final d'Audit de Securite Mobile

---

**Redige par :** Wissal Mokdad
**Encadrant :** Lachgar
**Date :** 17 Mars 2026
**Application cible :** DIVA (Damn Insecure and Vulnerable App) — Beta
**Outil d'analyse :** MobSF 3.9.7
**Environnement :** Mobexler VM

---

## 1. Resume Executif

L'analyse statique de l'application DIVA-beta.apk realisee avec MobSF a revele un **niveau de risque ELEVE**, avec un score de securite de **35/100**. L'application presente de nombreuses vulnerabilites critiques rendant toute mise en production impossible sans remediation complete.

**Verdict : L'application NE PEUT PAS etre deployee en production dans son etat actuel.**

---

## 2. Informations sur l'Application

| Champ          | Valeur                                   |
|----------------|------------------------------------------|
| Package        | `jakhar.aseem.diva`                      |
| Version        | 1.0 Beta                                 |
| SDK Minimum    | API 15 (Android 4.0.3)                   |
| SDK Cible      | API 25 (Android 7.1)                     |
| Score MobSF    | 35 / 100                                 |
| Niveau de risque | ELEVE                                  |
| SHA-256        | `68df00e46697b1afeca4c8543a50a49fc6a9eca06d5db89fa4d96a5c` |

---

## 3. Synthese des Vulnerabilites

### 3.1 Vulnerabilites Critiques

#### VC-01 — Injection SQL (CVSS : 9.8)
- **Localisation :** `SQLInjectionActivity.java`
- **Description :** L'entree utilisateur est directement concatenee dans une requete SQL brute via `rawQuery()`.
- **Impact :** Extraction complete de la base de donnees, contournement de l'authentification.
- **MASVS :** MASVS-CODE-4
- **Remediation :** Utiliser des `PreparedStatement` ou l'API parametree de `SQLiteDatabase`.

#### VC-02 — Identifiants Codes en Dur (CVSS : 9.1)
- **Localisation :** `HardcodeActivity.java`, `HardcodeActivity2.java`
- **Description :** Les mots de passe et cles API sont definis comme constantes statiques dans le code source.
- **Impact :** Compromission des comptes et services associes.
- **MASVS :** MASVS-STORAGE-1
- **Remediation :** Externaliser vers un service de gestion de secrets (ex : Android Keystore).

---

### 3.2 Vulnerabilites Elevees

#### VH-01 — Stockage Insecurise des Donnees (CVSS : 7.0)
- **Description :** Mots de passe stockes en clair dans SharedPreferences (MODE_WORLD_READABLE) et SQLite.
- **MASVS :** MASVS-STORAGE-1
- **Remediation :** Chiffrer avec AES-256 ; utiliser `EncryptedSharedPreferences` ou SQLCipher.

#### VH-02 — Trafic HTTP Non Chiffre (CVSS : 7.5)
- **Description :** Absence de `network_security_config.xml`, trafic HTTP autorise par defaut.
- **MASVS :** MASVS-NETWORK-1
- **Remediation :** Forcer TLS 1.2+, configurer `cleartextTrafficPermitted="false"`.

#### VH-03 — Application Deboguable en Production (CVSS : 7.2)
- **Description :** `android:debuggable="true"` dans le manifeste.
- **MASVS :** MASVS-RESILIENCE-2
- **Remediation :** Supprimer ce drapeau dans les versions de production.

#### VH-04 — Composants Exportes sans Protection (CVSS : 6.8)
- **Description :** 5 activites exportees sans verification de permission.
- **MASVS :** MASVS-PLATFORM-1
- **Remediation :** Ajouter `android:exported="false"` ou definir des permissions personnalisees.

#### VH-05 — Traversee de Repertoire (CVSS : 7.0)
- **Description :** Chemin de fichier non valide passe via Intent sans validation.
- **MASVS :** MASVS-CODE-4
- **Remediation :** Valider et normaliser tous les chemins de fichiers.

---

### 3.3 Vulnerabilites Moyennes

| ID    | Description                             | CVSS | MASVS            |
|-------|------------------------------------------|------|------------------|
| VM-01 | Sauvegarde ADB activee (`allowBackup=true`) | 5.5 | MASVS-STORAGE-1 |
| VM-02 | Donnees sensibles sur stockage externe  | 5.3  | MASVS-STORAGE-1  |
| VM-03 | Absence d'epinglage de certificat       | 5.9  | MASVS-NETWORK-2  |

---

## 4. Faux Positifs Identifies

| Constat                                  | Justification                                            |
|------------------------------------------|----------------------------------------------------------|
| `Log.d()` avec donnees potentiellement sensibles | Present uniquement dans les builds de debogage   |
| `WebView.setJavaScriptEnabled(true)`     | Requis pour le contenu web intentionnel de l'application |

---

## 5. Correspondance OWASP MASVS

| Categorie MASVS    | Statut        |
|--------------------|---------------|
| MASVS-STORAGE      | Non conforme  |
| MASVS-NETWORK      | Non conforme  |
| MASVS-PLATFORM     | Non conforme  |
| MASVS-CODE         | Non conforme  |
| MASVS-RESILIENCE   | Non conforme  |

---

## 6. Plan de Remediation Prioritaire

| Priorite | Action                                          | Delai          |
|----------|-------------------------------------------------|----------------|
| Critique | Corriger l'injection SQL                        | Immediat       |
| Critique | Supprimer les identifiants codes en dur         | Immediat       |
| Elevee   | Chiffrer le stockage local                      | Moins d'1 semaine |
| Elevee   | Forcer HTTPS + desactiver cleartext             | Moins d'1 semaine |
| Moyenne  | Desactiver le mode debogage en production       | Moins de 2 semaines |
| Moyenne  | Restreindre les composants exportes             | Moins de 2 semaines |
| Faible   | Desactiver `android:allowBackup`                | Moins d'1 mois |

---

## 7. Conclusion

L'application DIVA presente **12 vulnerabilites** dont 2 de niveau critique, 5 de niveau eleve et 3 de niveau moyen. Ces failles couvrent l'ensemble des categories OWASP MASVS et illustrent les risques associes aux mauvaises pratiques de developpement mobile.

Une remediation complete est indispensable avant tout deploiement en environnement de production.

---

*Rapport redige par Wissal Mokdad — Lab 6 Securite Mobile — Encadrant : Lachgar — 17 Mars 2026*
