# Just Kids with Dreams – Webseite

**Kein Heim. Ein Zuhause.**

Statische Webseite der Just Kids with Dreams gUG, eines Projekts der stationären Kinder- und Jugendhilfe in Nordrhein-Westfalen: ein Campus mit Wohngruppen und eigenem Therapiebereich unter einem Dach. Reines HTML, CSS und JavaScript, ohne Build-Schritt und ohne externe Abhängigkeiten.

## Struktur

```
index.html               Startseite
ueber-uns.html           Über uns
wohngruppen.html         Wohngruppen
therapiecampus.html      Unser Campus (Campusmodell, Therapiebereich, Weg zu Campus 1 und 2)
bildung.html             Bildung & Zukunft
karriere.html            Karriere
jugendaemter.html        Für Jugendämter
spenden.html             Spenden
unternehmen.html         Für Unternehmen
impact-partner.html      Impact-Partner
wohngruppe-1.html        Kampagne Wohngruppe 1 auf Campus 1: Einkaufsliste, Spenden, Förderpartner (Link im Footer)
partner-wohngruppe-1.html  Investoren Campus 1 (noindex, nicht verlinkt, nur persönlich weitergeben)
ehrenamt.html            Zeit spenden
partner.html             Partner & Netzwerk
transparenz.html         Transparenz
faq.html                 Häufige Fragen
kontakt.html             Kontakt
impressum.html           Impressum
datenschutz.html         Datenschutz (Platzhalter)
barrierefreiheit.html    Barrierefreiheit
assets/css/style.css     Gestaltung nach JKWD Corporate Design v2.0
assets/css/kampagne.css  Zusatz für die beiden Wohngruppe-1-Seiten
assets/js/main.js        Menü, Dropdown, Akkordeons, Formulare, Spenden-Widget
assets/img/              Symbolbilder (WebP), Link-Vorschau, App-Icon
assets/logos/            JKWD-Logos, Der Paritätische, Partnerlogos
assets/fonts/            Poppins und Lora, lokal gehostet
```

## Lokal ansehen

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Veröffentlichen mit GitHub Pages

1. Repository anlegen und alle Dateien hochladen (Repository zunächst **privat** lassen).
2. *Settings → Pages → Deploy from a branch → main / root*.
3. Eigene Domain unter *Settings → Pages → Custom domain* eintragen.

## Vor dem Go-live erledigen

- [x] Impressum und Datenschutzerklärung eingefügt (Stand Oktober 2026)
- [ ] E-Mail-Adresse im Impressum und in der Datenschutzerklärung eintragen (Pflichtangabe, Stelle im Code mit „E-MAIL EINTRAGEN“ markiert)
- [ ] Handelsregisternummer im Impressum eintragen (markiert mit „HRB-NUMMER EINTRAGEN“)
- [ ] Spendenkonto (IBAN) in `spenden.html` und `wohngruppe-1.html` ergänzen, sobald eingerichtet
- [ ] Formulare senden derzeit per WhatsApp; später optional an einen E-Mail-Versand anbinden
- [ ] Wohngruppe 1: Spendenstand (`IST`) und Finanzierungsstand (`FINANZIERT`, `INVESTOREN`) im Script der jeweiligen Seite pflegen
- [ ] `og:image` in allen Seiten auf die absolute Adresse setzen, z. B. `https://www.DOMAIN.de/assets/img/13_link-vorschau-1200x630.jpg`
- [ ] `robots.txt` auf `Allow: /` umstellen (derzeit sind Suchmaschinen ausgesperrt)
- [x] Investorenseite rechtlich geprüft (Zinsstaffel 5/6/7 %)
- [x] Investorenseite auf Campus Wuppertal umgestellt (Dezember 2026), Ziel 1.200.000 €, passwortgeschützt (Inhalt verschlüsselt im Code, Passwort nur persönlich weitergeben)
- [ ] Investorenseite: Stand (FINANZIERT, INVESTOREN, Datum) pflegen. Achtung: Der Inhalt ist verschlüsselt und lässt sich nicht direkt im HTML ändern, Änderungen über das Build-Skript bzw. Claude
- [ ] Vertragsunterlagen der Darlehen an den neuen Zweck (Start Campus Wuppertal) anpassen
- [ ] Freigaben: Partnernennungen und Logos (schriftlich abgelegt), Paritätischer-Mitgliedslogo NRW
- [ ] Beispielbeträge auf der Spendenseite und Stellenangebote final abstimmen

## Hinweise

- Alle Fotos sind KI-generierte Symbolbilder. Es werden keine erkennbaren Gesichter betreuter Kinder gezeigt.
- Partnerlogos werden mit Genehmigung der jeweiligen Rechteinhaber verwendet und dürfen nicht anderweitig genutzt werden.
- Schriften: SIL Open Font License 1.1, siehe `assets/fonts/LICENSE-FONTS.txt`.

© 2026 Just Kids with Dreams gUG (haftungsbeschränkt). Alle Rechte vorbehalten.

## Stand Dezember 2026

Inhalte auf das Campusmodell umgestellt: kein Standort öffentlich genannt (nur Nordrhein-Westfalen), Träger ist ein Projekt der JKWD Holding UG (haftungsbeschränkt) & Co. KG, keine Namen der Geschäftsführung außerhalb von Impressum und Datenschutz. Dateinamen und Links sind unverändert geblieben, damit bereits geteilte Links weiter funktionieren.
