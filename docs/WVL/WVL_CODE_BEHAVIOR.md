# WvL — codegedrag en technische bevindingen

Dit document bevat technische analyses van AIMI-code en waargenomen runtimegedrag. De algemene beheerafspraken staan in [WVL_DISCOVERIES.md](WVL_DISCOVERIES.md).

## Nieuw opgenomen bevindingen
### DynamicISF Adjustment Factor
- Rechtstreekse code-inspectie bevestigde dat DynamicISF Adjustment Factor het TDD-gedrag dat met dynISF samenhangt rechtstreeks vermenigvuldigt.
- Walter ontdekte dat zijn waarde op 200 stond, terwijl moderne standaardwaarden dichter bij 100–120 lijken te liggen.
- Dit geldt nu als een van de sterkste mogelijke oorzaken op instellingsniveau van overmatige adaptieve agressiviteit.

### Nieuw lopend experiment
- DynamicISF Adjustment Factor gewijzigd:
  - 200 -> 100
- Doel:
  - vertraagd afremmen verminderen;
  - aanhoudende correctiedruk verminderen;
  - late, snelle dalingen beperken.

### Nieuwe interpretatie van Temp Target
- Runtimewaarnemingen wijzen er steeds meer op dat Temp Targets eerder een zachte modulatie geven dan een dominante remming.
- De moderne AIMI-architectuur lijkt steeds sterker te worden bepaald door:
  - trajectsystemen;
  - de AutoDrive-status;
  - adaptieve basaalopschaling;
  - fysiologische modulatie.

### Fysiologische gebeurtenis met alcohol en warmte
- Er trad een belangrijke late daling op:
  - zonder wandelen;
  - tijdens alcoholgebruik;
  - bij warm weer.
- Dit versterkte sterk de hypothese dat vertraagde aanpassing aan veranderende fysiologie een centrale rol speelt.

### Runtimegedrag van Meal Risk High
- AIMI Context -> Meal Risk High leidde tijdens een situatie met fondue, brood en alcohol direct tot een insulineafgifte van ongeveer 2 U.
- Vermoedelijk werkt Meal Risk High als:
  - toestemming om op te schalen;
  - agressieve bevestiging van een maaltijdtoestand;
  - of een activering die op een prebolus lijkt.

### Waarneming bij een rustig ontbijt
- Een ontbijt met yoghurt en noten verloopt relatief goed wanneer AIMI het zelfstandig afhandelt.
- Dit versterkte de interpretatie dat de basisinstellingen waarschijnlijk niet fundamenteel verkeerd zijn.
- Het belangrijkste probleem lijkt vooral te zitten in:
  - opschalingsstatussen;
  - vertraagd afschalen;
  - adaptieve versterking.

### Bevinding over het circadiane maaltijdprofiel
- Bevestigd codegedrag:
  - `plugins/aps/src/main/kotlin/app/aaps/plugins/aps/openAPSAIMI/physio/CircadianMealProfileStore.kt` slaat `circadian_meal_profile.json` op en leest dit bestand in.
  - De JSON bevat aangeleerde maaltijdtiming en betrouwbaarheid per tijdvak voor `breakfast`, `lunch`, `dinner`, `snack` en `dawn`.
  - Elk tijdvak heeft `*_center_hour` en `*_samples`.
  - `CircadianMealProfileStore.priorForHour(hourOfDay)` berekent een circadiane maaltijdprior; `MealAbsorptionPhaseEngine` gebruikt die als `chronoPrior`.
- Gevolgen voor runtimegedrag:
  - expliciete maaltijdmodi (`bfast`, `lunch`, `dinner`, `snack`, `highcarb`) werken het profiel bij via `observeMealWindow(...)`;
  - koolhydraatschattingen van AIMI Meal Advisor werken het profiel bij via `observeEstimatedMeal(...)` wanneer `OApsAIMILastEstimatedCarbs > 10g` en de schatting recent is;
  - de ontbijtprior is zwak totdat er voorbeelden zijn; `breakfast_samples = 0` betekent dat de timing van het ontbijt alleen op de standaardwaarde berust;
  - de dawn-timing wordt apart bijgehouden en helpt hormonale/dawn-stijgingen van maaltijdstijgingen te onderscheiden.
- Praktische noot:
  - het profiel is een belangrijke aangeleerde timingfactor, maar niet de enige invoer voor maaltijdherkenning;
  - handmatig aanpassen is mogelijk, maar echte maaltijdregistraties zijn een veiligere en aanbevolen manier om het profiel te trainen;
  - dit bevestigt dat maaltijdmeldingen nuttig blijven, ook al kan AIMI maaltijden zelfstandig afleiden.
- Handmatig aangepast (2026-09-08)
  {
    "breakfast_center_hour": 7.75,
    "breakfast_samples": 10,
    "lunch_center_hour": 12.75,
    "lunch_samples": 12,
    "dinner_center_hour": 18.00,
    "dinner_samples": 10,
    "snack_center_hour": 15.25,
    "snack_samples": 2,
    "dawn_center_hour": 6.75,
    "dawn_samples": 12
  }
    - Waarom deze waarden
      7.75 = 07:45, een redelijk gemiddelde tussen werkdagen (07:20) en weekenden (08:00–09:00)
      12.75 = 12:45 voor de lunch
      18.00 = 18:00 voor het avondeten
      15.25 = 15:15 voor een snack, omdat het tijdstip daarvan onzeker is en vaker in de namiddag valt
      6.75 = 06:45 voor dawn, als weerspiegeling van een effect dat al vóór het opstaan begint

    - Aantal voorbeelden
      Gebruik 10–12 voor vaste maaltijdmomenten, zodat AIMI ze als redelijk goed aangeleerd beschouwt.
      Gebruik voor een snack een laag aantal, zoals 2, zolang het tijdstip onzeker blijft.

---

# Baseline van de repository
## Repository
- `MTR93600/OpenApsAIMI`
- branch waarop de aandacht ligt: `dev_OAPSAIMI`

## Basisversie
- baseline-commit: `2fd4d5f`

## Waargenomen ontwikkeling sinds de baseline
Recente AIMI-ontwikkeling wijst sterk in de richting van:
- insuline-logica die rekening houdt met trajecten;
- fysiologische context-engines;
- adaptieve afvlakking;
- UKF-/Kalman-concepten;
- sterkere bescherming tijdens inspanning;
- aanhoudende adaptieve basaalsystemen;
- voorspellend afremmen;
- filtering op basis van bevestigde stijgingen;
- fysiologie-afhankelijke modulatie;
- afremming en deduplicatie van AutoDrive-acties;
- integratie van AI Auditor;
- T3C-trajectremming;
- vooruitkijkende preventie van hyporisico.

---

Recente AIMI-ontwikkeling wijst sterk in de richting van:
- insuline-logica die rekening houdt met trajecten;
- fysiologische context-engines;
- adaptieve afvlakking;
- UKF-/Kalman-concepten;
- sterkere bescherming tijdens inspanning;
- aanhoudende adaptieve basaalsystemen;
- voorspellend afremmen.

---

# Samenvatting
## Belangrijkste huidige conclusie
Voor deze specifieke combinatie van:
- Libre2
- Lyumjev
- AutoDrive V3
- sterke handmatige prebolus
- korte wandelingen na de maaltijd

lijkt het hoofdprobleem NIET alleen te zijn:
- de agressiviteit van SMB's.

Waarschijnlijk mechanisme:
> aanhoudende insulineblootstelling door AutoDrive V3 + Adaptive Basal / BASAL_UNIFIED_SCALING, gecombineerd met vertraagd afremmen terwijl Libre 2 achterloopt op de werkelijke fysiologie.

---

## NIEUWE belangrijke aanscherping
Versterking door DynamicISF lijkt nu een mogelijk CENTRALE versterkingslaag.

Rechtstreekse code-inspectie bevestigde:

