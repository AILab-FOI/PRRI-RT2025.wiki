# Sažetak 
Ovaj dokument predstavlja Game Design Document (GDD) za Galaxy’s Doom, retro-futurističku FPS igru s implementiranim RayTracing algoritmom za realistične svjetlosne efekte. Igra je inspirirana klasičnim naslovima poput Doom (1993. godina) i tematikom iz knjige The Hitchhiker’s Guide to the Galaxy, kombinirajući humor, znanstvenu fantastiku i dinamičnu akciju.
U igri preuzimate ulogu Arthura Denta, nespretnog putnika kroz svemir koji se suočava s birokratskim tiranima, Vogonima, i njihovim bizarnim podanicima na brodu Beskonačna Beznađe. Igra koristi prikaz iz prvog lica, različite vrste oružja i neprijatelja te interaktivne elemente i zagonetke povezane s tematikom igre. Razvijena u Pythonu s Pygame okvirom, igra donosi spoj moderne realistične 3D estetike i modernih svjetlosnih efekata.
GDD dokument detaljno razrađuje mehanike igre, vizualni i zvučni dizajn, tehničke specifikacije, kao i plan razvoja i strategiju monetizacije. Cilj igre je ponuditi dinamičan FPS gameplay uz naglašeni humor i apsurd, ostajući vjeran izvornom materijalu.

**Ključne riječi:** FPS; RayTracing; Python; Pygame; space age; znanstvena fantastika; The Hitchhiker’s Guide to the Galaxy; retro-futurizam; birokracija; humor. 

# 1.Uvod 
## 1.1 Koncept igre 
**Galaxy’s Doom** je **retro-futuristička FPS igra** s implementacijom **RayTracing tehnologije** , razvijena u **Pythonu i Pygameu**. Inspirirana je klasičnim pucačinama iz 90-ih poput **Dooma (1993. godina)** , ali s dodatkom znanstveno-fantastične satire iz **The Hitchhiker’s Guide to the Galaxy.**

Igra prati **Arthura Denta**, nesretnog putnika kroz svemir, koji se nađe zarobljen na brodu **Beskonačna Beznađe** , gdje se mora boriti protiv **Vogona** , birokratskih tirana, i njihovih apsurdnih stvorenja. Kroz niz akcijskih razina, igrači će koristiti **različita oružja** , rješavati **zagonetke inspirirane administrativnim procedurama** i istraživati svijet u prvom licu, dok uživaju u **apsurdnom humoru** i kaotičnoj atmosferi.

## 1.2 Jedinstvenost 
Ono što Galaxy’s Doom čini posebnom je **kombinacija klasične FPS mehanike, RayTracing osvjetljenja i humoristične SF priče.** <br>
•	**RayTracing u retro stilu** – Igra koristi realističnu 3D estetiku, osvjetljenje je napredno i realističko, donoseći novi vizualni doživljaj u klasični FPS format.<br>
•	**Apsurdni humor** – Inspiriran djelima Douglasa Adamsa, igra nudi satiričan pogled na birokraciju, s neprijateljima poput droida računovođa i Vogonskih administrativnih zapisa koji eksplodiraju u lice.<br>
•	**Interaktivne zagonetke** – Osim borbe, igrači će se morati snalaziti kroz administrativne prepreke, poput popunjavanja formulara za otvaranje vrata ili borbe s AI recepcionerima.<br>
•	**Stilizirana space-age estetika** – Vizuali kombiniraju neonske boje, reflektivne metalne površine i retro futurizam kako bi stvorili jedinstvenu atmosferu.<br>

## 1.3 Ciljana publika 
Igra je dizajnirana za: <br>
•	**Ljubitelje klasičnih FPS igara** – Igrači koji uživaju u brzom, old-school napucavanju pronaći će poznate mehanike uz novi vizualni štih. <br>
•	**Obožavatelje znanstvene fantastike i satire** – Fanovi The Hitchhiker’s Guide to the Galaxy, Futurame i Terryja Pratchetta cijenit će humor i tematske reference.<br>
•	**Programere i entuzijaste RayTracing tehnologije** – Igra nudi zanimljivu implementaciju RayTracing efekata u retro vizualnom okruženju, što je rijetkost među indie FPS naslovima.<br>
•	**Casual i hardcore igrače** – Igra omogućuje prilagodbu težine, od jednostavnog istraživanja do izazovnih borbi protiv Vogonske administracije.<br>

# 2. Igranje 
## 2.1 Osnovne mehanike 
Ovaj odjeljak opisuje temeljne interakcije i sustave koji čine srž igranja iz perspektive prvog lica.
1. Kretanje:
Igrač kontrolira kretanje u  prostoru (renderiranom pomoću RayTracinga) iz perspektive prvog lica koristeći tipke W, A, S, D.
* W: Kretanje naprijed.
* S: Kretanje nazad.
* A: Kretanje ulijevo.
* D: Kretanje udesno.

