# Fotótérkép

**Az összes fotód és videód egy térképen, a saját gépeden.** Ingyenes Windows-program, regisztráció és feltöltés nélkül, akár 300 000 képhez.

### [⬇ Letöltés (Fototerkep.exe)](../../releases/latest/download/Fototerkep.exe)

Windows 10 vagy 11, 64 bit · telepíteni nem kell · [mi változott?](VALTOZASOK.md)

![A képek a térképen, mellettük a képrács, alul az idővonal](kepek/fooldal-terkep.webp)

## Mit tud?

- **Megmutatja, hol jártál.** A képek a térképen, hónapok vagy alkalmak szerint mellettük, alattuk lejátszható idővonal.
- **Gyorsan keres:** hely, mappa, dátum („2019 nyár”), fájlnév, kamera, címke. Ékezet nélkül is.
- **Ismeri a gyakori formátumokat:** JPEG, iPhone-os HEIC, a nagy gyártók RAW-képei, videók. Az azonos másolat egyszer látszik.
- **A hely nélküli képekkel is elboldogul:** az időben közeli képekből becsül, és te is megadhatod a helyet.
- **Magától követi a változásokat:** az új, átnevezett és áthelyezett képeket is, és szól, ha új változat jelent meg belőle.

| Minden utazás egyben | Hely megadása kézzel |
|---|---|
| ![Az összes kép Európa térképén](kepek/fooldal-europa.webp) | ![Hat kijelölt kép helyének megadása](kepek/fooldal-hely.webp) |

<sub>A képernyőképeken generált képek láthatók. Térkép: OpenFreeMap © OpenMapTiles, © az OpenStreetMap közreműködői.</sub>

## A képeid biztonságban vannak

- **Az eredeti képekhez nem nyúl.** Csak olvassa őket: nem módosítja, nem nevezi át, nem helyezi át és nem törli, és melléjük sem ír.
- **Semmit nem küld el** rólad vagy a képeidről. Az internet csak a részletes térképhez és a saját frissítéséhez kell. A térképszolgáltató annyit lát, melyik területet nézed éppen.
- **A Google Térkép csak akkor nyílik meg, ha te kattintasz rá**, a böngésződben. Csak azt az egy helyet kapja meg, a képet nem.
- **Csak felhőben lévő képet nem tölt le** a OneDrive-ról vagy a Google Drive-ról.

## Első indítás

1. Töltsd le a [Fototerkep.exe](../../releases/latest/download/Fototerkep.exe) fájlt.
2. Kattints rá duplán.
3. Ha a Windows figyelmeztet, mert az exe nincs aláírva: **További információ → Futtatás mindenképpen**.
4. Válaszd ki a képmappáidat, és kattints az **Indulhat** gombra. A képek folyamatosan érkeznek a térképre, közben már nézelődhetsz.

Az exét teheted bárhová. Asztali és Start menüs parancsikont a **Beállítások → Megjelenés** részben kérhetsz.

## Mindennapi használat

| Mit szeretnél? | Hogyan? |
|---|---|
| „Hol voltunk 2019 nyarán?” | **Ctrl+K**, majd írd be: `2019 nyár`, Enter |
| „Mikor jártunk itt?” | Kattints a képre a térképen, majd jobb oldalt az **Alkalmak** fülre |
| Képek egy területről | **Kör** vagy **Terület** gomb, majd húzd végig az egeret a térképen |
| Nagyban nézni | Kattints a képre. Nyilakkal lapozhatsz, görgővel nagyíthatsz, Esc bezárja |
| Csak néhány mappa vagy év | **Szűrők**. Név alatt el is mentheted |
| Címke (kulcsszó) szerint | **Szűrők → Címkék**. A képekbe írt címkéket mutatja, a pontosvesszővel elválasztottakat külön |
| Megadni, hol készült egy kép | A képek fölött **Kijelölés**, majd **Hely megadása**; egy képnél a nagy nézetben a **H** billentyű. A képfájl nem változik |
| Megnézni a helyet a Google Térképen vagy az Utcaképben | A térképen **jobb gomb** a képre vagy bármelyik pontra; a nagy nézetben a nyilas gombostű gomb. A koordináta itt másolható is |
| Megmutatni valakinek | **Bemutató mód** gomb felül. Az otthonod környéke elrejthető: Beállítások → Megjelenés |
| Megnyitni más programmal, megkeresni a mappában | A nagy nézetben a fenti gombokkal |

