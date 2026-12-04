Anglické kartičky – verze v90

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.

NOVÉ VE v90 (bez okna „Co je nového“)
- Automatický poslech (kartičky): prodleva od zobrazení anglické strany do slova 0,5 s (dřív 1 s) a od konce slova
  do ukázkové věty 0,5 s (dřív 1 s). Funkce autoListenCheck.
- Rub kartičky: 🔊 a 🎙 už nejsou vedle ukázkové věty, ale pod ní (pod výslovností) jako popsaná tlačítka
  „🔊 Poslech“ a „🎙 Opakuj po mně“ (řádek .ex-tools, třída .pill-btn); věta má celou šířku. Id backSpeak/backRepeat beze změny.
- sw.js: CACHE_VERSION karticky-v103, verze v.90.

==============================================================
Předchozí verze: v89

Anglické kartičky – verze v89

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění
(níže uvedené SQL už bylo 4. 12. spuštěno).
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.

NOVÉ VE v89 (bez okna „Co je nového“) – údržba Supabase, aplikace se funkčně nemění
- Kontrola zabezpečení 4. 12. 2026 (Supabase → Advisors → Security Advisor): 0 chyb.
  Opraveno: triggerové funkce typu SECURITY DEFINER už nejdou volat přímo:
    revoke execute on function public.tts_allowed_new_user() from public, anon, authenticated;
    revoke execute on function public.word_requests_daily_limit() from public, anon, authenticated;
  (doplněno do supabase_tts.sql a supabase_word_requests.sql)
  Ponecháno záměrně: „Leaked Password Protection Disabled“ (Auth; na bezplatném tarifu nejspíš nejde zapnout)
  a „RLS Enabled No Policy“ u tts_usage (tabulku smí číst a zapisovat jen funkce tts přes service role).
- Záloha dat 4. 12. 2026: Table Editor → ⋮ u tabulky → Export data → Export table as CSV pro user_state (nejdůležitější),
  verb_practice_answers, word_requests, tts_allowed a card_progress; spolu s *.sql a tts_funkce.ts ve složce
  „Záloha Supabase RRRR-MM-DD“. Bezplatný tarif nemá automatické zálohy → opakovat zhruba jednou měsíčně.
  CSV obsahují e-maily a postup uživatelů – neposílat dál.
- sw.js: CACHE_VERSION karticky-v102, verze v.89.

==============================================================
Předchozí verze: v88

Anglické kartičky – verze v88

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.

