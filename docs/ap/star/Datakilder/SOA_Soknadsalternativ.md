# SOA_Soknadsalternativ

Dette dokumentet beskriver innholdet i Tableau-datakilden SOA_Soknadsalternativ.

- [SOA_Soknadsalternativ](<https://rapport-dv.educloud.no/#/datasources>)

## Generelt

Denne kilden har FS-tabell SOKNADSALTERNATIV som primær kilde. Den inneholder også historiske data fra H_SOKNADSALTERNATIV. Datakilden er hovedkilden til opptak og søkertall.

## Datakilde detaljer

Primærnøkkelen til datakilden er institusjon/person/opptakstype/år/termin. Datakilden inkluderer kun interne søknader, som er når institusjonsnr = institusjonsnr_eier.

Denne datakilden er også utvidet til å innkludere NVB-data, hvor den tar med data fra det siste vitnemålet til studenter. Dette kommer i form av resultatkoder som viser J/N, og resultattall som gir poengverdier.

### Dim_alder

Det er to versjoner av dim_alder i datakilden: dim_alder og dim_alder_freg. Dim_alder er alderen i det aktuelle semesteret. Dim_alder_freg er alder ved første gangs registrering, som er første forekomst i REGISTERKORT.

## STAR rapporter som bruker datakilden

- [SOA1 Søkertall Samordna opptak](../Rapporter/SOA1%20Søkertall%20Samordna%20opptak.md)
- [SOA2 Søker og tilbudstall](../Rapporter/SOA2%20Søker%20og%20tilbudstall.md)
- [SOA3 Opptaksprosess](../Rapporter/SOA3%20Opptaksprosess.md)
- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **Har elekstronisk vitnemål**: ```IF NOT ISNULL([VGDOKNR]) THEN 'Ja' ELSE 'Nei' END```
- **NOM/UHG eller LOK**: ```CASE [OPPTAKSTYPEKODE]
WHEN "NOM" THEN "Samordna opptak"
else "Lokalt opptak" END```
- **Opptak fra teknisk fagskole**: ```IF
CONTAINS("GTK,TEK,TFS", [STUDENTGRUNNLAGKODE])
OR
CONTAINS("GTK,TEK,TFS", [KVALGRUNNLAGKODE_GENSTUDKOMP])
OR
CONTAINS("GTK,TEK,TFS", [KVALGRUNNLAGKODE_TEKNISK_FAGSK])
THEN 'True' ELSE 'False' END```
- **Vitnemål utstedt år**: ```YEAR([DATO_UTSTEDT])```
- **1.prioritet**: ```COUNTD(IF [PRIORITETSNR] = 1 THEN [PERSON_LOPENR_DV] END)```
- **Fått tilbud (NOM)**: ```COUNTD(IF ([TILBUDSTATKODE] = 'I' OR [TILBUDSTATKODE] = 'S'
OR [TILBUDSTATKODE] = 'L') THEN [PERSON_LOPENR_DV] END)```
- **Kvalifisert**: ```COUNTD(IF [STATUS_KVALIFISERT_BEREGNET] = 'J' THEN [PERSON_LOPENR_DV] END)```
- **Kvalifiserte 1.pri**: ```COUNTD(IF [PRIORITETSNR] = 1 AND [STATUS_KVALIFISERT_BEREGNET] = 'J' THEN [PERSON_LOPENR_DV] END)```
- **Med studierett**: ```COUNTD(IF NOT ISNULL([STUDIERETTSTATKODE_HPR])  THEN [PERSON_LOPENR_DV] END)```
- **Møtt**: ```COUNTD(IF [MOTTSTATKODE] = 'J' THEN [PERSON_LOPENR_DV] END)```
- **Poenggrense SO i år**: ```Min(if [VENTELISTENR] = 0 then 0 ELSE [POENG_GRENSE_IAAR] END)```
- **Registrert**: ```COUNTD(IF NOT ISNULL([STUDIEPROGRAMKODE_RAPPORTERING])
and ([TILBUDSTATKODE] ='S' or [TILBUDSTATKODE] ='I'
OR [TILBUDSTATKODE] = 'L') and ([SVARSTATKODE] = 'J')  THEN [PERSON_LOPENR_DV] END)```
- **Søkere**: ```COUNTD([PERSONLOPENR])```
- **Studieplasser**: ```{ FIXED [OST_ID_ost] : MAX([TALL_BUDSJ_PLASSER])}```
- **Svart ja**: ```COUNTD(IF [SVARSTATKODE] = 'J' AND [TILBUDSTATKODE] != 'V' THEN [PERSON_LOPENR_DV] END)```

## Underliggende tabeller

### Faktatabeller

Hovedtabellen er fak_soknadsalternativ.

- fak_soknadsalternativ
- fak_vgdok_unik_sistevm_v

### Dimensjonstabeller

- dim_sted
- dim_studieniva
- dim_mottstatus
- dim_person
- dim_alder
  - dim_alder_freg
- dim_skole
- dim_semester
- dim_skolebakgrunn
- dim_studieprogram
- dim_studieprogram_rapportering
- dim_tilbudsstatus
- dim_tilbudsvarstatus
- dim_opptakstudieprogramtermin
- dim_opptakstudieprogram
- dim_land_opplæring
- dim_kvote
- dim_kvoterunde
- dim_kvoterunde_so
- dim_dokumentasjonstatus
- dim_h_kvote
- dim_h_kvoterunde
