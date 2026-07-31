# Bookbot – knižný kvíz (registračná prihláška)

Statická stránka + krokový dotazník na registráciu do knižného kvízu v Bookbote
Bratislava. Zapisuje prihlášky do Google Sheetu a **vynucuje kapacitu** (5 tímov / 20 osôb).
Slovensky, v design systéme Bookbot/Knihobot.

## Obsah zložky
- `index.html` – celá stránka (HTML + CSS + JS v jednom súbore, žiadny build)
- `apps-script.gs` – kód Google Apps Scriptu (backend – kapacita + zápis do Sheetu; beží
  na strane Googlu, nie je súčasťou webu – iba referencia + návod v hlavičke súboru)
- `bookbots-green.svg`, `logo-sk.svg` – ilustrácia robotov a Bookbot wordmark (linkované
  relatívne z `index.html` – musia ležať vedľa neho)
- `README.md` – tento súbor

## Ako to funguje
1. **Úvod** → miesto a čas (Špitálska 2203/53, príchod 16:45, kvíz 17:00) + info o kvíze.
2. **„Máš tím alebo ideš ako jednotlivec?"**
   - **Tím** → počet členov (2/3/4) → názov tímu + kontakt vedúceho + súhlas → hotovo.
   - **Jednotlivec** → meno/prezývka + e-mail + súhlas → hotovo.
3. **Kapacita** (kontroluje sa pri kliknutí aj pri odoslaní, autoritatívne na serveri):
   - 5 tímov obsadených → stránka „tímy plné" (ponúkne registráciu jednotlivca + e-mail
     náhradníka).
   - 20 osôb celkovo → stránka „všetko plné" (iba e-mail náhradníka + info o ďalších kvízoch).

## Kam chodia dáta
Frontend komunikuje s Google Apps Scriptom cez **JSONP GET** (obchádza CORS a umožňuje
prečítať výsledok). Endpoint sa nastavuje v `index.html` v konštante **`ENDPOINT_URL`**.

Zapisuje do dvoch listov cieľového Google Sheetu:

**`Prihlasky`:**

| Čas | Typ | Názov tímu | Počet členov | Meno/prezývka | E-mail | Súhlas | Počet osôb |
|-----|-----|-----------|-------------|---------------|--------|--------|-----------|

**`Náhradníci`:**

| Čas | E-mail | Kontext |
|-----|--------|---------|

## Nasadenie

### 1. Frontend (GitHub Pages)
Čisto statická stránka bez závislostí a bez build kroku. Nahraj obsah zložky do koreňa
repozitára s názvom `kviz` a zapni Pages (main/root) → beží na `https://<účet>.github.io/kviz/`.
SVG musia ležať vedľa `index.html`. Fonty sa ťahajú z Google Fonts CDN.

### 2. Backend (Google Apps Script) – robí majiteľ Sheetu
Podľa návodu v hlavičke `apps-script.gs`: v cieľovom Sheete Rozšírenia → Apps Script →
vložiť kód → Nasadiť ako webová aplikácia (Spustiť ako „Ja", Prístup „Ktokoľvek") →
autorizovať → skopírovať `/exec` URL → vložiť do `ENDPOINT_URL` v `index.html`.

> **Demo režim:** pokiaľ je `ENDPOINT_URL` prázdny, stránka funguje naprázdno (nič
> nezapisuje, iba loguje do konzoly) – vhodné na testovanie.

## Poznámky
- Texty, otázky aj limity (`MAX_TEAMS`, `MAX_PEOPLE`) sa editujú priamo v `index.html`
  (a v `apps-script.gs` musia limity sedieť).
- Testovacie stavy kapacitných stránok: `?debug=fullteams` a `?debug=fullall` (len v demo
  režime).
- Súhlas so spracovaním osobných údajov je povinný, znenie podľa slovenského práva
  (GDPR + zák. 18/2018 Z. z. + 452/2021 Z. z.), prevádzkovateľ Bookbot s.r.o.,
  odkaz na zásady: https://bookbot.sk/c/gdpr
- Stránka je responzívna, bez cookies a bez externých trackerov.