NOVÉ VE v88 (s oknem „Co je nového“)
- Gramatika na typické chyby Čechů. Dlaždice Doplň slovo nabídne výběr: ✏️ Slovo do věty (dosavadní cvičení),
  🔤 Členy, ⏳ Předpřítomný čas, 🎭 Zrádná slova. Kolo = 10 otázek, po každé odpovědi krátké pravidlo česky,
  🔊 přečte celou větu, klávesy 1–3 na Macu. Výsledky se NEzapisují do plánu opakování ani do Mých chyb.
  • Členy: věty se berou z ukázkových vět aplikace (2 034 slov), jen jednoznačné případy:
    a × an (971 vět; vysvětlení i pro a university / an hour), the v ustálených případech (146 vět: 3. stupeň,
    řadové číslovky, the same/only/whole/rest/end, the sun/world/internet…, the weather/radio/cinema,
    in the morning, at the moment) a ustálená spojení s a (56 vět: a lot of, a few, twice a week, What a…, half an hour).
    V kole 4 × a/an, 4 × the, 2 × ustálené a.
  • Předpřítomný čas: 40 nových britských vět (předpřítomný × minulý čas; since/for/yet/just/ever/never/ago/last…,
    have been × have gone, It's the first time…) s českým překladem a pravidlem (data GRAM_PERF v index.html).
  • Zrádná slova: 26 dvojic (aktuální/current×actual, eventuálně/possibly×eventually, sympatický/nice×sympathetic,
    citlivý/sensitive×sensible, gymnázium/grammar school, recept/recipe×receipt×prescription, smoking/dinner jacket,
    kemp/campsite, parkoviště/car park, značka auta/make, hazard/gambling, angína/tonsillitis, prospekt/brochure,
    konzerva/tin, sešit/notebook, trafika/newsagent's …) – data GRAM_FF.
- sw.js: CACHE_VERSION karticky-v101, verze v.88.

==============================================================
Předchozí verze: v87

Anglické kartičky – verze v87

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.

NOVÉ VE v87 (s oknem „Co je nového“)
- Kartičky pro palec: „Otočit kartičku“ je dole přes celou šířku na stejném místě jako Umím/Neumím na rubu (obsah líce
  zůstává uprostřed); tlačítka vyšší (54 px, na nízkých displejích 44 px). Kompaktní psaní (v86) beze změny.
- Pořadí hodnocení: vlevo ✗ Neumím, vpravo ✓ Umím (pro pravý palec). Šipky na Macu sedí: ← Neumím, → Umím.
  (Lekce sloves a ostatní cvičení beze změny.)
- Nastavení → Velikost písma: normální / větší / největší (112,5 % / 125 %), jen pro toto zařízení (localStorage
  engcards-font). Lekce sloves (vložený rámeček) se nezvětšuje. Na malém telefonu s největším písmem se rub kartičky
  může posouvat uvnitř kartičky.
- Tmavý vzhled: světlejší šedé texty (--muted) kvůli čitelnosti.
- sw.js: CACHE_VERSION karticky-v100, verze v.87.

==============================================================
Předchozí verze: v86

Anglické kartičky – verze v86

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.

NOVÉ VE v86 (s oknem „Co je nového“)
- Psaní odpovědi česky → anglicky (v85) kompaktně, aby s otevřenou klávesnicí iPhonu bylo vidět vše: bez nápovědy,
  popisku a slovního druhu, menší české slovo, pole + tlačítko „Kontrola“ na jednom řádku, pod nimi vyhodnocení
  a menší „Otočit kartičku“ (třída body.cs-typing, jen když je psaní zapnuté a směr česky → anglicky).
- Týdenní cíl místo řady dní: Dnes ukazuje „Den N · tento týden X/5 dní“, po splnění „týdenní cíl splněn ✓ (X/7)“.
  Týden od pondělí, počítají se dny v daily.active (jako dřív). Cíl je pevně 5 dní (WEEK_GOAL).
- Pokrok: nahoře nová sekce „Tento týden“ – dny učení, procvičená slova (srs.t tento týden), úspěšnost kvízů tohoto
  týdne a nejtěžší slova (Moje chyby: slova w: a slovesa v:, podle počtu chyb, max. 5). Statistika „dní v řadě“
  nahrazena „nejdelší řada dní“. Formát uložených dat se nemění.
- sw.js: CACHE_VERSION karticky-v99, verze v.86.

==============================================================
Předchozí verze: v85

Anglické kartičky – verze v85

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.

NOVÉ VE v85 (s oknem „Co je nového“)
- Opakování (SRS): přihrádky 10 min, 1, 3, 7, 14, 30, 60 a 120 dní (přibyly 60 a 120 dní; platí i pro opakování sloves).
- Mírnější Neumím: slovo se vrátí o 2 přihrádky (120→30, 60→14, 30→7, 14→3, 7→1 den); slova z přihrádek 10 min,
  1 den a 3 dny dál za 10 minut. Hodnocení zůstává „Neumím“ (režim Pouze Neumím, Projít znovu). Totéž platí pro chybu
  v kvízu a cvičeních. ensureSrs už neresetuje slovo s Neumím na 10 min, když má vyšší přihrádku.
  Pozor: dokud některé zařízení běží na starší verzi, může tam slovo s Neumím ukázat znovu za 10 min (při synchronizaci
  vyhraje novější plán z účtu) – stačí aktualizovat obě zařízení.
- Pokrok: přehled přihrádek má i 60 a 120 dní.
- ✍️ Psát odpověď (česky → anglicky): zaškrtávací políčko v nastavení kartiček, jen pro toto zařízení (výchozí vypnuto).
  Ve směru česky → anglicky se na líci kartičky ukáže pole pro anglické slovo: Enter = kontrola, druhý Enter = další.
  Správně napsané se uloží jako Umím (u slova, které není na řadě, plán nemění), jinak ukáže správnou odpověď a hodnotíš sám.
- Úroveň B1/B2 (Nastavení → Moje úroveň): na rubu kartičky pod ukázkovou větou i druhá věta (ex2) s 🔊;
  překlad se ukáže spolu s „Ukázat překlad“. Kartička se nezvětšuje.
- sw.js: CACHE_VERSION karticky-v98, verze v.85.

==============================================================
Předchozí verze: v84

Anglické kartičky – verze v84

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.
Jen u balíčku z e-mailu: sw.js.txt před nahráním přejmenuj na sw.js (Gmail blokuje přílohy .js).
Ostatní soubory (*.sql, tts_funkce.ts, test_aplikace.js) na GitHub nepatří – jsou záloha a nástroj pro vývoj.
Soubor test-mikrofon.html na GitHubu už není potřeba (byl jen na zkoušku), smazat ho jde kdykoli.

NOVÉ VE v84 (s oknem „Co je nového“)
- 🎙 Opakuj po mně (diktafon): poslech vzorové věty (🔊 Vzor, 🐢 Pomalu), ⏺ Nahrát / ⏹ Zastavit, ▶️ Já.
  • Na kartičce: tlačítko 🎙 vedle 🔊 u ukázkové věty na zadní straně – jedna věta, Zavřít.
  • Cvičení: dlaždice Poslech → 🎙 Opakuj po mně. Věty dnešních nových slov a slov k opakování (max. 10, jinak
    naposledy procvičovaná – stejně jako Mluv s AI). Hodnocení „👍 Zní to dobře“ / „🔁 Ještě zkusím“ jen pro
    uživatele, plán opakování ani Moje chyby neovlivní. Na konci souhrn a 🔁 Znovu.
  • Nahrávka zůstává jen v zařízení (MediaRecorder), po další větě / zavření se zahodí; mikrofon se po každém
    nahrání vypne. Ověřeno 3. 12. na iPhonu v Safari i z ikony na ploše (test-mikrofon.html): opakované nahrávání
    funguje, povolení mikrofonu jen jednou.
- Hlasy Google: odpověď 429 (vyčerpaný denní strop) = 10 min pauza jako u 403, bez ověřování schválení.
  Předem se stahuje nejvýš 30 slov k opakování (slovo + ukázková věta), dnešní nová slova celá.
- Oprava údaje z v83: denní strop je 30 000 znaků pro všechny dohromady a 10 000 na jeden účet (funkce tts:
  DAILY_LIMIT, USER_LIMIT); při stropu vrací 429, u neschváleného účtu 403.
- Nové soubory v balíčku: supabase_tts.sql (tabulky tts_allowed + tts_usage, zápis nových účtů, oprávnění,
  funkce tts_use – lze spustit znovu), tts_funkce.ts (kód Edge Function tts), test_aplikace.js (kontrola před
  vydáním: node test_aplikace.js – načte aplikaci na 375 a 440 px a proklepe hlavní tlačítka).
- sw.js: CACHE_VERSION karticky-v97, verze v.84.

SUPABASE – PŘEHLED (co má být v projektu nastavené; pro případ obnovy)
- supabase_verb_practice_answers.sql – tabulky user_state a verb_practice_answers (od v13/v14).
- supabase_word_requests.sql – návrhy slov (od v76).
- supabase_tts.sql – schvalování hlasů a denní strop (od v78; aktuální stav v84).
- tts_funkce.ts – kód Edge Function tts (Edge Functions → tts → Code; Secret GOOGLE_TTS_KEY; Verify JWT zapnuté).
- supabase_zachrana_hesla.sql – ruční nastavení hesla, když nechodí e-mail.
- Data: bezplatný tarif Supabase nemá automatické zálohy – jednou za čas stáhnout tabulky (hlavně user_state)
  v Table Editoru jako CSV.

==============================================================
Předchozí verze: v83

Anglické kartičky – verze v83

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt. V Supabase se nic nemění.
Soubory *.sql v balíčku na GitHub nepatří – jsou pro Supabase (viz níže).

NOVÉ VE v83 (bez okna „Co je nového“)
- Projít znovu → „Jen ta, co jsem nevěděl“: Umím u slova, které bylo před chvílí Neumím, se uloží hned (dřív zůstalo
  Neumím, protože ještě nebylo na řadě, ale ze seznamu „co jsem nevěděl“ zmizelo). Seznam si pamatuje skutečný stav slova.
  Mimo Projít znovu platí dál: Umím u slova, které ještě není na řadě, plán nemění.
- Hlasy Google: odpověď 403 z funkce tts (neschválený účet NEBO denní strop) už uživatele automaticky neoznačí
  jako „čeká na schválení“. Aplikace na 10 minut přestane Google volat (mluví hlas zařízení) a stav schválení
  ověří v tabulce tts_allowed – poznámku „čeká na schválení“ ukáže jen tehdy, když tam opravdu je approved = false.
- Stahování nahrávek předem: najednou max. 150 nahrávek; u slov na řadě jen slovo a ukázková věta
  (to, co hraje automatický poslech). Šetří společný denní strop 100 000 znaků.
- sw.js: CACHE_VERSION karticky-v96, verze v.83.

SUPABASE – PŘEHLED (co má být v projektu nastavené; pro případ obnovy)
- supabase_verb_practice_answers.sql – tabulky user_state a verb_practice_answers (od v13/v14).
- supabase_word_requests.sql – návrhy slov (od v76).
- supabase_zachrana_hesla.sql – ruční nastavení hesla, když nechodí e-mail.
- Tabulky tts_allowed a tts_usage, automatický zápis nového účtu do tts_allowed a kód funkce tts (v78) v balíčku
  NEJSOU – byly nastavené přímo v Supabase. Doporučení: SQL, které se pro ně spouštělo, ulož v SQL Editoru
  (Save query, např. „tts_schvalovani“) a kód funkce tts si zkopíruj do souboru tts_funkce.txt,
  ať je podle čeho projekt obnovit.

==============================================================
Předchozí verze: v82

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt. V Supabase se nic nemění.

NOVÉ VE v82 (bez okna „Co je nového“) – Slož větu · Přeložit a vepsat
- Uzná se i plný tvar místo zkráceného u 's a 'd (he's got = he has got, I'd seen = I had seen), číslo místo
  slova (20 = twenty, 1st = first) a výraz přesunutý na začátek nebo konec věty (Please close the door. =
  Close the door, please.; I went home yesterday. = Yesterday I went home.; … every morning / in the evening …).
- Při neshodě se „Vzor“ i „Tvoje“ ukazují tak, jak jsou napsané (velká písmena, zkratky, interpunkce);
  zvýrazněná jsou jen slova, která se liší.
- Odpověď čekající na Další (i uznaná „✓ Měl jsem to správně“) se zapíše do opakování a Mých chyb i při zavření
  cvičení nebo spuštění nového kola.
- sw.js: CACHE_VERSION karticky-v95, verze v.82.

==============================================================
Předchozí verze: v81

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt. V Supabase se nic nemění.

NOVÉ VE v81 (bez okna „Co je nového“)
- Oprava: tlačítko ↻ Obnovit (v80) zůstalo viset na „Ukládám…“ (na iPhonu bez reakce) – volalo funkci, která
  je dostupná jen uvnitř jiné části kódu. Teď uloží změny a aplikaci znovu načte.

==============================================================
Předchozí verze: v80

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.

NOVÉ VE v80 (s oknem „Co je nového“)
- Vráceno z v77 (27. 11.), které 1. 12. přepsala jiná v77 z v76: dlaždice 🗣️ Mluv s AI (text pro hlasový chat
  v ChatGPT / Claude, Kopírovat + Sdílet, max. 10 slov: dnešní nová + k opakování), odkaz „Procvič mluvení s AI“
  v Hotovo u Nových slov a spojená dlaždice Poslech (výběr Bez rukou / Poslech vět).
- Slož větu: po klepnutí výběr Složit ze slov / Přeložit a vepsat. Přeložit a vepsat: česká věta → napsat anglicky;
  kontrola bez ohledu na velká písmena, interpunkci a zkrácené tvary (don't = do not, it's = it is…); při neshodě
  zvýrazněné rozdíly a „✓ Měl jsem to správně“ (uzná odpověď; výsledek se zapíše až při Další). 💡 Nápověda = počet
  slov a první písmena. Výsledky jdou do opakování a Mých chyb jako u ostatních cvičení.
- Projít znovu: po „Hotovo!“ u Dnešních nových slov a u Opakování tlačítka „🔁 Projít znovu všechna (N)“ a
  „Jen ta, co jsem nevěděl (N)“ (podle posledního dnešního hodnocení; jen v tomto zařízení). Hodnocení platí
  podle běžných pravidel (Umím u slova, které není na řadě, plán nemění; Neumím → za 10 min).
- Dnes: tlačítko ↻ Obnovit vpravo na řádku „Den … · … dní v řadě“ (na úzkých telefonech jen ↻). Nejdřív odešle
  rozpracované změny (nejvýš 3 s), pak aplikaci znovu načte. Řádek „Dnešní slova máš hotová ✓“ zrušen.
- Automatický poslech: pauza mezi slovem a větou 1 s (dřív 1,5 s).

==============================================================
Předchozí verze: v79

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud). V Supabase se nic nemění.

NOVÉ VE v79 (s oknem „Co je nového“)
- Kartička se otáčí jen tlačítkem Otočit kartičku (na Macu i mezerníkem); klepnutí jinam na kartičku ji neotočí.
- 🔊 Automaticky přehrát slovo a větu: zaškrtávací políčko v nastavení kartiček (nad Celkovým postupem), platí jen
  pro dané zařízení. Po zobrazení anglické strany: po 1 s slovo, po jeho dokončení a 1,5 s pauze ukázková věta.
  Směr česky → anglicky: až po otočení kartičky. Ruční 🔊, jiná kartička nebo odchod z kartiček přehrávání zruší.
  Platí ve všech režimech kartiček.
- Hlasy Google předem: po přihlášení / návratu do aplikace se na pozadí stáhnou nahrávky dnešních nových slov
  (slovo, ukázková věta, další příklady). Při zapnutém automatickém poslechu i slova na řadě k opakování.
  Stahuje se jen to, co v zařízení ještě není; neschválený účet, vypnuté hlasy Google a offline nestahují nic.
- Slovesa F · Spoj tvary: tvary se musí ťukat v pořadí 1. → 2. → 3. tvar; vybrané dlaždice ukazují číslo 1/2/3.
  Správné sloveso ve špatném pořadí se počítá jako chyba.

==============================================================
Předchozí verze: v78

CO NAHRÁT NA GITHUB: index.html, sw.js a README.txt (do stejné složky jako dosud).

NOVÉ VE v78 (bez okna „Co je nového“)
- Hlasy Google jen pro schválené účty: nový účet se v Supabase zapíše do tabulky tts_allowed jako neschválený.
  Správce ho schválí v Table Editoru (approved = true). Funkce tts kontroluje přihlášení, schválení a denní strop
  (100 000 znaků pro všechny dohromady, tabulka tts_usage).
- Neschválený uživatel vidí v Nastavení u hlasů poznámku „čeká na schválení správcem“ a aplikace se ho na Google
  zbytečně nepokouší posílat (mluví hlas zařízení).
- Správce (mec.miroslav@icloud.com) vidí na obrazovce Dnes „🔊 Hlas Google čeká na schválení: X (e-maily)“.
- Synchronizace plánu opakování: když mají iPhone a Mac u slova stejný čas změny (hlavně slova bez času ze
  Vstupního testu), vyhraje stav uložený v účtu – obě zařízení tak ukazují stejný počet slov na řadě.
  Vstupní test nově ke slovům zapisuje čas změny.

JEDNOU NASTAVIT V SUPABASE (pro v78) – SQL Editor → New query → Run:
  grant select on public.tts_allowed to authenticated;
  create policy "tts_allowed_spravce" on public.tts_allowed for select to authenticated
    using (lower(auth.jwt() ->> 'email') = 'mec.miroslav@icloud.com');

==============================================================
Předchozí verze: v77

CO NAHRÁT NA GITHUB: index.html a sw.js (oba spolu, do stejné složky jako dosud).

JEDNOU NASTAVIT V SUPABASE (pro v76/v77)
1) SQL Editor → New query → vlož celý soubor supabase_word_requests.sql → Run.
   Bez toho nefungují návrhy slov (tabulka word_requests v balíčku v76 chyběla). Skript je bezpečné spustit znovu.