2. Kontrola pogleda: 
Pogled igrača kontrolira se pomicanjem miša. Horizontalno pomicanje miša mijenja orijentaciju kamere (pogleda) lika. Vertikalno pomicanje ne postoji.
3. Pucanje:
Igrač puca iz trenutno opremljenog oružja pritiskom na lijevu tipku miša.
Smjer pucnja određen je trenutnom orijentacijom kamere (pogleda igrača).
Različita oružja imat će različite karakteristike (brzina paljbe, oštećenje, tip projektila, potrošnja streljiva, animacije prvog lica, "space age" dizajn). Dodatna oružja bi mogla uključivati sačmaricu, snajper, lanser projektila i druga tematski prikladna oružja.
Igrač će također u svakom trenutku zati koliki broj neprijatelja se nalazi na razini, u donjem desnom kutu će mu biti prikazan brojač neprijatelja koji će se smanjivati svaki puta kada je neprijatelj poražen. 

4. Izmicanje (Dash):
Pritiskom na tipku Space igrač izvodi brzi kratki trzaj (dash) u smjeru u kojem se trenutno kreće.
Dash ima kratki period hlađenja (cooldown).

5. Interakcija s okolinom (Interaction):
Igrač interagira s označenim elementima gledanjem u njih i pritiskom na tipku E (ili drugu odabranu tipku). Ovo se koristi za razgovor, aktiviranje mehanizama za rješavanje puzzli, otvaranje vrata i druge interakcije

## 2.2 Progresija igre 
Kako se napreduje kroz igru (nivoi, priča, itd.).

### Uvodni Nivo (Trippy Start):

Prvi nivo igre počinje s dezorijentirajućim vizualnim efektima, uključujući nagle promjene FOV-a i izobličenja okoline.
Kontrole kretanja i/ili nišanjenja mogu biti privremeno invertirane.
Cilj ovog kratkog uvoda je uvesti igrača u situaciju buđenja na brodu i primanje prvih uputa. Vizualni efekti i kontrole se normaliziraju na drugom nivou.

### Nivoi (Levels):
Igra se odvija kroz četiri glavna nivoa smještena unutar svemirskog broda.

* Level 1: Labirint s crvenim svjetlima. 
 Neprijatelji: Mutirani štakori i klonovi posade. 
 Cilj: Doći do mosta broda.

* Level 2: Labirint s plavim svjetlima. 
 Neprijatelji: Droidi računovođe i mutirani jazavci. 
 Cilj: Doći do mosta broda.

* Level 3: Labirint sa žutim svjetlima. 
 Neprijatelji: Umorni madraci i fanatični toasteri. 
 Cilj: Doći do mosta broda.

* Level 3 (ekstenzija): Labirint s bijelim svjetlima.
  Neprijatelji: Veliki paraziti. 
 Cilj: Doći do mosta broda.

* Level 4: Područje koje vodi do komandnog mosta s zelenim svjetlima. 
 Neprijatelj: Vogon (Big Boss). 
 Cilj: Poraziti Vogona.

Priča (Story):
Priča se odvija kroz dijaloge s Marvinom (prijateljskim robotom) koji vodi Arthura kroz brod i daje mu upute.
Napredak kroz nivoe prati narativ o spašavanju broda i oslobađanju posade od Vogona i preuzimatelja.
Na kraju igre, nakon poraza Vogona, Arthur je proglašen kapetanom broda, što ga iznenađuje, a završava s njegovom karakterističnom željom za čajem.

Mini-Boss: Moguće je uvesti mini-boss borbe prije susreta s glavnim bossom na kraju svakog seta nivoa (odluka ovisi o dizajnu svakog nivoa).

Puzzle: Na nivoima će biti implementirane zagonetke koje je potrebno riješiti za napredak, često povezane sa "space age" tehnologijom broda. Jedna od tih zagonetki bit će potrebna za otvaranje vrata na nekom od nivoa.
Otključavanje nove puške: Nova oružja bit će dostupna igraču kroz istraživanje nivoa, kao nagrade za rješavanje zagonetki ili nakon poraza određenih neprijatelja

## 2.3 Izazovi i nagrade
Vrste izazova i nagrada za igrača. 

Izazovi:
* Borba protiv raznovrsnih neprijatelja: Suočavanje s mutiranim štakorima, klonovima posade, droidima računovođama, mutiranim jazavcima, umornim madracima, fanatičnim tosterima i velikim parazitima, svaki sa svojim jedinstvenim napadima i ponašanjem.

