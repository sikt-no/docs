# UTV_Utveksling

Dette dokumentet beskriver innholdet i Tableau-datakilden UTV_Utveksling.

- [UTV_Utveksling](<https://rapport-dv.educloud.no/#/datasources/195178>)

## Generelt

Denne kilden har FS-tabell UTVPERSON som primær kilde.

## Datakilde detaljer

Primærnøkkelen til datakilden er Institusjon/person/dato-fra/avtale-ID.

### Dim_alder

Det er to versjoner av Dim_alder i datakilden: dim_alder og dim_alder_freg. Dim_alder er alderen i det aktuelle semesteret. Dim_alder_freg er alder ved første gangs registrering, som er første forekomst i REGISTERKORT.

### Dim_semester

Det er to versjoner av Dim_semester i datakilden: dim_semester_fra og dim_semester_til. Dim_semester_fra er basert på DATO_FRA (utvekslingens startdato). Dim_semester_til basert på DATO_TIL (utvekslingens sluttdato).

### Dim_sted

Det er to versjoner av Dim_sted i datakilden: dim_sted og dim_sted_studieprogram. Dim_sted er basert på stedinfo i UTVPERSON. Dim_sted_studieprogram er basert på stedinfo i STUDIEPROGRAM.

## STAR rapporter som bruker datakilden

- [UTV1 Utveksling](../Rapporter/UTV1%20Utveksling.md)
- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **Aktive avtaler pr. i dag**: ```IF [DATO_FRA_UTVAVTALE] <= TODAY()
and (TODAY() <= [DATO_TIL_UTVAVTALE] or ISNULL([DATO_TIL_UTVAVTALE])) then 'Aktiv avtale' ELSE 'Ikke aktiv avtale' END```
- **Aktive avtaler pr. valgt dato**: ```IF [DATO_FRA_UTVAVTALE] <= [valgt dato]
and ([valgt dato] <= [DATO_TIL_UTVAVTALE] or ISNULL([DATO_TIL_UTVAVTALE])) then 'Aktiv avtale' ELSE 'Ikke aktiv avtale' END```
- **dagens dato**: ```TODAY()```
- **Finansiering**:  ```[Antall utvekslinger over 3 mnd] *[Finansieringssats_kategori_G]* 2.5```, gir beregnet finansiering av utvekslinger
- **Finansieringssats_kategori_GS**: ```case [ARSTALL_NSDRAPPORTERT]
when 2010 then 6500
when 2011 then 7000
when 2012 then 7000
when 2013 then 7000
when 2014 then 7500
when 2015 then 8000
END```, satsene for finansieringskategori G (utveksling) er hentet fra DBH-dokumentasjonen
- **Varighet i dager**: ```(DATO_TIL+1) – DATO_FRA```, gir antall dager som avtalen varer. Definert på denne måten for å være identisk med DBH i forbindelse med rapportering.
- **Varighet i månder**: ```DATEDIFF('month' DATO_FRA, DATO_TIL +1)```, gir antall månder som avtalen varer. Definert på denne måten for å være identisk med DBH i forbindelse med rapportering.
- **Antall studenter**: ```COUNTD(PERSONLOPENR)```, antall unike studenter.
- **Antall studenter med utv over 3 mnd**: ```COUNTD(IF [STATUS_NSDRAPPORTER] ='J' and ([Varighet i dager] >= 90 or [Varighet i månder] >=3) THEN [PERSONLOPENR] END)```,  antall studenter som har utvekslinger med varighet 3 mnd eller mer.
- **Antall studenter med utv under 3 mnd**: ```COUNTD (IF( [STATUS_NSDRAPPORTER] ='J' and ([Varighet i dager] < 90 and [Varighet i månder] <3)) THEN [PERSONLOPENR] END)```, antall studenter som har utvekslinger med varighet under 3 mnd.
- **Antall utvekslinger over 3 mnd**: ```IF [STATUS_NSDRAPPORTER] ='J' and ([Varighet i dager] >= 90 or [Varighet i månder] >=3) THEN 1 END```, antall utvekslinger med varighet 3 mnd eller mer.
- **Antall utvekslinger under 3 mnd**: ```IF ( [STATUS_NSDRAPPORTER] ='J'and ([Varighet i dager] < 90 and [Varighet i månder] <3)) THEN 1 END```, antall utvekslinger med varighet under 3 mnd.

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_utvperson.

- fak_utvperson

### Dimensjonstabeller

- dim_gradkodeliste
- dim_institusjon_ekst
- dim_land_ekst
- dim_person
- dim_alder
  - dim_alder_freg
- dim_semester_fra
  - dim_semester_til
- dim_sted
  - dim_sted_studieprogram
- dim_studieprogram
- dim_utvekslingsprogram
- dim_utvekslingstatus
- dim_vilkarstatus
- dim_studieniva
- dim_studieretning
