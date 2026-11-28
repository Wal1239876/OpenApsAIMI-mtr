# WvL — praktijkgevallen, logs en upgradegeschiedenis

Dit document bevat historische praktijkwaarnemingen, loganalyses en upgradebesluiten. De algemene beheerafspraken staan in [WVL_DISCOVERIES.md](WVL_DISCOVERIES.md).

# Interpretatie van de fonduegebeurtenis
## Context
De test met Meal Risk High vond plaats tijdens:
- kaasfondue;
- brood;
- bier;
- sangria;
- warm weer;
- ontspannen rust.

Interpretatie:
- vanuit AIMI gezien lijkt dit inderdaad op een langdurig maaltijdtraject met een hoog risico.

Daarom:
- de eerste 2 U was op zichzelf mogelijk niet onredelijk.

De grotere zorg blijft echter:
- aanhoudende werking;
- opgetelde insulineblootstelling;
- vertraagd afremmen.

---

# Huidige werkafspraken
## Behouden
- CombinedDelta = 2
- Adaptive smoothing ON
- trajectory tuning shadow-only
- AutoDrive max basal = 4.5 U/h

## Belangrijkste lopende test
- DynamicISF Adjustment Factor:
  - 200 -> 100

## Voorlopig vermijden
- wandel-/activiteitscontext gebruiken bij korte wandelingen na de maaltijd;
- live trajectory tuning inschakelen;
- PK/PD agressief aanpassen;
- SMB sterk verlagen;
- MaxIOB sterk verlagen;
- de correctie-agressiviteit verder verhogen.

---

# Huidige betrouwbaarheidsindeling
## Sterk ondersteund door logs, instellingen en code
- belang van aanhoudende TBR;
- gedrag van Basal×2.15;
- verbetering door CombinedDelta;
- afremming van SMB door PKPD Guard;
- regelmatig temp basal van 5.5 U/h;
- aanhoudende werking van AutoDrive V3;
- expliciete SMB-blokkering tijdens activiteit;
- beperkte praktische invloed van Temp Target;
- DynamicISF Adjustment Factor versterkt adaptief gedrag rechtstreeks;
- DynamicISF-waarde 200 heeft de agressiviteit waarschijnlijk duidelijk verhoogd.

## Afgeleid uit gedrag, maar aannemelijk
- verband met de trajectory tunnel;
- emergente opschaling van adaptief basaal;
- omvang van de bijdrage door Libre 2-vertraging;
- timingverschil tussen fysiologie en AutoDrive;
- lagere prioriteit van Temp Target in de moderne AIMI-hiërarchie.

## Later opnieuw valideren
- exacte wisselwerking tussen:
  - DynamicISF-versterking
  - AutoDrive V3
  - adaptief basaal
  - PK/PD
  - PhysioModulation
  - trajectrelevantie
  - AI Auditor

---

# EINDE
- curve shape;
- parabolic projection;
- trajectory behaviour.

Doel:
> DynISF laten reageren op zowel de glucosewaarde als het gedrag van de curve.

---

## Huidige gebruikersconfiguratie
- trajectory tuning = ingeschakeld;
- shadow only = ON;
- max ISF change per tick = 0.060.

---

## max ISF change per tick
Waarschijnlijke betekenis:
> maximale DynISF-aanpassing per loopcyclus op basis van het traject.

Interpretatie:
- ongeveer ±6% aanpassing per loopcyclus.

Dit komt waarschijnlijk overeen met wat MTR de volgende functie noemde:
- "trajectory tunnel".

---

## Betekenis van shadow-only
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

## Nieuwer gedrag
Recente AIMI-ontwikkeling lijkt het volgende te omvatten:
- onderdrukking van SMB tijdens sport;
- sterkere blokkering van insuline;
- beperking van basaal;
- mogelijke blokkering zolang BG <= 220 mg/dL.

Interpretatie:
> de nieuwere filosofie geeft de voorkeur aan hypo-preventie boven agressieve maaltijdsturing.

---

## Praktijkbevinding voor deze setup
Het gebruik van de sportmodus/-context tijdens korte wandelingen na de maaltijd:
- veroorzaakte te sterke stijgingen.

Interpretatie:
- de huidige sportblokkering lijkt te sterk voor een lichte wandeling na de maaltijd.