* Rješavanje zagonetki: Korištenje logike i interakcija s okolinom za prevladavanje prepreka i otvaranje prolaza.

* Snalaženje u labirintskom okruženju: Navigacija kroz isprepletene prostorije svemirskog broda.

* Borba protiv bossa (Vogon) i eventualnih mini-bossova: Suočavanje s moćnijim neprijateljima koji zahtijevaju strateško korištenje oružja i izmicanja.

* Uvodni nivo s dezorijentirajućim efektima i invertnim kontrolama: Prevladavanje početne zbunjenosti.

Nagrade:
* Napredak u priči i otključavanje novih nivoa: Uspješno prolazak kroz nivoe i interakcija s Marvinom vode do napretka u narativu i otključavaju pristup novim dijelovima broda.

* Pristup novim oružjima: Pronalaženje ili dobivanje dodatnih oružja s različitim funkcijama.

* Power-upovi: Pronalaženje privremenih poboljšanja kao što su regeneracija zdravlja, dvostruka šteta (na 5-10 sekundi) i neranjivost (na kraće vrijeme).

* Završetak priče: Uspješno spašavanje broda i oslobađanje posade.

Dodatne mogućnosti (ako se implementiraju):
Endless Mode: Ako se implementira, nagrade bi uključivale bilježenje rezultata na semaforu (scoreboard) na temelju vremena preživljavanja i broja uništenih neprijatelja. Tijekom endless moda, mogla bi postojati postupna regeneracija zdravlja kako bi se produžilo preživljavanje.
 
## 2.4 Sučelje i korisničko iskustvo 
Pregled sučelja i shema upravljanja. 
Sučelje (HUD - Heads-Up Display):
* Health bar: Grafički prikaz Arthurovog trenutnog zdravlja.
* Prikaz trenutno odabranog oružja: Ikona ili tekstualni naziv trenutno aktivnog oružja.
* Crosshair (Nišan): Statički nišan u središtu ekrana za ciljanje. (ukoliko se odlučimo za ovo i da li se paše uz dizajn) 
* Interakcijski prompt: Tekstualna poruka (npr., "Pritisnite E za interakciju") kada je igrač u blizini interaktivnog objekta.
* Tekstualni prozor za dijaloge: Prozor u kojem se prikazuje tekst dijaloga s Marvinom.
* Indikator cooldown-a za Dash: Vizualni prikaz spremnosti mogućnosti izmicanja.
* Dodatno za Endless Mode (ako postoji): Timer i prikaz trenutnog rezultata.
* Prikaz power-upova: Ikone ili tekstualne oznake aktivnih power-upova i preostalog trajanja.

Shema upravljanja (Control Scheme - Prvo lice):
* Kretanje: WASD tipke.
* Pogled/Ciljanje: Pomicanje miša (horizontalno).
* Pucanje: Lijeva tipka miša.
* Izmicanje (Dash): Tipka Space.
* Interakcija: Tipka E.
* Pauza/Izbornik: Tipka Escape (Esc).

Korisničko iskustvo (UX):
* Intuitivne kontrole prvog lica.
* Jasne vizualne i audio povratne informacije o svim radnjama i događajima.
* Responsivnost i fluidnost igre.
* Čitljiv i pregledan HUD.
* Komuniciranje trajanja i efekata power-upova.

# 3. Priča i okruženje 
## 3.1 Narativ 
Narativ za početak:
Arthur Dent se budi na hladnom metalnom podu svemirskog broda. Vid mu je mutan a glava mu pulsira. Ne sjeća se ničeg te jedina stvar o kojoj može razmišljati je koliko mu se pije čaj. 
Iznad njega stoji Marvin, depresivan robot, gledajući ga sa svojim zelenim očima punim besmisla. 

„Ah…., bok.“ Promrmlja Marvin. „Čestitam, posljednji sin član posade ovog svemirskog broda, u napadu protiv Vogona su svi zatočeni osim tebe, nažalost.“ Arthur se trgne i samo ga zbunjeno pogleda. 

Arthur:„Molim? Što? Gdje… Što se događa?

Marvin: „Ono što se događa je tvoj najgori dan dosad. A vjeruj mi, bit će ih još gorih. Mutanti i klonovi su preuzeli brod. Da bi spasio posadu, moraš se probiti do mosta broda.“ Marvin uzdahne. „Ali iskreno, nemam pojma zašto bi se uopće trudio. Vjerojatno ćeš umrijeti u prvih pet minuta. Ili još gore – preživjeti.“

Arthur uzdahne i protrlja lice rukama. „Joj, muko moja, a baš mi se pije čaj.“

