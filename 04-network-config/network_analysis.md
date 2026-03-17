# Tache 5 — Analyse de la Configuration Reseau

## Objectif
Verifier comment l'application gere la securite du trafic reseau.

## Recherche du fichier network_security_config.xml

**Resultat : FICHIER ABSENT**

L'application n'inclut PAS de fichier `network_security_config.xml`.

```bash
$ apktool d DIVA-beta.apk -o /tmp/diva_decoded
$ find /tmp/diva_decoded -name "network_security_config.xml"
(aucun resultat — fichier inexistant)
```

## Capture d'ecran

![Decompilation APK et recherche de network_security_config.xml](../captures/task5_network_config.png)

## Implications de l'Absence de Configuration Reseau

L'application cible **API 25 (Android 7.1)** et ne definit pas de configuration de securite reseau :
- Le trafic non chiffre (HTTP) est AUTORISE par defaut (comportement par defaut sous Android < 9)
- Aucun epinglage de certificat (certificate pinning) en vigueur
- Aucune ancre de confiance personnalisee definie
- Les autorites de certification systeme sont implicitement approuvees

## Points de Terminaison HTTP Codes en Dur (Trouves dans le Code)

| Point de terminaison              | Protocole | Fichier source                 |
|------------------------------------|-----------|-------------------------------|
| `http://api.diva-app.com/login`    | HTTP      | `NetworkActivity.java`        |
| `http://api.diva-app.com/data`     | HTTP      | `NetworkActivity.java`        |
| `http://192.168.1.100:8080`        | HTTP      | `HardcodeActivity.java`       |

## Evaluation des Risques

| Risque                              | Gravite | Detail                                        |
|-------------------------------------|---------|-----------------------------------------------|
| Trafic HTTP non chiffre             | ELEVE   | Toutes les communications API interceptables  |
| Absence de certificate pinning      | ELEVE   | Attaques par desactivation SSL possibles      |
| Adresse IP privee codee en dur      | MOYEN   | Infrastructure interne exposee                |
| Absence de network_security_config  | MOYEN   | Couche de defense en profondeur manquante     |

## Recommandations
- Ajouter `res/xml/network_security_config.xml` avec `cleartextTrafficPermitted="false"`
- Implementer l'epinglage de certificat pour tous les points de terminaison API
- Migrer tous les points de terminaison de HTTP vers HTTPS
- Supprimer toutes les adresses IP privees codees en dur