```kotlin
val dynISFadjust = sp.getString(key_DynISFAdjust, "120") / 100.0
val dynISFadjusthyper = sp.getString(key_DynISFAdjusthyper, "150") / 100.0

bg > 180 -> tdd * dynISFadjusthyper
else -> tdd * dynISFadjust
```

Interpretatie:
- DynamicISF Adjustment Factor versterkt het TDD-gedrag dat met dynISF samenhangt rechtstreeks.
- Waarden boven 100 verhogen de agressiviteit van adaptieve correcties.
- Dit gedrag is bevestigd in de code.

Walter gebruikte nog:

```text
DynamicISF Adjustment Factor = 200
```

terwijl moderne standaardwaarden rond het volgende lijken te liggen:
- 100-120.

Huidige interpretatie:
> de modulatie van adaptieve gevoeligheid kan hierdoor sterk zijn versterkt.

Dit kan sterk bijdragen aan:
- aanhoudende correctiedruk;
- vertraagd afremmen;
- een beperkt zichtbaar effect van Temp Target;
- sterke late dalingen;
- een overdreven reactie op:
  - alcohol;
  - warmte;
  - wandelen na een maaltijd;
  - versnelling van het glucosetraject.

---

## Sterkste bevestigde praktische bevinding
De wijziging van:
- `CombinedDelta: 1 -> 2`

verbeterde het gedrag aanzienlijk.

Interpretatie:
> AutoDrive reageerde waarschijnlijk te snel op kortdurende CGM-bewegingen.

---

## Beste huidige samengestelde hypothese
1. Er wordt een stijging gedetecteerd.
2. Versterking door DynamicISF vergroot de adaptieve interpretatie van de gevoeligheid.
3. AutoDrive V3 schaalt op.
4. Adaptive Basal verhoogt de basaalfactor.
5. De correctiedruk houdt te lang aan.
6. Libre 2 loopt nog achter op de werkelijke fysiologie.
7. Lyumjev begint sterk te werken.
8. De insulineblootstelling is al opgelopen.
9. Het afremmen komt laat op gang.
10. Daarna volgt een sterke daling of bijna-hypo.

---

# Context van de gebruikerssetup
## Insuline
- Lyumjev

## Sensor
- Freestyle Libre 2

## Activiteitspatroon
Gebruikelijke routine:
- Maandag / dinsdag / donderdag / vrijdag:
  - ongeveer 20 minuten wandelen kort na het ontbijt;
  - ongeveer 20 minuten wandelen kort na de lunch.

- Maandag / dinsdag / donderdag:
  - ongeveer 45 minuten activiteit kort na het avondeten.

Belangrijke implicatie:
> het glucoseverloop kan fysiologisch al eerder omkeren dan Libre 2 laat zien.

---

# Waarneming bij een rustig ontbijt
## Belangrijke praktijkbevinding
Een ontbijt met:
- yoghurt,
- noten;
- een relatief lage glykemische belasting,

verloopt relatief goed wanneer AIMI het zelfstandig afhandelt.

Interpretatie:
- het basisprofiel lijkt waarschijnlijk NIET fundamenteel verkeerd;
- het hoofdprobleem lijkt vooral te zitten in:
  - dynamische opschalingsstatussen;
  - agressieve adaptieve interpretatie;
  - vertraagd afschalen.

Dit ondersteunt sterk de rol van:
- adaptieve versterking;
- aanhoudende AutoDrive-werking;
- vertraagd afremmen,

meer dan die van algemeen onjuiste basaal-/ISF-instellingen.

---

# AutoDrive V3
15-07-2026, MTR:
geen V1 en V3 meer; er is nog maar één versie, je hebt nu een gefuseerde AutoDrive.

## Bijgestelde interpretatie
Oudere interpretatie:
> agressieve SMB-/prebolus-engine.

Huidige interpretatie:
> dynamische engine voor metabole responsstatussen.

De engine lijkt invloed te hebben op:
- gevoeligheid van triggers;
- SMB-toestemming;
- aanhoudend TBR-gedrag;
- adaptieve basaalopschaling;
- interpretatie van trajecten;
- afremgedrag;
- PK/PD-context;
- fysiologische modulatie.

---

## Waargenomen gedrag in logs
Veelvoorkomende markers:
- `Autodrive: ✔V3`
- `AdaptiveBasal`
- `BASAL_UNIFIED_SCALING`
- `Basal×2.15`

Waargenomen patroon:
- herhaaldelijk langdurige hoge temp basals;
- vaak tot aan de bovengrens van 5.5 U/h;
- terwijl PKPD Guard de SMB's al deels verlaagt.

Interpretatie:
> blootstelling via basaal is waarschijnlijk belangrijker dan de ruwe SMB-grootte.

---

# AutoDrive: Recursive Belief Tree (RBT) + Hyper Trajectory Release (HTR)
## Beschrijving
Recursive Belief Tree (RBT) is AIMI's geneste beslisarchitectuur. Elke loopcyclus werkt RBT belief-leaves uit en gebruikt geloofwaardigheid, bevoegdheidspoorten en patrooncontext om SMB-/TBR-beslissingen te beïnvloeden.

RBT is niet zomaar een extra dosiscalculator. Met RBT kan AIMI fysiologische patronen, recursieve belief-bevoegdheid en HTR/RBT-samenvoegregels combineren. Daardoor kan het bij complexe situaties, zoals inspanning, slaaptekort of tegenregulatoir risico, de insulineafgifte voorzichtiger begrenzen of onderdrukken.

HTR vult deze laag aan als trajectgebaseerd vrijgavepad: HTR kan de SMB-ondergrens verhogen wanneer een geloofwaardig hyperstijgingstraject wordt herkend, terwijl RBT bepaalt of het signaal betrouwbaar genoeg is om erop te handelen.

In de praktijk kan RBT in de volgende modi werken:
- **shadow mode** voor export en validatie;
- **authority mode** voor daadwerkelijke pompacties wanneer de beslisboom wordt vertrouwd.

De gecombineerde AutoDrive-laag achter aanduidingen zoals `AutodriveV3+RBT` en `AutodriveV3+HTR` kan dus aangeven: "deze belief is nog niet geloofwaardig genoeg", voordat agressieve afgifte wordt toegestaan.

---

# Adaptive Basal / BASAL_UNIFIED_SCALING
## Belangrijkste huidige verdachte
Er zijn sterke aanwijzingen dat:
> aanhoudende blootstelling aan adaptief basaal centraal staat in het waargenomen patroon van bijna-hypo's.

---

## Belangrijke waargenomen waarden
Uit logs:
- `Basal×2.15`
- herhaalde TBR van 5.5 U/h

Uit de learner-status:
- shortTermMultiplier = 2.5
- mediumTermMultiplier = 2.5

Interpretatie:
- AIMI lijkt een gecombineerde adaptieve basaalfactor te berekenen;
- `Basal×2.15` is waarschijnlijk GEEN afzonderlijke instelling;
- waarschijnlijk is dit de resulterende effectieve factor van meerdere adaptieve systemen.

Mogelijke bijdragen:
- Adaptive Basal;
- Basal Learner;
- trajectstatus;
- maaltijdstatus;
- PK/PD;
- unified scaling;
- versterkte dynISF-interpretatie.

---

# SMB tegenover basaalblootstelling
## Belangrijke bevinding
Logs wijzen erop dat:
- SMB's vaak gematigd zijn;
- PKPD Guard ze vaak verder verlaagt.

Ondertussen:
- blijft temp basal vaak langdurig hoog.

Interpretatie:
> de SMB-beveiliging werkt mogelijk al redelijk,
terwijl het aanhoudende basaal-/TBR-gedrag agressief blijft.

---

# DynamicISF Adjustment Factor
## NIEUW: bevestigd codegedrag
Rechtstreekse code-inspectie bevestigde:

```kotlin
val dynISFadjust = sp.getString(key_DynISFAdjust, "120") / 100.0
```

en:

```kotlin
tdd * dynISFadjust
```