Marvin uzdahne još jednom, kao da mu je fizički bolno odgovarati.
Marvin kimne. „Da, da, razumijem. Pijenje čaja je važno. No, nažalost, brod je u kaosu, posada je nestala, a ti ćeš se vjerojatno suočiti s krajem svog bijednog postojanja. Ali, hej, možda negdje usput nađeš malo čaja. Ako ne umreš prije toga.“

Arthur: „Pa hvala ti, Marvine. Puna si podrška.“

„Podrška?“ Marvinove oči bljesnu slabim plavim svjetlom. „Oh, vjeruj mi, kad bih imao programsku opciju da te utješim, sada bih je koristio. Ali s obzirom na tvoje trenutno stanje, izračunao sam da su tvoje šanse za uspjeh 0,0037%. Dakle… sretno, pretpostavljam.“
Arthur uzdahne duboko i ode prema oružju koje se nalazi na stolu. Dok Marvin tiho mrmlja: „Oh, kako se veselim gledati kako propadaš…“


Narativ za kraj: 
Brod je tih i ekrani trepere. Arthur stoji na mostu broda, iscrpljen i pun prašine i osušene krvi, dok kraj njega stoji Marvin gledajući ga pogledom čiste ravnodušnosti.

Pa, čestitam.“ promrmlja Marvin. „Obranio si brod, oslobodio posadu i spriječio totalnu katastrofu. Uspjeh je, naravno, potpuno besmislen jer će nas svemir kad-tad sve progutati u crnu rupu, ali eto… barem možeš uživati u svom trenutku.“

Arthur uzdahne, previše umoran da bi se sada svađao s robotom. Oči mu kliznu prema ekranu na kojem titra poruka: „IDENTIFIKACIJA POTVRĐENA: VI STE SLUŽBENI KAPETAN SVEMIRSKOG BRODA BESMISLENO BEZNAĐE.“

Arthur se ukoči. „Kapetan? Ja? To nije moguće.“

Marvin se napokon uspravi i slegne metalnim ramenima. „Oh, ali jest. Ti si kapetan. Oduvijek si bio. Samo… nisi znao.“

Arthur polako okrene glavu prema njemu. „Molim? Kako to misliš?“

Marvin: „Tako kako sam i rekao, bio si kapetan svojeg broda od početka i borio si se protiv Vogona da bi spriječio izradu Hyper Bypassa“

Arthur trepne. „Što?! Čekaj, ti si od početka znao?!“

Marvin kimne. „Naravno. Moji sustavi su odmah prepoznali tvoju identifikaciju. Ali, iskreno… pomisao da ti odmah kažem činila mi se toliko mučnom da jednostavno nisam mogao“

Arthur otvori usta, zatim ih zatvori, a onda samo stisne šake. „Znači, sve ovo vrijeme… Mogao si mi reći da sam kapetan? Onda bih imao pristup komandama! Mogli smo riješiti stvari puno brže! I… i…“

U tom trenutku, iz dubina broda polako se pojavljuje njegova posada, iscrpljena i zbunjena, ali živa. Jedan od časnika pogleda Arthura s očekivanjem u očima. „Kapetane… što sada?“

Arthur pogleda prema njima. Duboko udahne, razmisli na trenutak i slegne ramenima. „Mislim da nam je prva naredba… pronaći čaj.“
Marvin uzdahne. „Oh, divno. Još jedna avantura osuđena na propast.“

## 3.2 Postavke svijeta 
Svijet igre je svemirski brod "Beskonačna Beznađe", koji je u kaotičnom stanju nakon napada Vogona. Igrač prolazi kroz niz povezanih prostorija-labirinta, gdje svaki nivo ima drugačiju atmosferu i boju osvjetljenja:
* 	Level 1 (crvena svjetla): Mračni, klaustrofobični hodnici. Neprijatelji: mutirani štakori (crvene boje, spremni da ugrizu), klonirani bivši članovi posade (naoružani puškama).
* 	Level 2 (plava svjetla): Hladni, sterilni dijelovi broda. Neprijatelji: droidi računovođe (bacaju papire kao oružje), mutirani jazavci (napadaju u trku spremni na smrtnosni ugriz).
* 	Level 3 (žuta svjetla): Eksperimentalni laboratoriji broda. Neprijatelji: umorni madraci (skaču na igrača), fanatični toasteri (ispaljuju tosteve).
* 	Level 3 (ekstenzija) (bijela svjetla): Medicinski odjel. Neprijatelji: paraziti (pokušavaju zaraziti igrača svojom otrvnom slinom).
* 	Level 4 (zelena svjetla): Zapovjedni most broda, mjesto konačne bitke. Neprijatelj: Vogon (glavni boss).

