# SOAPIVOT_Soknadsalternativ_pivotert

Dette dokumentet beskriver innholdet i Tableau-datakilden SOAPIVOT_Soknadsalternativ_pivotert.

- [SOAPIVOT_Soknadsalternativ_pivotert](<https://rapport-dv.educloud.no/#/datasources/192543>)

## Generelt

Denne datakilden er en versjon av [SOA_Soknadsalternativ](../Datakilder/SOA_Soknadsalternativ.md) med store deler fjernet. Den består kun av en faktatabell med mye likt SOA kilden og NVB data inkludert. Datakilden har også følgende særtrekk:

- Kun NOM-opptak er med

- Kun interne søknader er med (INSTITUSJONSNR = INSTITUSJONSNR_EIER)

- Det er lagt inn filter knyttet til sperrefrist, dvs. data for 2018 er filtrert vekk fram til midt i april.

- Pivoteringen innebærer at studieprogram knyttet til inntil 10 prioriterte søknader er lagt ved siden av hverandre som 10 kolonner/felter, i stedet for at de ligger under hverandre som inntil 10 rader. Dette gjør det enklere å analysere sammenhenger mellom studieprogram man har søkt på, som er hovedhensikten med datakilden.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Institusjons akronym**: ```IF [INSTITUSJONSNR_EIER] = 150 then 'NiH' ELSEIF
[INSTITUSJONSNR_EIER] = 178 then 'NMH' ELSEIF
[INSTITUSJONSNR_EIER] = 184 then 'UiB' ELSEIF
[INSTITUSJONSNR_EIER] = 185 then 'UiO' ELSEIF
[INSTITUSJONSNR_EIER] = 186 then 'UiT' ELSEIF
[INSTITUSJONSNR_EIER]= 189 then 'AHO' ELSEIF
[INSTITUSJONSNR_EIER]= 190 then 'MF' ELSEIF
[INSTITUSJONSNR_EIER] = 191 then 'NHH' ELSEIF [INSTITUSJONSNR_EIER]=192 then 'NMBU' ELSEIF
[INSTITUSJONSNR_EIER]= 194 then 'NTNU' ELSEIF
[INSTITUSJONSNR_EIER]= 195 then 'UNIS' ELSEIF
[INSTITUSJONSNR_EIER]= 201 then 'UiA' ELSEIF
[INSTITUSJONSNR_EIER]= 203 then 'HVL' ELSEIF
[INSTITUSJONSNR_EIER]=204 then 'Nord' ELSEIF
[INSTITUSJONSNR_EIER]=209 then 'HInn' ELSEIF
[INSTITUSJONSNR_EIER]=211 then 'HiMolde' ELSEIF
[INSTITUSJONSNR_EIER]=215 then 'OsloMet' ELSEIF
[INSTITUSJONSNR_EIER]=217 then 'UiS' ELSEIF
[INSTITUSJONSNR_EIER]=222 then 'USN' ELSEIF
[INSTITUSJONSNR_EIER]=223 then 'HiVolda' ELSEIF
[INSTITUSJONSNR_EIER]=224 then 'HiOf' ELSEIF
[INSTITUSJONSNR_EIER]=230 then 'LDH' ELSEIF
[INSTITUSJONSNR_EIER]=231 then 'SA/SH' ELSEIF
[INSTITUSJONSNR_EIER]=233 then 'PHS' ELSEIF
[INSTITUSJONSNR_EIER]=251 then 'VID' ELSEIF
[INSTITUSJONSNR_EIER]=253 then 'DMMH' ELSEIF
[INSTITUSJONSNR_EIER]=254 then 'NLA' ELSEIF
[INSTITUSJONSNR_EIER]=255 then 'AHS' ELSEIF
[INSTITUSJONSNR_EIER]=258 then 'FIH' ELSEIF
[INSTITUSJONSNR_EIER]=259 then 'Noroff' ELSEIF
[INSTITUSJONSNR_EIER]=260 then 'KHiO' ELSEIF
[INSTITUSJONSNR_EIER]=1615 then 'HK' ELSEIF
[INSTITUSJONSNR_EIER]=1627 then 'FORSV' ELSEIF
[INSTITUSJONSNR_EIER]=1661 then 'KRUS' ELSE
'ukjent' END```
- **Antall søkere**: ```COUNT([PERSONLOPENR])```

## Underliggende tabeller

### Faktatabeller

SOAPivot bruker kun tabellen fak_soknadsalternativ_pivot.

- fak_soknadsalternativ_pivot