Új képekkel nincs teendőd: a program a belső meghajtókat folyamatosan figyeli, a külső és hálózati meghajtókat indításkor és kétóránként ellenőrzi.

## Ha hiányzik egy kép

Kattints felül az állapotjelzőre (**Naprakész**). A **Feldolgozás** ablak minden fájlról megmondja, mi lett vele: térképen van, nincs benne helyadat, sérült, másolat, csak a felhőben van. A számokra kattintva a fájlok listája is megnyílik.

- **Nincs benne helyadat:** üzenetküldőn átküldött és régi képeknél gyakori. A képet a listában és a mappaszűrővel így is megtalálod, és a helyét kézzel is megadhatod (**Szűrők → Egyéb → Nincs helyadat**, majd **Kijelölés**).
- **Csak a felhőben van (OneDrive, Google Drive):** ezekhez a program nem nyúl, mert a megnyitásuk letöltést indítana. Az Intézőben: jobb gomb → **Mindig maradjon meg ezen az eszközön**.
- **Hiányzó kodek:** főleg az iPhone és a Samsung HEVC-videóinál. A program megmutatja, melyik Microsoft-csomag kell.

## Jó tudni

- A program adatai (bélyegképek, kedvencek, szűrők, kézzel megadott helyek) itt vannak: `%LOCALAPPDATA%\FotoTerkep`. A helyük a **Beállítások → Adatok** részben áthelyezhető. 300 000 képhez kb. 3–8 GB kell, a képek részletességétől függően.
- Internet csak a részletes térképhez és a frissítések kereséséhez kell (ingyenes OpenFreeMap szolgáltatás). A már megnézett részek internet nélkül is megmaradnak; máshol egy beépített, egyszerűbb térkép látszik. Minden más internet nélkül is működik.
- A program semmilyen adatot nem küld rólad vagy a képeidről. Ha egy helyet megnyitsz a Google Térképen vagy az Utcaképben, azt a böngésződ nyitja meg, és csak a hely koordinátája kerül a címbe.
- **Frissítés:** a 2.3.0-tól a program indításkor szól, ha van új változat, és egy gombnyomásra lecseréli magát. Letölteni csak a kérésedre fog. Kikapcsolható: **Beállítások → Névjegy**. Kézzel is frissíthetsz: zárd be a programot, és cseréld le az exét. A beállítások, szűrők és kedvencek így is, úgy is megmaradnak.
- **Eltávolítás:** töröld az exét és a fenti adatmappát. A képeidet ez nem érinti.
- A képmappát és az almappáit futás közben is átnevezheted. A képmappa **fölötti** mappát viszont a Windows addig nem engedi átnevezni, amíg a program fut: előbb zárd be. Ha emiatt máshová került a képmappa, a Beállítások → Képmappák részben a **Máshol van** gombbal mutasd meg az új helyét; semmi nem vész el.
- Ha furcsán viselkedik: **Beállítások → Adatok → Napló megnyitása**. A géped sebességét a **Gépteszt** méri meg.

## Hibát találtál?

Írd meg a [hibajelentéseknél](../../issues). Ez az oldal nyilvános: **saját képet, naplót, e-mail-címet vagy mappaneveket ne tegyél bele**, elég leírni, mit csináltál és mi történt.

<sub>**In English:** Fotótérkép shows your photos and videos on a map, entirely on your own Windows PC. It only reads your files and never uploads them. The user interface is in Hungarian.</sub>