## 3.3 Likovi 
Arthur Dent (glavni lik igre) – Nesretni, zbunjeni protagonist, koji samo želi popiti čaj, ali umjesto toga mora spašavati svemirski brod.

Marvin (NPC asistent) – Depresivni, sarkastični robot, koji istovremeno pomaže i obeshrabruje igrača.

Vogon – Glavni antagonist, okrutan birokrat koji želi uništiti brod radi postavljanja svemirskog hyper-bypassa.

Neprijatelji – Mutirani štakori, klonovi bivše posade, droidi računovođe, mutirani jazavci, madraci, toasteri, paraziti.



# 4. Vizuali 
## 4.1 Vizualni stil 
Igra koristi retro-futuristički vizualni stil inspiriran klasičnim FPS igrama poput Doom (1993) i Wolfenstein 3D, ali s modernim RayTracing efektima koji donose dinamično osvjetljenje i refleksije. Stil oblikovanja prati estetiku "space age" dizajna – sjajne metalne površine, zaobljeni rubovi, neon-svjetla i visoki kontrasti između hladnih i toplih tonova.

Inspiracija:
* The Hitchhiker’s Guide to the Galaxy – humoristični i apsurdni SF elementi.
* Doom (1993) – jednostavni modeli likova, mračne atmosfere.
* Blade Runner (1982) & 2001: A Space Odyssey (1968) – snažan naglasak na neon-rasvjetu i reflektivne površine.
* RayTracing efekti – realistični odsjaji na metalnim površinama, dinamična sjena koja se prilagođava izvorima svjetla, svemirski odsjaji.

## 4.2 Dizajn likova 
**Arthur Dent (Protagonist)**
* Oprema: Tipični svemirski skafander, ali s kućnim ogrtačem i papučama – vizualni humoristični detalj koji aludira na njegovu zbunjenost.
* Animacije: Trčanje izgleda nespretno, dok mu oružje lagano poskakuje u ruci.
* Inspiracija: Klasični anti-junaci, kombinacija nespretnog izgleda i ozbiljnih situacija.

**Marvin (Depresivni robot)**
* Izgled: Sjajna metalna bijela glava s velikim digitalnim zelenim očima koje uvijek izražavaju tugu. Tijelo je humanoidno, ali pomalo nespretno, kao da je stalno spreman pasti.
* Animacije: Kreće se sporo, povremeno spušta ramena u znak umora.
* Inspiracija: Kombinacija robota C-3PO i Wall-E-ja, ali s mračnim smislom za humor.

**Vogon (Glavni antagonist)**
* Izgled: Velika, nezgrapna humanoidna figura s masivnim tijelom. Ima zelenkastu kožu, ružne naborane usne i uvijek nosi birokratski kostim.
* Animacije: Sporo se kreće, ali izvodi snažne napade (gađanje šurikenima).
* Inspiracija: Klasični Vogoni iz knjige, ali s dodatnim mehaničkim implantatima koji povećavaju njegovu moć.

**Neprijatelji**
* Mutirani štakori – Četveronožni stvorovi s velikim crvenim očima, crvenom dlakom, velikim kandžama te zubima spremnima na ugriz .
* Klonirani članovi posade – Izgledaju kao normalni ljudi, ali se ponašaju kao zombiji s beživotnim pogledima.
* Droidi računovođe – Metalni humanoidni roboti s elektroničkim kalkulatorima umjesto glava, bacaju papire koji eksplodiraju.
* Mutirani jazavci – Četveronožni mutanti jazavaca s plavim opasnim očima i velikim zubima koji sadrže smrtonosan otrov.
* Fanatični toasteri – Mali, skakutavi roboti koji izbacuju užarene tostove kao projektile.
* Depresivni madraci - Kolosalna bića od tkanine i tuge bacaju se naprijed poput mrtve težine katapultirane iz sna i drobe sve pred sobom, ostavljajući za sobom trag beznađa i spljoštenih nada.


## 4.3 Dizajn okruženja 
Svemirski brod Beskonačna Beznađe podijeljen je na nekoliko različitih sektora, od kojih svaki ima jedinstveni vizualni identitet.

**1. Hodnici broda (Level 1)**
* Tamni metalni paneli s povremenim crvenim alarmnim svjetlima.
* RayTracing efekti stvaraju duge, jezive sjene.
* Zidovi su puni djelomično nečitljivih birokratskih dokumenata zalijepljenih trakom.

**2. Tehnički odjel (Level 2)**
* Sterilno, hladno-plavo osvjetljenje s reflektirajućim metalnim podovima.
* Oprema i kablovi vise sa zidova, povremeno iskriče.
* Monitori stalno prikazuju besmislene birokratske upute.

