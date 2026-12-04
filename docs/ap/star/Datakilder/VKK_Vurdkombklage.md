# VKK_Vurdkombklage

Dette dokumentet beskriver innholdet i Tableau-datakilden VKK_vurdkombklage.

- [VKK_Vurdkombklage](<https://rapport-dv.educloud.no/#/datasources/195174>)

## Generelt

Denne datakilden er bygd opp rundt FS-tabellen VURDKOMBKLAGE som primærkilde.

## Datakilde detaljer

Detaljnivået i VKK-kilden er bestemt av faktatabellen FAK_VURDKOMBKLAGE. Primærnøkkelen her er satt sammen av: Institusjon/person/emne/vurderingskombinasjon/vurderingstid/løpenr.

### Dim_alder

Det er to versjoner av Dim_alder i datakilden: Dim_alder og Dim_alder_freg. Dim_alder tar utgangspunkt i alder ved det aktuelle semester, mens Dim_alder_freg tar utgangspunkt i alder ved første gangs registrering.

### Dim_sted

Det er to versjoner av Dim_sted i datakilden: Dim_sted_emne og Dim_sted_studieprogram. Dim_sted_emne tar utgangspunkt i stedet til EMNE i Fak_vurdkombklage, som gir informasjon om hvilken emne som klagen kommer fra. Dim_sted_studieprogram er koblet til fak_gjennomstr_student, som da gir sted informasjon om studieprogramet som emnet er en del av.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Antall studenter(antall unike studenter)**:
  - ```COUNTD([PERSONLOPENR])```

## Liste over alle dimensjoner i datakilden

### Faktatabeller

Hovedtabellen er fak_vurdkombklage.

- fak_vurdkombklag
- fak_gjennomstr_student

### Dimensjonstabeller

- dim_vurderingstid
- dim_vurderingskombinasjon
- dim_vurdkombenhet
- dim_vurdresstatus
- dim_emne
- dim_person
- dim_semester
- dim_studieniva_emne
- dim_sted_emne
  - dim_sted_studieprogram
- dim_alder
  - dim_alder_freg
- dim_tallkarakter
- dim_studieprogram