2) Edge Functions → tts → Settings (Details) → „Verify JWT“ (Enforce JWT verification) nechat zapnuté.
   Aplikace od v77 posílá hlasům Google přihlašovací token. Samotné „Verify JWT“ ale nepřihlášené nezastaví
   (projde i veřejný klíč z index.html) – přihlášení musí ověřit kód funkce tts. To dělá funkce z v78
   (kontrola přihlášení, schválení v tts_allowed a denního stropu).
3) Volitelně v Google Cloud Console nastavit kvótu / rozpočtové upozornění pro Text-to-Speech.

NOVÉ VE v77 (opravy po kontrole v76)
- Synchronizace hodnocení (Umím/Neumím): posílají se jen změněná slova (dřív se při každém klepnutí posílala všechna
  a přepisovala novější hodnocení z jiného zařízení). Hodnocení se nově ukládá podle slova ve stavu účtu (user_state.grades);
  na každém slově vyhrává novější změna. Stará tabulka card_progress je podle pořadového čísla slova, které se od v55
  přidáváním slov posunulo – načte se už jen u účtu, který ještě hodnocení ve stavu účtu nemá.
- Odhlásit a smazat data: smaže se až po ověřeném odeslání všech změn; když odeslání selže, nic se nesmaže a ukáže se hláška.
  Maže se i seznam navržených slov.
- Odhlášení odhlásí jen toto zařízení (dřív všechna); po odhlášení zmizí správcovský seznam návrhů. Odhlášení z jiného důvodu
  (vypršení přihlášení) se v aplikaci projeví hned.
- Hlasy Google jen pro přihlášené (s tokenem). Uložené nahrávky se drží na max. 3 000 (nejstarší se mažou).
- Poslech se zamčenou obrazovkou: skládá max. 60 slov najednou (méně paměti v iPhonu), na konci nabídne pokračovat dalšími;
  ovládání na zamčené obrazovce se po zavření poslechu uvolní; slovní spojení se vybírá pevně (stejné nahrávky se nestahují znovu).
- Šipky a mezerník už neohodnotí kartičku schovanou pod otevřeným cvičením.
- Procvičovací kvíz se už nepočítá jako dnešní Kvíz dne. Import zálohy zachová hvězdičky (oblíbená) a plán opakování.
- Navržená slova se pamatují zvlášť pro každý účet. Srozumitelné hlášky u návrhu slova (denní limit, vypršelé přihlášení).
- Pokrok a „další opakování“ počítají jen slova, která v aplikaci opravdu jsou.
- Návrat do aplikace během poslechu nebo otevřeného cvičení už nenačte stránku znovu.
- Název aplikace na ploše (manifest) byl rozsypaný – opraveno na „Anglické kartičky – 2 000 slovíček“ / „Kartičky EN“.
- Lekce sloves:
  · B (Překlad vět): uzná se jen věta se správným 2. tvarem a alespoň polovinou slov vzoru (dřív stačilo napsat jen sloveso).
  · Opraveno -ing (beginning, forgetting, stopping…), show/showed a forbid/forbad jako další správné tvary, bear: born se v režimu
    tří tvarů neuznává jako 3. tvar „have …“, lie a hang se nepovažují za pravidelná.
  · Tvary (A): při jednom prázdném políčku se ukáže „Vyplň obě políčka“ a odpověď se nepočítá.
  · C (zápor): uzná se i „didn't go“ / „did not go“. F (Spoj tvary): chyba se zapíše ke správnému slovesu.
  · „Začít znovu“ a přepnutí režimu mažou jen aktuální kolo; vlastní výběr sloves z Moje chyby jde znovu vybrat.
  · Opraveny překlady vět (steal, think, bear, bend, mean, smell) a neutrální tvary poznámek; vypnutá autokorekce v políčkách.
  · Telefon otočený na šířku už neukazuje hlasové odpovědi.
- sw.js: CACHE_VERSION karticky-v90, verze v.77.

NEZMĚNĚNO (vědomě): 🔊 ve cvičení přečte tvar před kontrolou (slouží jako nápověda); zastavení diktování Enterem (jen Mac).

