# Kleiderspenden-Portal – Fallstudie IPWA01-01

Dieses Repository enthält die praktische Ausarbeitung zur Fallstudie im Modul **„Programmierung von Webanwendungsoberflächen“ (IPWA01-01)** der IU Internationalen Hochschule. Ziel der Webanwendung ist die digitale Erfassung und Registrierung von Kleiderspenden für einen gemeinnützigen Verein unter Berücksichtigung verschiedener Übergabewege und Endgeräte.

---

##  Übersicht & Kernfunktionen

Die Webanwendung deckt zwei zentrale Szenarien für Spenderinnen und Spender ab sowie eine abschließende Zusammenfassung:

1. **Persönliche Übergabe an der Geschäftsstelle (Tablet-Modus):**
   * Speziell für die Erfassung an einem vor Ort bereitgestellten Tablet konzipiert.
   * Bei Auswahl von *„Übergabe an der Geschäftsstelle“* wird der Adressbereich dynamisch ausgeblendet.
   * Es müssen lediglich die Art der Kleidung und das gewünschte Krisengebiet aus Dropdown-Listen ausgewählt werden.
   * Als Übergabeort wird standardmäßig die Geschäftsstelle (Musterstraße 1, 10115 Berlin) hinterlegt.

2. **Abholung durch ein Sammelfahrzeug:**
   * Bei Auswahl von *„Abholung“* wird die Eingabemaske für die Abholadresse (Straße, Hausnummer, PLZ, Wohnort) dynamisch eingeblendet.
   * **Postleitzahlen-Validierung:** Das Sammelfahrzeug bedient ausschließlich das Einzugsgebiet der Geschäftsstelle. Es wird clientseitig geprüft, ob die ersten beiden Ziffern der Postleitzahl mit denen der Geschäftsstelle übereinstimmen (PLZ-Bereich `10xxx`).

3. **Bestätigungsansicht:**
   * Nach erfolgreicher Validierung wird das Formular ausgeblendet und eine strukturierte Bestätigungstabelle eingeblendet.
   * Ausgegeben werden: Übergabeart, Art der Kleidung, Krisengebiet, Datum, Uhrzeit und der bestätigte Ort.

---

##  Verwendete Technologien & Standards

* **HTML5:** Semantische Strukturierung (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
* **CSS3 & Bootstrap 5 (v5.2):**
  * Responsives 12-Spalten-Grid (`col-lg-*`, `col-sm-12`).
  * Mobile Optimierung über den Viewport-Meta-Tag (`<meta name="viewport" ...>`).
* **Vanilla JavaScript (ES6):**
  * DOM-Manipulation und Event-Handling (`onchange`, `onsubmit`).
  * Dynamische Generierung von Datum und Uhrzeit über das `Date`-Objekt.
  * Formularvalidierung (Pflichtfelder, PLZ-Gebietsabgleich).
* **Sicherheit:** Schutz vor Cross-Site-Scripting (XSS) durch konsequente Textknoten-Befüllung mittels `innerText` anstelle von ungesichertem `innerHTML`.

---

##  Projektstruktur

```text
├── index.html   # Hauptseite mit Navigation, Formular und Bestätigungsbereich
├── logo.png     # Vereinslogo im Header
└── README.md    # Projektdokumentation
```
