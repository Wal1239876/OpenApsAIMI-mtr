# WvL-instellingen en profiel

Dit document bevat de profiel- en hardwaregegevens, vastgelegde instellingen en het overzicht van AIMI-instellingen. De algemene beheerafspraken staan in [WVL_DISCOVERIES.md](WVL_DISCOVERIES.md).

## Patiënt- en hardware-instellingen (WvL-profiel)

- **Insuline:** **Lyumjev** (Ultra-rapid lispro analoog met treprostinil/citraat; snelle onset 10–15 min, felle vroege piek rond 45–60 min).
- **Insulinepomp:** **Medtrum Nano** (Patchpomp met directe subcutane toediening).
- **Sensor:** **FreeStyle Libre 2** (Interstitiële CGM; inherente fysiologische vertraging van 10–15 minuten t.o.v. capillair bloed plus sensorfiltering).
- **Glucose-eenheden:** **mmol/L** (i.p.v. mg/dL). Intern rekent AAPS/AIMI vaak in mg/dL (1 mmol/L ≈ 18.0 mg/dL).
- **De closed-loop dynamiek van deze specifieke setup:**
  De interactie tussen *zeer snel piekende insuline (Lyumjev)* en een *vertraagd reagerende sensor (Libre 2)* is de hoofdoorzaak van de waargenomen overcorrecties op de piek:

    1. De bloedglucose bereikt fysiologisch zijn piek en begint al te zakken door de actieve Lyumjev.
    2. De Libre 2 toont door de sensor-lag nog een stijgende of vlakke curve (delta >= 0).
    3. AIMI "ziet" op de sensor nog een hoge glucose die niet snel genoeg zakt en besluit een forse SMB af te vuren.
    4. Deze extra bolus valt bovenop de reeds piekende Lyumjev, met een hardnekkige hypo 45–90 minuten later als gevolg.
    5. Deze setup vereist daarom striktere remmen (`RiseCeilingGuard`, `TrajectoryGuard`, lagere `Max SMB` en realistische `Max IOB`).

---

## Instellingen
In dit onderdeel worden wijzigingen bijgehouden die de gebruiker in de instellingen heeft aangebracht. Zo blijven die gescheiden van bevindingen over code- en runtimegedrag.

### PK/PD-instellingen
- 2026-07-05 13:46 — De gebruiker heeft "DynISF trajectory tuning" in de app-instellingen van On naar Off gezet.
- 2026-07-05 13:46 — Deze wijziging is vastgelegd als een door de gebruiker aangebrachte instelling en is relevante runtimecontext voor latere interpretaties.
- 2026-07-03 — De gebruiker meldde dat "Correction aggressiveness" en "Late insulin action (SMB)" al helemaal links stonden, aan de voorzichtigste kant van hun schuifregelaars.
- 2026-07-03 — Deze twee PK/PD-schuifregelaars zijn niet verder aangepast, omdat ze al op de voorzichtigste stand stonden.

### Overige instellingen
- Voeg toekomstige wijzigingen hier toe, met datum en een korte beschrijving.
- 2026-08-02 — De legacy-instelling `openaps_smb_min_5m_carbimpact` werd vroeger gebruikt in oudere OpenAPS/AMA-achtige SMB-logica als minimale ondergrens voor de geschatte koolhydraatimpact. Zo werden zeer kleine maaltijdgerelateerde BG-effecten niet als verwaarloosbaar behandeld.
- 2026-08-02 — De huidige AIMI-implementatie gebruikt deze instelling niet in het belangrijkste berekeningspad. De AIMI-plugin geeft `min_5m_carbimpact = 0.0` door en markeert de instelling in de code als "not used". De ingestelde waarde wordt daardoor momenteel in de praktijk genegeerd.

#### Ondergrens voor SMB tail-damping
- Een lagere ondergrens maakt de bewaking sterker.
- Een hogere ondergrens maakt de bewaking zwakker.

