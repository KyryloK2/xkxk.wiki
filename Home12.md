# Prosjekt: Automatisk sikkerhetskopiering i Python
# ![Python](https://www.python.org/static/community_logos/python-logo.png)

Dette prosjektet er et enkelt Python-verktøy som brukes til å opprette automatiske sikkerhetskopier av utvalgte mapper på en lokal server.

## Funksjoner

Verktøyet inneholder blant annet:

* Automatisk komprimering av sikkerhetskopier ved hjelp av Python-biblioteket `zipfile`
* Logging av utførte handlinger til en tekstfil
* Automatisk e-postvarsling dersom det oppstår en feil under sikkerhetskopieringen

## Installasjon og bruk

For å komme i gang med prosjektet:

1. Last ned eller klon prosjektet fra GitHub.
2. Installer eventuelle nødvendige avhengigheter.
3. Start programmet fra terminalen.

## Eksempel

En sikkerhetskopiering kan startes manuelt med følgende kommando:

```bash
python backup.py --source /home/data --target /home/backups
```