Interpretatie:
- DynamicISF Adjustment Factor is GEEN cosmetische instelling;
- deze instelling beïnvloedt adaptief dynISF-gedrag rechtstreeks;
- een waarde boven 100 verhoogt de agressiviteit van adaptieve correcties.

---

## Belangrijke praktische implicatie
Walter gebruikte eerder:

```text
DynamicISF Adjustment Factor = 200
```

Interpretatie:
- de invloed van adaptieve gevoeligheid kan daardoor sterk zijn versterkt.

Dit is nu een van de sterkste concrete mogelijke oorzaken op instellingsniveau.

---

## Nieuwe actieve test
Lopend experiment:

```text
DynamicISF Adjustment Factor:
200 -> 100
```

terwijl de overige instellingen gelijk blijven.

Doel:
- het effect van adaptieve versterking afzonderlijk onderzoeken.

Let op:
- minder snelle late dalingen;
- minder langdurige TBR;
- eerder afremmen;
- minder Safety Halt-/LGS-gebeurtenissen;
- behoud van maaltijdsturing.

---

# CombinedDelta
## Huidige interpretatie
CombinedDelta bepaalt:
> hoe snel AIMI een stijging als reden voor agressieve opschaling ziet.

---

## Gedrag
### Lage waarde (1)
- zeer gevoelig;
- kwetsbaar voor ruis en vertraging van Libre 2;
- AutoDrive schaalt makkelijker op;
- meer fout-positieve detectie van versnelling;
- groter risico op doorschieten.

### Gematigde waarde (2)
- meer bevestiging vereist;
- gelijkmatiger gedrag;
- minder onterechte opschaling.

---

## Praktijkwaarneming
De wijziging van:
- 1 -> 2

leverde een duidelijke praktische verbetering op.

Dit blijft een van de sterkst bevestigde waarnemingen.

---

# Gedrag van Libre 2 + Lyumjev
## Belangrijke conclusie
Libre 2 + Lyumjev gedraagt zich anders dan:
- combinaties met tragere insuline;
- CGM-systemen met minder vertraging.

---

## Waargenomen risicopatroon
1. De glucose begint te stijgen.
2. AutoDrive schaalt op.
3. Lyumjev begint snel te werken.
4. Libre 2 toont nog steeds een vertraagde stijging.
5. AIMI blijft corrigeren.
6. De werkelijke fysiologie is al aan het omslaan naar een daling.
7. Er volgt een doorschieter of bijna-hypo.

---

## Belangrijke gevolgen
Deze combinatie heeft baat bij:
- minder triggergevoeligheid;
- gelijkmatiger aanpassing;
- minder aanhoudende TBR;
- sterker afremmen;
- eerder kritisch kijken naar het traject.

---

# Fysiologische waarneming: alcohol en warmte
## Belangrijke praktijkgebeurtenis
Een snelle late daling trad op tijdens:
- bier;
- sangria;
- warm weer (ongeveer 29 °C);
- rustig lezen;
- geen wandeling;
- geen verdere maaltijd.

Interpretatie:
- late dalingen treden NIET alleen op na wandelen na een maaltijd;
- veranderende fysiologie zelf lijkt een centrale rol te spelen.

Mogelijke bijdragen:
- verhoogde insulineopname door warmte;
- verminderde glucoseafgifte door de lever door alcohol;
- vertraging van Libre 2;
- versterkt adaptief dynISF-gedrag.

Dit versterkt sterk de hypothese van:
> vertraagde aanpassing aan veranderende fysiologie.

---

# Nieuwe interpretatie van Temp Target
## Nieuwe interpretatie
Waargenomen gedrag wijst er sterk op dat:
- Temp Targets in moderne AIMI geen dominante regelingslaag meer zijn.

De waarschijnlijke volgorde van invloed is nu:
1. traject- en relevantiesystemen;
2. AutoDrive-status;
3. adaptieve basaalopschaling;
4. PK/PD-interpretatie;
5. fysiologische modulatie;
6. Temp Target-bias.

Interpretatie:
> Temp Targets werken nu mogelijk meer als zachte modulatie dan als harde remming.

Dit is afgeleid uit gedrag, maar wordt sterk ondersteund door runtimewaarnemingen.

---

# Context Meal Risk High
## Runtimewaarneming
Het gebruik van:
- AIMI Context → Meal Risk High

leidde tot:
- directe insulineafgifte van ongeveer 2 U.

Interpretatie:
- Meal Risk High lijkt aanzienlijk agressiever dan een passieve contextuele bias;
- het werkt mogelijk meer als:
  - toestemming om op te schalen;
  - bevestiging van een maaltijdtoestand;
  - of een activering die op een prebolus lijkt.

Maar:
- de exacte interne werking is nog niet bevestigd.

---

# Logica voor sport en activiteit
## Bevestigde runtimeontwikkeling
Het huidige runtime-/codegedrag lijkt wezenlijk te verschillen van oudere handleidingen.

Waargenomen gedrag omvat:
- expliciete SMB-blokkering tijdens activiteit;
- mogelijk stopzetten van basaal bij BG <= 220;
- blokkering van insuline tijdens inspanning;
- sterke bescherming waarbij hypo-preventie voorrang krijgt.

Praktische implicatie voor Walter:
> gebruik de sport-/activiteitscontext waarschijnlijk NIET standaard voor korte wandelingen na de maaltijd.

Reden:
- de huidige activiteitsblokkering lijkt voor dit specifieke gebruik te agressief.

---

# Definitieve samengevoegde interpretatie
De sterkste huidige samengestelde interpretatie:

> Bij Walters setup wordt de adaptieve insuline-interpretatie tijdens snel veranderende fysiologie waarschijnlijk versterkt. Daardoor kan de totale insulineblootstelling te hoog oplopen voordat het afremmen volledig actief wordt.

De belangrijkste vermoedelijke bijdragen zijn:
- DynamicISF Adjustment Factor = 200;
- aanhoudende AutoDrive-werking;
- Adaptive Basal-opschaling;
- vertraging van Libre 2;
- snelle werking van Lyumjev;
- vertraagde herkenning van fysiologische veranderingen.

Belangrijkste huidige experiment:

```text
DynamicISF Adjustment Factor:
200 -> 100
```

waarbij alle andere belangrijke instellingen gelijk blijven.

## Samengevoegd tot en met 2026-05-26
Dit document is bedoeld als de nieuwe volledige hoofdversie en primaire bron van waarheid voor de kennisbank.

Samengevoegde bronnen:
- oorspronkelijke AIMI-kennisbank;
- aanvullingen uit de upgradeanalyse van 2026-05-22;
- ALLE belangrijke bevindingen uit de bespreking van 2026-05-26.

Uitgangspunten:
- behoud het oorspronkelijke detailniveau;
- behoud historische waarnemingen;
- behoud hypotheses en betrouwbaarheidsniveaus;
- voeg nieuwe bevindingen INLINE toe;
- laat code- en runtimegedrag leidend zijn boven handleidingen.

---

## Beste huidige hypothese
Probleemverloop:
1. De maaltijdstijging begint.
2. AutoDrive V3 schaalt op.
3. De adaptieve basaalfactor neemt toe.
4. Temp basal bereikt vaak 5.5 U/h.
5. Lyumjev en wandelen verhogen de insulinewerking.
6. Libre 2 toont nog een vertraagde of stijgende curve.
7. De insulineblootstelling is al opgelopen.
8. Later volgt een sterke daling of bijna-hypo.
9. Safety Halt / LGS treedt pas in werking wanneer de daling al bezig is.

---

## Belangrijkste huidige aanbevelingen
### Behouden
- CombinedDelta = 2
- Adaptive smoothing = ON
- DynISF trajectory tuning = shadow only

### Recent gewijzigd
- AutoDrive max basal:
  - 5.5 -> 4.5 U/h