**3. Eksperimentalni laboratoriji (Level 3)**
* Zidovi od prozirnih materijala, unutar kojih su nepoznati entiteti u staklenim komorama.
* Osvjetljenje je žuto i povremeno treperi, kao da sustav gubi struju.
* Podovi su ispunjeni tragovima nepoznatih bića.

**4. Medicinski sektor (Level 3 - ekstenzija)**
* Zidovi su čisto bijeli, s povremenim crvenim mrljama koje sugeriraju nesreće.
* Holografske projekcije pacijenata povremeno iskaču iz zidova i "pokušavaju razgovarati".
* Glavni problem su paraziti koji iskaču iz ventilacija.

**5. Zapovjedni most (Level 4 – Boss fight)**
* Masivni panoramski prozori s pogledom na svemir, ali zvijezde povremeno nestaju zbog kvarova u sustavu.
* Dominiraju zeleni tonovi, boje koje se povezuju s Vogonima.
* U centru prostorije nalazi se ogroman ekran na kojem Vogon čita svoju poeziju kao napad na igrača.



# 5. Zvuk i glazba 
Zvuk i glazba u igri imaju ključnu ulogu u stvaranju atmosfere i uranjanju igrača u futuristički svijet. Oni ne samo da poboljšavaju vizualno iskustvo već i oblikuju dojam o okolini, akciji i dinamici igre. Zvukovi oružja i ambijentalni efekti osiguravaju uzbudljivo i imerzivno iskustvo dok glazba dodatno pojačava atmosferu, te prati tempo igre i prilagođava se njenim razinama. Korištenjem pažljivo dizajniranih zvučnih efekata i glazbene podloge koja odgovara intenzitetu i tempu igre, osigurava se da svaki trenutak igranja bude maksimalno uzbudljiv i emotivno dojmljiv.
## 5.1 Zvučni efekti 
Zvučni efekti u igri naglašavaju intenzitet borbe i interakciju s okruženjem. Poseban naglasak stavljen je na zvukove oružja, ambijentalne šumove, zvukove interakcije te neprijatelja. Ključni elementi zvučnih efekata uključuju:

* Zvukovi oružja – svako oružje ima svoj jedinstveni zvuk, uključujući pucanj te ponovno punjenje 

* Ambijentalni zvukovi svemira – tihi odjeci, elektromagnetski valovi i drugi zvukovi koji dodatno stvaraju osjećaj izolacije u svemiru

* Interakcija s neprijateljima – zvukovi koje proizvode neprijatelji, uključujući režanje i viku

* Podizanje i mijenjanje oružja – zvučni signal koji naglašava značajnu promjenu u arsenalu igrača.

Ovi zvukovi su dizajnirani tako da budu što realističniji, ali i da odgovaraju futurističkoj estetici te doživljaju igre.

## 5.2 Glazba
Glazba u igri inspirirana je synthwave žanrom, kombinirajući atmosferične elektronske tonove s brzim i intenzivnim ritmovima. Cilj glazbene podloge je dodatno pojačati osjećaj napetosti i dinamike tijekom igranja. Ključne karakteristike ove vrste glazbe su:

* Elektronski sintisajzeri – stvaraju osjećaj retro-futurizma uz moderan pristup produkciji

* Pulsirajući ritmovi – naglašavaju akcijske sekvence i borbe

* Atmosferični tonovi – dodaju misterioznost i dubinu okruženju

* Dinamična promjena glazbe – glazba se prilagođava situaciji u igri, odnosno razinama, od mirnijih dionica na početnim razinama do ubrzanih ritmova tijekom kasnijih razina.

Synthwave glazba doprinosi imerzivnom doživljaju i usklađena je s vizualnim i tematskim smjerom igre. Cilj je stvoriti prepoznatljivu zvučnu pozadinu koja će igračima ostati u pamćenju te ih dodatno motivirati na igranje.

# 6. Tehnički opis 
## 6.1 Stroj igre
Za razvoj igre koristi se Python programski jezik u kombinaciji s PyGame okvirom, koji omogućava jednostavno upravljanje prikazom, unosom korisnika i zvukom. Budući da se igra temelji na RayTracing tehnici renderiranja, za izračune svjetlosnih efekata koriste se NumPy i Pillow (PIL) biblioteke. Moguće je koristiti PyOpenGL kako bi se postigle dodatne optimizacije u prikazu.

## 6.2 Platforme 
S obzirom na to da se igra temelji na klasičnim FPS naslovima iz ranih 1990-ih, te da koristi 2D RayTracing umjesto punog 3D renderiranja, sustavski zahtjevi su optimizirani kako bi omogućili igranje na što širem spektru uređaja.
* Operacijski sustavi: Windows, Linux, macOS
* Podrška za različite arhitekture: x86_64, ARM64
* Distribucija igre: Izvršna datoteka (EXE, AppImage) i Python skripta