Huidige aanbeveling:
> gebruik de sportmodus NIET standaard voor korte wandelingen na de maaltijd.

Reden:
- het echte probleem lijkt de langdurige insulinewerking later te zijn,
niet een gebrek aan vroege maaltijdsturing.

---

# 11. Huidige werkafspraken
## Behouden
- CombinedDelta = 2
- Adaptive smoothing ON
- trajectory tuning shadow-only

## Huidige actieve test
- AutoDrive max basal:
  - 5.5 -> 4.5

Let op:
- minder bijna-hypo's;
- minder Safety Halt-gebeurtenissen;
- minder steile negatieve delta's;
- minder vaak preventief moeten eten;
- aanvaardbare maaltijdpieken.

---

## VOORLOPIG NIET wijzigen
- MaxIOB;
- profile basal globaal aanpassen;
- ISF profile;
- DIA;
- Unified Reactivity;
- live trajectory tuning.

---

# 12. Betrouwbaarheidsindeling
## Sterk ondersteund door logs en instellingen
- belang van aanhoudende TBR;
- gedrag van Basal×2.15;
- verbetering door CombinedDelta;
- afremming van SMB door PKPD Guard;
- regelmatig temp basal van 5.5 U/h;
- aanhoudende werking van AutoDrive V3.

## Afgeleid uit gedrag, maar aannemelijk
- verband met de trajectory tunnel;
- emergente opschaling van adaptief basaal;
- omvang van de bijdrage door Libre 2-vertraging;
- timingverschil tussen activiteit en AutoDrive.

## Later in de code verifiëren
- exacte interne opbouw van Basal×2.15;
- exacte weging van trajectgeometrie;
- exacte adaptieve UKF-implementatie;
- volledige voorwaarden voor de inspanningsblokkering.

---

# 13. Werkwijze voor toekomstige updates
## Aanbevolen proces
### Chatfase
Gebruik de chat voor:
- hypotheses;
- experimenten;
- wijzigingen in instellingen;
- interpretatie van logs;
- wijzigingen in de repository.

### Updates van de kennisbank
Werk de kennisbank alleen periodiek bij om:
- stabiele bevindingen op te nemen;
- inzichten samen te vatten;
- herhalingen te verwijderen;
- conclusies met verwijzingen naar commits bij te werken.

---

# 14. Bedoeld gebruik in toekomstige chats
Dit document is bedoeld als:
- herbruikbare AIMI-context;
- basis voor het oplossen van problemen;
- historisch overzicht van kennis;
- naslagwerk voor het gedrag van instellingen.

Belangrijk:
- toekomstige chats kunnen dit document als startcontext gebruiken;
- nieuwe commits en logs kunnen oudere conclusies vervangen.

---

Dit document is bedoeld als:
- herbruikbare AIMI-context;
- basis voor het oplossen van problemen;
- historisch overzicht van kennis;
- naslagwerk voor het gedrag van instellingen.

Belangrijk:
- toekomstige chats kunnen dit document als startcontext gebruiken;
- nieuwe commits en logs kunnen oudere conclusies vervangen.

---


---

# 15. Laatste update over de repository- en upgradebeslissing
## Datum van toevoeging
- 2026-05-22

## Besluit van de gebruiker
Walter besloot na bespreking van recente wijzigingen in de repository over te stappen op de nieuwste beschikbare AIMI-build.

## Reden om de nieuwste versie te overwegen
Het huidige probleem blijft:
> terugkerende hypo's/bijna-hypo's, waarschijnlijk door vertraagd afremmen en opgetelde insulineblootstelling in plaats van alleen de SMB-grootte.

De richting van de nieuwere repository lijkt relevant, omdat recente commits wijzigingen bevatten aan:
- logica voor bevestigde stijgingen;
- gedrag van PK/PD-absorptiebewaking;
- MPC-preventie van hyporisico over 60/120/180 minuten;
- scoring van trajectrelevantie;
- fysiologische poortbewaking / PhysioModulation;
- afhandeling van beslissingen door AI Auditor;
- refactoring van AutoDrive-status en -beslissingen;
- wijzigingen aan adaptieve basaalopschaling;
- uitgebreidere verzameling van fysiologische gegevens;
- T3C / neuraal leren in brittle mode.

