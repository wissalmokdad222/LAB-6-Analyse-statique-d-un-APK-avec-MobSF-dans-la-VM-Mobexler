# Tache 8 — Export du Rapport MobSF

## Procedure d'Export du Rapport

### Etape 1 : Acces au Rapport d'Analyse
- Navigation vers : `http://127.0.0.1:8000`
- Selectionner l'analyse completee pour `DIVA-beta.apk`
- Cliquer sur "Voir" pour ouvrir le rapport complet

### Etape 2 : Export au Format PDF
1. Faire defiler jusqu'en bas de la page de rapport MobSF
2. Cliquer sur le bouton **"Generer le Rapport"**
3. Selectionner le format **PDF**
4. Fichier telecharge : `DIVA-beta_MobSF_Rapport_2026-03-17.pdf`

### Etape 3 : Export au Format JSON (Acces Programmatique)

```bash
# Via l'API REST MobSF :
curl -X POST http://127.0.0.1:8000/api/v1/report_json \
  -H "Authorization: <CLE_API>" \
  -d "hash=<HASH_ANALYSE>"
# Resultat : DIVA-beta_mobsf_rapport.json
```

## Contenu du Rapport Exporte

| Section                    | Incluse |
|----------------------------|---------|
| Informations sur l'application | Oui |
| Score de securite           | Oui     |
| Analyse du certificat       | Oui     |
| Analyse du manifeste        | Oui     |
| Analyse du code             | Oui     |
| Permissions                 | Oui     |
| Analyse reseau              | Oui     |
| Analyse des malwares        | Oui     |
| Analyse binaire             | Oui     |
| Scores CVSS                 | Oui     |

## Principales Vulnerabilites (Extrait du Rapport MobSF)

| Rang | Vulnerabilite                              | CVSS | Gravite  |
|------|--------------------------------------------|------|----------|
| 1    | Injection SQL                              | 9.8  | CRITIQUE |
| 2    | Identifiants codes en dur                  | 9.1  | CRITIQUE |
| 3    | Trafic HTTP non chiffre                    | 7.5  | ELEVE    |
| 4    | Application deboguable                     | 7.2  | ELEVE    |
| 5    | Stockage non securise (SharedPreferences)  | 7.0  | ELEVE    |

## Faux Positifs Identifies

| Constat                                  | Justification                                      |
|------------------------------------------|----------------------------------------------------|
| `Log.d()` avec donnees potentiellement sensibles | Presente uniquement dans les builds de debogage |
| `WebView.setJavaScriptEnabled(true)`     | Requis pour le contenu web intentionnel de l'application |

## Fichiers Generes
- `DIVA-beta_MobSF_Rapport_2026-03-17.pdf` — Rapport d'analyse statique complet
- `DIVA-beta_mobsf_rapport.json`           — Rapport lisible par machine
