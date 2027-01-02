# Változások

A legfrissebb változat van felül. Letöltés: [Fototerkep.exe](../../releases/latest/download/Fototerkep.exe)

## Mi új a 2.5.1-ben

**Javítás:** ha a nagy nézetben a „Rosszul járt a gép órája?” ablakot Esc-kel zárod be, a nagy nézet nyitva marad. Eddig az is bezárult.

A 2.5.0 újdonsága, hogy egy kép helye megnyitható a Google Térképen és az Utcaképben: a térképen jobb gombbal, a nagy nézetben a nyilas gombostű gombbal.

## Mi új a 2.5.0-ban

**Egy kép helye két kattintással megnyílik a Google Térképen vagy az Utcaképben**, a megszokott böngésződben:
- **Nagy nézetben:** az új, nyilas gombostű gomb felül, vagy az adatlapon a **Megnyitás térképen**.
- **A térképen:** jobb gomb egy képre vagy bármelyik pontra. Billentyűzettel a menü billentyű vagy a Shift+F10.
- **A koordináta másolható is**, így üzenetbe, naptárba vagy útvonaltervezőbe illesztheted.

**Nem kell hozzá fiók, kulcs vagy beállítás.** A Google csak akkor kap meg bármit, ha te kattintasz rá, és akkor is csak azt az egy helyet, a képet nem. Bemutató módban a menü nem érhető el.

## Mi új a 2.4.0-ban

**Kézzel is megadhatod, hol készült egy kép.** Így az üzenetben kapott, szkennelt és régi képek is felkerülnek a térképre:
- **Több képnek egyszerre:** a képek fölött kattints a **Kijelölés** gombra (vagy a képek sarkában a pipára), jelöld ki az egy helyen készülteket, majd **Hely megadása**. Shifttel egész sort, a hónapok melletti **Mind** szóval egész hónapot jelölhetsz ki.
- **Egy képnek:** nagy nézetben a **Hely megadása** gomb vagy a **H** billentyű. A rossz vagy becsült hely is így javítható.
- A helyet kattintással, kereséssel, vagy az időben közeli képek és a legutóbb megadott hely közül választhatod ki. A jelölő húzással pontosítható.
- **Visszavonható**, és később is törölhető: ilyenkor a kép saját helyadata jön vissza, ha van.
- A kézzel megadott helyek külön szűrhetők: Szűrők → Egyéb.

**A képfájljaid ettől sem változnak:** a hely csak ebben a programban látszik. A kép másolatai is megkapják, és átnevezés vagy áthelyezés után is megmarad.

**Biztonságosabb kedvencek:** ha egy képmappát leveszel a listáról, a kedvenc jelölés nem vész el, ha a kép egy másik mappádban is megvan.

## Mi új a 2.3.0-ban

**A program magát frissíti.** Indításkor megnézi, van-e belőle új változat, és ha igen, szól. Letölteni és telepíteni csak a te kérésedre fog:
- Egy kattintás a **Frissítés** gombra: letölti, ellenőrzi és kipróbálja az új változatot, közben nézelődhetsz.
- Megvárja, amíg a feldolgozás végez, és nagy nézet közben sem indul újra. Utána lecseréli az exét, és ugyanott folytatod. Kérheted azt is, hogy csak kilépéskor cserélje.
- Ha az új változat nem indulna el a gépeden, a következő indításkor magától visszaáll az előző.
- Kikapcsolható: Beállítások → Névjegy. Ugyanitt kézzel is kerestetheted a frissítést.

Erre a változatra még kézzel kell átállni: lépj ki a programból, és cseréld le a régi exét. Ha a régi kilépés után is fut, indítsd újra a gépet, és utána cseréld le. A mappák, a kedvencek és a beállítások megmaradnak.

## Mi új a 2.2.0-ban

**Kilépéskor a program tényleg leáll.** Eddig előfordulhatott, hogy az ablak bezárása után a háttérben tovább futott, például egy nem válaszoló meghajtóra várva, és emiatt az exét nem lehetett törölni. Most elmenti a munkáját, és rendszerint egy másodpercen belül véget ér. Ha valami mégis megakad, 45 másodperc után magát állítja le. (Egy hibás meghajtó-illesztőprogram ezt is késleltetheti, azon a Feladatkezelő sem segít.)

