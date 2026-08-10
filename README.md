# Chicken Flame's – Website

Statische One-Page-Website für **Chicken Flame's**, Grillhähnchen-Imbiss in Mönchengladbach.
Live: https://36ilyas.github.io/chicken-flames/

## Inhalt

| Datei | Zweck |
| --- | --- |
| `index.html` | Komplette Startseite (Hero, Speisekarte, Bildband, Kontakt, Footer) |
| `impressum.html` | Impressum & Datenschutzhinweise |
| `assets/` | Bilder, Logo, Favicons, selbst gehostete Schriften |
| `source/` | Ursprünglicher Design-Entwurf (`.dc.html`) inkl. Original-Assets |

Kein Build-Schritt, kein Framework, keine Abhängigkeiten – HTML + CSS + ~15 Zeilen JS.

## Umsetzung

* **Selbst gehostete Schriften** (Anton, Oswald, Caveat, Subset `latin`) – keine Requests an Google Fonts, damit kein Cookie-/Consent-Banner nötig ist.
* **Responsiv** ab 320 px; Header klappt auf Mobil um, Hero nutzt ein eigenes Hochformat-Bild.
* **Performance**: Hero per `preload`, Bilder als progressive JPEGs (Gesamtgewicht der Seite ca. 1 MB).
* **Zugänglichkeit**: semantisches Markup, Skip-Link, sichtbare Fokus-Ringe, `prefers-reduced-motion` wird respektiert. Ohne JavaScript bleiben alle Inhalte sichtbar.
* **SEO**: Meta-/OpenGraph-Tags plus `Restaurant`-Schema (JSON-LD) mit Adresse, Telefon und Öffnungszeiten.

## Bilder

Das Logo stammt vom Instagram-Auftritt des Ladens. Die Foodfotografie sind Platzhalter von
[Pexels](https://www.pexels.com) (Pexels-Lizenz, kommerzielle Nutzung ohne Namensnennung erlaubt):

* Hero – gegrillte Hähnchen ([Pexels 27643014](https://www.pexels.com/photo/27643014/))
* Bildband – Fingerfood ([Pexels 20535804](https://www.pexels.com/photo/20535804/))

**Empfehlung:** durch eigene Fotos vom Laden ersetzen. Dazu einfach die Dateien in `assets/`
(`hero.jpg` 1800×1013, `hero-mobile.jpg` 900×1200, `fingerfood.jpg` 1800×562, `og-image.jpg` 1200×630)
gleichnamig überschreiben.

## Noch offen

* Impressum: Inhaber:in, E-Mail und ggf. USt-IdNr. in `impressum.html` ergänzen (die Stellen sind
  im Text markiert). Ein vollständiges Impressum ist in Deutschland Pflicht.

## Lokal ansehen

```bash
python -m http.server 8000
```

Danach http://localhost:8000 öffnen.
