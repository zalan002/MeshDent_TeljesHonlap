# MeshDent teljes honlap

Az ügyfél által elfogadott főoldal az „Összekapcsolva” nyitását és a „Folyamat” görgetésre képváltó részét egyesíti. A nyilvános honlap nem tartalmaz koncepcióválasztót vagy OXO-tartalmat.

- Honlap: https://www.meshdent.hu/
- Teljes DOF Freedom Air landing: https://www.meshdent.hu/FreedomaAir
- Kapcsolat: https://www.meshdent.hu/kapcsolat
- Ugyanez a build a Vercel-címen: https://meshdentteljeshonlap.vercel.app/

## Fejlesztés

A fő honlap előre generált, önálló HTML-oldalakból áll. A saját CSS/JavaScript kezeli a menüt, képgalériát, munkafolyamatot, CRM-et és a hozzájárulásos mérést. A Freedom Air az eredeti Next.js/React oldal külön, statikus exportja; saját stílusa és médiája megmarad. Nincs távoli beágyazás vagy iframe.

- `site/templates/home.html`: az összeállított főoldal forrása.
- `site/content/`: szolgáltatások, képek és nyilvános integrációs azonosítók.
- `site/build.py`, `site/components.py`: fő honlap generátora.
- `site/static/`: közös stílusok, böngészős működés, CRM-kliens.
- `site/generated/`: generált HTML-ek; a Vercel-buildhez verziókezelve.
- `app/FreedomaAir/`, `components/`, `lib/`: átemelt DOF-oldal és CRM-bekötés.
- `public/`: a DOF-oldal eredeti médiája és saját kiszolgálású betűkészletei.
- `design/2026-10-21/`, `research/2026-10-21/`: megőrzött tervek és forrásarchívum. Nem kerülnek a publikált csomagba.

```bash
npm ci
python site/build.py
npm run typecheck
npm test
npm run build
npm start
```

A Python-generátorhoz Python 3.12 szükséges, külső csomag nem kell. Az `npm test` és a böngészős ellenőrző Node 24-et igényel; Node 22 nem ismeri a `--test-isolation` kapcsolót. A böngészős ellenőrző Chromiumot is kér: `node tests/browser-check.mjs`. Ha a Chromium nem a `/usr/bin/chromium` útvonalon van, a `CHROMIUM_PATH` környezeti változóval adható meg. A teszt minden külső hálózati hívást elfog; valódi leadet és analitikai eseményt nem küld. A helyi szerver a `127.0.0.1:8766` címen indul.

A Vercel `main` ágból, `npm run build` paranccsal épít; a publikált könyvtár `dist`. A telepítési kulcsok és környezeti titkok nincsenek a repóban.

## CRM

Az általános kapcsolatfelvétel a felhasználó által megadott `26ff2dd524be7123e4dd8604c91801d7` publikus formot használja. Mezők: `last_name`, `email`, `phone`, `company`. A `company` ebben az űrlapban **a „Miben segíthetünk?” üzenetet** jelenti. A választott szolgáltatás az üzenet előtagja; nincs kitalált CRM-mező.

A Freedom Air megtartja saját `b3725c8d4d3837fccbae3a3e00873109` formját és mezőit. A részleges mentés a telefonszám és a kifejezett hozzájárulás után történik. Mindkét űrlap a CRM aláírt `submission` + `resume` válaszával egészíti ki ugyanazt az érdeklődést. A végső beküldés bevárja a részleges rögzítést. Egyértelmű mezőhiba javítható; 403 esetén egyszeri tokenfrissítés történik; bizonytalan hálózati hiba után nincs automatikus új beküldés vagy hamis sikerjelzés.

Az általános űrlap a kitöltés végén ment, nem küld adatot gépelés közben. A korábbi Freedom Air n8n/CAPI-mellékágát az új honlap nem hívja: az új oldalon a CRM a rögzítés egyetlen igazolási pontja. Az eredeti külön Vercel-projekt változatlan.

## GA4, Ads és hozzájárulás

A megerősített GA4-azonosító: `G-8ZCCREN6X4`. A honlap Consent Mode v2 **advanced** módban mér (2026-12-11 óta): a GA4 és a Google Ads címke minden oldalon betöltődik, de az első parancs minden kategóriát tiltva állít be, és `ads_data_redaction` is be van kapcsolva. Hozzájárulás nélkül a címkék nem írnak és nem olvasnak sütit, csak sütik nélküli, összesített jelzést küldenek, amelyből a Google modellezi az elmaradt konverziókat; a hirdetési kattintásazonosítót ilyenkor kitakarja. Az analitikai hozzájárulás az `analytics_storage`, a marketing az `ad_storage` és `ad_user_data` kategóriát engedi; a kettő külön választható, a személyre szabott reklám (`ad_personalization`) tiltott marad. A beállítás visszavonható és hat hónap után lejár; visszavonáskor töröljük a `_ga`/`_gcl_` sütiket, és a mérés visszaáll a sütik nélküli módra. Erre azért váltottunk, mert a korábbi, csak hozzájárulás után betöltődő címkét a Google nem érzékelte („missing Google tag”), és a hozzájárulást nem adó látogatókról semmilyen jel nem érkezett.

