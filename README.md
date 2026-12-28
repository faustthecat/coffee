# Coffee Companion — první verze

## Spuštění
Aplikace je statická PWA. Nahraj celý obsah složky na hosting s HTTPS (např. GitHub Pages, Netlify nebo Vercel). Otevři URL v Safari na iPhonu → Sdílet → Přidat na plochu.

Pro lokální test lze spustit v adresáři:
`python3 -m http.server 8000`
a otevřít `http://localhost:8000` (service worker vyžaduje localhost nebo HTTPS).

## Funkce v 0.1
- Výběr objemu, pražení, chuťového cíle a metody (nebo automatický výběr).
- Výpočet dávky, vody, teploty, času a orientačního mletí pro Timemore C3S Max.
- Postupy pro Moccamaster, V60, moka konvičku, vacuum pot, Chemex, Kalitu a AeroPress.
- Uložení hodnocení a historie lokálně v prohlížeči.
- Offline cache a PWA manifest.

## Poznámky
Recepty jsou výchozí orientační profily, ne laboratorně ověřené nastavení každé kávy. Kliky C3S Max vyžadují kalibraci konkrétního mlýnku. U moka konvičky rozhoduje fyzická velikost košíku; dávku je nutné přizpůsobit košíku. Data historie jsou zatím pouze v zařízení a nejsou synchronizována.