## 6.3 Sistemski zahtjevi
| Komponenta  | Minimalni zahtjevi | Preporučeni zahtjevi |
| ----------- | ------------------ | -------------------- |
| CPU  | Pentium II 233 MHz  | Pentium III 500 MHz|
| RAM  | 64 MB  | 128 MB |
| GPU  | 8 MB grafička kartica s OpenGL podrškom (npr. RIVA TNT, Voodoo 2)  | 16 MB ili jača OpenGL kartica (npr. Voodoo 3, GeForce 256) |
| Pohrana  | 500 MB slobodnog prostora  | 1 GB slobodnog prostora |
| Operacijski sustav  | Windows 95/98/ME/2000, Linux  | Windows 98/2000, Linux |

## 6.4 Arhitektura igre
Igra je modularno organizirana u nekoliko ključnih komponenti:

* **Render Engine (RayTracing)** – Izračunava svjetlosne efekte i prikazuje scenu pomoću RayTracing metode.
* **Game Loop** – Glavni ciklus igre koji obrađuje unos korisnika, kretanje i promjene stanja igre.
* **Entity System** – Upravljanje objektima u igri (igrač, neprijatelji, interaktivni elementi).
* **Physics Engine** – Osnovna simulacija kretanja i sudara (bounding box detekcija).
* **AI sustav** – Jednostavno ponašanje neprijatelja poput patroliranja, napada i izbjegavanja prepreka.
* **Zvuk i glazba** – Upravljanje zvučnim efektima i pozadinskom glazbom.
* **UI/HUD sustav** – Prikaz informacija poput zdravlja, oružja i municije.
 
## 6.5 Mrežna komponenta 
Ova verzija igre neće imati multiplayer, ali će podržavati online distribuciju putem GitHub repozitorija i web stranice igre.

## 6.6 Alati i eksterne biblioteke
Razvoj igre oslanja se na sljedeće alate i programske biblioteke:
* **Python 3.10+** – programski jezik
* **PyGame** – okvir za unos, zvuk i osnovni prikaz
* **NumPy** – matematičke operacije za RayTracing algoritam
* **Pillow (PIL)** – manipulacija slikama
* **PyOpenGL (moguće korištenje)** – dodatne optimizacije renderiranja
* **Git/GitHub** – verzioniranje i pohrana koda
* **Blender/Aseprite** – izrada spriteova i 2D modela

## 6.7 Optimizacija i performanse 
Kako bi se osigurala optimalna izvedba čak i na starijim uređajima, koriste se sljedeće metode optimizacije:
* **Smanjenje rezolucije raycastinga** – RayTracing će raditi u nižoj rezoluciji, a zatim će se rezultat skalirati.
* **Bounding Volume Hierarchy (BVH)** – Algoritam za optimizaciju izračuna svjetlosnih zraka.
* **Double Buffering** – Smanjuje treperenje slike i poboljšava fluidnost prikaza.
* **Precomputed Lighting** – Svjetlosni efekti mogu biti prethodno izračunati za statične objekte radi poboljšanja performansi.

## 6.8 Sigurnost i zaštita podataka 
S obzirom na to da je igra single-player, sigurnosni aspekti nisu ključni, no implementirat će se osnovne mjere:
<br>
**Sigurno spremanje podataka:** Spremljene igre će se pohranjivati u JSON formatu.
<br>
**Provjera integriteta datoteka:** Implementacija jednostavnog hash algoritma kako bi se spriječila neovlaštena izmjena ključnih datoteka.
 

# 7. Plan razvoja 
## 7.1 Ključne točke 
Glavni cilj: Razviti igru prema zadanim specifikacijama u roku od 10 tjedana. <br> 
**Specifični ciljevi:** <br> 
• Razviti funkcionalnu i stabilnu verziju igre. <br>
• Implementirati sve ključne mehanike igre. <br>
• Osigurati kvalitetan dizajn i korisničko iskustvo. <br>
• Pripremiti i objaviti igru na platformi itch.io. <br>
• Dokumentirati razvoj u GitHub repozitoriju. <br>
• Izraditi završnu prezentaciju projekta. <br>