Események: `page_view`, `click_phone`, `click_email`, `generate_lead`, hozzájárulástól függetlenül (hozzájárulás nélkül sütik nélkül). A leadesemény csak sikeres CRM-válasz után keletkezik. A köszönőoldal megnyitása vagy újratöltése nem küld konverziót. Név, e-mail, telefonszám és üzenet egyik Google-címkébe sem kerül.

A GA4 az oldal címéből csak a kampányjelölőket (`utm_source`, `utm_medium`, `utm_campaign`, `utm_id`, `utm_term`, `utm_content`, `gclid`, `gbraid`, `wbraid`) kapja meg, `@` és más szokatlan karakter nélkül; külső hivatkozóból csak a domaint. Enélkül a GA4 minden látogatást közvetlen forgalomnak látna, és nem tudná a Google Ads kattintásokhoz kötni.

A Google Ads címke erre a szűrésre nem hagyatkozik: a böngésző címsorát olvassa, így a teljes URL-t minden paraméterével, valamint a böngésző által átadott hivatkozót kapja meg. Ezért a honlap URL-jeibe és a kampánylinkekbe ne kerüljön személyes adat.

A Google Ads a `PUBLIC_ADS_ID` (`AW-…`) és a `PUBLIC_ADS_LABEL` környezeti változóval kapcsol be; az éles Vercel-környezetben mindkettő be van állítva (`AW-18581416666`). Ezek együtt kapcsolják be az Ads-kategóriát és a sikeres leadhez tartozó, CRM-azonosítóval deduplikált konverziót. GA4-importot és közvetlen Ads-konverziót ugyanarra a célra ne állítsunk egyszerre elsődlegesre.

## Keresőoptimalizálás és saját domain

Egyedi cím/leírás/canonical/OG, szerverről olvasható HTML, Organization/WebSite/Service/BreadcrumbList/FAQ strukturált adatok, `sitemap.xml`, `robots.txt` és `llms.txt` készül. Az `llms.txt` tájékoztató, nem garantál kereső- vagy AI-megjelenést.

Az éles build a www.meshdent.hu címre készül, indexelhetően: a canonical, a sitemap és a strukturált adatok erre a címre mutatnak, a `meshdent.hu` pedig 308-as átirányítással ide visz. Ezt a `SITE_URL` és a `SITE_INDEXABLE=true` környezeti változó adja. `*.vercel.app` `SITE_URL` vagy hiányzó `SITE_INDEXABLE` esetén a build noindex. A meshdentteljeshonlap.vercel.app cím ugyanazt az éles buildet szolgálja ki, ezért a canonical ott is a www.meshdent.hu címre mutat. A koncepció-URL-ek az új főoldalra, a megszűnt OXO-URL a DOF-oldalra irányítanak.

## Ellenőrzés és még szükséges üzleti adatok

A 2026-10-24-i ellenőrzés: TypeScript és production build; CRM-protokoll tesztelt sikerrel, 422/403/5xx hibákkal, hiányzó bizonylattal, hálózati bizonytalansággal és kettős beküldéssel; asztali/mobil Chromium-ellenőrzés; képszakaszok, menü, galéria, hozzájárulás, mérés és mindkét űrlap útvonala.

A 2026-10-25-i éles kapcsolati ellenőrzéskor mindkét CRM-form GET kérése HTTP 200 választ és érvényes render-tokent adott; az új Vercel-origin engedélyezett. Személyes adatok nélküli, hozzájárulást nem tartalmazó POST-tal a szerveroldali elutasítást is ellenőriztük: mindkét form HTTP 422 választ adott. Érvényes leadet ez az ellenőrzés nem hozott létre; a sikeres rögzítés böngészős tesztje továbbra is ellenőrzött CRM-válasszal igazolt.

A 2026-11-29-i és 11-30-i éles ellenőrzés a www.meshdent.hu címen, teszt-gclid-del, a Google- és Meta-mérőhívások blokkolásával történt, így adat nem került a statisztikákba. A Google Ads címke (`AW-18581416666`) a főoldalon, a `/kapcsolat` és a `/FreedomaAir` oldalon is csak marketing-hozzájárulás után töltődik be, és megkapja a gclid-et. A konverzió a kód szerint csak sikeres CRM-válasz után, a CRM-azonosítóval duplikációszűrve indul; valódi beküldéssel ezt nem teszteltük. A GA4 2026-11-30 óta csak a kampányjelölőket és a hivatkozó domaint kapja meg (PR #3), és ezt élesben is ellenőriztük. A GA4 DebugView és a Google Ads fiókon belüli konverziódiagnosztika nincs igazolva.

A production telepítés a www.meshdent.hu címen fut, a `contactEnabled` beállítás igaz, a fő honlap a felhasználó által megadott éles CRM-formot használja. Külön próba/éles CRM-kapcsoló nincs. A `freedomair.meshdent.hu` aldomaint továbbra is az eredeti, külön Vercel-projekt szolgálja ki. Ott nincs Google-címke, a Meta-pixel pedig hozzájárulás nélkül betöltődik, ezért Google Ads céloldalnak a www.meshdent.hu/FreedomaAir oldal való.

Még hiányzik: a hivatalos cégjegyzékszám és adószám az impresszumban, valamint az adatmegőrzés és a CRM-adatfeldolgozó teljes adatainak véglegesítése. Ezeket nem pótoltuk feltételezéssel. Az átemelt DOF-oldal műszaki állításai az eredeti forrás szerinti tartalmak; az ismert szakmai adateltérések a kutatási jegyzékben szerepelnek.
