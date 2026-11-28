# AIMI-ontdekkingen (kennisbank)

## Inhoud

De uitgebreide kennisbank is verdeeld over deze documenten:

- [Instellingen en profiel](WVL_SETTINGS.md) — hardware, gebruikersinstellingen en actuele AIMI-instellingen.
- [Codegedrag en technische bevindingen](WVL_CODE_BEHAVIOR.md) — analyses van AIMI-logica en runtimegedrag.
- [Praktijkgevallen, logs en upgradegeschiedenis](WVL_CASES_AND_LOGS.md) — waarnemingen, loganalyses en historische besluiten.

De bestaande inhoud is naar onderwerp verplaatst. Historische bevindingen en hun detail zijn behouden. Gebruik de beheerafspraken hieronder ook bij wijzigingen in de gekoppelde documenten.

## Doel van dit document
Dit document bevat bevindingen die in de loop van de tijd zijn gedaan door de code en documentatie te analyseren.

Uitgangspunten:
- behoud het oorspronkelijke detailniveau;
- behoud historische waarnemingen;
- behoud hypotheses en betrouwbaarheidsniveaus;
- voeg nieuwe bevindingen INLINE toe;
- laat code- en runtimegedrag leidend zijn boven handleidingen.

## Volledig samengevoegde hoofdversie
## Samengevoegd tot en met 2026-05-26
## Versie 2 — interpretatie van DynamicISF / MealRisk / Temperature toegevoegd

## Kennisbankversie en traceerbare metadata
- Datum van de kennisbankversie: 2026-05-26
- Versielabel: `v2_dynamicisf_integrated`
- Baseline-commit van de repository: `2fd4d5f`
- Repository-branch waarop de aandacht ligt: `dev_OAPSAIMI`
- Bronperiode voor deze update: chatanalyses tot en met 2026-05-26
- Runtime-/codestatus: combinatie van historische en huidige runtime-interpretaties
- Status van commit-traceerbaarheid:
  - baseline-commit bevestigd;
  - nieuwere runtime- en codewaarnemingen zijn deels aan commits gekoppeld;
  - nog niet al het moderne runtimegedrag is aan exacte commits gekoppeld.

---

# PRINCIPES VOOR HET BEHEER VAN DE KENNISBANK
## Doel van deze kennisbank
Dit document is een blijvende kennisbank voor technisch onderzoek naar de code en runtime. Het doel is om het volgende te bewaren:
- het oorspronkelijke detailniveau en historische waarnemingen;
- hypotheses en veranderingen in de mate van zekerheid;
- de ontwikkeling van de repository en interpretaties van runtimegedrag;
- verouderde of vervangen conclusies met duidelijke labels.

Deze kennisbank is niet bedoeld als doorlopende samenvatting, korte probleemoplossingsnotitie of herschreven verkorte versie.

---

## Uitgangspunten voor updates
Bij het bijwerken van deze kennisbank:
- schrijf nieuwe en bijgewerkte tekst in het Nederlands;
- behoud technische termen, code-identifiers, eigennamen en exacte namen van app-instellingen in de oorspronkelijke taal wanneer dat nodig is om ze in de code of app terug te vinden;
- begin je met de meest recente volledige hoofdversie;
- voeg je nieuwe bevindingen inline toe;
- vervang of verkort je de bestaande kennisbank niet als eindresultaat;
- verwijder je eerdere inhoud niet zonder vermelding;
- markeer je verouderde punten expliciet als verouderd, vervangen of ongeldig.

Deze uitgangspunten voorkomen dat automatische samenvattingen oorspronkelijk detail verloren laten gaan.

---

## Werkwijze voor toekomstige chats
Bij toekomstige updates:
- gebruik je de meest recente volledige hoofdversie als blijvende basiscontext;
- voeg je nieuwe bevindingen samen met die kennisbank;
- gebruik je losse conceptnotities alleen tijdelijk, nooit als definitieve kennisbank.

---

## Richtlijnen voor metadata
Elke update bevat passende metadata zodat de herkomst kan worden nagegaan.

### Aanbevolen metadata
- versielabel van de kennisbank;
- datum van de kennisbankversie;
- tijdstip van de update en auteur;
- bronchat of updatecontext;
- repository-branch en baseline-commit;
- geanalyseerde commitreeks of repositorystatus, indien bekend;
- classificatie van de runtime-/codestatus, indien bekend.

Als exacte commits niet bekend zijn:
- vermeld de onzekerheid expliciet;
- verzin geen commit-traceerbaarheid.

---

## VERPLICHT: HISTORISCHE BEVINDINGEN BEHOUDEN
Historische bevindingen blijven waardevol, ook als ze deels verouderd zijn.

Daarom:
- behoud oude interpretaties;
- behoud oude runtimewaarnemingen;
- behoud oude hypotheses;
- behoud oude praktische bevindingen;
- behoud oude instellingsexperimenten.

Vermeld vervolgens of ze:
- nog geldig lijken;
- deels geldig zijn;
- verouderd zijn;
- of afhankelijk zijn van de architectuur.

