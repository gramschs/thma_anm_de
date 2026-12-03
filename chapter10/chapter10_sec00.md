---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# Vorbereitung

In den Kapiteln 10.1 bis 10.4 lösen wir Differentialgleichungen numerisch,
zuerst mit dem Euler-Verfahren und dann mit `solve_ivp()` aus SciPy. Dafür
brauchen Sie etwas Mathematik, Python und Physik, die Sie aus früheren
Semestern und Kapiteln kennen. Prüfen Sie vor der Vorlesung mit dem Quiz auf
dieser Seite, ob alles sitzt. Das dauert rund zehn Minuten. Für jedes Thema,
bei dem Sie Fehler machen, finden Sie unter dem Quiz, was Sie wiederholen
können.

## Das sollten Sie mitbringen

Aus der **Mathematik** sollten Sie Folgendes können:

* die Ableitung als Änderungsrate mit Einheit deuten, zum Beispiel in Kelvin
  pro Sekunde, und damit abschätzen, wie stark sich eine Größe in kurzer Zeit
  ändert
* den Vorwärtsdifferenzenquotienten aus Messwerten berechnen
* eine abklingende e-Funktion wie $20 + 25\,e^{-t/20}$ auswerten
* aus der Fehlerordnung eines Verfahrens vorhersagen, wie sich der Fehler beim
  Halbieren der Schrittweite ändert

In **Python** sollten Sie Folgendes können:

* eine Funktion ohne Klammern als Argument an eine andere Funktion übergeben
* mit `for`, `if` und `break` den ersten Eintrag suchen, der eine Bedingung
  erfüllt
* ein Array mit `np.zeros()` anlegen und in einer Schleife füllen, in der jeder
  Eintrag aus dem vorherigen folgt
* bei einem zweidimensionalen Array die Form mit `.shape` ablesen und mit
  `y[0, -1]` auf einen Eintrag zugreifen

Aus der **Physik** sollten Sie Folgendes kennen und können:

* die Wärme aus Leistung und Zeit berechnen und daraus mit der Wärmekapazität
  die Temperaturänderung
* das Newtonsche Gesetz $m\,a = F$ anwenden, wenn zwei Kräfte
  entgegengesetzt wirken

Die Anwendungen in Part 10, also Laden des E-Autos, Tank, Elektromotor und
Paketabwurf, erklären die Kapitel selbst. Ausflussgesetz, thermischen
Widerstand und Luftwiderstand brauchen Sie vorher nicht zu kennen.

## Vorkenntnis-Check

Das Quiz stellt zehn Fragen zu den drei Themen. Am Ende sehen Sie, wie viele
Fragen Sie pro Thema richtig beantwortet haben. Ihr Lernstand bleibt in Ihrem
Browser gespeichert. Beim nächsten Durchlauf kommen die falsch beantworteten
Fragen zuerst. Ein Klick auf das Bild startet das Quiz, das Kreuz oben rechts
schließt es wieder.

% <!-- markdownlint-disable -->
<details class="applet-overlay">
<summary>
<img src="pics/chap10_sec00_quiz_vorschau.png"
  alt="Vorschau des Vorkenntnis-Checks. Klicken Sie, um das Quiz zu starten.">
</summary>
<div class="applet-container">
<iframe
  title="Vorkenntnis-Check zu Kapitel 10"
  src="https://gramschs.github.io/thma_anm_assets/interactive/chapter10/chap10_sec00_quiz.html"
  width="100%"
  frameborder="0"
  scrolling="auto">
</iframe>
</div>
</details>

% <!-- markdownlint-enable -->

## Was Sie wiederholen können

### Mathematik

