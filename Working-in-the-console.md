Some of the features are intended to be used in the console only and are designed for the developers only.

## How to import new translations

Database for the project is filled with translations data gathered from the *.bibx files used by the desktop version of rBiblia. This project comes with CLI tools which simplifies process of importing translations to database.

### Import single translation from a given file (eg. env_kjv.bibx)

```bash
php bin/console.php i --file en_kjv.bibx
```

### Import all translations

```bash
php bin/console.php i --all
```

### Import translations for a given language group only (eg. en)

```bash
php bin/console.php i --all --language en
```

### Import authorized translations for a given language group only

```bash
php bin/console.php i --all --language pl --authorised 1
```