- 0.70 = sterkste demping (tot −30% SMB aan het einde van de insulinewerking);
- 0.85 = standaarddemping (tot −15% SMB aan het einde van de insulinewerking);
- 0.92 = lichtste demping (tot −8% SMB aan het einde van de insulinewerking);
- 1.0 = bewaking in de praktijk uitgeschakeld.

Praktisch effect:
Lagere ondergrens → meer SMB-reductie bij een lange insulinewerkingstail/hoge IOB → gelijkmatiger en voorzichtiger gedrag, met meer bescherming tegen hypo's.
Hogere ondergrens → minder SMB-reductie tijdens de tail → agressievere SMB-toediening, waarmee langdurige stijgingen beter kunnen worden gevolgd.

### Samenvatting van recente wijzigingen en de reden daarvoor
- 2026-08-02 — Werksamenvatting van recente afstellingen en de achterliggende reden.
  Mijn vraag:
  Ik krijg weer te sterke correcties. Komt dat misschien doordat mijn weekenden anders verlopen?
  Ik zie ook dat AIMI soms nog vrij grote SMB's geeft wanneer mijn BG-stijging al begint af te vlakken.
  Overdag is het lastig dit te corrigeren door het basaal tegen te houden, want mijn basaal staat dan al erg laag (0,25 om 16:00).

  Antwoord van MTR:
  Je kunt in Autodrive instellen dat het rustiger met de wachtrij omgaat.

  Acties:
- AutoDrive max basal: 6 -> 4.5 U/h. Reden: langdurige blootstelling via basaal en aanhoudende druk door hoge temp basals verminderen, zonder de maaltijdsturing in het algemeen te verstoren.
- HTR hyper trajectory SMB release uitgezet. Reden: hierdoor is het systeem minder geneigd om een op een belief gebaseerde beslissing met volledige invloed uit te voeren.
Dit is een goede instelling om het systeem minder agressief en terughoudender te maken.

- Eerder:
- DynamicISF Adjustment Factor: 200 -> 100. Reden: de versterkte agressiviteit van adaptieve correcties verminderen, het afremmen minder vertragen en late sterke dalingen beperken die ontstaan door een te sterke interpretatie van stijgende of afvlakkende curves.
- CombinedDelta: 1 -> 2. Reden: meer bevestiging van een stijging vereisen voordat AutoDrive opschaalt. Dit zou fout-positieve reacties op versnelling door Libre 2-vertraging of ruis moeten verminderen.

- DynISF trajectory tuning: in de app-instellingen van On naar Off gezet. Reden: het systeem voorzichtiger houden zolang de huidige architectuur bij wisselende dagindeling en afvlakkende curves nog te makkelijk lijkt op te schalen.
- Deze wijzigingen zijn gecombineerd omdat het waargenomen probleem niet alleen "te veel SMB" was. Het ging ook om de opgetelde insulineblootstelling door aanhoudende AutoDrive-/adaptieve-basaalwerking en vertraagd afremmen. De wijzigingen richten zich daarom eerst op opschaling en aanhoudende werking, niet alleen op de uiteindelijke SMB-grootte.

### AutoDrive: HTR + RBT
- HTR (Hyper Trajectory SMB Release) en RBT (Recursive Belief Tree) maken allebei deel uit van de beslisstack van AutoDrive.
- HTR is de trajectgebaseerde vrijgavelaag: wanneer AutoDrive V3 actief is, kan HTR de SMB-ondergrens van V3 verhogen op basis van een geloofwaardig voorspeld hypertraject, in plaats van te wachten op een vaste drempel van 200 mg/dL.
- RBT is de belief-poort: bij elke loopcyclus werkt het geneste belief-leaves uit, beoordeelt het de geloofwaardigheid en bevoegdheid en kan het SMB/TBR begrenzen of onderdrukken wanneer het signaal zwak of tegenstrijdig is.
- Samen maken ze AutoDrive voorwaardelijker: HTR kan de SMB-ondergrens verhogen wanneer het traject geloofwaardig is, terwijl RBT de actie kan afremmen of beperken als de onderliggende belief onvoldoende betrouwbaar is.
- De agressieve HTR-instelling verhoogt de HTR-SMB-ondergrens met ongeveer 15% wanneer het scenario een hyperstijging bevestigt.
- 2026-08-02 — Door de gebruiker gemeld runtimepatroon: overcorrecties keren terug wanneer de dagindeling verandert, vooral in het weekend. Het probleem is vooral zichtbaar wanneer BG al afvlakt of piekt en AIMI toch nog een relatief grote SMB afgeeft.
- Dit ondersteunt de interpretatie dat het probleem niet alleen de ruwe SMB-grootte betreft. De AutoDrive-/HTR-laag kan een afvlakkende curve nog steeds geloofwaardig genoeg vinden voor een late correctie wanneer de dagroutine verandert.
- De gebruiker merkte ook op dat het overdag lastig is om dit op te vangen door het basaal te verlagen, omdat het basaal al erg laag is (bijvoorbeeld ongeveer 0.25 U/h om 16:00). Dit versterkt de hypothese dat het hoofdprobleem de opgetelde blootstelling door aanhoudend AutoDrive-/adaptief-basaalgedrag is, en niet alleen een behoefte aan verdere basaalverlaging.

