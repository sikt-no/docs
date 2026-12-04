# SOAX_Soknadsalternativ_til_eksterne_institusjoner

Dette dokumentet beskriver innholdet i Tableau-datakilden SOAX_Soknadsalternativ_til_eksterne_institusjoner.

- [SOAX_Soknadsalternativ_til_eksterne_institusjoner](<https://rapport-dv.educloud.no/#/datasources/192549>)

## Generelt

Denne datakilden er en versjon av [SOA_Soknadsalternativ](../Datakilder/SOA_Soknadsalternativ.md), men som har med eksterne søkere (søknader der INSTITUSJONSNR != INSTITUSJONSNR_EIER). Som følge av det å har datakilden mye flere rader, men de eksterne søknadene mangler STUDIEPROGRAM i OPPTAKSTUDIEPROGRAMTERMIN. Derfor er følgende dimensjoner fjernet i forhold til SOA-kilden:

- dim_studieprogram
- dim_studieniva
- dim_sted

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **NOM/UHG eller LOK**: ```CASE [OPPTAKSTYPEKODE]
WHEN "NOM" THEN "Samordna opptak"
else "Lokalt opptak"
END```
- **1.prioritet**: ```COUNTD(IF [PRIORITETSNR] = 1 THEN [PERSON_LOPENR_DV] END)```
- **Fått tilbud**: ```COUNTD(IF ([TILBUDSTATKODE] = 'I' OR [TILBUDSTATKODE] = 'S'
OR [TILBUDSTATKODE] = 'L') THEN [PERSON_LOPENR_DV] END)```
- **Kvalifisert**: ```COUNTD(IF [STATUS_KVALIFISERT_BEREGNET] = 'J' THEN [PERSON_LOPENR_DV] END)```
- **Kvalifiserte 1.pri**: ```COUNTD(IF [PRIORITETSNR] = 1 AND [STATUS_KVALIFISERT_BEREGNET] = 'J' THEN [PERSON_LOPENR_DV] END)```
- **Møtt**: ```COUNTD(IF [MOTTSTATUS] = 'J Møtt' THEN [PERSON_LOPENR_DV] END)```
- **Registrert**: ```COUNTD(IF NOT ISNULL([STUDIEPROGRAMKODE_RAPPORTERING])
and ([TILBUDSTATKODE] ='S' or [TILBUDSTATKODE] ='I'
OR [TILBUDSTATKODE] = 'L') and ([SVARSTATKODE] = 'J')  THEN [PERSON_LOPENR_DV] END)```
- **Søkere**: ```COUNTD([PERSONLOPENR])```
- **Studieplasser**: ```{ FIXED [OST_ID_ost] : MAX([TALL_BUDSJ_PLASSER])}```
- **Svart ja**: ```COUNTD(IF [SVARSTATKODE] = 'J' THEN [PERSON_LOPENR_DV] END)```

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_soknadsalternativ

- fak_soknadsalternativ

### Dimensjonstabeller

- dim_alder
- dim_institusjon
- dim_mottstatus
- dim_opptakstudieprogram
- dim_opptakstudieprogramtermin
- dim_person
- dim_semester
- dim_skolebakgrunn
- dim_tilbudsstatus
- dim_tilbudsvarstatus
