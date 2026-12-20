# Impressum und Datenschutz

Kanonische Rechtsseite für die Webangebote von Ralf Stockmann.

**Live:** https://rstockm.github.io/impressum/

![Impressum und Datenschutzerklärung, Desktop-Ansicht](docs/impressum-desktop.png)

## Inhalt

Eine Seite, zwei Abschnitte:

- **Impressum** – Angaben gemäß § 18 Abs. 1 MStV (Name, Anschrift, E-Mail).
- **Datenschutzerklärung** – Art. 13 DSGVO: Verantwortlicher, Hosting
  (GitHub Pages und eigener Server bei netcup), Server-Logfiles, Matomo
  (cookieless, selbst gehostet), lokale Speicherung im Browser, optionale
  Mastodon-Anmeldung, KI-Funktionen über OpenRouter, externe CDNs und
  Schnittstellen, Betroffenenrechte.

## Verlinkt von

Alle öffentlichen Dienste verweisen im Footer auf diese Seite:

- `rstockm.github.io/{fediwings,Metroviz,personasearch,mastowall,mastotags,mastothread,svg-tags}`
- `rstockm.github.io/fedipol` und `fedipol.wolkenbar.de`
- `freakshow.wolkenbar.de`, `testabend2.wolkenbar.de`
- `rstockm.wolkenbar.de` (LinkStack)
- `pad.wolkenbar.de` (HedgeDoc, Imprint-Seite unter `/s/imprint`)

## Bearbeiten

`index.html` ändern, committen, pushen. GitHub Pages baut automatisch.
Es gibt keine Build-Kette: reines HTML und CSS, keine externen Ressourcen,
kein JavaScript.

## Prüfen

```sh
curl -fsS https://rstockm.github.io/impressum/ | grep -E 'Winsstraße|impressum_stockmann'
```

Screenshot aktualisieren: Seite im Browser öffnen, Screenshot bei 800 × 600 px
aufnehmen und als `docs/impressum-desktop.png` ablegen.

## Grenzen

- Die Anschrift ist eine ladungsfähige Anschrift, keine Postfachadresse. Sie
  steht damit öffentlich im Netz – das ist bei § 18 MStV die Pflicht.
- Kein volles Impressum nach § 5 DDG: Es gibt derzeit keine kommerzielle
  Nutzung. Käme Werbung, Bezahlung oder Akquise dazu, müssten zusätzlich
  Telefonnummer und ggf. Umsatzsteuer-ID aufgenommen werden.
- Keine Rechtsberatung; die Seite ist eine technische Umsetzung, keine
  juristische Prüfung.