NOVÉ VE v76
- Návrhy slov pro všechny: ve Slovníku, když hledané slovo chybí, přihlášený uživatel klepne na „＋ Navrhnout slovo“. Uloží se jen anglické slovo (malými písmeny) do Supabase tabulky word_requests (max. 20 denně na uživatele, stejné slovo od stejného uživatele jen jednou). Nepřihlášený uživatel vidí výzvu k přihlášení.
- Správce (mec.miroslav@icloud.com): na obrazovce Dnes „📬 Návrhy slov od uživatelů: N“ → seznam (s počtem navržení), „Zkopírovat seznam“ (pro Clauda) a „Smazat už doplněné“ (slova, která už v aplikaci jsou).
- Osobní „Moje slova“ (v75) zrušena v rozhraní; uložená data zůstávají ve stavu účtu a slova se po přihlášení jednou odešlou jako návrhy.
- Potřebná tabulka v Supabase: viz soubor supabase_word_requests.sql (jednorázově spustit v SQL Editoru).

NOVÉ VE v75
- Vlastní slova („Moje slova“): ve Slovníku, když hledané slovo chybí, tlačítko ＋ Přidat. Pole: anglické slovo, český význam, nepovinně vzorová věta a překlad. Úprava a smazání tlačítkem ✎. Kontrola duplicit (i se slovníkem 2 000 slov).
- Vlastní slova jsou ve Slovníku (filtr Moje slova), v Kartičkách (Režim: Moje slova), v Opakování a v Poslechu (Co poslouchat: Moje slova). Nemají lekci ani úroveň, nepočítají se do 2 000 ani do statistik postupu; kvíz a cvičení je nepoužívají.
- Slovník → Otevřít nově přepne na Kartičky (dřív zůstala zobrazená obrazovka Dnes).
- Synchronizace: vlastní slova jsou ve stavu účtu (user_state.custom, u každého slova novější změna vyhrává, smazání se pamatuje); jejich hodnocení se na jiném zařízení odvodí z plánu opakování (srs). Do tabulky card_progress (podle čísla slova) se nezapisují. Export/import výsledků je obsahuje.

NOVÉ VE v74
- Oprava: po první přípravě se nezobrazovaly kartičky a tlačítko ukazovalo Spustit (konec krátkého „odemykacího“ zvuku se bral jako konec poslechu).
- Během přípravy se ukazuje počet nahrávek (u Vět a Spojení 2 na slovo – česky a anglicky).

NOVÉ VE v73
- Poslech se zamčenou obrazovkou: jedna nepovedená nahrávka už nezastaví celý poslech (místo ní 1 s ticha); přehrávání se spouští hned po přípravě bez čekání na načtení; když se poslech přepne na obyčejný, poznámka ukáže důvod.

NOVÉ VE v72
- Poslech bez rukou hraje i se zamčenou obrazovkou: z uložených nahrávek hlasů Google se podle aktuálního nastavení (směr, obsah, pauzy, rychlost) poskládá jeden zvukový soubor (WAV 24 kHz) a přehraje se jako podcast; ovládání na zamčené obrazovce (Media Session). Chybějící nahrávky se před spuštěním stáhnou; když to nejde, poslech hraje postaru (hlas iPhonu, zastaví se při zamčení).
- Nastavení Poslechu: „Hrát i se zamčenou obrazovkou“ (zapnuto, dočasný přepínač do ověření).
- Rychlost řeči platí pro celý poslech včetně češtiny.

NOVÉ VE v71
- Poslech bez rukou: volba Obsah – Slova / Spojení / Věty (výchozí Spojení). Spojení se u každého slova vybírá náhodně ze 3 slovních spojení; Věty čtou vzorovou větu a její překlad. V režimu Slova se drobná slova (předložky, zájmena, spojky, členy, částice) čtou ve slovním spojení. Volby „vzorová věta“ jsou vidět jen v režimu Slova.
- Samotné české k, v, s, z se čtou jako ke, ve, se, ze (ne jako písmeno).

NOVÉ VE v70
- Kvalitní hlasy: krátká samostatná slova (do 4 písmen, např. On, Tam, At) se posílají s tečkou, aby je hlas vyslovil.
- Každá nově stažená nahrávka se zkontroluje (hlasitost); skoro tichá (jen nádech) se neuloží, zkusí se znovu a případně promluví hlas iPhonu.
- Čeština (Poslech bez rukou): výrazy oddělené „;“ se čtou jako krátké věty se stejnou pauzou. Text v závorkách se nečte (jako dřív).
- Dřívější uložené nahrávky (tts-v1) se jednou smažou a stahují se znovu (tts-v2).

NOVÉ VE v69
- Čeština (Poslech bez rukou, ukázka českého hlasu) mluví kvalitním hlasem Google cs-CZ-Chirp3-HD-Laomedeia přes stejnou funkci „tts“ (v Supabase je třeba povolit i tento hlas). Při chybě / bez internetu mluví český hlas iPhonu. Rychlost češtiny zůstává max. 1×.
- Zobrazí se „Co je nového“.

NOVÉ VE v68
- Kvalitní hlasy Google Cloud Text-to-Speech (Chirp 3 HD): hlavní Algenib, druhý hlas Laomedeia (Rozhovory, střídání hlasů). Volání přes Supabase Edge Function „tts“ (klíč GOOGLE_TTS_KEY je uložen v Supabase Secrets, v aplikaci není). Nahrávky se ukládají do telefonu (Cache Storage) – každá věta se stahuje jen jednou a pak hraje i bez internetu. Bez internetu / při chybě mluví hlas iPhonu.
- Platí i v lekci sloves (poslech tvarů a vět, Spoj tvary, Najdi chybu).
- Nastavení → Hlas angličtiny: přepínač „Kvalitní hlasy Google“ (zapnuto). Ukázky hlasů iPhonu v seznamu dál hrají hlasem iPhonu.
- Zobrazí se „Co je nového“.

NOVÉ VE v67
- Nastavení → Hlas angličtiny: každý hlas je v seznamu jen jednou (iPhone hlásí stejný hlas dvakrát). Stažené vylepšené a prémiové hlasy iPhone webovým aplikacím nezpřístupňuje – aplikace může použít jen základní hlasy, které Safari nabídne.

NOVÉ VE v66
- Kartičky: na rubu kartičky se nezobrazuje číslo kartičky (je na líci) – dlouhý slovní druh se s ním už nepřekrývá; velikost kartičky ani rozložení se nemění.
- Poslech a Diktát: střídání hlasů funguje i s jedním britským hlasem v iPhonu – střídá se hlavní hlas, druhý hlas (Nastavení → Druhý hlas) a další hlasy přízvuku.
- Rozhovory: po každé replice se rozhovor posune, aby byla vidět poslední replika a tlačítko Další replika / možnosti.
- Aplikace spuštěná z ikony na ploše: když se ráno probudí v nový den, celá se znovu načte (jako po zavření v přepínači aplikací) – Dnešní plán je hned nový. Pokud se den změní během otevřeného cvičení (o půlnoci), načte se až po jeho zavření. Pokrok se nemění.

NOVÉ VE v65
- Dnes a Kartičky: když se obsah vejde na displej, obrazovka stojí – nejde posouvat ani „pružit“ prstem (jako ve cvičeních). Když se obsah nevejde (malý displej, dlouhá kartička), posouvat jde dál. Nastavení a Slovník se posouvají jako dřív.

NOVÉ VE v64
- Obrazovka Dnes kompaktně (varianta A): bez velkého tlačítka „▶ Pokračovat“ (co je na řadě, ukazuje Dnešní plán), menší uvítací karta, nižší řádky plánu a týdne, bez textu „x/7 dní tento týden“, cvičení 4 v řadě jen s ikonou a názvem (dlouhé názvy se na úzkém displeji zalomí). Na velkém displeji se dlaždice už neroztahují po výšce obrazovky.

NOVÉ VE v63 (obsahuje i v61 a v62)
- Nová cvičení (Doplň slovo, Slož větu, Spoj dvojice, Poslech vět): bez horního řádku se zadáním; vyhodnocení v jednom řádku ✓ Správně / ✗ Špatně (Správně je) · 🔊 · Další, pod ním jen věta (bez IPA a významu slova). Další se neschová pod okraj obrazovky.
- Slož větu: okno na skládání má pevnou výšku 3 řádků a místo pro dlaždice pod ním je pevné – obraz se neposouvá.
- Poslech vět: tlačítka 🔊 Poslech a 🐢 jsou dole v řádku s Nevím (místo velkých kulatých nahoře).
- Spoj dvojice: výslovnost (IPA) malým písmem v dlaždici anglického slova; po kole jen „✓ Kolo hotové“ a Další.

