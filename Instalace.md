# Instalace

## 1. HACS

1. Home Assistant → **HACS** → tři tečky vpravo nahoře → **Vlastní repozitáře**.
2. Adresa: `https://github.com/matata86/nokturno-ha`, kategorie **Integrace** → Přidat.
3. Vyhledat **Nokturno** v HACS → Stáhnout.
4. Restartovat Home Assistant.

## 2. Přidat integraci

**Nastavení → Zařízení a služby → Přidat integraci → Nokturno.**

Zobrazí se jeden formulář se všemi zdroji i předvolbami najednou (stejný, jaký později najdeš i v Nastavení integrace — viz [Nastavení](Nastaveni)) — vyplň, co máš, klidně i nic (integrace funguje i s jedním zdrojem, i bez žádného pro katalog/hledání, viz [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni)).

Po dokončení integrace zaregistruje kartu `custom:nokturno-card` do Lovelace resources automaticky — není potřeba ji přidávat ručně (pokud dashboard běží v UI módu, ne v YAML).

## 3. Přidat kartu na dashboard

Úprava dashboardu → Přidat kartu → vyhledat **Nokturno** (nebo ručně `type: custom:nokturno-card`). Karta potřebuje vědět, který senzor stahování používat — při přidání přes UI editor se doplní automaticky.

## 4. Propojit s Kodi

Integrace hraje výsledky přes `plugin://plugin.video.nokturno/…` — potřebuješ mít **nainstalovaný a nastavený [Kodi doplněk Nokturno](https://github.com/matata86/plugin.video.nokturno)** na zařízení, na kterém se má přehrávat, a Kodi entitu v Home Assistantu (integrace Kodi, standardní součást HA).

## Aktualizace

HACS nabídne aktualizaci integrace i karty automaticky. Aktuální stabilní řada je **6.3.x**. Po aktualizaci restartuj Home Assistant a mobilní aplikaci úplně zavři a otevři znovu, ať si stáhne novou verzi karty.

**Aktualizace se v HACS neukázala?** HACS obnovuje data vlastních (ručně přidaných) repozitářů jen jednou za 48 hodin, takže nové vydání může chvíli trvat. Vynutíš to v HACS → Nokturno → tři tečky → **Update information** (Aktualizovat informace); pak se nabídne **Aktualizovat**.

 Po aktualizaci se **cache API sama vymaže** (stejně jako u Kodi doplňku) — staré odpovědi zdrojů se nedrží až do vypršení platnosti.

Pokračuj na [Nastavení](Nastaveni).
