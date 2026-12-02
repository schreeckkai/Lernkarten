# Mathe-Schreck \u2013 interaktive Lernkarten

**Mathematische Begriffe, Rechenverfahren und Zusammenh\u00e4nge aktiv wiederholen.**

\u27a1\ufe0f **[Lernkarten-Trainer mit einem Beispielstapel \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.1.1)**

Dieses Projekt verbindet thematisch geordnete Mathematik-Lernkarten mit einem browserbasierten Trainer. Die Sammlung befindet sich im Aufbau und wird schrittweise erweitert. Karteninhalte und Trainer sind getrennt: Neue Stapel k\u00f6nnen als JSON-Dateien erg\u00e4nzt werden.

## Lernprinzip und Funktionen

- Vorderseite zun\u00e4chst selbst beantworten, anschlie\u00dfend die R\u00fcckseite aufdecken.
- Bearbeitung in Bl\u00f6cken von bis zu f\u00fcnf Karten.
- Vor- und Zur\u00fcckbl\u00e4ttern sowie Mischen des aktuellen Blocks.
- Aufdeckbare L\u00fcckentexte (Cloze) f\u00fcr entsprechend gestaltete Karten.
- Mathematischer Formelsatz mit KaTeX.
- Anzeige des Bearbeitungsstands innerhalb der aktuellen Sitzung.

Der Trainer unterst\u00fctzt selbstst\u00e4ndige Wiederholung und Selbstkontrolle. Er bewertet Antworten nicht automatisch und ist kein adaptives Spaced-Repetition-System. Die Fortschrittsanzeige ist kein Nachweis des Lernerfolgs.

## Direkt ausprobieren

| Kartensammlung | Einstieg |
|---|---|
| Q1.1.1 | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.1.1) |
| Q1.1.4 | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.1.4) |
| Q1.3 (Sammeldeck) | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.3) |
| Q1.3 \u00b7 e-Funktionen und Wachstum | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.3/e-funktionen-wachstum) |
| Q1.3 \u00b7 Nullstellen | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.3/nullstellen) |
| Q1.3 \u00b7 Extrempunkte | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q1.3/extrempunkte) |
| Graphisches Ableiten (E.2) | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=E.2/graphisches-ableiten) |
| Periodische Prozesse | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=E5.1/periodische-prozesse) |
| Ableitung von Sinus und Kosinus | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=E.5.2/ableitung-sinus-kosinus) |
| Ableitung mit der Kettenregel | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=E5.3/ableitung-mit-kettenregel) |
| Q3.2 \u00b7 Bernoulli-Formel am Galton-Brett | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=Q3.2/bernoulli-formel) |
| Tag der offenen T\u00fcr (Mittelstufe, leicht) | [Trainer \u00f6ffnen](https://schreeckkai.github.io/Lernkarten/trainer.html?deck=ToT/tag-der-offenen-tuer) |

## Eigene Karten erg\u00e4nzen

Der Trainer l\u00e4dt \u00fcber den URL-Parameter `deck` eine JSON-Datei. Der Parameter enth\u00e4lt den Pfad **ohne** die Endung `.json`.

Beispiel f\u00fcr einen einfachen Stapel:

```json
[
  {
    "front": "Was beschreibt eine Ableitung an einer Stelle?",
    "back": "Die lokale \u00c4nderungsrate beziehungsweise die Steigung der Tangente."
  }
]
```

Eine Datei `mein-stapel.json` l\u00e4sst sich \u00fcber `trainer.html?deck=mein-stapel` ausw\u00e4hlen. Inhalt, mathematische Richtigkeit und Darstellung neuer Karten sollten vor dem Einsatz gepr\u00fcft werden.

## Sammeldecks

Jedes Thema liegt als **Unterdeck** im Halbjahresordner (z. B. `Q1.3/nullstellen.json`). Das zugeh\u00f6rige **Sammeldeck** im Repo-Root (z. B. `Q1.3.json`) vereint alle Unterdecks des Halbjahres in fester Reihenfolge und wird bei jedem neuen Thema neu erzeugt.

- Unterricht und Edumap verlinken das Unterdeck (Stundenthema).
- Wiederholung \u00fcber alle Themen des Halbjahbers l\u00e4uft \u00fcber das Sammeldeck - die Durchmischung wirkt als verteiltes Wiederholen.
- Beim Anlegen eines Themas: Unterdeck erg\u00e4nzen, dann alle Unterdecks des Ordners in Reihenfolge zum Sammeldeck zusammenf\u00fchren.

## Technischer Aufbau

- `trainer.html`: Trainer mit dynamischem Laden von JSON-Stapeln.
- `karten.html`: weitere Kartenansicht im Repository.
- JSON-Dateien und Themenordner: getrennt gepflegte Lerninhalte.
- HTML, CSS und JavaScript; KaTeX f\u00fcr Formeln; Ver\u00f6ffentlichung \u00fcber GitHub Pages.

F\u00fcr das Laden der Stapel sollte die gehostete Seite oder ein lokaler Webserver verwendet werden; ein blo\u00dfer Doppelklick auf die HTML-Datei kann durch Browserbeschr\u00e4nkungen beim Nachladen von JSON scheitern. Externe Bibliotheken und Webschriften ben\u00f6tigen eine Internetverbindung.

## Entwicklungsstand

Trainer und mehrere Kartensammlungen sind vorhanden. Das Repository enth\u00e4lt au\u00dferdem Testdateien und Platzhalter; nicht jede Datei ist ein fertig aufbereiteter Lernstapel. Ziel ist eine erweiterbare Sammlung f\u00fcr den Mathematikunterricht, keine bereits vollst\u00e4ndige Abdeckung aller Oberstufenthemen.

**Ein Projekt von Kai \u00b7 [GitHub-Profil](https://github.com/schreeckkai)**