![Gatogram projekta](https://github.com/AILab-FOI/PRRI-RT2025/blob/main/resources/Online%20Gantt%2020250403.png) <br>

| Tjedan (od početka nastave) | Aktivnost                             | Opis |
|----------------------------|--------------------------------------|------|
| 2                          | Planiranje i istraživanje            | Definiranje koncepta igre, raspodjela uloga, tehnička analiza. |
| 3-12                       | Izrada GDD-a                        | Pisanje Game Design Documenta s ključnim detaljima. |
| 3-4                        | Proučavanje prototipa               | Proučavanje dostupnog prototipa i upoznavanje s mehanikama. |
| 4-11                       | Glavna implementacija               | Razrada igrivosti, grafike, zvuka i dodatnih mehanika. |
| 4-11                       | Testiranje i ispravljanje grešaka   | Interno testiranje i optimizacija igre. |
| 5-11                       | Integracija elemenata unutar projekta | Integracija između različitih elemenata projekta (koda, grafike, zvuka). |
| 11                         | Završno testiranje                   | Finalno testiranje, evaluacija konačnog rješenja. |
| 9-12                       | Dokumentacija i priprema za objavu   | Dovršavanje GitHub repozitorija, itch.io stranice i tehničke dokumentacije. |
| 12                         | Prezentacija projekta                | Predstavljanje igre i rezultata rada. |
<br> 

## 7.2 Pregled proračuna 
Gruba procjena budžeta, uključujući softver, hardver i troškove rada.
-u fazi istrazivanja I razrade <br>

## 7.3 Analiza rizika 
| Rizik                                      | Vjerojatnost | Utjecaj | Mjere ublažavanja |
|--------------------------------------------|-------------|---------|--------------------|
| Kašnjenje u razvoju                        | Srednja     | Visok   | Redoviti sastanci, praćenje gantograma. |
| Tehnički problemi                          | Visoka      | Srednji | Dokumentacija i planiranje alternativnih rješenja. |
| Nedostatak resursa                         | Niska       | Visok   | Osiguranje potrebnih alata i materijala unaprijed. |
| Problemi s RayTracing implementacijom      | Srednja     | Visok   | Korištenje postojećih algoritama i konzultacija s ekspertima. |
| Optimizacija performansi                   | Srednja     | Srednji | Testiranje igre na različitim konfiguracijama i optimizacija koda. |
| Nedostatak interesa publike                | Srednja     | Srednji | Fokus na marketinške kampanje i aktivnu komunikaciju s gaming zajednicom. |
| Član tima ne radi ili odustane             | Srednja     | Visok   | Raspodjela zadataka među ostalim članovima tima, osiguravanje fleksibilnosti u timu. |
<br> 

# 8. Marketing i monetizacija 
Uspjeh videoigre ovisit će o dobro osmišljenoj marketinškoj strategiji i učinkovitoj monetizaciji. Kroz ciljani marketing igra će doprijeti do prave publike, dok će fleksibilan model monetizacije omogućiti igračima da podrže daljnji razvoj i poboljšanje videoigre.
## 8.1 Marketinška strategija
Za promociju igre planira se korištenje više kanala kako bi se privukla pažnja indie gaming zajednice i šire publike. Ključni elementi marketinške strategije uključuju:

* Objavljivanje demo verzije na itch.io – omogućavanje igračima da isprobaju igru prije konačnog izlaska, čime se stvara interes i potencijalna baza fanova

* Promocija kroz indie gaming zajednice i Reddit forume – aktivno sudjelovanje u indie gaming zajednicama, dijeljenje napretka razvoja te interakcija s potencijalnim igračima

* Video prikazi razvoja na YouTube/TikTok platformama – redovito objavljivanje sadržaja koji prikazuje napredak u razvoju te gameplay isječke

## 8.2 Strategija monetizacije 
Kako bi se osigurao prihod i podržao daljnji razvoj igre, primijenit će se fleksibilan model monetizacije:

* Besplatna verzija s opcijom donacija – igra će biti dostupna besplatno, ali uz mogućnost dobrovoljnih donacija putem platformi kao što su itch.io i Patreon.

* Moguće buduće DLC nadogradnje – ako igra stekne popularnost, planirat će se dodatni sadržaji poput novih nivoa, oružja ili modova igranja kao opcionalni DLC-ovi.

Ovakav pristup omogućuje da igra privuče široku publiku, dok istovremeno ostavlja mogućnost dodatnog financiranja kroz podršku zajednice i potencijalne nadogradnje bez tjeranja igrača da troši novce ako ne želi.

# 9. Dodaci 
•	Reference: Inspiracija iz Doom (1993), Quake i The Hitchhiker’s Guide to the Galaxy. <br>
•	Izvori i licence:
•	PyGame (open-source)<br>
•	Vizualni resursi iz Creative Commons baze.<br>
•	Besplatni zvučni resursi pod Creative Commons Zero licencom.<br>
•	Rječnik: FPS – First Person Shooter, RayTracing – Algoritam za simulaciju svjetlosnih efekata.<br>
•	Dnevnik promjena: Verzija 1.0 – Početna verzija GDD dokumenta.<br>