### 2026-11-01 — Aanpak overcorrecties op de BG-top / post-piek hypo's
- **Probleemstelling:** Zelfs wanneer de BG zijn absolute top heeft bereikt en afvlakt (delta ≈ 0), blijft AIMI relatief grote SMB's afvuren, waardoor er kort daarna een forse dip/hypo ontstaat.
- **Uitgevoerde code-analyse:**
  - Red Carpet logica (`DetermineBasalAIMI2.kt:15225-15305`) herstelt bolussen die door zachtere remmen (throttle, interval, tail damping) zijn verlaagd zodra maaltijd-/COB-context actief is.
  - Maaltijdfase `PEAK_CORRECTION` (`MealAbsorptionPhaseEngine.kt:80`) wordt actief bij BG >= 180 mg/dL, IOB hoog en delta <= 2.0. Deze fase heeft `bypassesIobSurveillance = true`, waardoor de anti-stacking IOB-surveillance (`InsulinStackingStance.kt`) op de piek wordt omzeild en Red Carpet vrij spel heeft.
  - Veiligheidsremmen voor dalende glucose (`isDroppingFastAtHigh` bij delta < -1.5 en `isNegDelta`) zien de vlakke top (delta ≈ 0) niet als daling en grijpen niet in.
  - Eerdere instellingsinversie (`max smb = 0.8` vs `max smb high = 0.7`) liet door de SafetyNet-vergelijking (`max(baseLimit, maxSMBHB)`) alsnog 0.8 U per cyclus door.
  - Een ruime `max iob = 8` met `priority factor = 1.05` en `extra = 0.5` creëerde tot 8.5 U IOB-ruimte om te blijven stapelen.