### VOORLOPIG NIET doen
- Schakel live trajectory tuning niet in.
- Verlaag MaxIOB niet sterk.
- Verminder SMB niet drastisch.
- Verlaag het profielbasaal niet overal.
- Gebruik de `sport`-modus niet voor korte wandelingen na een maaltijd.

---

# Belangrijkste bevindingen over gedrag
# 1. AutoDrive V3
## Bijgestelde interpretatie
Oudere interpretatie:
> agressieve SMB-/prebolus-engine.

Huidige interpretatie:
> dynamische engine voor metabole responsstatussen.

De engine lijkt invloed te hebben op:
- gevoeligheid van triggers;
- SMB-toestemming;
- aanhoudend TBR-gedrag;
- adaptieve basaalopschaling;
- interpretatie van trajecten;
- afremgedrag;
- PK/PD-context;
- fysiologische modulatie.

---

## Waargenomen gedrag in logs
Veelvoorkomende markers:
- `Autodrive: ✔V3`
- `AdaptiveBasal`
- `BASAL_UNIFIED_SCALING`
- `Basal×2.15`

Waargenomen patroon:
- herhaaldelijk langdurige hoge temp basals;
- vaak tot aan de bovengrens van 5.5 U/h;
- terwijl PKPD Guard de SMB's al deels verlaagt.

Interpretatie:
> blootstelling via basaal is waarschijnlijk belangrijker dan de ruwe SMB-grootte.

---

## Betekenis van recente repository-ontwikkeling
Recente wijzigingen in de repository hebben ook het volgende toegevoegd:
- logica voor bevestigde stijgingen;
- afremming van AutoDrive;
- periodieke deduplicatie;
- expliciete afhandeling van beslissingen;
- filtering op trajectrelevantie.

Interpretatie:
> nieuwere AutoDrive-generaties lijken zich steeds meer te richten op het voorkomen van onterechte opschaling en vertraagd afremmen.

---

# 2. Adaptive Basal / BASAL_UNIFIED_SCALING
## Belangrijkste huidige verdachte
Er zijn sterke aanwijzingen dat:
> aanhoudende blootstelling aan adaptief basaal centraal staat in het waargenomen patroon van bijna-hypo's.

---

## Belangrijke waargenomen waarden
Uit logs:
- `Basal×2.15`
- herhaalde TBR van 5.5 U/h

Uit de learner-status:
- shortTermMultiplier = 2.5
- mediumTermMultiplier = 2.5

Interpretatie:
- AIMI lijkt een gecombineerde adaptieve basaalfactor te berekenen;
- `Basal×2.15` is waarschijnlijk GEEN afzonderlijke instelling;
- waarschijnlijk is dit de resulterende effectieve factor van meerdere adaptieve systemen.

Mogelijke bijdragen:
- Adaptive Basal;
- Basal Learner;
- trajectstatus;
- maaltijdstatus;
- PK/PD;
- unified scaling.

---

## Huidige afstelrichting
De meest redelijke eerste aanpassing:
- AutoDrive max basal verlagen

Recent gewijzigd:
- 5.5 -> 4.5 U/h

Doel:
- aanhoudende insulineblootstelling verminderen;
- zonder de maaltijdsturing te verstoren.

---

## Belangrijke opmerking na de upgrade
Recente commits wijzen erop dat de logica voor adaptieve basaalopschaling wezenlijk is gewijzigd.

Daarom:
> oude conclusies blijven belangrijk, maar moeten na de upgrade opnieuw worden gevalideerd.

---

# 3. SMB tegenover basaalblootstelling
## Belangrijke bevinding
Logs wijzen erop dat:
- SMB's vaak gematigd zijn;
- PKPD Guard ze vaak verder verlaagt.

Ondertussen:
- blijft temp basal vaak langdurig hoog.

Interpretatie:
> de SMB-beveiliging werkt mogelijk al redelijk,
terwijl het aanhoudende basaal-/TBR-gedrag agressief blijft.

---

## PKPD Guard
Waargenomen gedrag:
- SMB-reductie treedt vaak op.

Voorbeelden:
- 0.58 -> 0.29 U
- 0.77 -> 0.46 U
- 0.78 -> 0.47 U

Interpretatie:
> PKPD Guard remt SMB af,
maar voorkomt niet noodzakelijk een te hoge insulineblootstelling via basaal.

---

# 4. CombinedDelta
## Huidige interpretatie
CombinedDelta bepaalt:
> hoe snel AIMI een stijging als reden voor agressieve opschaling ziet.
## 3.1 CombinedDelta
CombinedDelta is een gevoeligheidsparameter voor de afstelling van AIMI's AutoDrive. In de code hoort deze bij de voorkeur `OApsAIMIcombinedDelta` en wordt hij toegepast op een gecombineerde glucoseveranderingssnelheid:
- `combinedDelta = (delta + predictedDelta) / 2.0`

Dit is dus geen directe insulinedosis of vaste snelheid. Het is een triggerdrempel: zowel de huidige CGM-delta als de op korte termijn voorspelde delta moeten sterk genoeg zijn voordat AutoDrive agressief opschaalt.

In de praktijk:
- een lagere waarde zoals `1` maakt AIMI eerder geneigd op kleine stijgingen te reageren. Door sensorvertraging en kortdurende ruis kan dat bij Libre 2 en Lyumjev te gevoelig zijn;
- een gematigde waarde zoals `2` vereist meer bevestiging van het momentum en maakt de reactie op een stijging doorgaans gelijkmatiger, met minder fout-positieve agressieve opschaling;
- in de huidige gebruikerssetup gaf de wijziging van `CombinedDelta` van `1` naar `2` een duidelijke gedragsverbetering.

Het belangrijkste effect van CombinedDelta is dus dat het afstelt hoe snel AutoDrive een kortdurende stijgende trend als geldige reden ziet om SMB/TBR te verhogen. De instelling verandert niet rechtstreeks de toegediende hoeveelheid insuline.

---

## Gedrag
### Lage waarde (1)
- zeer gevoelig;
- kwetsbaar voor ruis en vertraging van Libre 2;
- AutoDrive schaalt makkelijker op;
- meer fout-positieve detectie van versnelling;
- groter risico op doorschieten.

### Gematigde waarde (2)
- meer bevestiging vereist;
- gelijkmatiger gedrag;
- minder onterechte opschaling.

---

## Praktijkwaarneming
De wijziging van:
- 1 -> 2

leverde een duidelijke praktische verbetering op.

Dit blijft een van de sterkst bevestigde waarnemingen.

---

# 5. AIMI-gedragsfamilies en Control Center

AIMI gebruikt vijf algemene gedragsfamilies om gebruikersdoelen om te zetten naar bestaande AIMI-instellingen. Deze families vormen de belangrijkste gebruikersgerichte bedieningselementen van het AIMI Control Center.

Het AIMI Control Center is het belangrijkste startpunt voor deze functies. Het is bedoeld om brede gedragsvoorkeuren aan te passen, niet om interne parameters rechtstreeks te wijzigen. Het Control Center:

- toont de huidige status van de vijf families op basis van bestaande voorkeuren;
- laat de gebruiker de schuifregelaar verplaatsen ten opzichte van die huidige status;
- toont de verwachte gedragsverandering voordat instellingen worden opgeslagen;
- schrijft daarna alleen de legacy-sleutels terug die bij het gekozen familieprofiel horen.

Het Control Center is dus geen verborgen systeem met presets. Het is een bedieningspaneel op gedragsniveau dat bestaande gebruikersinstellingen behoudt en plotselinge, onverklaarde wijzigingen voorkomt.

- **Protection**
  - Bepaalt hoe voorzichtig of agressief AIMI reageert op risico op lage glucose en op stijgende BG.
  - Beïnvloedt de correctiesterkte, max SMB, max IOB en veiligheidsdrempels.
  - Een beschermender profiel versterkt de preventie van hypoglykemie en vermindert agressieve correcties.

