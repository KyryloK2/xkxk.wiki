# Prosjekt: Automatisk-backup Python-skript

Dette prosjektet er et enkelt Python-verktøy designet for å ta automatisk sikkerhetskopi av valgte mapper på en lokal server.

## Funksjoner og krav

Følgende funksjoner er inkludert:

- Automatisk komprimering via Python zipfile-biblioteket
- Loggføring av alle handlinger til en tekstfil
- Varsling på e-post dersom en feil oppstår

## Installasjon og oppstart

Følg disse trinnene for å sette opp prosjektet:

1. Klon kildekoden fra GitHub.
2. Installer nødvendige avhengigheter.
3. Kjør skriptet fra terminalen.

## Eksempel på kjøring

Bruk følgende kommando i terminalen for å starte backup manuelt:

```bash
python backup.py --source /data --target /backup