**Biztonságosabb adatok** (a program saját adatbázisa; a képeidet eddig sem érintette):
- Betelt lemez vagy zárolt fájl miatt többé nem cseréli régi mentésre a jó adatbázist. A valóban sérültet viszont elsőre helyreállítja.
- Ha ugyanazon a helyen egy másik memóriakártya van, nem keveri össze a kettő képeit.
- Átnevezett mappa után is jó marad a mentett szűrő, és a kedvenc jelölés sem vész el, ha a kép egyik másolatát törlöd.

**Javítások:**
- A fekete-fehér szkennelt TIFF-képek már nem üresek, és nem látszanak negatívban.
- A feldolgozás közben módosított képekről is a friss kép és adat látszik.
- Ha a feldolgozás közben egy tágabb mappát is hozzáadsz, a képek nem látszanak kétszer. A korábban így maradt kettőzéseket az első indítás kitakarítja.
- Egy alvó vagy lassú meghajtó nem tartja fel a többi mappát.
- Gyors gépelésnél az Enter a beírt szöveget keresi, nem az előzőt.
- A diavetítés megvárja, amíg a kép kiélesedik.
- Ha egy kép több helyen is megvan, a látszó példány megkapja a másolatai mellett tárolt helyet, címkét és RAW-párt is.
- Kis ablakban is jól elférnek a panelek, és a „Nagy rács” tényleg nagy.

## Mi új a 2.1.0-ban

- **Utcaszintű térkép.** A részletes térkép mostantól az ingyenes OpenFreeMap szolgáltatásból jön, magyar feliratokkal, világos és sötét változatban. A 2.0.0-ban több gépen csak a beépített, egyszerű térkép látszott. Internet nélkül továbbra is a beépített térkép látszik, a már megnézett részek pedig utcákkal együtt megmaradnak.
- **Szűrés címkékre (kulcsszavakra).** A képekbe írt címkék külön szűrőt kaptak, a pontosvesszővel elválasztottak egyenként. A kereső és a képek adatlapja is ismeri őket. A program az első indításkor egyszer átolvassa a már feldolgozott képek adatait; a bélyegképek megmaradnak.
- **Gépteszt:** a „Beépített előkép” sor a JPEG-képek előképét is számolja, eddig csak a RAW-ét nézte, ezért írt 0%-ot.
- Ha nincs részletes térkép, a program kiírja az okát is.

## Mi változott az 1.0.1 óta

- **Saját ablak.** Nincs parancsablak, böngésző és nyitott port.
- **Új felület** képes jelölőkkel, képráccsal, nagy nézettel, diavetítéssel és bemutató móddal, világos és sötét témában.
- **Szűrők:** mappa, év, időszak, típus, kamera, kedvencek, becsült hely. A szűrő névvel elmenthető.
- **Idővonal:** kijelölhető és évről évre lejátszható.
- **Kereső:** hely (internet nélkül is), mappa, dátum („2019 nyár”), fájlnév, kamera. Ékezet nélkül is talál.
- **Több formátum:** iPhone-os HEIC és AVIF kodek nélkül; CR3, CR2, NEF, ARW, DNG, RAF, ORF, RW2; videók bélyegképpel és lejátszással. Az élő kép és a RAW + JPEG pár egy elem, az azonos másolat egyszer látszik.
- **Becsült hely** a GPS nélküli fényképezőgép képeihez, a telefonnal nagyjából ugyanakkor készült képek alapján, jelölve.
- **Magától frissül.** Az új, törölt, átnevezett és áthelyezett képeket is követi; átnevezés után semmit nem kell újra feldolgoznia.
- **A géphez igazodik:** használat közben a háttérben marad, egyébként kihasználja a gépet.
- **Hibatűrő:** áramszünet, betelt vagy lecsatolt meghajtó, sérült fájl után is folytatja. A Feldolgozás ablak minden fájlról megmondja, mi lett vele.

A program a képeidet **csak olvassa**: nem módosítja, nem nevezi át, nem mozgatja és nem törli őket, és melléjük sem ír.

Az 1.0.1 adatbázisát nem veszi át: az első indításkor újra ki kell választani a képmappákat.