- **Doorgevoerde instellingswijzigingen (2026-11-01):**
  - `max smb`: 0.8 -> **0.4 U** (voorkomt grote individuele doses).
  - `max smb high`: 0.7 -> **0.5 U** (herstelt de hiërarchie; begrenst high BG bolussen effectief).
  - `max iob`: 8 -> **6 U** (verkleint de maximale insulinekamer).
  - `Stop repeating biggest bolus` (`OApsAIMIRiseCeilingGuard`): **AAN** gezet (weigert herhaalde maximale bolussen na 3 opeenvolgende cycli tijdens stijging).
  - `Trajectory Guard` (`OApsAIMITrajectoryGuardEnabled`): gecontroleerd **AAN**.
  - `Straight-line tube advisor` (`OApsAIMIStraightLineTubeAdvisorEnabled`): **AAN**.
  - `Bolus channel: ignore a veto built on a floored prediction` (`OApsAIMITubeVetoIgnoreFloorArtefact`): **OFF** (houdt veiligheidsveto's van de tube strikt intact).
  - `Bolus channel: judge high glucose with insulin on board` (`OApsAIMITubeHyperClampPhysicalBound`): **ON** (blokkeert SMB's als actieve IOB de glucose fysiek al voldoende laat dalen).
  - `Late meal damping` (`OApsAIMISmbLateFatDamping`): verduidelijkt dat dit een multiplier is (0 = 0% bolus / code-floor 0.50 bij late vetstijging 2-7u na maaltijd; aangeraden terug naar 0.70 of 1.0).
- **Verwijzing:** De analyse van piek-overcorrecties staat in [Praktijkgevallen, logs en upgradegeschiedenis](WVL_CASES_AND_LOGS.md). Het overzicht van AIMI-instellingen staat hieronder.

### 2026-11-02 — Medtrum-pomp bleef hangen op ‘handshaking’
- **Probleem:** De Medtrum-pomp bleef hangen op ‘handshaking’.
- **Geprobeerd:** In Medtrum Settings → Advanced Settings **Scan on connection error** op **ON** gezet en de telefoon herstart. Dit had geen effect.
- Daarna **BT watchdog** opgezocht en op **ON** gezet. Na een telefoonherstart werkte de verbinding weer.
- **Conclusie:** De BT-watchdog-instelling was de laatste wijziging vóór herstel, maar omdat de instellingen na elkaar zijn aangepast, is niet zeker welke stap het probleem oploste. De oorzaak is niet bevestigd.

### 2026-11-04 — Betekenis en gedrag van Manual Mode-maaltijdinstellingen
- **Gebruikersvraag:** In de praktijk leek het niet alsof de Manual Mode-factoren invloed hadden op de maaltijdsturing. Ook was onduidelijk hoe ze zich verhouden tot `Meal Modes Max Basal`, prebolussen, modusduur en `Oaps Aimi BF interval`.
- **Door gebruiker gemelde waarden in de instellingen:**
  - Breakfast / BF factor: **50**
  - Lunch factor: **1** (eerder ongeveer **75** ingesteld)
  - Dinner factor: **1** (eerder **100** ingesteld)
  - High Carb factor: **140**
  - Snack factor: **25**
  - Generic Meal factor: **50**
- **Factoren — codebevinding:** De factoren worden als percentages opgeslagen en door 100 gedeeld. De actieve maaltijdmodus selecteert de bijbehorende factor voor de SMB-berekening. De factor verandert niet rechtstreeks `Meal Modes Max Basal` en ook niet de ingestelde legacy-prebolus; die worden via afzonderlijke paden afgehandeld. De factor stuurt SMB's zolang de automation-notitie de maaltijdmodus actief houdt. Veiligheidslogica en de factorgrenzen kunnen het effect op de uiteindelijke SMB verkleinen of begrenzen.
- **Factoren — belangrijke eenhedenfout:** De TPO-mealfactorladder gebruikt waarden als `0.70`, `0.85` en `1.00`, terwijl de maaltijd-factorvoorkeuren percentages zijn met een minimum van `1.0`. Bij toepassing worden ladderwaarden naar dat minimum begrensd. Dit codepad kan dus een factor op `1` zetten. Dit is een plausibele verklaring voor de gemelde Lunch- en Dinner-waarden, maar zonder voorkeurhistorie/TPO-sessielogs is niet bevestigd dat TPO deze waarden bij deze gebruiker heeft gewijzigd.
- **Factoren — tweede schaalinconsistentie:** Advisor-tuning berekent kleine stappen (`0.05`–`0.20`) op dezelfde voorkeuren die in procentpunten worden opgeslagen. Daardoor zijn zulke voorgestelde wijzigingen in de praktijk vrijwel onzichtbaar. De automatische writers moeten met dezelfde schaal als de opgeslagen waarden werken.
- **`Meal Modes Max Basal`:** Dit is een aparte vaste TBR-instelling, geen maaltijd-factor. In de eerste 30 minuten van een actieve legacy Manual Mode vraagt AIMI de ingestelde basaalrate aan als temp-basaal voor 30 minuten. Dit is een vaste ingestelde rate, geen SMB-factor. De aanvraag wordt gedaan in die eerste 30-minutenperiode; standaard veiligheidsgrenzen kunnen de uitvoering wel begrenzen. Als de aanvraag is geaccepteerd, maakt het verlopen van de maaltijdnotitie die temp-basaal niet vanzelf korter: de pomp kan de ingestelde temp-basaal nog tot het einde van die 30 minuten uitvoeren, tenzij een latere pomp-/loopbeslissing deze vervangt of aanpast.
- **Prebolussen:** De ingestelde prebolusbedragen zijn vaste bedragen en worden via een aparte legacy-route aangeboden in de ingestelde prebolusvensters binnen de eerste 30 minuten van de modus. Ze worden niet met de maaltijd-factor vermenigvuldigd. De aanvraag kan door veiligheidsvoorwaarden, zoals de IOB-bewaking, worden tegengehouden; “vast ingesteld” betekent dus niet dat de pomp de dosis onder alle omstandigheden altijd krijgt.
- **Modusduur:** Een automation-notitie kan een eigen duur hebben. Zolang die notitie actief is, herkent AIMI de bijbehorende modus; de code controleert de activiteit aan de hand van `timestamp + duration`. De duur van de notitie bepaalt dus hoelang de maaltijdmodus actief is, maar trekt een al aangevraagde temp-basaal van 30 minuten niet automatisch in. De notitieduur kan wel latere modusacties verhinderen. Bij Dinner wordt P2 alleen geprobeerd als Dinner nog actief is in het venster van minuut 15 tot en met 24. Een notitie die vóór minuut 15 verloopt, verhindert daarom de Dinner-P2 via deze route. Ook P1 en P2 blijven afhankelijk van de veiligheidsvoorwaarden; dit beschrijft codegedrag en garandeert geen aflevering.
- **SMB-factor en -interval:** Dit zijn instellingen voor de SMB-sturing naast de vaste TBR en ingestelde prebolussen. De factor schaalt de berekende SMB; de interval bepaalt de basiswachttijd tussen SMB's. Ze gelden zolang de automation-notitie de bijbehorende maaltijdmodus actief houdt, niet alleen in de eerste 30 minuten. De interval kan op basis van omstandigheden worden aangepast; bij delta > 15 mg/dL per 5 minuten kiest de berekening bijvoorbeeld 1 minuut in plaats van de ingestelde basisinterval.
- **`Oaps Aimi BF interval = 3`:** Dit is dus een basiswachttijd van **3 minuten tussen SMB's** wanneer Breakfast-modus actief is; het is geen modusduur of prebolustiming.
- **Bron en zekerheid:** Bevindingen uit code-inspectie in de huidige werkboom plus door de gebruiker gemelde schermwaarden; de getoonde Lunch/Dinner waarden en eerdere waarden zijn gebruikersrapportage. Niet vastgesteld wanneer of door welke instelling/writer deze waarden zijn veranderd. Dit is een uitleg van codegedrag, geen aanbeveling om insulinedoseringen te wijzigen.

---

# Instellingen
De actuele ontsleutelde instellingen staan in `docs/WVL`: `2026-05-20_151959_full.json.decrypted.sanitized.pretty.json`.

## Deel 2: Overzicht van AIMI-instellingen (menu's, werking en actuele waarden)

Dit overzicht beschrijft alle relevante instellingen voor bolussturing, anti-stacking en trajectcontrole, gerangschikt per menulocatie.

### 2.1 Menu: Preferences Lab > Dose Limits & Control Center > Protection (Dosisplafonds)

| Instelling (Code Key) | Menu-pad | Werking & Toelichting | Standaard | Actuele Waarde (WvL) |
| :--- | :--- | :--- | :--- | :--- |
| **Max SMB** (`OApsAIMIMaxSMB`) | Preferences Lab > Lab Dose Limits | Het absolute basisplafond voor een enkele Super Micro Bolus onder de High BG drempel. | 0.5 U | **0.4 U** *(was 0.8)* |
| **Max SMB (High BG)** (`OApsAIMIHighBGMaxSMB`) | Preferences Lab > Lab Dose Limits | Het maximale bolusplafond zodra BG boven de High BG drempel (>= 180 mg/dL / 10.0 mmol/L) komt. Moet >= normale Max SMB zijn. | 0.8 U | **0.5 U** *(was 0.7)* |
| **High BG threshold** (`OApsAIMIHighBg`) | Preferences Lab > Lab Dose Limits | De bloedsuikerdrempel (mg/dL) waarboven AIMI overschakelt naar agressievere correctiepaden en `Max SMB (High BG)` hanteert. (180 mg/dL = 10.0 mmol/L). | 180 mg/dL | **180 mg/dL** (10.0 mmol/L) |
| **Max IOB** (`AapsSmbMaxIob`) | OpenAPS / AIMI parameters | De maximale hoeveelheid actieve insuline (IOB) die de loop door toedoen van SMB's en verhoogde basalen mag opbouwen. | 4.0 – 6.0 U | **6.0 U** *(was 8.0)* |
| **Priority Max IOB Factor** (`OApsAIMIPriorityMaxIobFactor`) | Control Center > Protection | Vermenigvuldigingsfactor voor Max IOB tijdens actieve maaltijden (bijv. 1.05 = Max IOB x 1.05). | 1.20 | **1.05** |
| **Priority Max IOB Extra U** (`OApsAIMIPriorityMaxIobExtraU`) | Control Center > Protection | Vaste hoeveelheid extra eenheden IOB die tijdens maaltijdstijgingen bovenop de Max IOB mag worden gestapeld. | 2.0 U | **0.5 U** |
| **Red Carpet Restore Threshold** (`OApsAIMIRedCarpetRestoreThreshold`) | Control Center > Protection | Drempelwaarde waaronder Red Carpet bolusverminderingen herstelt (0.50 – 0.95). | 0.75 | **0.75** |

### 2.1.1 Vooruitblik: Boost en High BG in nieuwere KPM-versies

Deze functies zijn beschreven op basis van verzamelde informatie over een nieuwere KPM-versie.
Ze zijn niet bevestigd in de huidige codecheckout en horen daarom niet bij de actuele instellingen
hierboven.

- **Boost** zou 60 minuten actief zijn en daarna de normale waarden herstellen. Met de standaard
  verhoging van 30% (instelbaar van 10% tot 100% op de Essentials-pagina) worden drie plafonds
  verhoogd:
  - Max SMB (High BG): 2.5 → 3.25 U;
  - Max basal: 4.0 → 5.2 U/h;
  - Autodrive max basal: 4.0 → 5.2 U/h.
- Tijdens Boost zou AIMI's eigen target op maximaal 80 mg/dL (4.4 mmol/L) worden gehouden.
  De gewone Max SMB (1.5 U) en Max IOB (10 U) zouden niet worden verhoogd.
- De nieuwere KPM-versie zou ook **High BG** onder **Dose limits** tonen. De gemelde standaard is
  180 mg/dL (10.0 mmol/L). TWilho schreef op 22-11 dat 130 mg/dL (7.2 mmol/L) wordt aanbevolen.
  Dit is een toegeschreven aanbeveling uit de verzamelde notitie, geen advies om de instelling te
  wijzigen.

---

### 2.2 Menu: Preferences Autodrive > Safety / Protection (Anti-Stacking & Plafondbewaking)

| Instelling (Code Key) | Menu-pad | Werking & Toelichting | Standaard | Actuele Waarde (WvL) |
| :--- | :--- | :--- | :--- | :--- |
| **Stop repeating the biggest bolus while glucose climbs** (`OApsAIMIRiseCeilingGuard`) | Preferences Autodrive (of Protection) | Weigert de bolus zodra de loop tijdens een stijging (delta >= 8 mg/dL/5m / 0.44 mmol/L) 3 keer op rij exact het maximale bolusplafond heeft afgeleverd. Voorkomt dead-time stacking vóórdat eerdere insuline zichtbaar is. | **OFF** | **AAN** *(zojuist aangezet)* |
| **IOB surveillance (anti-stacking)** (`OApsAIMIIobSurveillanceGuard`) | AIMI Settings > Protection | Detecteert plateaus en afvlakkende stijgingen met al substantiële IOB. Dempt SMB (0.32x, cap 0.38 U), blokkeert Red Carpet restore en geeft tijdelijk lichte voorkeur aan TBR. | **ON** | **ON** |
| **Meal-confirmed early release** (`OApsAIMIMealConfirmedEarlyRelease`) | Preferences Autodrive | Laat de loop vroegtijdig het volledige SMB- en basaalplafond benutten bij een bevestigde maaltijdstijging. | OFF | **OFF** |
| **Aggressive-rise SMB floor** (`OApsAIMIautodriveAggressiveSmbFloor`) | Preferences Autodrive | Garandeert bij een bevestigde agressieve stijging minimaal de gedefinieerde prebolus-waarde als bodem. | OFF | **OFF** |

---

### 2.3 Menu: Preferences Trajectory > Trajectory Guards & Tube Tuning (Baan- & Kokersturing)

| Instelling (Code Key) | Menu-pad | Werking & Toelichting | Standaard | Actuele Waarde (WvL) |
| :--- | :--- | :--- | :--- | :--- |
| **Trajectory Guard Enabled** (`OApsAIMITrajectoryGuardEnabled`) | Preferences Trajectory > Trajectory Guards | Hoofdschakelaar fase-ruimte trajectbewaking. Berekent kromming kappa, convergentiesnelheid v en energie E. Dempt SMB (15% – 70%) bij afbuigen naar doel (`CLOSING_CONVERGING`) of overmatige kromming (`TIGHT_SPIRAL`). | OFF | **AAN** |
| **Straight-line tube advisor** (`OApsAIMIStraightLineTubeAdvisorEnabled`) | Preferences Trajectory > Trajectory Guards | Voorspellende discrete regelaar (MPC-lite). Berekent een veilige koker (tube) en spreekt een bindend **veto** uit (SMB = 0) als de voorspelling onder de veilige ondergrens dreigt te zakken. | OFF | **AAN** |
| **Bolus channel: ignore a veto built on a floored prediction** (`OApsAIMITubeVetoIgnoreFloorArtefact`) | Preferences Trajectory > Trajectory Guards | Wanneer AAN, negeert de loop een Tube-veto als de voorspelling botst op de minimale wiskundige rekenbodem (39 mg/dL / 2.2 mmol/L). Wanneer **OFF**, blijft het veto altijd strikt gehandhaafd. | OFF | **OFF** *(veilige stand)* |
| **Bolus channel: judge high glucose with insulin on board** (`OApsAIMITubeHyperClampPhysicalBound`) | Preferences Trajectory > Trajectory Guards | Vervangt de kunstmatige 80 mg/dL clamp bij hoge BG door de fysische verwachting: BG - (IOB x ISF). Blokkeert SMB's als de reeds aanwezige IOB toereikend is om de glucose omlaag te trekken. | ON | **ON** *(veilige stand)* |
| **Tube: minimum predicted BG floor** (`AimiTubeHypoFloorMgdl`) | Preferences Trajectory > Tube Advanced Tunables | De harde ondergrens van de koker. Een bolus mag de voorspelde curve hier nooit onder drukken. (72 mg/dL = 4.0 mmol/L). | 72.0 mg/dL (4.0 mmol/L) | **72.0 mg/dL** (4.0 mmol/L) |
| **Tube: hyper band above target** (`AimiTubeHyperBandMgdl`) | Preferences Trajectory > Tube Advanced Tunables | Marge boven target. Binnen deze band stuurt de tube rustig; daarboven wordt sterker richting target getrokken. (35 mg/dL ≈ 1.9 mmol/L). | 35.0 mg/dL (1.9 mmol/L) | **35.0 mg/dL** (1.9 mmol/L) |
| **Tube: aggressiveness** (`AimiTubeAggressiveness`) | Preferences Trajectory > Tube Advanced Tunables | Correctiescherpte van de koker (1.0 = standaard, < 1.0 is voorzichtiger). | 1.0 | **1.0** |
| **Tube: max basal trim** (`AimiTubeBasalTrimMax`) | Preferences Trajectory > Tube Advanced Tunables | Percentage waarmee basaal getrimd mag worden als SMB gereduceerd is (max 12%, interne vloer 88%). | 0.12 | **0.12** |
| **Tube: kappa safety margin** (`AimiTubeKappaSafetyMargin`) | Preferences Trajectory > Tube Advanced Tunables | Veiligheidsmarge op de geschatte BG-daling per eenheid SMB. | 0.08 | **0.08** |

---

### 2.4 Menu: Preferences PK/PD > Tail Prudence / Stability (Insulinedemping)

| Instelling (Code Key) | Menu-pad | Werking & Toelichting | Standaard | Actuele Waarde (WvL) |
| :--- | :--- | :--- | :--- | :--- |
| **SMB tail damping factor** (`OApsAIMISmbTailDamping`) | Preferences PK/PD > Tail Prudence | Multiplier voor SMB wanneer actieve insuline in de piek/staartfase zit. **Let op:** lagere waarde = sterkere demping (`0.70` = -30%, `0.85` = -15%, `0.92` = -8%). | 0.85 | **0.70** *(sterkste demping)* |
| **Late meal damping factor** (`OApsAIMISmbLateFatDamping`) | Preferences PK/PD > Stability | Multiplier voor SMB bij vermoeden van late vet/eiwit-stijging (2–7 uur na maaltijd). `0.70` = 30% demping. `0` dwingt code-ondergrens 0.50 af. | 0.70 | **0** *(advies: 0.70)* |
| **SMB exercise damping** (`OApsAIMISmbExerciseDamping`) | Preferences PK/PD > Stability | Multiplier voor SMB tijdens of kort na geregistreerde lichamelijke inspanning. | 0.60 | **0.60** |

---

### 2.5 Menu: Preferences Manual Modes & Maaltijden (Interval & Factoren)

| Instelling (Code Key) | Menu-pad | Werking & Toelichting | Standaard | Actuele Waarde (WvL) |
| :--- | :--- | :--- | :--- | :--- |
| **High BG SMB interval** (`OApsAIMIHighBGinterval`) | Preferences Manual Modes > High BG | Minimale wachttijd (minuten) tussen twee opeenvolgende SMB's wanneer BG > 120 mg/dL (6.7 mmol/L). | 3 min | **3 min** |
| **Meal factor** (`OApsAIMIMealFactor`) | Preferences Manual Modes > Meal Mode | Schaalfactor voor SMB tijdens algemene maaltijdmodus (100 = 1.0x). | 100% | **100%** |
| **Breakfast factor** (`OApsAIMIBFFactor`) | Preferences Manual Modes > Breakfast | Schaalfactor voor SMB tijdens ontbijt (100 = 1.0x). | 100% | **100%** |
| **Lunch factor** (`OApsAIMILunchFactor`) | Preferences Manual Modes > Lunch | Schaalfactor voor SMB tijdens lunch (100 = 1.0x). | 100% | **100%** |
| **Dinner factor** (`OApsAIMIDinnerFactor`) | Preferences Manual Modes > Dinner | Schaalfactor voor SMB tijdens diner (100 = 1.0x). | 100% | **100%** |
| **High Carb factor** (`OApsAIMIHCFactor`) | Preferences Manual Modes > High Carb | Schaalfactor voor SMB tijdens koolhydraatrijke maaltijden. | 100% | **100%** |

---

### 2.6 Aanbevolen werkwijze bij toekomstige afstemming

1. **Als de stijging op de piek te traag afbuigt:**
   Verhoog `Max SMB (High BG)` niet meteen; controleer eerst de koolhydraatverhouding (ICR) of geef een fractie meer prebolus.
2. **Als er na de piek toch nog te veel insuline valt:**
   Verlaag `Max IOB` met stapjes van 0.5 U of zet `Tube minimum predicted BG floor` van 72 naar 75-78 mg/dL (4.2 - 4.3 mmol/L).
3. **Behoud van stabiliteit:**
   Houd `Stop repeating biggest bolus` altijd AAN en laat de Tube Advisor met `judge high glucose with IOB = ON` actief.