- **Meal capture**
  - Bepaalt hoe sterk AIMI een stijging interpreteert als een niet-aangekondigde maaltijd of snelle glucoseverandering.
  - Beïnvloedt automatische maaltijdherkenning, recursieve belief-bevoegdheid, vrijgave bij een hypertraject en prebolusgedrag.
  - Een nadrukkelijker profiel voor maaltijdherkenning laat AIMI sneller reageren op onverklaarde stijgingen. Een voorzichtiger profiel voorkomt dat stress, dawn of hormonen ten onrechte als maaltijd worden geïnterpreteerd.

- **Stability**
  - Bepaalt hoeveel AIMI glucosetrends afvlakt en schommelingen tegengaat.
  - Beïnvloedt demping en afvlakking, en hoelang het systeem wacht voordat het de insuline aanpast terwijl glucose al beweegt.
  - Een profiel gericht op stabiliteit geeft de voorkeur aan mildere correcties en minder abrupte veranderingen. Dat helpt jojo-effecten en instabiliteit te verminderen.

- **Physio**
  - Bepaalt het belang van fysiologische context, zoals inspanning, hormonen en andere signalen over de toestand van het lichaam.
  - Beïnvloedt of AIMI fysiologische invoer sterk meeweegt of dichter bij de standaard trajectgebaseerde regeling blijft.
  - Bij een sterker Physio-profiel vertrouwt AIMI meer op de lichaamscontext; een zwakker profiel houdt het systeem voorzichtiger en meer modelgestuurd.

- **Autonomy**
  - Bepaalt hoeveel AIMI zonder tussenkomst van de gebruiker kan doen.
  - Beïnvloedt het activeren van AutoDrive, de bevoegdheid van veiligheidsbewaking en de vrijheid om basaal-/SMB-instellingen te wijzigen.
  - Meer autonomie betekent dat AIMI grotere, meer automatische acties uitvoert. Bij minder autonomie blijft het systeem terughoudender en laat het meer beslissingen aan de gebruiker.

Deze families zijn zelf geen afzonderlijke algoritmen. Het zijn gebruikersgerichte invalshoeken die worden vertaald naar de daadwerkelijke AIMI-configuratie.

Het Control Center leest de huidige voorkeurwaarden, koppelt die aan niveaus van de families, laat de gebruiker een familieschuifregelaar aanpassen ten opzichte van de huidige status en schrijft pas daarna de bijbehorende legacy-sleutels terug.

De AIMI Advisor gebruikt dezelfde indeling in families. De Advisor beveelt wijzigingen op familieniveau aan in plaats van ruwe voorkeurssleutels, zodat de aanbevelingen van het Control Center begrijpelijker zijn.

---

# 6. Meal Advisor en maaltijdmodi

AIMI bevat een Meal Advisor die de benodigde insuline voor maaltijden kan berekenen en toedienen.
Deze functie is ontworpen om drie dingen te doen:
1. de juiste bolus berekenen;
2. de bolus automatisch toedienen;
3. indien nodig een TBR activeren met overschrijving van veiligheidslimieten.

Volgens de documentatie:
- de formule voor de maaltijdbolus is:
  `netBolus = (Carbs / IC) - IOB - (TBR_rate × 0.5h)`
- het systeem kan de bolus versturen via `finalizeAndCapSMB(...)`;
- TBR van een maaltijdmodus kan worden ingesteld met `overrideSafetyLimits = true`, waardoor TBR tot `max_basal` kan oplopen.

Maaltijdmodi zijn expliciete acties van de gebruiker, zoals:
- breakfast, lunch, dinner, highcarb, snack, sport, sleep en stop.

## Sportmodus
- `sport` is in AIMI de code voor een aparte inspanningsmodus.
- De modus wordt behandeld als een aangekondigde activiteit of inspanningscontext, niet als een gewone maaltijd.
- Wanneer de sportmodus actief is, schakelt AIMI `exerciseInsulinLockout` in.
- Dit betekent meestal:
  - **SMB = 0**;
  - **basaal wordt verlaagd**;
  - basaal kan soms naar **0 U/h** gaan als BG laag genoeg is (≤ 220 mg/dL).
- Het doel is om stapeling van insuline te voorkomen en te beschermen tegen inspanningsgebonden hypoglykemie.
- Bij sommige situaties met hoge BG of sterke fysiologische stress kan AIMI de toediening nog aanpassen via een veilige override-regel, maar het blijft voorzichtig.

De documentatie van Meal Advisor laat zien dat maaltijdsturing een bewust proces is en geen onbedoeld pad voor insulinetoediening.

## Maaltijdmodi: `meal`, `anticip` en `fcl`

Dit zijn verschillende manieren om AIMI over een maaltijd te informeren; ze zijn niet onderling uitwisselbaar.

- **Maaltijdmodi**, zoals breakfast, lunch, dinner, snack, high-carb en generic meal, hebben aparte
  instellingen voor bepaald gedrag, waaronder prebolushoeveelheden en intervallen. Kies de modus
  die bij de maaltijdcategorie past.
- **`anticip`** is één algemene maaltijdmelding, geen afzonderlijk profiel voor breakfast/lunch/dinner.
  De notitie blijft gedurende de ingestelde duur actief en gebruikt niet de gewone prebolus van een
  maaltijdmodus. Een optionele basaalvloer kan apart worden ingeschakeld; deze staat standaard uit,
  gebruikt een gedeeld insulinebudget (standaard 2 U) over 30 minuten en wordt uitgeschakeld onder
  ongeveer 4,4 mmol/L of bij een daling van ongeveer 0,17 mmol/L of meer per 5 minuten.
  Instellingen: **AAPS Settings → OpenAPS AIMI → AIMI Lab → Autodrive**. Daar staan **Help a meal
  you have declared**, het bijbehorende **Declared meal budget** en de aparte instelling **Treat a
  declared meal as meal evidence**. Beide schakelaars staan standaard uit.
- **`fcl`** vereist een recente `fcl`-notitie en een lage tijdelijke target (tot 85 mg/dL, ongeveer
  4,7 mmol/L). Een sportnotitie voorkomt activering; zodra de tijdelijke target eindigt, eindigt ook
  de modus. FCL kan, binnen andere limieten en veiligheidsvoorwaarden, ten minste de ingestelde
  maaltijd-basaallimiet aanvragen. Dit is een floor op de door de loop berekende basaalrate, geen vaste
  rate: FCL verlaagt een rate die de loop al heeft gekozen niet. De loop bepaalt nog steeds de duur
  van de temp basal; FCL legt zelf geen temp basal van 30 minuten op.
- De huidige loop heeft ook een aparte, eenmalige prebolusroute in de eerste minuten, met de
  Autodrive-prebolusinstelling. FCL is dus geen alternatief zonder prebolus. De maaltijdmelding telt
  ook als expliciete maaltijdcontext voor de Autodrive-poort. Daardoor kan Autodrive al bij een kleinere
  stijging inschakelen dan via de gewone stijgingsroute nodig is, maar er is nog steeds een kleine
  positieve stijging nodig en de overige poort- en veiligheidsvoorwaarden blijven gelden. Dit kan
  helpen wanneer wachten op een sterkere stijging de maaltijdsturing zou vertragen.

Kort samengevat: maaltijdmodi bieden meer afstemming per maaltijdcategorie en vragen een exacte temp
basal voor 30 minuten aan; `anticip` is een algemene maaltijdmelding met optioneel, apart in te
schakelen gedrag; en FCL combineert een eenmalige prebolus met een dynamische basaalvloer zolang de
notitie en lage temp target actief zijn. Er is geen gegarandeerde overdracht van FCL naar Autodrive
wanneer FCL eindigt: Autodrive kan door de maaltijdcontext al actief zijn, maar of het blijft werken
hangt af van de overige voorwaarden. Alle drie kunnen de insulineafgifte wijzigen. Dit beschrijft
codegedrag en is geen aanbeveling om een behandelplan aan te passen.

