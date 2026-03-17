# Tache 2 — Lancement de MobSF

## Objectif
Demarrer MobSF dans la machine virtuelle Mobexler et verifier l'accessibilite de l'interface web.

## Etapes Realisees

### 1. Localisation de l'installation MobSF

```bash
$ find /opt -name "manage.py" 2>/dev/null
/opt/MobSF/manage.py

$ ls /opt/MobSF/
MobSF/  manage.py  requirements.txt  setup.py  ...
```

### 2. Demarrage du serveur MobSF

```bash
$ cd /opt/MobSF
$ python manage.py runserver 127.0.0.1:8000
Performing system checks...

System check identified no issues (0 silenced).
March 17, 2026 - 15:08:22
Django version 3.2.15, using settings 'MobSF.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

### 3. Verification de l'interface web

- URL            : http://127.0.0.1:8000
- Statut         : Accessible
- Version MobSF  : 3.9.7
- Interface      : Zone de depot visible, prete pour l'APK

## Capture d'ecran

![Lancement de MobSF dans le terminal Mobexler](../captures/task2_mobsf_launch.png)

## Observations
- MobSF charge correctement apres ~10 secondes de demarrage
- Aucune analyse precedente dans la base de donnees locale
- Le point d'acces API est egalement accessible via http://127.0.0.1:8000/api/v1/