NOVÉ VE v62
- Slovesa G · Najdi chybu: český překlad i u vět se záporem / otázkou (did/didn't) a s have/has – bere se z existujících překladů cvičení C a D (s ženským tvarem).
- Slovesa bear, seek, quit, forbid, sew: doplněna IPA a český překlad vět pro cvičení C a D.
- Zpřesněno 10 překladů vět C/D (hit, bend, tear, lie, know, run, spend, spread, meet, sleep).

NOVÉ VE v61
- Dnes: 4 nová cvičení pod Rozhovory / Moje chyby / Poslech / Diktát – Doplň slovo (4 možnosti do mezery ve větě), Slož větu (ťukáním z rozházených slov podle českého překladu), Spoj dvojice (5 dvojic EN–CZ v kole) a Poslech vět (uslyšíš větu, vybereš překlad ze 4). Slova se berou z probraných slov (nebo jiného výběru); výsledky se počítají do opakování jako v kvízu, chyby jdou do Mých chyb.
- Slovesa: nové režimy F · Spoj tvary (trojice tvarů 4 sloves v kole) a G · Najdi chybu (špatný tvar ve větě → ťuknout a vybrat správný). Počítají se do opakování sloves a do Mých chyb.
- Dny používání + ukazatel „Cesta k 2 000“ přesunuty hned pod Dnešní plán. Pokrok: milníky 100–2000, nový odznak „Dva tisíce“.
- Zobrazí se „Co je nového“.

NOVÉ VE v60
- +300 nových slov úrovně B2 (3 dávky: particular, data, store … compensation, versus) – celkem 2034 slov, 41 lekcí. Zařazena na konec (B2) podle četnosti (NGSL) spolu s 8 dřívějšími slovy B2. Britský pravopis (honour, offence, fulfil). U části vět je i ženská verze překladu. Pokrok se nemění.
- Nastavení → Moje úroveň: přidána volba B2 (nová slova až od B2).
- Zobrazí se „Co je nového“.

NOVÉ VE v59 (obsahuje i v58)
- Doplněna britská IPA tří tvarů a příkladové věty u 50 sloves, kde chyběla (be, have, do … become, show, draw).
- Slovesa: sady seřazeny podle úrovně (CEFR-J: A1 → A2 → B1) a uvnitř podle četnosti (NGSL). Sada 1: be, have, do, say, go, know, get, think, make, see … sada 11: beat, hang, bet, burst, forgive. V nabídce sad je i úroveň (např. „Sada 1 · A1: be, have, do…“).
- +5 sloves A2: bear (bore, borne/born), seek (sought), quit (quit), forbid (forbade, forbidden), sew (sewed, sewn/sewed) – s větami pro cvičení B–D a tipy. Slovesa A1 a A2 jsou kompletní; 105 sloves v 11 sadách.
- Pokrok u sloves (opakování) se nemění – je uložen podle slovesa. Uložená vybraná sada ukazuje nové složení.
- Zobrazí se „Co je nového“.

NOVÉ VE v57
- +400 nových slov úrovně B1 (4 dávky: whether, term, process … emphasize, maximum) – celkem 1734 slov, 35 lekcí. Zařazena v B1 podle četnosti (NGSL); B2 zůstává na konci. U 15 vět je i ženská verze překladu. Pokrok se nemění.
- Slovesa, cvičení A: mezerník v políčku 2. tvaru přesune kurzor do 3. tvaru (stejně jako Enter); funguje i mezera z našeptávače na iPhonu.
- Slovesa: tlačítko 🔊 nebere kurzor z políčka – klávesnice zůstane otevřená.
- Zobrazí se „Co je nového“.

NOVÉ VE v56
- Doplněno 34 základních slov, která chyběla: měsíce (February, March, April, May, June, July, August, December – March a May jako samostatné kartičky měsíců; „march“ = pochodovat a „may“ = smět zůstávají), čísla 11–19 a desítky (eleven … ninety), fourth, fifth, barvy pink, purple, grey, rodina grandmother, grandfather, uncle, ear a jídlo vegetable, cheese, rice, sugar, salt.
- Dny v týdnu, všech 12 měsíců a čísla 11–90 jsou pohromadě na začátku A1 (kartičky 101–138). Ostatní nová slova jsou zařazena podle úrovně a četnosti.
- Celkem 1334 slov, 27 lekcí; ostatní slova se posunula (čísla kartiček se počítají automaticky). Pokrok se nemění.
- Úroveň fourth/fifth doplněna ručně jako A1 (v CEFR-J chybí/B1) – NEJISTÉ, ověř. salt je podle CEFR-J A2.

NOVÉ VE v55
- +300 nových slov úrovně A2 (dávky 1–3: even, since, provide … passenger, rush) – celkem 1300 slov, 26 lekcí. Každé slovo má význam, britskou IPA, slovní druh, 2 věty s překladem a IPA a 3 slovní spojení; u 6 vět je i ženská verze překladu.
- Lekce přeřazeny: lekce 1 = 50 základních sloves, dál A1 → A2 → B1 → B2, uvnitř úrovně podle četnosti (NGSL); dny a měsíce na začátku A1. Pořadí lekcí = pořadí nových slov denně.
- Pokrok se nemění (je uložen podle slova). Změnil se obsah lekcí a čísla kartiček (x/1300).
- Počet lekcí se počítá z počtu slov (výběr lekce, vstupní test, statistiky). Vstupní test má teď 2 otázky z každé z 26 lekcí.
- Zobrazí se „Co je nového“.

NOVÉ VE v54
- Úroveň slova (A1/A2/B1/B2, podle CEFR-J) jako barevný štítek na kartičce vedle slovního druhu a ve Slovníku vedle čísla lekce. U 8 slov (born, children, said, women, goodbye, oh, zero, according) je úroveň doplněná ručně – NEJISTÉ, ověř.
- Pojistka pro Safari na Macu se zmenšenou stránkou (Cmd −): cvičení sloves se už neposune mimo obrazovku.
- Zobrazí se „Co je nového“.

NOVÉ VE v53
- Nastavení → „Moje úroveň“ (A1 – začínám od začátku / A2 – A1 už umím / B1 – A1 i A2 už umím). Nová slova denně se nabízejí až od zvolené úrovně; 50 základních nepravidelných sloves zůstává vždy. Přeskočená slova se neoznačují jako naučená – jsou dál v lekcích a ve Slovníku.
- Při změně úrovně se dnešní ještě neohodnocená nová slova pod úrovní hned vymění.
- Když slova tvé úrovně dojdou, nová slova se už nenabízejí a Dnes ukáže „slova tvé úrovně máš 🎉“ (další slova se budou doplňovat).
- Úroveň se synchronizuje mezi zařízeními jako počet nových slov. Zobrazí se „Co je nového“.

NOVÉ VE v52
- Nová slova denně se vybírají v pořadí: 50 základních sloves, pak A1 → A2 → B1 → B2, uvnitř úrovně od nejčastějších; dny a měsíce na začátku A1. Lekce, číslování kartiček, naučená slova a opakování se nemění. Dnešní už vybraná slova zůstávají.
- Zdroje: CEFR-J Wordlist (Tono Laboratory, TUFS, https://github.com/openlanguageprofiles/olp-en-cefrj) a New General Service List (Browne, Culligan & Phillips, CC BY-SA 4.0, https://www.newgeneralservicelist.com/). Uvedeno i v Nastavení.
- Kartičky: odstraněn zelený štítek „znovu za …“ z v51; informace zůstává v panelu „⚙ změnit“.
- Po aktualizaci se jednou zobrazí „Co je nového“.

NOVÉ VE v51
- Diktát: kratší popisky tlačítek – Nevím | Kontrola | Další (vejdou se i na telefonu).
- Kartičky: po klepnutí na Umím / Neumím se na 3 s ukáže, kdy bude slovo znovu na řadě (např. „znovu za 1 den“ nebo „zatím beze změny, na řadě za 1 den“).

NOVÉ VE v50
- Diktát: klávesnice zůstává otevřená – 1. Enter zkontroluje, 2. Enter další slovo. Nové rozvržení: 🔊 🐢 + význam, pod tím Nevím | Zkontrolovat | Další →, políčko a vyhodnocení s příkladovou větou. 🐢 přečte slovo pomalu dvakrát.
- Slovesa B (Překlad vět): hodnotí se jen 2. tvar procvičovaného slovesa. Když se zbytek věty liší od vzoru, ukáže se „Přirozeněji: …“ se zvýrazněnými rozdíly – nepočítá se jako chyba.
- Slovesa otevřená z Dnešního plánu a z „Moje chyby → Procvičit slovesa“: kurzor bliká v políčku a na iPhonu se otevře klávesnice.
- Okno „Co je nového“ se po aktualizaci zobrazí jednou.

NOVÉ VE v49
- Kartičky: „Umím“ u slova, které ještě není na řadě, už neposune opakování dál – plán zůstane (píše se „zatím beze změny, na řadě za …“). Nová slova a slova na řadě se posouvají jako dřív, „Neumím“ vrací slovo na 10 minut.
- Slovesa, cvičení A: po Enteru u 2. tvaru už obrazovka neposkočí nahoru a při dalším slovese zpět dolů.
- Slovesa, cvičení A–D: po otevření cvičení a po klepnutí na →, ←, „Začít znovu“ bliká kurzor v políčku a na iPhonu se otevře klávesnice.

NOVÉ VE v48
- Slovesa: tlačítka zjednodušena na ← | Kontrola | 🔊 | → (vejdou se bez ořezání textu).
- Kartičky: na telefonu odebráno tlačítko 🎤 u slova a u věty (anglicko-české i česko-anglické); na širokém displeji (Mac) zůstává.

NOVÉ VE v47
- Slovesa: čtyři kompaktní tlačítka v jednom řádku Zpět – Kontrola – Poslech – Další (cvičení A–E; v E je „Ukázat“).
- Slovesa: na telefonu odebrány hlasové odpovědi (zůstávají na širokém displeji, např. Mac); odebrán výběr Výslovnost – přízvuk se bere z Nastavení (Hlas angličtiny).
- Cvičení A: znovu dvě samostatná políčka (2. tvar, 3. tvar).
- Vyhodnocení u překladu vět už nepřekrývá anglickou větu s výslovností.
- Kvíz: na konci už se nezobrazuje tlačítko Poslech.
- „Co ti zatím nejde“: odebráno tlačítko Poslechnout slovíčka (zůstává 🔊 u jednotlivých slov).

NOVÉ VE v46
- Opravy příkladových vět a častých spojení (kontrola proti slovníkům):
  chair: "comfortable chair" = pohodlná židle (bylo křeslo); cousin: "first cousin" = bratranec / sestřenice;
  flat: "a flat tyre" = píchlá pneumatika; arrangement: "flower arrangement" = aranžmá z květin;
  test: "pass a test" = složit test (+ věta o řidičské zkoušce); work: "začíná pracovat v devět";
  between: "mezi jednou a druhou hodinou"; arm: "pod paží"; common: "in common" = společné.

NOVÉ VE v45
- Kontrola slovíček: opraveny 4 nálezy. service (nový překlad „služba; obsluha“, česká věta „Obsluha je tady velmi dobrá.“), age (nová věta „He started school at the age of six.“ včetně výslovnosti a překladu; výslovnost věty NEJISTÉ – ověř), long (česká věta „Na nádraží je to dlouhá cesta.“), miss (do překladu přidáno „stýskat se“).
- sw.js: CACHE_VERSION karticky-v58, verze v.45.


NOVÉ VE v44
- Kartičky „Nová slova“ (dnešní slova): po ohodnocení poslední kartičky se zobrazí „Hotovo!“ s textem „Dnešní nová slova jsou hotová.“ a tlačítkem „Zpět na Dnes“ (dřív se vracelo na první kartičku).
- Kvíz: tlačítko „🔊 Poslech“ u všech typů otázek. U „Co znamená?“ je hned, u ostatních typů (doplňování, česky→anglicky, rozhovory a chyby) až po odpovědi, aby neprozradilo řešení. U otázky „Poslech“ zůstává původní reproduktor.
- „Co je nového“ má záznam pro v44.
- sw.js: CACHE_VERSION karticky-v57, verze v.44.


NOVÉ VE v43
- Slovesa: rámeček s výsledkem (správně/špatně + řešení) je hned pod políčkem pro odpověď, ne až pod tlačítky, takže ho na iPhonu nezakryje klávesnice.
- sw.js: CACHE_VERSION karticky-v56, verze v.43.


NOVÉ VE v42
- Okno „Co je nového“: po aktualizaci s výraznými změnami se stávajícímu uživateli jednou zobrazí popis změn (tlačítko „Rozumím“). Nový uživatel ho nevidí. Znovu jde otevřít v Nastavení → „Co je nového“. Verze se pamatuje v prohlížeči (karticky-seen-ver). Texty jsou v souboru index.html v poli NEWS; u výrazné verze se přidá další záznam s v:číslo a major:true.
- Obsahuje všechny změny z v41 (verze v41 se nenasazovala samostatně).
- sw.js: CACHE_VERSION karticky-v55, verze v.42.

NOVÉ VE v41
- Nové tlačítko „Zpět na Dnes“ na konci cvičení: v kartičkách místo nefunkčního „Otočit kartičku“ (stav „Hotovo!“), na konci kvízu (místo „Zpět ke kartičkám“), u diktátu (místo „Hotovo“), u vstupního testu a u sloves po dokončení kola.
- Nastavení: počet nových slov denně má navíc možnost 3 (3, 5, 10, 15, 20, 30).
- Slovesa, režim A: hodnotí se jen 2. a 3. tvar. 1. tvar se nevyhodnocuje (zápis „run run“ už nehlásí chybějící tvar); zápis se všemi třemi tvary se pořád uzná.
- Špatná odpověď: kruh ✓/👎 je v rohu rámečku s výsledkem (je vidět i s otevřenou klávesnicí na iPhonu), vysvětlení „2. tvar používáme…“ je pryč a zmizel prázdný řádek „Poslech dokončen.“.
- sw.js: CACHE_VERSION karticky-v54, verze v.41.


NOVÉ VE v40
- Režim E (rychlé opakování): tlačítko „Poslech“ přečte všechny tři tvary už před odhalením (slouží jako nápověda), ne jen první.
- sw.js: CACHE_VERSION karticky-v53, verze v.40.


NOVÉ VE v39
- Lekce sloves, režim A „Tři tvary“: píšou se jen 2. a 3. tvar (1. tvar je v zadání). Dřívější zápis se všemi třemi tvary se pořád uzná.
- NOVÝ režim E „Rychlé opakování (bez psaní)“: vidíš sloveso a český význam, klepneš na „Ukázat tvary“, uvidíš 2. a 3. tvar s výslovností a ohodnotíš se ✓ Umím / ✗ Neumím (na Macu šipky → a ←). Hodnocení se počítá do skóre i do opakování sloves jako ostatní odpovědi.
- sw.js: CACHE_VERSION karticky-v52, verze v.39.


NOVÉ VE v38
- Lekce sloves na telefonu: kompaktnější rozložení, aby se cvičení i „Průběžný výsledek“ vešly bez scrollování. Tlačítka 🔊 a 🎤 jsou vedle sebe (na telefonu „🔊 Poslech“, na Macu celý text), „Výslovnost“ s výběrem je pod nimi, mezera mezi slovem a výslovností je menší a průběžný výsledek je kompaktní s tlačítkem „Začít znovu“ vpravo.
- sw.js: CACHE_VERSION karticky-v51, verze v.38.


NOVÉ VE v37
- Kartičky Česky → anglicky: už se nic nepíše. Funguje to stejně jako Anglicky → česky: vidíš české slovo, kartičku otočíš (tlačítko / mezerník), uvidíš anglické řešení a ohodnotíš (Umím / Nejistě…). Políčko pro psaní je skryté (kód zůstal v souboru, jen se nezobrazuje).
- sw.js: stránka se při každém otevření ověřuje na síti (cache: no-cache), takže telefon nezůstane na staré verzi z HTTP cache. CACHE_VERSION karticky-v50, verze v.37.


NOVÉ VE v36
- Kvíz: šipky (↑ ↓ ← →) posouvají výběr mezi odpověďmi (zvýrazněný rámeček), Enter vybranou odpověď potvrdí; klávesy 1–4 fungují dál. Po odpovědi Enter / → přejde na další otázku jako dosud.
- sw.js: CACHE_VERSION karticky-v49, verze v.36.


NOVÉ VE v35
- Po kliknutí na „Přihlásit“ a úspěšném přihlášení se spustí obrazovka Dnes (dřív zůstalo Nastavení, protože se přihlášení a načtení postupu překrývaly). Aplikace počká na dokončení načtení postupu a pak přepne.
- sw.js: CACHE_VERSION karticky-v48, verze v.35.


NOVÉ VE v34
- Lekce sloves: kruh s fajfkou / palcem dolů je nově vpravo nahoře nad políčkem s českým významem (řádek se zadáním), takže je vidět i při otevřené klávesnici na iPhonu.
- sw.js: CACHE_VERSION karticky-v47, verze v.34.


NOVÉ VE v33
- Lekce sloves: vyhodnocení odpovědi je vidět na první pohled – vpravo nahoře u „Otázka x z y“ se objeví zelená fajfka (správně)
  nebo červený kruh s palcem dolů (špatně). Je vidět i při vysunuté klávesnici. Textové vysvětlení dole zůstává.
- sw.js: CACHE_VERSION karticky-v46, verze v.33.

NOVÉ VE v32
- Vedle nadpisu „Anglické kartičky“ nahoře je vidět číslo aktuální verze (v.32), aby bylo hned jasné, kterou verzi telefon načetl.
  Při každém vydání se číslo mění v index.html (span id="appVer") a CACHE_VERSION v sw.js.
- sw.js: CACHE_VERSION karticky-v45.

NOVÉ VE v31
- Kvíz, Vstupní test a Diktát: karta se vždy vejde nad spodní lištu a obsah se posouvá uvnitř karty.
  Tlačítko dole (Další / Zkontrolovat) zůstává pevně na spodním okraji karty a nezakrývá text odpovědi.
- sw.js: CACHE_VERSION karticky-v44.

NOVÉ VE v30
- Cvičení (Kvíz, Slovník, Slovesa, Pokrok, Rozhovory, Diktát, Moje chyby, Poslech, Vstupní test) už nemají tlačítko „← Zpět“
  ani horní pruh; zavírají se klepnutím na ikonu ve spodní liště. Víc místa pro obsah.
- Výška spodní lišty se sleduje průběžně, takže obsah cvičení už nezajíždí pod lištu (iPhone s různým spodním okrajem).
- Tlačítka dole (Další, Zkontrolovat) už nemají dvojí spodní okraj.
- Lekce sloves: skryté „Zpět ke kartičkám“, dole rezerva pro poslední řádek.
- sw.js: CACHE_VERSION karticky-v43.

NOVÉ VE v29
- Spodní lišta (Dnes, Kartičky, Kvíz, Slovník, Slovesa, Pokrok) zůstává vidět i ve všech cvičeních.
  Klepnutím na ikonu se aktuální cvičení zavře a otevře se vybraná obrazovka. Tlačítka „← Zpět“ zatím zůstávají.
- Když je na telefonu vysunutá klávesnice, lišta se skryje, aby nepřekrývala pole pro psaní.
- sw.js: CACHE_VERSION karticky-v42.

NOVÉ VE v28
- iPhone: pole formulářů mají písmo 16 px (aplikace i lekce sloves) a je vypnuté přiblížení dvojklepnutím –
  Safari už stránku při klepnutí na výběr nepřiblíží a nerozjede do stran.
- Kartičky Česky → Anglicky: po otevření kartiček a po každé kartičce bliká kurzor v poli pro odpověď.
  První Enter zkontroluje odpověď (přesně správná se uloží jako Umím), druhý Enter přepne na další kartičku.
- Kvíz dne, Slovník, Pokrok, Rozhovory, Diktát, Moje chyby, Poslech a Vstupní test: zelený pruh nahradilo
  malé tlačítko „← Zpět“ nahoře (jako u sloves) – víc místa pro obsah. U Rozhovorů zůstává vedle tlačítka název rozhovoru.
- sw.js: CACHE_VERSION karticky-v41.

NOVÉ VE v27
- Kvíz, Diktát a Rozhovory: tlačítko Další / Zkontrolovat / Další replika je vždy vidět dole – už není schované pod okrajem.
- Záhlaví těchto obrazovek je na telefonu v jednom řádku (nadpis vlevo, tlačítko Zpět vpravo) – víc místa pro otázku.

VE v26
- iPhone: stránka se už nedá posunout do strany – Kvíz, Rozhovory, spodní lišta ani karty se neuseknou vpravo
  (projevovalo se hlavně při zvětšení stránky v Safari přes aA).
- Dnešní plán: u hotové položky je jen zaškrtnutí (dřív se ikona kreslila přes zaškrtnutí).

VE v25
- Po přihlášení se aplikace vrátí na obrazovku Dnes (dřív zůstala v Nastavení).

VE v24 (zapomenuté heslo)
- Přihlášení: odkaz „Zapomněl/a jsem heslo“. Napiš e-mail účtu a klepni na něj – přijde e-mail s odkazem.
  Odkaz otevře aplikaci s oknem „Nové heslo“; po uložení jsi přihlášený/á i s celým postupem.
- Po přihlášení: tlačítko „Změnit heslo“ (Nastavení → Synchronizace).

JEDNOU NASTAVIT V SUPABASE (asi 2 minuty) – bez toho odkaz z e-mailu nepovede do aplikace
1) Authentication → URL Configuration
   - Site URL: adresa aplikace na GitHubu, např. https://mecmirek.github.io/nazev-repozitare/
   - Redirect URLs → Add URL: tutéž adresu a ještě s hvězdičkou na konci, např.
     https://mecmirek.github.io/nazev-repozitare/**
   (Přesnou adresu zkopíruj z adresního řádku Safari, když máš aplikaci otevřenou.)
2) Doporučeno: Authentication → Sign In / Providers → Email → zapnout „Confirm email“.
   Nový účet se aktivuje až po kliknutí na potvrzovací e-mail – víš tak, že e-mail je správně a obnova hesla bude fungovat.