# 7. PK/PD en absorptiegedrag

PK/PD is een belangrijk onderdeel van de AIMI-veiligheid.
De documentatie beschrijft een specifiek probleem: na een aanpassing aan de logica voor vroegtijdig
terugkeren konden SMB- en basaalbeslissingen elkaar overlappen en overcorrectie veroorzaken.

Het PK/PD-werk van AIMI richt zich op:
- herkennen of de insulinewerking nog toeneemt;
- DIA/peak/tail en IOB-activiteit gebruiken om de timing van SMB's aan te passen;
- zachte modulatie toepassen in plaats van harde blokkering;
- snelle herhaalde SMB's tijdens het insulineabsorptievenster voorkomen.

Het auditdocument definieert een fysiologisch veiligheidsvenster:
- de fasen `PRE_ONSET`, `ONSET`, `PEAK` en `TAIL`;
- elke fase krijgt een mildere SMB-factor en een wachttijd tot de volgende SMB.

Dit is een belangrijk veiligheidsprincipe: dien niet te agressief insuline toe terwijl eerdere doses nog worden opgenomen.

---

## PKPD Pragmatic Relief

### Wat het is
PKPD pragmatic relief voorkomt dat de PKPD-absorptiebewaking SMB's te sterk dempt bij expliciete maaltijdcontexten of bevestigde sterke stijgingen.

De PKPD Guard verlaagt SMB's normaal gesproken om overdosering te voorkomen zolang eerdere insuline nog wordt opgenomen. Pragmatic relief stelt een **ondergrens** in voor deze verlaging, zodat SMB's in situaties met prioriteit voldoende effect behouden.

### Hoe het werkt
Wanneer pragmatic relief **is ingeschakeld** EN er sprake is van een **agressieve context met prioriteit**, mag PKPD Guard de SMB niet verder verlagen dan de **minimale relief-factor** (standaard **0.75**).

Voorbeeld:
- PKPD Guard berekent: SMB verlagen tot 0.30×;
- de relief-ondergrens is ingesteld op: 0.75×;
- **resultaat: SMB wordt slechts verlaagd tot 0.75×** (niet tot 0.30×).

Zo blijft de bedoeling van de maaltijdbolus behouden, terwijl de PK/PD-veiligheid intact blijft.

### Wanneer het actief wordt (contexten met prioriteit)
Relief geldt in de volgende situaties:
1. **Expliciete Meal Advisor** — je hebt de maaltijdboluscalculator handmatig gestart;
2. **Actieve maaltijdmodus** — breakfast, lunch, dinner, snack of high-carb is actief;
3. **Bevestigde sterke stijging** — AIMI detecteert een bevestigde agressieve glucosestijging.

### Instellingen in de app
| Instelling | Standaard | Bereik | Effect |
|---------|---------|-------|--------|
| **Enable PKPD pragmatic relief** | ON | Schakelaar | Hoofdschakelaar voor deze functie |
| **PKPD relief minimum factor** | 0.75 | 0.50–1.00 | Ondergrensfactor voor SMB in contexten met prioriteit |

### Richtlijn voor afstelling
- **Verhoog naar 0.80–0.90** als SMB's bij expliciete maaltijden of sterke stijgingen nog te veel worden gedempt → zo blijft meer maaltijdsturing behouden.
- **Verlaag naar 0.65–0.70** als je na maaltijden te snelle dalingen of terugkerende hypo's ziet → zo kan PKPD sterker afremmen.
- **Schakel de functie alleen helemaal uit** als herhaaldelijk overcorrecties optreden ondanks harde limieten.

### Betekenis voor Walters setup
Standaard ingeschakeld (nee, uitgeschakeld op 09-07-26). Dit mechanisme richt zich specifiek op het probleem dat PKPD Guard tijdens maaltijden te voorzichtig kan zijn. Dat past bij de hypothese in deze kennisbank dat het probleem niet alleen agressieve SMB's betreft, maar ook vertraagd afremmen en opgetelde insulineblootstelling. Relief helpt de maaltijdsturing voldoende ruimte te geven en voorkomt tegelijk dat het absorptievenster onnodig wordt genegeerd.

# 8. AI Decision Auditor

AIMI heeft ook een tweede beoordelingslaag.
Deze afzonderlijke AI Decision Auditor:
- analyseert AIMI-beslissingen in hun context;
- geeft een oordeel en betrouwbaarheidsniveau;
- kan beslissingen optioneel op milde wijze bijsturen.

De auditor ondersteunt drie modi:
- **AUDIT_ONLY**: beslissingen analyseren, maar niet wijzigen;
- **SOFT_MODULATION**: beslissingen bijsturen als het vertrouwen hoog genoeg is;
- **HIGH_RISK_ONLY**: alleen bijsturen wanneer er expliciete risicomarkers zijn.

De auditor verstuurt nooit rechtstreeks pompcommando's en bepaalt geen losse insulinedoses.
De auditor past alleen de bestaande AIMI-beslissing aan met begrensde factoren, zoals een SMB-vermenigvuldiger of een langere interval.

# 9. Aanbevelingen van AIMI Advisor en profieladviseur

AIMI bevat een profieladviseur die instellingen beoordeelt en wijzigingen aan voorkeuren voorstelt.
Deze adviseur werkt meer als een coach dan als een automatische afsteller.
De adviseur verzamelt gegevens over meerdere dagen en stelt wijzigingen voor aan PK/PD-instellingen, ISF-fusie, max SMB en andere AIMI-voorkeuren.

Belangrijke punten uit de documentatie van de adviseur:
- de adviseur behandelt momenteel slechts een deel van de AIMI-voorkeuren;
- de ondersteuning voor PK/PD-instellingen is uitgebreider dan voor traject- of maaltijdmodusinstellingen;
- veel recente functies, zoals Trajectory Guard, beheer van adaptief basaal en WCycle, vallen nog niet volledig onder de aanbevelingen;
- aanbevelingen kunnen zichtbaar zijn, toegepast kunnen worden of alleen als richtlijn dienen.

# 10. Implementatie en kwaliteitsstatus

De AIMI-implementatie wordt actief onderhouden en gecontroleerd.
Belangrijke ontwikkelonderwerpen in de documentatie zijn:
- een checklist voor de refactoring van `DetermineBasalAIMI2`;
- verbeteringen aan prestaties en caching;
- testdekking voor veiligheid en voorspellingen;
- verwijderen van verouderde `runBlocking`-aanroepen;
- logregistratie van definitieve beslissingen en audittags.

De checklist voor de refactoring laat zien dat:
- veel onderdelen voor veiligheid en voorspellingen klaar zijn;
- er nog taken voor prestaties en refactoring openstaan;
- het plan voor beheer van adaptief basaal alleen op het apparaat draait en geen cloud gebruikt.

---

# 11. Adaptive Smoothing / UKF
## Belangrijk inzicht
Adaptive smoothing is NIET alleen visuele afvlakking.

De functie doet waarschijnlijk het volgende:
- vlakt ruis in CGM-bewegingen af;
- neemt IOB mee als context;
- compenseert voor compressielows;
- verbetert de betrouwbaarheid van trajecten;
- stabiliseert AutoDrive-triggers;
- beoordeelt de sensorkwaliteit.

---

## Advies van MTR
MTR adviseerde nadrukkelijk:
> gebruikers zonder G6-sensor kunnen Adaptive Smoothing het beste ingeschakeld laten.

Dit is vooral relevant voor:
- Libre2
- noisy sensors
- compression lows
- rapid glucose changes

---

## Interpretatie van UKF
UKF = Unscented Kalman Filter.

AIMI gebruikte intern al ideeën uit UKF/Kalman-filters voordat nieuwere zelfstandige UKF-plugins beschikbaar kwamen.

---

UKF = Unscented Kalman Filter.

AIMI gebruikte intern al ideeën uit UKF/Kalman-filters voordat nieuwere zelfstandige UKF-plugins beschikbaar kwamen.

