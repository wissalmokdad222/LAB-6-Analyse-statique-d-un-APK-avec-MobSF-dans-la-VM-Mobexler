# Tache 4 — Analyse du Manifeste et des Permissions

## Informations sur l'Application (AndroidManifest.xml)

```xml
<manifest
    package="jakhar.aseem.diva"
    android:versionCode="1"
    android:versionName="1.0">

    <uses-sdk
        android:minSdkVersion="15"
        android:targetSdkVersion="25" />

    <application
        android:allowBackup="true"
        android:debuggable="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">
```

## Capture d'ecran

![Analyse des permissions via aapt dans le terminal Mobexler](../captures/task4_manifest_analysis.png)

## Problemes Critiques du Manifeste

| Probleme                   | Valeur  | Risque                                 |
|----------------------------|---------|----------------------------------------|
| `android:allowBackup`      | `true`  | ELEVE — sauvegarde ADB possible        |
| `android:debuggable`       | `true`  | CRITIQUE — API de debogage ouverte     |
| `usesCleartextTraffic`     | (non defini, SDK<28 par defaut=true) | ELEVE |

## Permissions Declarees

### Permissions Dangereuses

| Permission                      | Categorie | Risque |
|---------------------------------|-----------|--------|
| `READ_EXTERNAL_STORAGE`         | Stockage  | ELEVE  |
| `WRITE_EXTERNAL_STORAGE`        | Stockage  | ELEVE  |
| `READ_PHONE_STATE`              | Telephone | ELEVE  |
| `PROCESS_OUTGOING_CALLS`        | Telephone | ELEVE  |
| `READ_CONTACTS`                 | Contacts  | ELEVE  |
| `CAMERA`                        | Camera    | MOYEN  |

### Permissions Normales

| Permission                | Categorie |
|---------------------------|-----------|
| `INTERNET`                | Reseau    |
| `ACCESS_NETWORK_STATE`    | Reseau    |
| `ACCESS_WIFI_STATE`       | Reseau    |
| `VIBRATE`                 | Materiel  |
| `RECEIVE_BOOT_COMPLETED`  | Systeme   |
| `WAKE_LOCK`               | Systeme   |

## Composants Exportes (Accessibles par d'autres Applications)

### Activites Exportees

```
jakhar.aseem.diva.MainActivity                    — android:exported="true"
jakhar.aseem.diva.InsecureDataStorage1Activity    — android:exported="true"
jakhar.aseem.diva.InsecureDataStorage2Activity    — android:exported="true"
jakhar.aseem.diva.InsecureBankingActivity         — android:exported="true"
jakhar.aseem.diva.InputValidation1Activity        — android:exported="true"
```

### Recepteurs Exportes (Receivers)

```
jakhar.aseem.diva.receiver.OutgoingCallReceiver   — exported non defini (defaut=true, SDK<31)
```

## Analyse de Securite

- 5 activites exportees peuvent etre lancees par n'importe quelle autre application sans authentification
- Le mode debogage permet a un attaquant de connecter un debogueur via ADB
- La sauvegarde activee permet l'extraction de toutes les donnees applicatives via USB