3) Volitelně česky: Authentication → Email Templates → Reset Password
   Předmět: Obnovení hesla – Anglické kartičky
   Text:
   <h2>Obnovení hesla</h2>
   <p>Někdo (nejspíš ty) požádal o nové heslo k účtu v aplikaci Anglické kartičky.</p>
   <p><a href="{{ .ConfirmationURL }}">Nastavit nové heslo</a></p>
   <p>Pokud jsi o nic nežádal/a, tento e-mail ignoruj – heslo zůstane stejné.</p>
4) Bezplatný Supabase pošle jen několik e-mailů za hodinu – pro rodinu stačí.

ZÁCHRANA, KDYŽ E-MAIL NEFUNGUJE
- Soubor supabase_zachrana_hesla.sql: přepiš v něm e-mail a nové heslo a spusť v SQL Editoru.
  Postup v aplikaci zůstane zachovaný.

VE v23
- Jméno, oslovení a osobní nastavení (vzhled, rod, překlad vět, poslech) patří k účtu. Po odhlášení se úvodní
  stránka zobrazí prázdná („Dobrý den!“). Dosavadní jméno v zařízení se při prvním přihlášení přesune k účtu.
- Oprava: synchronizace, která doběhla až po odhlášení, mohla zapsat postup účtu do režimu bez přihlášení.
  Teď se vše ukládá vždy k tomu, komu data patří.
