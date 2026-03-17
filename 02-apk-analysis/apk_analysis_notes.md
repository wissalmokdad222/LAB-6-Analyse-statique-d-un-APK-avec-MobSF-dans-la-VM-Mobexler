# Tache 3 — Importation et Analyse de l'APK

## Application Cible

| Champ       | Valeur                                  |
|-------------|------------------------------------------|
| Package     | `jakhar.aseem.diva`                     |
| Nom         | DIVA (Damn Insecure and Vulnerable App) |
| Version     | 1.0 (Beta)                              |
| SDK minimum | API 15 (Android 4.0.3)                  |
| SDK cible   | API 25 (Android 7.1)                    |
| Taille      | ~1.3 Mo                                 |
| SHA-256     | `68df00e46697b1afeca4c8543a50a49fc6a9eca06d5db89fa4d96a5c` |

## Score de Securite MobSF

```
SCORE DE SECURITE : 35 / 100
NIVEAU DE RISQUE  : ELEVE
```

## Capture d'ecran

![Tableau de bord MobSF apres analyse de DIVA-beta.apk](../captures/task3_mobsf_analysis.png)

## Synthese de l'Analyse MobSF

| Categorie    | Problemes Detectes | Gravite      |
|--------------|--------------------|--------------|
| Permissions  | 12 total, 6 dangereuses | ELEVE   |
| Manifeste    | 4 vulnerabilites        | ELEVE   |
| Code         | 8 resultats             | MOYEN-ELEVE |
| Reseau       | 2 problemes             | ELEVE   |
| Binaire      | 1 probleme              | FAIBLE  |

## Chronometrie
- Duree du depot       : ~3 secondes
- Duree de l'analyse   : ~42 secondes
- Duree totale         : ~45 secondes

## Principales Constatations
1. Trafic HTTP non chiffre — l'application autorise les connexions non securisees
2. Sauvegarde activee — `android:allowBackup="true"` dans le manifeste
3. Mode debogage — l'application est deboguable dans la version de production
4. Identifiants integres en dur — trouves dans le code source
5. Stockage de donnees non securise — SQLite et SharedPreferences exposes
6. Activites exportees — plusieurs activites accessibles sans permission
