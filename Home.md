# Nokturno pro Home Assistant — wiki

Integrace + karta **Nokturno** do Home Assistantu: přehrávač **vlastního úložiště** (WebDAV) a volitelně i jedno hledání ve WebShare, Sosáči, Luně, na HellSpy, Sledujteto, FastShare, CZtoru a Přehraj.to, přehrání v Kodi, stahování s titulky, odkazy do mobilu, sledované seriály a seznam k zhlédnutí i pro filmy, které teprve vyjdou.

![Karta Nokturno](images/karta-hlavni.png)

## Stránky

- **[Instalace](Instalace)** — HACS, přidání integrace a karty na dashboard
- **[Nastavení](Nastaveni)** — všechna pole konfigurace integrace vysvětlená (účty, přehrávání, stahování, torrenty, oznámení)
- **[Používání](Pouzivani)** — hledání, výsledky, seznam streamů, watchlist, sledované seriály, stahování
- **[Řešení problémů](Reseni-problemu)** — časté dotazy

## V kostce

- **Vlastní úložiště** — až tři WebDAV složky (NAS, Nextcloud, server); soubory jsou u titulů mezi streamy první a pustí se v Kodi i na jiném přehrávači přes HA. Viz [Nastavení](Nastaveni#vlastní-úložiště) a [Používání](Pouzivani#soubory-z-vlastního-úložiště).

Volitelně integrace sdílí i doplňkové zdroje z internetu a logiku s [Kodi doplňkem Nokturno](https://github.com/matata86/plugin.video.nokturno) — obě aplikace se chovají shodně a mají společnou [wiki tam s podrobným popisem jednotlivých zdrojů](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni) (WebShare, Sosáč, **Luna**, HellSpy, Sledujteto, FastShare, **CZtor**, Přehraj.to, vlastní databáze/TMDB) — vyplatí se ji přečíst, popisuje principy platné i tady.

Co je tu navíc oproti Kodi doplňku samotnému:

- **Karta na dashboardu** s vizuálním ovládáním (hledání, výběr streamu, přehrání v Kodi, stažení, poslání do mobilu) — bez nutnosti sahat po dálkovém ovladači.
- **Stahování do Home Assistantu** (ne jen do Kodi) a **odkazy do mobilu** přes Nabu Casa/VPN.
- **Sledované seriály a "K zhlédnutí"** fungují jako automatizace na pozadí — kontrola nových dílů (každých 6 hodin, hlídají se jen už odvysílané díly) a kontrola dostupnosti (jednou denně, i pro Trakt.tv watchlist), s notifikací, když se něco objeví nebo přibude další zdroj.
- **CZtor jako sedmý zdroj** (od 6.0.0) — párování PINem přímo v nastavení integrace, heslo integrace nikdy nevidí. Viz [Nastavení](Nastaveni#cztor).
- **Přehraj.to jako osmý zdroj** (od 7.1.0) — přepínač v nastavení integrace zapnutý ve výchozím stavu, **funguje i bez účtu** (první strana výsledků a překódovaný soubor v 1080p). Nepovinný Premium účet (pole e-mail/heslo) přidá stránkování a původní soubor včetně 4K. Viz [Nastavení](Nastaveni#přehrajto).
- **Stav zdrojů** — `sensor.nokturno_stav_zdroju` (od 6.3.2) hlásí, který zdroj potřebuje zásah (vypršelé předplatné, nespárovaný CZtor, Luna, která neběží…); hodnota `0` = vše v pořádku.
- **Synchronizace s Kodi** — zhlédnuto, rozkoukaná pozice, „Můj seznam“ a historie se sdílí obousměrně s Kodi doplňkem, doma přes klíč, **kdekoli přes skupinu na dashboardu** (od 6.6.0, kód skupiny).
- **Česky, slovensky i anglicky** — formulář nastavení, popisy služeb i názvy senzorů podle jazyka Home Assistantu.
- **Oprava přihlášení** — když WebShare odmítne heslo, integrace sama nabídne zadání údajů znovu (viz [Řešení problémů](Reseni-problemu#integrace-hlásí-vyžaduje-opravu)).

## Právní upozornění

Nokturno je především přehrávač a správce **vlastního úložiště** — obsahu, který si
uživatel sám nahraje a zpřístupní (např. přes WebDAV). Vyhledávače třetích stran
(WebShare, Sosáč, HellSpy, Sledujteto, FastShare, Přehraj.to, CZtor, Luna,
OpenSubtitles) jsou jen volitelná doplňková služba — integrace sama žádný obsah
nehostuje. Plný text se zobrazí při prvním kroku přidání integrace (souhlas je
povinný) a je trvale na <https://nokturno.tailf0014.ts.net/terms>.

## Odkazy

- Repozitář: <https://github.com/matata86/nokturno-ha>
- Kodi doplněk (stejné zdroje, přehrávání přímo v Kodi): <https://github.com/matata86/plugin.video.nokturno>
- Stremio doplněk (i Nuvio): <https://github.com/matata86/nokturno-stremio>
- Addony pro Home Assistant (Luna, Sosáč proxy): <https://github.com/matata86/ha-addons>

---

☕ **Podpoř autora:** [Ko-fi](https://ko-fi.com/matata86) · [PayPal](https://paypal.me/matata86) · Bitcoin `bc1qhjwt8xxmuym0xsd50yfpvjph00386uz73gqwlc`
