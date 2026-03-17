# Tache 6 — Analyse du Code et des Ressources

## Methodologie
Analyse statique du code realisee via MobSF et revision manuelle du code Smali/Java decompile.

---

## 1. Secrets Codes en Dur

### Constat HC-01 : Cle API Codee en Dur

```java
// Fichier : jakhar/aseem/diva/HardcodeActivity.java
private static final String API_KEY = "OSXXXXXXXXXXapiproxykey";
private static final String VENDOR_KEY = "AIzaSyBm5xXXXXXXXXXXnAGJYg";
```

### Constat HC-02 : Identifiants Codes en Dur

```java
// Fichier : jakhar/aseem/diva/HardcodeActivity2.java
String vendorKey = "supXXXXXXXXXXXXXXXXXXer";
// Compare directement a la saisie utilisateur — contournement d'authentification possible
if (passq.equals(vendorKey)) {
    // acces autorise
}
```

### Constat HC-03 : Base de Donnees sans Protection

```java
// Fichier : jakhar/aseem/diva/SQLInjectionActivity.java
SQLiteDatabase db = openOrCreateDatabase("ids5", MODE_PRIVATE, null);
// Aucun mot de passe sur la base de donnees, aucune validation des entrees
```

## Capture d'ecran

![Recherche de secrets codes en dur dans le code Smali](../captures/task6_code_analysis.png)

---

## 2. Vulnerabilite d'Injection SQL

```java
// Fichier : jakhar/aseem/diva/SQLInjectionActivity.java
Cursor c = db.rawQuery("SELECT * FROM sqliuser WHERE user = '" + srchtxt + "'", null);
// Entree utilisateur directement concatenee dans la requete SQL — CRITIQUE
```

**Exemple d'exploitation :**
```
Saisie : ' OR '1'='1
Requete resultante : SELECT * FROM sqliuser WHERE user = '' OR '1'='1'
Effet : Retourne TOUS les enregistrements utilisateurs
```

---

## 3. Stockage de Donnees Non Securise

### SharedPreferences (en Clair)

```java
// Fichier : jakhar/aseem/diva/InsecureDataStorage1Activity.java
SharedPreferences p = getSharedPreferences("jakhar.aseem.diva_preferences", MODE_WORLD_READABLE);
p.edit().putString("user", userInput).putString("password", passInput).apply();
// Donnees stockees EN CLAIR et accessibles par toutes les applications (WORLD_READABLE)
```

### SQLite (en Clair)

```java
// Fichier : jakhar/aseem/diva/InsecureDataStorage2Activity.java
db.execSQL("CREATE TABLE myuser (user VARCHAR, password VARCHAR);");
db.execSQL("INSERT INTO myuser VALUES ('" + username + "','" + password + "')");
// Aucun chiffrement, identifiants stockes en clair
```

### Stockage Externe

```java
// Fichier : jakhar/aseem/diva/InsecureDataStorage3Activity.java
File uinfo = new File(Environment.getExternalStorageDirectory() + "/.uinfo.txt");
// Fichier stocke sur le stockage externe, accessible par toutes les applications
```

---

## 4. Problemes de Validation des Entrees

### Traversee de Repertoire (Path Traversal)

```java
// Fichier : jakhar/aseem/diva/AccessControl2Activity.java
String filePath = getIntent().getStringExtra("path");
File f = new File(filePath);
// Aucune verification — permet la lecture de fichiers arbitraires sur le systeme
```

---

## 5. Tableau Recapitulatif des Constats

| ID      | Type                          | Fichier source                          | Gravite  |
|---------|-------------------------------|-----------------------------------------|----------|
| HC-01   | Cle API codee en dur          | `HardcodeActivity.java`                 | ELEVE    |
| HC-02   | Identifiants codes en dur     | `HardcodeActivity2.java`                | CRITIQUE |
| HC-03   | Base SQLite non protegee      | `SQLInjectionActivity.java`             | ELEVE    |
| SQLi-01 | Injection SQL                 | `SQLInjectionActivity.java`             | CRITIQUE |
| IDS-01  | SharedPrefs en clair           | `InsecureDataStorage1Activity.java`     | ELEVE    |
| IDS-02  | SQLite en clair               | `InsecureDataStorage2Activity.java`     | ELEVE    |
| IDS-03  | Stockage externe              | `InsecureDataStorage3Activity.java`     | MOYEN    |
| IV-01   | Traversee de repertoire       | `AccessControl2Activity.java`           | ELEVE    |