De kennisbank moet functioneren als:
> een doorlopende geschiedenis van onderzoek.

NIET als:
> een opgeschoonde eindsamenvatting.

---

## VERPLICHT: NIEUWE BEVINDINGEN INLINE VERWERKEN
Nieuwe bevindingen moeten ALTIJD worden verwerkt in:
- bestaande relevante onderdelen;
- betrouwbaarheidsclassificaties;
- onderdelen over runtime-interpretatie;
- aanbevelingen;
- onderdelen over de ontwikkeling van de repository.

Doe NIET het volgende:
- alle nieuwe bevindingen alleen achteraan plaatsen;
- losse bijlagen als definitieve versie maken;
- of losse, niet-verbonden mini-updates toevoegen.

---

## VERPLICHT: BETROUWBAARHEID CLASSIFICEREN
Classificeer elke belangrijke conclusie bij voorkeur als:

### Bevestigd codegedrag
- rechtstreeks bevestigd in de broncode.

### Bevestigd runtime-/loggedrag
- herhaaldelijk waargenomen in logs of tijdens runtime.

### Afgeleid gedrag, maar aannemelijk
- sterke gedragsinterpretatie die nog niet in de code is bevestigd.

### Interpretatie van repository-ontwikkeling
- afgeleid uit de richting van commits en refactorings.

### Later opnieuw valideren
- belangrijk, maar nog onzeker.

---

## VERPLICHT: PRIORITEITEN VAN DE GEBRUIKER
De gebruiker geeft expliciet prioriteit aan:
1. historical preservation,
2. cumulative engineering knowledge,
3. commit-aware reasoning,
4. runtime truth over documentation,
5. long-term continuity across chats.

Belangrijke werkaantekening:
- De gebruiker wil voor dit werk geen codewijzigingen. Bespreek je een afstelling of gedragswijziging, geef dan de voorkeur aan instellingen die al op de instellingenpagina's van de app beschikbaar zijn.

Bij toekomstig onderhoud van de kennisbank MOETEN deze doelen voorrang houden, ook als:
- de kennisbank erg groot wordt;
- onderdelen zich herhalen;
- of de geschiedenis uit meerdere lagen bestaat.

Inkorten of samenvatten is NIET het hoofddoel.

---

## REGELS VOOR HET ONDERHOUD VAN DE KENNISBANK
### Verplichte werkwijze voor samenvoegen
Bij elke toekomstige update van de kennisbank:
- gebruik ALTIJD de meest recente volledige hoofdversie als basis;
- maak NOOIT gedeeltelijke aanvullingen als definitieve versie;
- behoud ALLE historische bevindingen, tenzij ze expliciet als verouderd zijn gemarkeerd;
- verwerk nieuwe bevindingen ALTIJD INLINE in bestaande relevante onderdelen;
- maak ALTIJD een volledige hoofdversie die alle eerdere inhoud omvat;
- geef runtime- en codegedrag voorrang boven oudere handleidingen;
- maak duidelijk onderscheid tussen:
  - bevestigd codegedrag;
  - bevestigd runtime-/loggedrag;
  - hypotheses;
  - interpretaties van de repository;
  - aanbevelingen.

---

## Richtlijnen voor commits en versies
Vermeld bij elke update:
- datum van de kennisbankversie;
- versielabel van de kennisbank;
- repository-branch;
- baseline-commit;
- bekende runtime-/codeperiode;
- herkomst of bronnotitie, indien nuttig.

Als de exacte koppeling met commits onbekend is:
- benoem de onzekerheid expliciet;
- verzin nooit commit-traceerbaarheid.

Verwerk nieuwe bevindingen inline in plaats van ze te verzamelen in een apart onderdeel "Wijzigingen sinds de vorige versie".

---

## Regels voor het behouden van historie
Doe NIET het volgende:
- oude bevindingen stilzwijgend overschrijven;
- eerdere interpretaties zonder uitleg verwijderen;
- verschillen in betrouwbaarheid samenvoegen;
- historische runtimewaarnemingen wegwerken in een samenvatting.

Doe in plaats daarvan het volgende:
- behoud de historische context;
- voeg nieuwe interpretaties INLINE toe;
- markeer verouderde interpretaties duidelijk.

---

# Status
Doorlopende kennisbank over:
- AIMI / dev_OAPSAIMI
- AutoDrive V3
- DynISF / PKPD
- Adaptive Basal
- gedrag van Libre 2 + Lyumjev;
- trajectsystemen;
- activiteits-/sportsystemen;
- fysiologische modulatie;
- analyse van praktijklogs;
- versterking van dynamicISF-gedrag.

Doel:
- praktische en technische bevindingen uit herhaalde analyses bewaren;
- de kloof tussen handleidingen en runtime-/codegedrag overbruggen;
- een herbruikbare basis bieden voor toekomstige chats en updates van de repository.

Belangrijk:
- code- en runtimegedrag gaat vóór oudere handleidingen;
- veel conclusies zijn afgeleid uit gedrag en moeten na toekomstige commits opnieuw worden gevalideerd.

---

# Documentatie
staat in de map `/docs`.