Interpretatie:
> de codebasis beweegt verder in de richting van afremmen op basis van trajecten, fysiologische filtering en expliciete preventie van hyporisico. Dit sluit aan bij het vermoede probleem met Libre 2 + Lyumjev + AutoDrive.

## Belangrijke bevindingen uit commits van 2026-03
### Bevestigde stijging / PKPD Guard / MPC-hyporisico
Een commit van 2026-03-18 introduceerde `isConfirmedRise` om aanpassingen van de reactivity learner en het gedrag van PK/PD-absorptiebewaking te wijzigen. Ook werd MPC-preventie van hyporisico over 60/120/180 minuten toegevoegd.

Praktische interpretatie:
- AIMI vereist mogelijk sterkere bevestiging voordat een stijging als reden voor actie geldt;
- PKPD Guard houdt mogelijk meer rekening met de context;
- hypo-preventie kijkt mogelijk verder vooruit dan oudere logica.

Betekenis voor Walter:
> mogelijk nuttig bij doorschietpatronen door vertraging van Libre 2 en de snelle werking van Lyumjev.

### Trajectrelevantie en PhysioModulation
Commits van 2026-03-13 voegden scoring van trajectrelevantie en weergave van trajectinzichten op het dashboard toe. Ook werd trajectmodulatie hernoemd en omgebouwd tot PhysioModulation met fysiologische poortbewaking.

Praktische interpretatie:
- trajectmodulatie zou worden gefilterd op relevantie en betrouwbaarheid;
- ruisachtige of weinig relevante trajectsignalen hebben mogelijk minder invloed;
- fysiologische context krijgt een explicietere rol bij het bijsturen van beslissingen.

Betekenis:
> mogelijk nuttig bij ruis en vertraging van Libre 2 en bij wandelen na de maaltijd.

### Refactoring van Auditor- en AutoDrive-beslissingen
Commits introduceerden expliciete afhandeling van beslisresultaten en validatie van de UI-status van Auditor. Ook werd AutoDrive aangepast om nieuwere beslismodellen en statusbeheer te gebruiken.

Praktische interpretatie:
- beslissingen kunnen nu explicieter worden weergegeven als goedgekeurd, verlaagd, afgewezen, overgeslagen of geannuleerd;
- hierdoor kunnen veiligheidsreacties en logging duidelijker worden;
- de interne werking van AutoDrive kan verschillen van het eerder waargenomen AutoDrive V3-gedrag.

Betekenis:
> controleer oude aannames na de upgrade opnieuw.

### Adaptieve basaalopschaling
Een commit van 2026-03-17 paste adaptieve basaalopschaling na de boostberekening overal toe.

Praktische interpretatie:
- het gedrag van adaptief basaal kan wezenlijk zijn veranderd;
- de eerdere bevinding dat langdurige basaalblootstelling een centrale rol speelt, blijft belangrijk, maar het precieze mechanisme kan anders zijn.

Betekenis:
> valideer na de upgrade oude conclusies over `Basal×2.15` en aanhoudende TBR opnieuw aan de hand van nieuwe logs.

### T3C / neuraal leren voor brittle mode
Verschillende commits hebben de T3C neural learner en training/agressiviteit in brittle mode toegevoegd of uitgebreid.

Praktische interpretatie:
- nieuwere AIMI-versies kunnen mogelijk meer leren uit fysiologische en prestatiegegevens;
- extra learner-status kan de agressiviteit in de loop van de tijd beïnvloeden.

Betekenis:
> neem oude learner-status niet zonder controle mee als het gedrag na de upgrade instabiel is.

### T3C / T3C Brittle — korte samenvatting

**Wat is het?**

Type 3c-diabetes (ook **pancreatogene diabetes** genoemd) is een vorm van diabetes die wordt veroorzaakt door structurele schade aan of ziekte van de alvleesklier, en niet door auto-immuunschade (type 1) of insulineresistentie (type 2).

### Belangrijke kenmerken