- Nové tlačítko „Odhlásit a smazat data z tohoto zařízení“ (Nastavení → Synchronizace): odešle poslední změny,
  odhlásí a smaže z telefonu/Macu postup, jméno i nastavení. Účet v Supabase zůstane a po přihlášení se stáhne.
- Supabase: beze změny.

VE v22
- Slovesa, cvičení Tři tvary: po klepnutí na 🎤 mikrofon poslouchá nepřetržitě, dokud neřekneš všechny
  tři tvary – mezi nimi můžeš udělat pauzu (go … went … gone). Po třetím tvaru (nebo po 3 s ticha) se sám zastaví;
  dřív můžeš klepnout na Zastavit. Už není potřeba spouštět mikrofon pro každý tvar zvlášť – druhé spuštění
  iPhone často nerozpoznal („Nic jsem nerozpoznal, čas vypršel“).
- Mezi dvěma poslechy počká iPhone 2 s, aby se mikrofon stihl uvolnit.

VE v21
- Diktát: tlačítko 🐢 Pomalu čte výrazně pomaleji (rychlost 0,4) a na iPhonu už nevynechá.
- Všechna tlačítka poslechu: oprava chyby Safari na iPhonu, kdy se po přerušení předchozí řeči nové slovo nepřečetlo.
- Výslovnost (IPA): prověřeno všech 1 000 slov; opraveno mountain /ˈmaʊntɪn/, emergency /ɪˈmɜːdʒənsi/,
  direction /daɪˈrekʃn/ – ve slovech i ve vzorových větách. Ve větách „I give him a book“ a „He has his own
  business“ opraveno /ɪm/ → /hɪm/ a /ɪz/ → /hɪz/ (bez h jen v rychlé řeči).