```{admonition} Aus der Mathematik: Änderungsrate, e-Funktion, Fehlerordnung
:class: note
Die Ableitung $\dot{T}(t)$ gibt an, wie schnell sich eine Größe $T$ zum
Zeitpunkt $t$ ändert. Ihre Einheit ist die Einheit von $T$ geteilt durch die
Zeiteinheit, zum Beispiel Kelvin pro Sekunde. Bleibt die Änderungsrate eine
kurze Zeit $\Delta t$ lang ungefähr gleich, ändert sich $T$ um ungefähr
$\dot{T} \cdot \Delta t$. Bei $\dot{T} = 0.05\,\text{K/s}$ steigt die
Temperatur in einer Minute also um etwa
$0.05\,\text{K/s} \cdot 60\,\text{s} = 3\,\text{K}$.

Liegen nur Messwerte im Abstand $\Delta t$ vor, ersetzt der
**Vorwärtsdifferenzenquotient** die Ableitung:

$$\dot{s}(t_k) \approx \frac{s_{k+1} - s_k}{\Delta t}.$$

Er verwendet den Wert zum Zeitpunkt $t_k$ und den nächsten Wert. Der
Rückwärtsdifferenzenquotient verwendet stattdessen den vorherigen Wert, der
zentrale Differenzenquotient den vorherigen und den nächsten.

Eine **abklingende e-Funktion** wie $T(t) = 20 + 25\,e^{-t/20}$ beginnt bei
$T(0) = 20 + 25 = 45$ und nähert sich mit wachsendem $t$ immer langsamer dem
Wert $20$, ohne ihn zu erreichen. Wegen $e^{-1} \approx 0.37$ ist nach
$t = 20$ noch gut ein Drittel des Abstands übrig:
$T(20) = 20 + 25\,e^{-1} \approx 29.2$.

Hat ein Verfahren die **Fehlerordnung** $p$, ist sein Fehler ungefähr
proportional zu $\Delta t^p$. Halbieren wir die Schrittweite, sinkt der Fehler
etwa auf $1/2^p$, bei Fehlerordnung 2 also auf ein Viertel.
```

### Python

Alle nötigen Werkzeuge kamen in früheren Kapiteln vor. Wiederholen Sie dort,
was im Quiz nicht gesessen hat:

* eine Funktion als Argument übergeben, `zentral()`: Abschnitt "Wie genau ist
  der Differenzenquotient?" in [Kapitel 7.2](../chapter07/chapter07_sec02.md)
* eine Schleife mit `break` beenden: Abschnitt "Wann sind wir am Ziel?" in
  [Kapitel 8.1](../chapter08/chapter08_sec01.md) und Teil 3 in
  [Kapitel 9.2](../chapter09/chapter09_sec02.md)
* ein Array mit `np.zeros()` anlegen und Wert für Wert aufaddieren: Abschnitt
  "Rechtecke oder Trapeze?" in [Kapitel 9.1](../chapter09/chapter09_sec01.md)
  und Teil 2 in [Kapitel 9.2](../chapter09/chapter09_sec02.md)
* Matrizen und zweidimensionale Arrays: Abschnitt "Wie schreiben wir ein
  Gleichungssystem als Matrix?" in
  [Kapitel 3.1](../chapter03/chapter03_sec01.md)
* alles auf einen Blick: [Spickzettel Python](../chapter01/chapter01_sec06.md)

### Physik

```{admonition} Aus der Physik: Wärme und Kräfte
:class: note
Nimmt ein Körper über die Zeit $\Delta t$ die konstante Leistung $P$ als Wärme
auf, ist die Wärme $Q = P \cdot \Delta t$. Gibt er keine Wärme ab, steigt seine
Temperatur um

$$\Delta T = \frac{Q}{C}.$$

Die **Wärmekapazität** $C$ gibt an, wie viel Energie den Körper um ein Kelvin
erwärmt. Zum Beispiel ergeben $600\,\text{W}$ über $60\,\text{s}$ die Wärme
$36\,000\,\text{J}$. Bei $C = 12\,000\,\text{J/K}$ steigt die Temperatur
damit um $3\,\text{K}$.

Nach dem **Newtonschen Gesetz** ist die Masse mal die Beschleunigung gleich der
Summe aller Kräfte, $m\,a = F$. Wirken zwei Kräfte entgegengesetzt, zählt eine
davon negativ. Auf einen fallenden Körper wirkt nach unten die Gewichtskraft
$m\,g$ mit $g = 9.81\,\text{m/s}^2$ und nach oben der Luftwiderstand $F_W$.
Zählen wir nach unten positiv, gilt

$$m\,a = m\,g - F_W.$$
```