* **Onderliggende oorzaken:** Vaak aandoeningen die de alvleesklier beschadigen, zoals chronische pancreatitis, alvleesklierkanker, een alvleesklieroperatie, cystische fibrose of hemochromatose.
* **Uitval van twee functies:** Door de beschadigde alvleesklier kan er zowel een tekort aan **insuline** (waardoor de bloedsuiker stijgt) als aan **spijsverteringsenzymen** (waardoor voedingsstoffen minder goed worden opgenomen en tekorten kunnen ontstaan) optreden.
* **"Brittle" en instabiel:** T3c-diabetes is moeilijk te behandelen. De aandoening wordt vaak "brittle diabetes" genoemd, **omdat patiënten extreme, onvoorspelbare en snelle schommelingen kunnen ervaren, van dag tot dag of zelfs van uur tot uur, tussen zeer hoge en gevaarlijk lage bloedsuikerwaarden.**
* **Minder tegenregulatie:** Mensen met deze vorm van diabetes hebben vaak ook een tekort aan *glucagon* (het hormoon dat de bloedsuiker verhoogt wanneer die daalt). Daardoor kan het lichaam plotselinge hypo's moeilijker zelf corrigeren.

* Een extra **veiligheidsrem** voor mensen die zeer gevoelig zijn voor insuline of snel hypo's krijgen.
* AIMI wordt daardoor **voorzichtiger** met insuline.

**Effect volgens handleidingen/KB**

* Lagere effectieve IOB-limieten.
* Tragere verhoging van basaal/TBR.
* Minder agressieve correcties bij stijgende glucose.
* Minder kans op overshoot → minder hypo's.

**Nadeel**

* Hoge glucosewaarden kunnen langer aanhouden.
* AIMI kan "te braaf" worden.

**Voor jouw setup (Libre 2 + Lyumjev + AutoDrive V3)**

* In je KB staat expliciet: **"Désactivé t3c"** (uitgezet).
* In de huidige runtime-context staat T3C echter **aan**.
* De huidige werkhypothese in je kennisbank is dat het probleem eerder werd veroorzaakt door:

  * AutoDrive V3,
  * langdurige hoge TBR's,
  * Libre2-lag,
  * Lyumjev + wandelen,

  en **niet** door te agressieve SMB's alleen.

In de huidige runtime-interpretatie lijkt T3C vooral een extra veiligheidsrem te zijn die AIMI voorzichtiger maakt wanneer de beslisboom neigt naar basaal-first, TBR-only of strengere hypo-preventie. De relevante code- en logsignalen suggereren dat T3C in deze build eerder een beschermlaag is die de richting bepaalt dan de primaire oorzaak van het probleem. Voor Walters setup betekent dit dat T3C niet de eerste instelling is om aan te passen wanneer het doel is overcorrecties en late dalingen te verminderen. Directere stuurparameters, zoals CombinedDelta, AutoDrive max basal en Adaptive Smoothing, verdienen eerst aandacht. T3C kan als vervolgstap worden bekeken als de basisinstellingen nog steeds tot structurele overcorrecties of herhaalde late hypo's leiden.

### Mijn huidige advies

**T3C uit laten.**

Eerst optimaliseren via:

* CombinedDelta,
* AutoDrive max basal,
* Adaptive Smoothing,
* eventuele toekomstige PKPD/Trajectory-tuning.

T3C zou ik pas testen als je ondanks die aanpassingen nog steeds structureel hypo's krijgt door overcorrecties. Dat maakt AIMI veiliger, maar waarschijnlijk ook merkbaar minder effectief tegen hoge waarden.

---

# 16. Veiligheidsplan voor de upgrade
## Voor de upgrade
Aanbevolen:
- exporteer alle voorkeuren;
- bewaar schermafbeeldingen of notities van:
  - AutoDrive-instellingen;
  - PK/PD-instellingen;
  - CombinedDelta;
  - Adaptive Smoothing;
  - trajectory tuning / shadow mode;
  - max SMB;
  - max IOB;
  - AutoDrive max basal;
  - maaltijdmodusfactoren;
  - reactivity / unified reactivity;
  - basaalplafonds.

## Instellingen die na de upgrade eerst behouden blijven
- CombinedDelta = 2
- Adaptive smoothing = ON
- DynISF trajectory tuning = shadow only
- AutoDrive max basal = voorlopig 4.5 U/h
- huidige voorzichtige PK/PD-test:
  - PKPD initial peak gewijzigd van 40 naar 50 minuten.