- Supabase: beze změny.

VE v20 (Nastavení ⚙ → Vzhled, hlas a překlad vět)
- Přehledný výběr anglického hlasu: filtr Britské / Americké / Všechny, u každého hlasu popis
  (např. „Daniel – britský · mužský“), štítek vylepšený / prémiový a tlačítko ▶ pro ukázku.
  Nejlepší hlasy jsou nahoře, robotické hlasy se nenabízejí.
- Druhý hlas v Rozhovorech: druhá postava mluví jiným hlasem (automaticky opačné pohlaví, nebo si ho vybereš).
- Český hlas pro Poslech bez rukou (např. Zuzana vylepšená).
- Střídání hlasů v Poslechu a Diktátu – každé slovo namluví jiný hlas.
- Návod, jak si do iPhonu a Macu stáhnout přirozenější (vylepšené / prémiové) hlasy.

VE v19
- Nový vzhled obrazovky Dnes: kroužek dnešního cíle a dny v řadě, tlačítko ▶ Pokračovat, Dnešní plán
  (zvýrazněný řádek „teď“ ukazuje, co je na řadě), dlaždice Rozhovory / Moje chyby / Poslech / Diktát a dole týden.
  Volné místo se rozdělí mezi bloky; na současných iPhonech se vše vejde bez posouvání.
- Kartička: význam nahoře, tlačítka Umím / Neumím vždy dole pod palcem; karta sahá až ke spodní liště.
- Diktát (dlaždice Diktát): aplikace přečte anglické slovo, ty ho napíšeš. Přehrát znovu, 🐢 pomalu,
  volitelně český význam (pomůže u slov, která zní stejně). Po kontrole ukáže správný zápis s červeně
  označenými písmeny, výslovnost a vzorovou větu. Chybná slova jdou do Mých chyb; na konci „Znovu chybná slova“.
- Vstupní test je na Dnes jen první den, potom v Nastavení.

VE v18
- Obrazovka Kartičky se vejde na displej bez posouvání: výška kartičky se přizpůsobí telefonu, tlačítka
  ← Zpět / ↺ Znovu / Další → jsou v jednom řádku nad spodní lištou. Delší zadní strana se posouvá uvnitř kartičky.
- Obrazovka Dnes je zhuštěná a vejde se na všechny současné iPhony bez posouvání.
- Celý název v záhlaví se vejde i na menší telefony.

VE v17
- Úvodní stránka je jen „Dnes“: velké tlačítko ▶ Pokračovat (samo vybere další krok: nová slova → opakování →
  slovesa → kvíz dne → moje chyby → poslech) a pod ním dlaždice.
- Kartičky mají vlastní obrazovku (Kartičky dole). Lekce, směr a režim jsou schované v jednom řádku nahoře – klepni na „⚙ změnit“.
- Nastavení (⚙ vpravo nahoře): jméno a oslovení, počet nových slov, přihlášení a synchronizace, vzhled, hlas, záloha.
  Odznak ☁ vedle ukazuje stav synchronizace (✓ v pořádku, ! problém, „Přihlásit“ když nejsi přihlášená).
- Gesto zpět na iPhonu vrátí z Kartiček nebo Nastavení na Dnes.
- Oprava: kartička se v Safari na iPhonu už nezobrazuje zrcadlově a strany se nepřekrývají.

VE v16
- Hláška „Rozpoznávání řeči není povoleno“: iPhone někdy odmítne mikrofon spuštěný se zpožděním.
  Aplikace si to zapamatuje a při dalším klepnutí na 🎤 spustí mikrofon hned. Když to nepomůže,
  ukáže přesný postup nastavení iPhonu (diktování, Siri, mikrofon pro web v Safari).

VE v15
- Tři tvary hlasem: Safari na iPhonu často napíše slovo, které zní stejně (want/when místo went, gun místo gone,
  sore místo saw, 8 místo ate). Aplikace to teď pozná podle zvuku a opraví na správný tvar; pod polem napíše,
  co upravila. Skutečné chyby (goed, teached, came místo come, tvar jiného slovesa) se neopravují.
- Totéž platí pro jedno slovo ve cvičeních C a D.
- SUPABASE: pokud se v aplikaci objevuje „permission denied for table user_state“, spusť v SQL Editoru
  konec souboru supabase_verb_practice_answers.sql (tři řádky GRANT).

Z PŘEDCHOZÍ VERZE v14 (Moje chyby, opakování sloves, Poslech bez rukou)

CO NAHRÁT NA GITHUB (do repozitáře, ze kterého běží GitHub Pages)
- index.html  – celá aplikace (kartičky, lekce sloves, rozhovory, slovník, pokrok); nahraď původní soubor
- sw.js       – offline režim; nahraď původní soubor. Nahrávej ho vždy spolu s index.html,
                jinak aplikace na iPhonu přestane fungovat bez internetu.
- Oba soubory patří do stejné složky jako dosud (vedle sebe). Po nahrání (Commit changes) trvá GitHub Pages
  obvykle 1–2 minuty, než se nová verze objeví.

SUPABASE
- Pokud jsi už spustila SQL z verze v13 (tabulka user_state), není potřeba nic dělat.
- Pokud ne: Supabase → SQL Editor → New query, vlož celý obsah souboru supabase_verb_practice_answers.sql a klikni Run.
  Skript je bezpečné spustit opakovaně.

CO JE NOVÉ VE v14
- Moje chyby (nová dlaždice na obrazovce Dnes): sbírají se sem chybná slovíčka z kvízu, chybně doplněná slova
  a odpovědi z rozhovorů a slovesa, ve kterých ses spletla. Tlačítka „Procvičit slovíčka a rozhovory“
  a „Procvičit slovesa“. Chyba zmizí po 2 správných odpovědích za sebou, nebo ji smažeš křížkem.
- Slovesa v chytrém opakování (dlaždice Slovesa): každé sloveso, na které odpovíš, dostane plán opakování
  jako slovíčka (chyba → za 10 minut, správně → za 1, 3, 7, 14, 30 dní). Dlaždice ukazuje, kolik sloves je na řadě,
  a otevře je rovnou ve cvičení Tři tvary.
- Poslech bez rukou (tlačítko 🎧 pod dlaždicemi): anglicky → česky, česky → anglicky nebo střídavě.
  Pauzu na rozmyšlenou nastavíš tlačítky − / + (1–15 s), stejně tak mezeru před dalším slovem.
  Volitelně přečte i vzorovou větu a její český překlad. Výběr: dnešní slova, slova na řadě, lekce,
  Moje chyby, oblíbená, naučená. Displej zůstane zapnutý; při zamčení telefonu se poslech zastaví.
  Pro češtinu je potřeba český hlas: iPhone/Mac → Nastavení → Zpřístupnění → Předčítaný obsah → Hlasy → Čeština.
- Chyby, opakování sloves i nastavení poslechu se synchronizují mezi MacBookem a iPhonem.

TESTUJ NEJDŘÍV NA MACU A IPHONU; PŮVODNÍ ZÁLOHU ZATÍM NENAHRAZUJ.


POZOR (verze pro e-mail): soubor sw.js.txt před nahráním na GitHub přejmenuj na sw.js (Gmail blokuje přílohy .js).