Waarschuwing van MTR:
- als je AIMI Adaptive Smoothing vervangt door zelfstandige UKF-afvlakking, kunnen de volgende onderdelen verloren gaan:
  - adaptief gedrag;
  - logica voor sensorkwaliteit;
  - integratie van IOB-context;
  - afhandeling van compressielows.

---

## Variabele R
Waarschijnlijk de betrouwbaarheidsschatting voor meetruis in Kalman/UKF.

Een slechte schatting van R kan:
- te veel vertrouwen geven aan ruis in Libre 2-metingen;
- de trajectinterpretatie ontregelen;
- doorschieten verergeren.

---

# 6. DynISF / PKPD / trajectsystemen
## Belangrijke nieuwe architectuurontwikkeling
Recente AIMI-ontwikkeling wijst sterk op een verschuiving weg van:
- uitgebreide handmatige PK/PD-afstelling;
- losse aanpassingen van DIA/peak;
- gedetailleerd handmatig bijstellen van agressiviteit.

En in de richting van:
- afremmen op basis van trajecten;
- modulatie op basis van fysiologie;
- voorspellende preventie van hyporisico;
- filtering op betrouwbaarheid en relevantie;
- toezicht door AI Auditor;
- adaptief leren.

Interpretatie:
> nieuwere AIMI-generaties lijken steeds meer engines voor metabole toestanden te worden in plaats van eenvoudige SMB-calculators.

---

## DynISF trajectory tuning (CGM-geometrie)
Deze functie gebruikt waarschijnlijk:
- CGM-geometrie over een korte tijdshorizon;
- versnelling;
- de vorm van de curve;
- parabolische projectie;
- trajectgedrag.

Doel:
> DynISF laten reageren op zowel de glucosewaarde als het gedrag van de curve.

---

## Huidige gebruikersconfiguratie
- trajectory tuning = enabled
- shadow only = ON
- max ISF change per tick = 0.060

---

## Interpretatie van shadow-only
Huidig gedrag:
- registreert wat het systeem ZOU doen;
- zonder de daadwerkelijke insulineafgifte te beïnvloeden.

Huidige aanbeveling:
> laat shadow-only voorlopig ingeschakeld.

Reden:
- het systeem voelt nu al te agressief;
- tuning op basis van geometrie kan ISF verder aanscherpen;
- trajectsystemen ontwikkelen zich nog snel.

---

# 7. Gedrag van Libre 2 + Lyumjev
## Belangrijke conclusie
Libre 2 + Lyumjev gedraagt zich anders dan:
- combinaties met tragere insuline;
- CGM-systemen met minder vertraging.

---

## Waargenomen risicopatroon
1. De glucose begint te stijgen.
2. AutoDrive schaalt op.
3. Lyumjev begint snel te werken.
4. Libre 2 toont nog steeds een vertraagde stijging.
5. AIMI blijft corrigeren.
6. De werkelijke fysiologie is al aan het omslaan naar een daling.
7. Er volgt een doorschieter of bijna-hypo.

---

## Belangrijke gevolgen
Deze combinatie heeft baat bij:
- minder triggergevoeligheid;
- gelijkmatiger aanpassing;
- minder aanhoudende TBR;
- sterker afremmen;
- eerder kritisch kijken naar het traject.

---

# 8. Logica voor sport en inspanning
## Ouder gedrag
Oudere handleidingen beschrijven:
- lager basaal tijdens sport;
- lagere SMB;
- langere intervallen;
- mildere activiteitsmodulatie.

Voorbeelden:
- lichte cardio: −15% tot −25%;
- matig intensief: −30% tot −40%;
- intensief: −50% tot −60%.

Dit kwam ook overeen met eerder gedrag in de praktijk.

---

Oudere handleidingen beschrijven:
- lager basaal tijdens sport.

Voorbeelden:
- lichte cardio: −15% tot −25%;
- matig intensief: −30% tot −40%;
- intensief: −50% tot −60%.

---

## NIEUW, HARD BEVESTIGD: ACTIVITEITSBLOKKERING
Het huidige runtime-/codegedrag is wezenlijk anders.

Recente wijzigingen in de repository hebben het volgende toegevoegd:
- blokkering van insuline tijdens inspanning;
- sterkere veiligheid waarbij hypo-preventie voorrang krijgt;
- expliciete onderdrukking van SMB tijdens activiteit;
- blokkering van basaal bij bepaalde activiteitsvoorwaarden.

---

## Activiteitscontexten komen in dezelfde verwerkingsketen terecht
De huidige architectuur lijkt de volgende vormen van activiteit via dezelfde onderliggende Activity-verwerkingsketen te leiden:
- wandelen;
- cardio;
- yoga;
- krachttraining;
- sport.

De verschillen lijken vooral te zitten in:
- intensiteit;
- duur;
- metadata.

De onderliggende insuline-logica verschilt NIET fundamenteel.

Praktische implicatie:
> walking low is NIET een unieke, milde verlagingsmodus.

---

## Expliciete SMB-blokkering
Het huidige runtime-/codegedrag stelt expliciet het volgende in:

```kotlin
maxSMB = 0.0
maxSMBHB = 0.0
```

wanneer:
- sport-/activiteitscontext actief is;
- de inspanningsblokkering actief is.

Interpretatie:
> onderdrukking van SMB tijdens activiteit is expliciet runtimegedrag.

---

## Basal en SMB expliciet stoppen bij BG <= 220
Het huidige runtime-/codegedrag bevat:

```kotlin
if (exerciseInsulinLockoutActive && bg <= 220)
```

Waargenomen runtime-log:

```text
Sport / contexte AIMI activité : basale & SMB arrêtés (BG<=220)
```

Bijbehorend gedrag:

```kotlin
setTempBasal(0.0, ...)
```

Dit betekent:
- basaal = 0;
- SMB = 0,

zolang de activiteitsblokkering actief is en BG <= 220.

---

## Belangrijke nuance
De oudere reductielaag van ContextInfluenceEngine bestaat nog steeds:
- SMB ×0.92;
- SMB ×0.85;
- SMB ×0.75;
- SMB ×0.60;
- `preferBasal=true`.

Maar:
> de latere inspanningsblokkering bepaalt uiteindelijk het praktische runtimegedrag.

Dit verklaart waarom:
- oudere handleidingen;
- ouder runtimegedrag;
- en het huidige runtimegedrag

elkaar nu lijken tegen te spreken.

---

## Praktijkbevinding voor Walter
Het gebruik van de sport-/wandelcontext tijdens korte wandelingen na de maaltijd:
- veroorzaakte te sterke stijgingen;
- omdat de maaltijdsturing in de praktijk werd onderbroken.

Huidige aanbeveling:
> gebruik de sport-/activiteitscontext NIET standaard voor korte wandelingen na de maaltijd.

Reden:
- de huidige activiteitsblokkering lijkt voor dit gebruik te agressief.

---

# 9. Physio-context
Huidige waargenomen status:
- state = OPTIMAL
- reduceBasal = false
- reduceSMB = false

Interpretatie:
- AIMI gaat er op dit moment van uit dat de fysiologie normaal/veilig is;
- er is geen automatische demping actief.

Mogelijke beperking:
> wandelen na de maaltijd wordt mogelijk niet vroeg genoeg herkend.

---

# 10. Bevestigde bevindingen uit AAPS-logs
## Geanalyseerde periode
- 2026-05-19 tot 2026-05-20

## Waarnemingen
- herhaalde activiteit van AutoDrive V3;
- herhaaldelijk temp basal van 5.5 U/h;
- herhaalde opschaling met Basal×2.15;
- SMB wordt vaak verlaagd door PKPD Guard;
- later volgt LGS/Safety Halt na sterke dalingen.

---

- 156 AIMI APSResult-vermeldingen;
- herhaalde activiteit van AutoDrive V3;
- herhaald temp basal van 5.5 U/h;
- herhaalde opschaling met Basal×2.15;
- SMB wordt vaak verlaagd door PKPD Guard;
- later volgt LGS/Safety Halt na sterke dalingen.