## Niet tegelijk wijzigen
Wijzig ook niet:
- profile basal;
- ISF profile;
- MaxIOB;
- global reactivity;
- maaltijdmodusfactoren;
- live trajectory tuning;
- de sport-/activiteitsstrategie.

Reden:
> de upgrade zelf is al een grote veranderfactor.

## Voorzichtig met learner-status
Omdat recente wijzigingen in de repository invloed hebben op AutoDrive, PKPD Guard, trajecten, fysiologie, adaptief basaal en neuraal leren, worden eerder aangeleerde statussen mogelijk niet probleemloos overgezet.

Overweeg eventueel de volgende statussen te resetten of nauwlettend te volgen:
- aangeleerde PK/PD-status;
- AutoDrive-/adaptieve learner-status;
- trajectlearner-status;
- oude learnerbestanden in CSV-formaat.

Voorzichtige aanpak:
> neem voorkeuren mee, maar wees voorzichtig met oude adaptieve/ML-status als het gedrag in de eerste 24–72 uur vreemd is.

---

# 17. Controlelijst voor monitoring na de upgrade
Controleer de eerste 2–3 dagen na de upgrade in de logs specifiek het volgende:

## Hypo-preventie / afremmen
- frequentie van Safety Halt / LGS;
- meldingen over voorspelde hypo's / hyporisico;
- MPC-verwijzingen naar 60/120/180 minuten, indien gelogd;
- of het afremmen eerder begint dan voorheen.

## AutoDrive
- namen van AutoDrive-statussen / V3-markers;
- markers voor bevestigde stijgingen;
- overgeslagen/geannuleerde/verlaagde beslissingen;
- of herhaalde glucosegestuurde en periodieke beslissingen worden gededupliceerd of afgeremd.

## PK/PD
- aangeleerde DIA;
- aangeleerde piek;
- verlagingen door PK/PD-absorptiebewaking;
- of de piek rond 70–80 minuten blijft of verschuift na instelling van initial peak = 50.

## Adaptief basaal
- bereikte maximale TBR;
- duur van hoge TBR;
- eventuele markers `Basal×...` / unified scaling;
- of de limiet van 4.5 U/h wordt gerespecteerd;
- of langdurige basaalblootstelling afneemt.

## Activiteit / fysiologie
- markers van PhysioModulation of fysiologische poortbewaking;
- of wandelen na de maaltijd wordt herkend;
- of SMB/basaal tijdens licht wandelen te sterk wordt verlaagd.

## Praktische uitkomstmaten
- minder sterke late dalingen;
- minder preventieve koolhydraten;
- minder LGS-/Safety Halt-gebeurtenissen;
- aanvaardbare maaltijdpieken;
- geen langdurige hoge terugveren door te sterk afremmen.

---

# 18. Huidige interpretatie na het upgradebesluit
De eerdere hoofdhypothese blijft gelden totdat nieuwe logs iets anders aantonen:

> In Walters setup zijn de belangrijkste problemen waarschijnlijk opgetelde insulineblootstelling en vertraagd afremmen, versterkt door de vertraging van Libre 2 en de dynamiek van Lyumjev en wandelen.

Na de overstap naar de nieuwste versie kan echter het volgende anders zijn:
- de interne werking van AutoDrive;
- adaptieve basaalopschaling;
- de manier waarop trajectrelevantie beslissingen filtert;
- het gedrag van PKPD Guard;
- de mate waarin hyporisico vooruit wordt voorspeld.

Daarom:
> oude loginterpretaties blijven nuttige achtergrondinformatie, maar nieuwe logs van de nieuwe build moeten de nieuwe bron van waarheid worden.

---

# 19. Aanbevolen vervolganalyse
Verzamel na gebruik van de nieuwe versie een of meer logperioden met:
- een ontbijt/lunch gevolgd door een wandeling;
- een avondmaaltijd-/activiteitsperiode;
- indien die optreedt: een hypo of bijna-hypo;
- een stabiele periode zonder maaltijd of activiteit.

Belangrijke vraag voor de volgende analyse:
> Vermindert de nieuwe versie de langdurige basaalblootstelling en remt deze eerder af, of treden er ondanks verbeterde traject-/PK/PD-veiligheid nog hypo's op?

