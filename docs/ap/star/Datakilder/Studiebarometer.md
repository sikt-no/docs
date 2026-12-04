# Studiebarometeret

Dette dokumentet beskriver innholdet i Tableau-datakilden Studiebarometeret.

- [Studiebarometeret](<https://rapport-dv.educloud.no/#/datasources/195194>)

## Generelt

Datakilden er bygd opp rundt STUDIEBAROMETER tabellen. Datakilden blir oppdatert annenhvert år med et datautdrag fra hkdir etter når studiebarometerundersøkelsene skjer.

## Datakilde detaljer

Datakilden er bygd opp av to tabeller som er for studiebarometerdataen: studiebarometer og studiebarometer_sporsmaal. Studiebarometer har dataen for svarene til undersøkelsen. Studiebarometer_sporsmaal innholder informasjon om alle spørsmålene som har blitt stilt.

## STAR rapporter som bruker datakilden

- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **Antall Studenter**: ```COUNTD([id])```

## Underliggende tabeller

### Faktatabeller

Hovedtabellen er studiebarometer.

- studiebarometer
- studiebarometer_sporsmaal

### Dimensjonstabeller

- dim_sted
- dim_studieprogram
- dim_studieniva