---

## Belangrijke interpretatie
AIMI remt uiteindelijk WEL af.

Het probleem lijkt te zijn dat:
> het afremmen pas begint nadat de insulineblootstelling al flink is opgelopen.

---

# 11. Interpretatie van de upgrade
## Waarom een upgrade naar een nieuwere AIMI-versie logisch lijkt
Recente wijzigingen in de repository hebben het volgende toegevoegd:
- filtering op bevestigde stijgingen;
- trajectrelevantie;
- afremming van AutoDrive;
- periodieke deduplicatie;
- verbeteringen aan Adaptive Smoothing;
- T3C-trajectremming;
- MPC-preventie van hyporisico;
- fysiologische poortbewaking;
- verdere ontwikkeling van AI Auditor.

Interpretatie:
> de richting van de nieuwere AIMI-versie sluit goed aan bij het vermoede doorschietprobleem van Libre 2 + Lyumjev.

---

## Belangrijke nuance
Ga er NIET automatisch van uit dat de nieuwere versie in alle opzichten beter is.

Wel lijkt de richting van de architectuur specifiek relevant voor deze setup.

---

# 12. Huidige werkafspraken
## Behouden
- CombinedDelta = 2
- Adaptive smoothing ON
- trajectory tuning shadow-only
- AutoDrive max basal = 4.5 U/h

## Voorlopig vermijden
- wandel-/activiteitscontext gebruiken bij korte wandelingen na de maaltijd;
- live trajectory tuning inschakelen;
- PK/PD agressief aanpassen;
- SMB sterk verlagen;
- MaxIOB sterk verlagen.

---

# 13. Betrouwbaarheidsindeling
## Sterk ondersteund door logs, instellingen en code
- belang van aanhoudende TBR;
- gedrag van Basal×2.15;
- verbetering door CombinedDelta;
- afremming van SMB door PKPD Guard;
- regelmatig temp basal van 5.5 U/h;
- aanhoudende werking van AutoDrive V3;
- expliciete SMB-blokkering tijdens activiteit;
- basaalstop bij BG <= 220 tijdens activiteitsblokkering;
- verwerking van verschillende activiteitscontexten via dezelfde keten;
- verschil tussen oudere handleidingen en huidig runtimegedrag.

## Afgeleid uit gedrag, maar aannemelijk
- verband met de trajectory tunnel;
- emergente opschaling van adaptief basaal;
- omvang van de bijdrage door Libre 2-vertraging;
- timingverschil tussen activiteit en AutoDrive.

## Later opnieuw valideren
- exacte volgorde van alle veiligheidslagen;
- exacte wisselwerking tussen:
  - ActivityManager
  - Auditor
  - PhysioModulation
  - blokkering van insuline tijdens inspanning;
  - adaptieve basaalsystemen;
  - afremming op basis van trajecten.

---

# 14. Werkwijze voor toekomstige updates
## Aanbevolen proces
### Chatfase
Gebruik de chat voor:
- hypotheses;
- experimenten;
- wijzigingen in instellingen;
- interpretatie van logs;
- wijzigingen in de repository.

### Kennisbankfase
Werk de kennisbank alleen periodiek bij om:
- stabiele bevindingen op te nemen;
- historische conclusies te behouden;
- betrouwbaarheidsclassificaties bij te werken;
- nieuwe interpretaties van de repositoryontwikkeling samen te voegen.

---

# 15. Definitieve samengevoegde interpretatie
De nieuwere AIMI-generatie lijkt steeds meer gericht op:
- betrouwbaarheid van trajecten;
- afremmen op basis van fysiologie;
- voorspelling van hyporisico;
- filtering van onterechte stijgingen;
- adaptieve veiligheid.

Deze richting lijkt zeer relevant voor:
- vertraging van Libre 2;
- snelle werking van Lyumjev;
- doorschieten na wandelen na een maaltijd;
- patronen met vertraagd afremmen.

Maar:
- nieuwe logs na de upgrade moeten de nieuwe bron van waarheid worden.

Oudere aannames over:
- AutoDrive;
- adaptieve basaalopschaling;
- trajectgedrag;
- afhandeling van inspanning;
- PK/PD-dynamiek

zijn mogelijk niet meer ongewijzigd van toepassing.

# 21. AIMI-contextsysteem — codeanalyse

## Contexttypen (uit `ContextIntent.kt`)

Het AIMI Context-systeem ondersteunt de volgende contexttypen die invloed hebben op de insulinedosering:

| Contexttype | Pictogram | Doel | Effect op insuline |
| :--- | :--- | :--- | :--- |
| **Activity** | 🏃 | Inspanning (cardio, krachttraining, yoga, sport, wandelen) | ⬇️ SMB −30% tot −60% (hyporisico) |
| **Illness** | 🤒 | Ziekte, infectie, koorts | ⬆️ +20% tot +50% (resistentie) |
| **Stress** | 😰 | Emotionele stress, werkstress of examenspanning | ⬆️ +10% tot +30% (cortisol) |
| **Alcohol** | 🍷 | Alcoholgebruik | ⬇️⬆️ Complex (eerst een daling, daarna een vertraagde stijging) |
| **UnannouncedMealRisk** | 🍕 | Risico op onverwachte maaltijden/snacks | Blijf reageren met veiligheidsmarges |
| **SlowCarbMeal** | 🧀 | Maaltijden met veel vet/eiwit (pizza, kaas, enz.) | Vroege SMB begrensd, late dekking gedempt |
| **HypoRecovery** | 🍬 | Aangekondigde hypo-/herstelperiode | SMB hard uit, voorkeur voor basaal |
| **MenstrualCycle** | 🔄 | Fase van de menstruatiecyclus | Wisselend (luteale fase = +10–20% resistentie) |
| **Travel** | ✈️ | Tijdzonewisselingen, reisstress | Voorzichtige modus |
| **Custom** | 📝 | Algemene/niet-herkende contexten | Door gebruiker bepaald |

## Pump Site Change is GEEN AIMI-context

**Bevinding:** "Pump Site Change" is **GEEN** AIMI-contexttype.

- De string `careportal_pump_site_change` in `core/ui/src/main/res/values/strings.xml` (regel 364) is een **Careportal-itemtype** om infusieplaatswisselingen te registreren.
- Dit is een **registratiefunctie**, geen context voor insulinedosering.
- De string staat in de UI-teksten, maar er is **geen bijbehorende `ContextIntent`** in de codebasis.

## BG-drempels voor Activity-context (uit `ContextInfluenceEngine.kt`)

De huidige code laat zien dat:
- Activity-context SMB met 8–40% verlaagt, afhankelijk van de intensiteit;
- `preferBasal = true` instelt bij MEDIUM/HIGH/EXTREME-intensiteit;
- extra voorzichtigheid toepast wanneer `currentBG < 90` of `currentBG < 110 && iob > 2.0`.

**Opmerking:** In WVL_DISCOVERIES.md werden eerder "mogelijk stoppen van basaal bij BG <= 220" en "expliciete SMB-blokkering tijdens activiteit" genoemd als **waargenomen runtimegedrag**. Dit kan komen door:
1. oudere code die sindsdien is gerefactord;
2. een andere module (Autodrive, Physio of Safety);
3. runtimegedrag dat ontstaat door de combinatie van meerdere systemen.

## Betrouwbaarheidsindeling

- **Bevestigd codegedrag**: `ContextIntent.kt` en `ContextInfluenceEngine.kt` bevatten de daadwerkelijke contexttypen.
- **Bevestigd runtime-/loggedrag**: De BG-drempel van 220 voor activiteit kan afkomstig zijn uit oudere versies of uit gecombineerde systeemeffecten.
- **Later opnieuw valideren**: De exacte wisselwerking tussen Activity-context en basaal/TBR tijdens inspanning.

---