Als hypo's blijven optreden, blijft de volgende waarschijnlijke afstelrichting:
- aanhoudende werking van AutoDrive/adaptief basaal,
en niet als eerste een algemene verlaging van SMB.

---

# 20. Hormonitor-onderzoeksraamwerk

## Wat is Hormonitor?
Hormonitor is een raamwerk voor klinisch onderzoek en gegevensexport binnen AIMI (OpenAPS-AAPS). Het biedt een gestructureerde, leesbare beschrijving van de fysiologische toestand van het lichaam en de behandelbeslissingen.

**Schemaontwikkeling:** `1.1.0` → `1.2.0` → `1.3.0` (uitbreidend)
**Exportbestand:** `Documents/AAPS/AIMI_HORMONITOR_event_stream_v1.jsonl`

## Kernarchitectuur
Hormonitor betekent een verschuiving van een loop die uitgaat van "eerst de dosis" naar een loop die uitgaat van "eerst de toestand van het lichaam":

- **Recursive Belief Tree (RBT)** — bij elke cyclus wordt één geneste boom uitgewerkt; bestaande engines worden sensoren (leaves) in plaats van concurrerende beslissers die op de achtergrond werken;
- **Eerst de fysiologische toestand, dan de actie** — fase, maaltijdabsorptie, UAM-hypotheses, latente fysiologische kansen en patiëntmodus worden beoordeeld **voordat** de SMB-/TBR-kanalen worden bepaald;
- **Patient story in Hormonitor** — een leesbaar `patient_story`-veld met actuele wearable-context, zodat een onderzoeksreplay kan laten zien *waarom* AIMI voor een bepaalde aanpak koos en niet alleen *hoeveel* insuline werd toegediend.

## Belangrijke datastructuren

### PatientStateSnapshot
Bevat onder meer fysiologische gegevens:
- fysiologische fase (dawn, vasten, na een hypo, enz.);
- maaltijdabsorptiefase en belief;
- kans op tijdelijke resistentie;
- slaaptekortscore;
- status van de UAM-hypothese (Unannounced Meal);
- thermische ontstekingsindex en herstelbelasting.

### PhysioLiveDigest
Actuele fysiologische signalen van wearables/telefoon, waaronder:
- stappen (15/60 min), hartslag en HRV;
- activiteitsstatus en slaaptekort;
- thermische hypothese en beschrijving.

## Patient Story (schema 1.2.0)
Het blok `patient_story` bevat:
- `patient_mode` — de belangrijkste klinische interpretatie (bijvoorbeeld DAWN_ENDOGENOUS, STRESS_RESISTANCE);
- `patient_strategy_hint` — de gekozen behandelstrategie (BASAL_BRIDGE, SMB_PRIORITY, enz.);
- `patient_narrative` — samenvatting in gewone taal;
- `patient_reason_codes` — traceerbare codes die verwijzen naar latente/UAM-/patroon-/contextlogica;
- `physio_live` — momentopname van wearables op het tijdstip van export;
- `thermal_belief` — gestructureerde thermische hypothese (schema 1.3.0).

## Thermal Belief Layer (schema 1.3.0)
- Gebruikt de temperatuurontwikkeling ten opzichte van de persoonlijke basiswaarde, niet een absolute koortsgrens.
- Bronnen: huidtemperatuur van Garmin/Oura → Health Connect → Oura API.
- Ruisdrempel: 0.03 °C delta, 0.01 °C/uur helling.
- Levert invoer voor latente resistentie/herstel, patiëntmodus, UI en Hormonitor — vóór RBT en de dosiskanalen.

## Mogelijke onderzoekshypotheses
1. Minder onterechte agressieve maaltijdreacties tijdens dawn.
2. Samenhang van bescherming na een hypo.
3. Activiteit zonder insulineactie als trigger.
4. Verband tussen spanning in de beslisboom en de uitkomst.
5. Thermische signalen tegenover onterechte detectie van ziekte.
6. Analyse van BBT (basale lichaamstemperatuur) tijdens de cyclus.

