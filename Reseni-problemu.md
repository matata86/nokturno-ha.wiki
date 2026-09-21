# Řešení problémů

Většina principů je shodná s Kodi doplňkem — podrobnosti jsou v jeho [wiki, sekce Řešení problémů](https://github.com/matata86/plugin.video.nokturno/wiki/Reseni-problemu) (chybějící jazyk zvuku u streamu, nabídnutý jiný titul, žánry anglicky apod. — vše platí beze změny i tady, protože integrace sdílí stejné knihovny zdrojů). Tahle stránka se soustředí na věci specifické pro Home Assistant.

## "Pokračovat ve sledování" je prázdné, i když mám rozkoukaný film

Karta cachuje poslední známý stav a zobrazuje ho i chvíli po vypnutí/nedostupnosti obou Kodi. Pokud je prázdné i tak, zkontroluj, že integrace Kodi v HA vůbec vidí zařízení (`media_player.kodi_…` musí existovat a být dostupné aspoň jednou, aby se stav měl z čeho cachovat).

## Karta nereaguje na kliknutí / vypadá zaseklá

Zkus **Vymazat cache** integrace (Nastavení → Zařízení a služby → Nokturno → tři tečky, nebo služba `nokturno.clear_cache`) — cache se navíc automaticky maže při každé aktualizaci verze, takže tohle by mělo být potřeba jen výjimečně.

## Notifikace nechodí

- Ověř, že je v [Nastavení](Nastaveni#stahování-vpn-a-oznámení) vyplněná platná `notify.` služba — prázdné pole neznamená "nic", ale "poslat jako notifikaci přímo v Home Assistantu" (persistent notification), ne do mobilu.
- Sledování nových dílů běží jednou za 6 hodin, kontrola watchlistu jednou denně — notifikace tedy nepřijde okamžitě po vydání dílu/filmu, ale až při nejbližší kontrole.
- Ruční spuštění kontroly: služba `nokturno.check_series` (nové díly) nebo `nokturno.trakt_watchlist` (k zhlédnutí).

## Odkaz do mobilu nefunguje mimo domácí síť

Zkontroluj **Adresu mimo domácí síť (Tailscale/VPN)** v [Nastavení](Nastaveni#stahování-vpn-a-oznámení) — bez ní HA neví, na jaké adrese je stažený soubor dosažitelný zvenku, a odkaz povede na lokální adresu, která mimo síť neodpoví.

## Přehrání v Kodi nic nedělá

- Ověř, že vybraná entita v **Výchozí přehrávač (Kodi)** odpovídá zařízení, na kterém běží [Kodi doplněk Nokturno](https://github.com/matata86/plugin.video.nokturno) — integrace hraje přes `plugin://plugin.video.nokturno/…`, takže doplněk tam musí být nainstalovaný.
- Zkontroluj, že Kodi entita v HA je dostupná (ne "unavailable") — typicky vyžaduje zapnuté ovládání přes web server/JSON-RPC v Kodi nastavení sítě.
- Pokud sám přenos vypadá spuštěný, ale v Kodi se nic neděje nebo spadne, jde spíš o problém na straně Kodi doplňku než HA integrace — na tom zařízení pošli **Nastavení Nokturna v Kodi → Pokročilé → Odeslat log Kodi** (viz [Potřebuju poslat podklady k chybě](#potřebuju-poslat-podklady-k-chybě) níže).

## Synchronizace s Kodi nefunguje

`sync_key` musí být **stejný** na obou stranách — v HA integraci (Nastavení) i v Kodi doplňku (Nastavení → Synchronizace, kde se navíc zadává i adresa HA). Zkontroluj v Kodi, že je synchronizace zapnutá přepínačem, ne jen vyplněná.

Přes skupinu na dashboardu (Kodi mimo domácí síť) musí být v poli *Kód skupiny* týž kód `NKT-XXXX-XXXX-XXXX-XXXX`, který ukázalo první Kodi po *Založit skupinu*. Prázdné pole = Home Assistant do skupiny nevstupuje.

## Integrace hlásí „vyžaduje opravu"

WebShare odmítl přihlášení (změněné heslo, zablokovaný účet). V **Nastavení → Zařízení a služby → Nokturno** klikni na **Opravit** a zadej e-mail a heslo znovu — heslo se před uložením ověří a integrace se sama znovu načte. Výpadek sítě nebo WebShare tenhle stav nespouští, jen skutečné odmítnutí přihlášení.

## HACS nenabízí novou verzi

HACS obnovuje data ručně přidaných repozitářů jen jednou za 48 hodin. Vynuť to: HACS → Nokturno → tři tečky → **Update information**, pak **Aktualizovat**, restart HA a úplné zavření a znovuotevření mobilní aplikace.

## Stav zdrojů hlásí nespárovaný CZtor

Otevři Nastavení integrace, zapni přepínač CZtor a spáruj zařízení PINem z `cztor.com/activate` (viz [Nastavení](Nastaveni#cztor)). Vypršelý PIN vyžádej znovu.

## Notifikace o novém dílu nepřišla, i když seriál vyšel

Kontrola hlásí jen díly, které už vyšly (mají datum vydání) a mají stream. Díl, u kterého TMDB datum ještě nemá, se nehlídá, dokud se neobjeví.

## Senzory se jmenují jinak než v návodu

Od verze 4.0 se názvy senzorů překládají podle jazyka Home Assistantu. Instalace z dřívějška si původní `entity_id` ponechají (`sensor.nokturno_stahovani`, `sensor.nokturno_nove_dily`, `sensor.nokturno_k_zhlednuti`); nová instalace v angličtině dostane třeba `sensor.nokturno_downloads`. Karta si senzor stahování najde sama, v automatizacích a vlastních kartách použij skutečné `entity_id` z *Nastavení → Entity*.

## Potřebuju poslat podklady k chybě

U integrace **⋮ → Stáhnout diagnostiku**. Hesla, účty i klíče (WebShare, Streamuj, Sledujteto, FastShare, Trakt, Prowlarr, qBittorrent, úložiště, klíč pro synchronizaci) se do souboru nedostanou.

Jde-li o problém při přehrávání v Kodi (ne v samotné integraci), přidej k tomu i log z Kodi:
[Nastavení doplňku v Kodi → Pokročilé → Odeslat log Kodi](https://github.com/matata86/plugin.video.nokturno/wiki/Reseni-problemu#nic-z-tohohle-nepomohlo--jak-nahlásit-chybu)
pošle po potvrzení posledních ~500 KB `kodi.log` na server.

## Nic z tohohle nepomohlo

Nahlas to na [Issues](https://github.com/matata86/nokturno-ha/issues) — napiš verzi integrace (HACS → Nokturno), co je zapnuté za zdroje a přesně co se stalo.