## Relatie met de bestaande kennisbank
Hormonitor biedt de **observatie- en auditlaag** die het besluitvormingsproces van AIMI inzichtelijk en analyseerbaar maakt voor klinisch onderzoek. Het vult de bestaande kennisbank aan door:
- de "waarom"-informatie achter beslissingen te exporteren, niet alleen de "wat"-informatie;
- verbanden tussen fysiologische toestand en insuline-uitkomsten te kunnen onderzoeken;
- gestructureerde gegevens te leveren om hypotheses in deze kennisbank te valideren.

**Bron:** `docs/AIMI_HORMONITOR_STUDY_NOTES_2026-06-06.md`
**Codebestand:** `plugins/aps/src/main/kotlin/app/aaps/plugins/aps/openAPSAIMI/patient/PatientStateSnapshot.kt`

---

# 22. Analyse van piek-overcorrecties en overzicht van AIMI-instellingen

## Deel 1: Walters setup en technische analyse van de hoofdoorzaak van overcorrecties op de BG-top (2026-11-01)

### 1.0 Walters hardware- en therapieprofiel (de dynamiek van "Lyumjev + Libre 2 + Medtrum Nano")

Om het gedrag en de beslissingen van AIMI goed te doorgronden, is Walter's specifieke combinatie van insuline, pomp, sensor en weergave-eenheid doorslaggevend:

- **Insuline: Lyumjev (Ultra-rapid lispro analoog)**
    - Door toevoeging van treprostinil en citraat treedt vaatverwijding op en start de opname al na 10–15 minuten.
    - De **piekactiviteit valt al na 45–60 minuten** (in plaats van 75–90 min bij gewone Novorapid/Humalog).
    - Werkt sneller en feller uit. Als de loop rond minuut 45–60 (op de sensorpiek) nog flinke SMB's aflevert, vallen die bovenop de maximale bloedpiek van de maaltijdinsuline.
- **Sensor: FreeStyle Libre 2 (Interstitiële CGM)**
    - Heeft een fysiologische vertraging van **10–15 minuten** (glucose in interstitieel vocht loopt achter op capillair bloed) plus sensorfiltering.
    - **Het gevaar:** Wanneer de werkelijke bloedglucose rond minuut 45–50 al begint te dalen door de Lyumjev, toont de Libre 2 door deze vertraging nog een stijgende lijn of een vlakke top (delta >= 0).
- **Pomp: Medtrum Nano**
    - Patchpomp met directe subcutane infusie zonder slangetjes.
- **Weergave-eenheid: mmol/L (i.p.v. mg/dL)**
    - Walter rekent en leest af in **mmol/L**. Intern rekent AAPS/AIMI in **mg/dL** (1 mmol/L ≈ 18.0 mg/dL).
    - Om vlot te schakelen tussen app-instellingen en dagelijkse bloedsuikers is onderstaande conversietabel leidend:

#### Conversietabel van mmol/L en mg/dL voor AIMI-parameters

| Waarde in mmol/L | Waarde in mg/dL | Relevante AIMI Functie / Drempelwaarde |
| :--- | :--- | :--- |
| **3,3 mmol/L** | 60 mg/dL | Absolute bodem / HypoGuard hard zero (`isBelowMinThreshold`) |
| **4,0 mmol/L** | 72 mg/dL | `Tube Hypo Floor` (`AimiTubeHypoFloorMgdl`) standaard ondergrens |
| **4,4 mmol/L** | 80 mg/dL | Ondergrens normale band / start actieve hypoprotectie |
| **5,5 mmol/L** | 100 mg/dL | Typische streefwaarde / target glucose |
| **6,7 mmol/L** | 120 mg/dL | Omschakeling naar `High BG SMB interval` & SafetyNet overgang |
| **7,8 mmol/L** | 140 mg/dL | Start van gematigde correcties & verhoogde maaltijdwaakzaamheid |
| **8,9 mmol/L** | 160 mg/dL | `Hyper Clamp` drempel (berekening met fysieke IOB) |
| **10,0 mmol/L** | 180 mg/dL | **`High BG threshold`** (`OApsAIMIHighBg`): inschakeling `Max SMB High BG` & `PEAK_CORRECTION` |
| **11,1 mmol/L** | 200 mg/dL | Diepe hyper correcties |
| **13,9 mmol/L** | 250 mg/dL | Maximale correctiezone / Autodrive urgentie |
| **+0,11 mmol/L / 5m** | +2,0 mg/dL / 5m | Drempel voor "bevestigde stijging" (bypasst IOB surveillance) |
| **+0,44 mmol/L / 5m** | +8,0 mg/dL / 5m | `RiseCeilingGuard` drempel voor snelle stijging |

---

### 1.1 Het waargenomen fenomeen

Wanneer de bloedglucose na een maaltijd zijn top heeft bereikt en afvlakt (crest / plateau, met een delta rond 0 of licht negatief), blijft AIMI doordoseren met relatief forse Super Micro Bolussen (SMB). Hierdoor wordt overtollige insuline gestapeld (stacking) en volgt 45 tot 90 minuten later een harde daling richting hypo.

---

### 1.2 Oorzaken in de broncode (Waarom gebeurt dit?)

#### 1. Red Carpet / Meal Mode overrule (`DetermineBasalAIMI2.kt:15225-15305`)

In situaties met actieve maaltijden, koolhydraten (COB) of impliciete maaltijdcontext (`isRedCarpetSituation`) treedt de "Red Carpet" bescherming in werking:

```kotlin
// DetermineBasalAIMI2.kt regels 15255-15262
val candidateUnits = if (gatedUnits < proposedUnits.toFloat() * 0.6f) {
    consoleLog.add("✨ RED CARPET: Restoring meal bolus blocked by minor safety (Proposed=${"%.2f".format(proposedUnits)} vs Gated=${"%.2f".format(gatedUnits)})")
    proposedUnits.toFloat()
} else { gatedUnits }
```

Wanneer eerdere veiligheidschecks (zoals PK/PD tail damping, refractaire wachttijd of throttle) de bolus proberen af te remmen met meer dan 40%, herstelt Red Carpet de dosis naar de oorspronkelijke `proposedUnits`.

#### 2. `PEAK_CORRECTION` schakelt IOB Surveillance uit (`MealAbsorptionPhaseEngine.kt:80-95` & `MealAbsorptionPhase.kt:24`)

Wanneer BG >= 180 mg/dL (10,0 mmol/L), delta <= 2.0 mg/dL/5min en er al aanzienlijke IOB aanwezig is, classificeert het maaltijdmodel dit als `MealAbsorptionPhase.PEAK_CORRECTION`.

In `MealAbsorptionPhase.kt`:

```kotlin
val bypassesIobSurveillance: Boolean
    get() = this == FIRST_WAVE || this == SECOND_WAVE || this == PEAK_CORRECTION
```

Hierdoor wordt `InsulinStackingStance` (de IOB Surveillance guard die op plateaus bolussen afkapt tot max 0.38 U en Red Carpet blokkeert) **volledig overgeslagen**. De loop behandelt de situatie als "actieve correctie gewenst".

#### 3. Veiligheidsremmen zijn blind op vlakke pieken (`DetermineBasalAIMI2.kt:16511-16550`)

De valbeveiligingen grijpen pas in bij een scherpe daling:

- `isDroppingFastAtHigh`: vereist BG > 180 mg/dL én delta < -1.5 mg/dL/5min.
- `isDroppingFast`: vereist delta < -2.0 mg/dL/5min.
- `isNegDelta`: is inactief tijdens maaltijdvensters (`!context.mealTime`).

Op de top (delta tussen -0.5 en +0.5) ziet het algoritme géén snelle daling, maar wél een hoge actuele glucose.

#### 4. De parameter-inversie (`max smb = 0.8` vs `max smb high = 0.7`)

In `SafetyNet.kt` en `DetermineBasalAIMI2.kt`:

```kotlin
val maxSmbCap = if (maxSMBHB > baseLimit) maxSMBHB.toFloat() else baseLimit.toFloat()
```

Omdat `baseLimit` kan oplopen tot de normale `maxSMB` (0.8 U), en `maxSMBHB` op 0.7 U stond, won `baseLimit` (0.8 U). Hierdoor kon elke 5 minuten alsnog 0.8 U binnenvallen.

#### 5. Ruime Max IOB headroom

Bij `max iob = 8` met `priority max iob factor = 1.05` en `extra = 0.5` mag de actieve insuline oplopen tot 8.5 U. Zolang de actuele IOB daar nog onder zat, bleef de loop doordoseren.

---

