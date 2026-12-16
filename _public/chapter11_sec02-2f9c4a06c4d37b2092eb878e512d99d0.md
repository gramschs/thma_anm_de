---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 11.2 Wie tief sinkt der Lastenaufzug beim Beladen?

In Kapitel 11.1 haben wir die Trommel einer Waschmaschine schwingen lassen.
Dieselbe DGL beschreibt alles, was an einer Feder hängt, auch eine
Aufzugskabine an ihren Stahlseilen. Jetzt gehen Sie mit einem Lastenaufzug
dieselben Schritte wie bei der Trommel: System aufstellen, mit `solve_ivp()`
lösen und die Schwingungsdauer prüfen. Bearbeiten Sie die Teile möglichst zu
zweit und der Reihe nach.

Die Abbildung zeigt den Aufbau. Die Kabine hängt an Stahlseilen, die über die
**Treibscheibe** zum Gegengewicht laufen. Während des Beladens ist die
Treibscheibe gebremst. Das Gegengewicht spielt für die Kabine deshalb keine
Rolle.

```{figure} pics/chap11_aufzug.svg
:alt: Schematische Ansicht eines Aufzugsschachts. Oben hängt die Treibscheibe an der Decke. Links von ihr führt das Seil der Länge L senkrecht nach unten zur hellblauen Kabine, rechts hängt das graue Gegengewicht. In der Kabine steht eine orange Palette. Links vom Schacht liegt die Etage. Der Kabinenboden liegt etwas tiefer als die Etage, der Abstand ist als Stufe bemaßt.
:align: center
:label: fig_chap11_aufzug

Lastenaufzug mit Palette, Längen nicht maßstäblich, Stufe stark überhöht.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

```{admonition} Projekt: Wie tief sinkt der Lastenaufzug beim Beladen? (✩✩)
:class: tip
In einer Lagerhalle bringt ein Lastenaufzug Paletten in das Obergeschoss. Die
Kabine steht im Erdgeschoss bündig mit dem Hallenboden. Ein Gabelstapler steht
vor der Kabine, schiebt eine Palette mit der Gabel hinein und setzt sie ab. Er
selbst fährt nicht in die Kabine. Beim Absetzen sinkt die Kabine ein, weil sich
die Seile unter der zusätzlichen Last dehnen. Zwischen Hallenboden und
Kabinenboden entsteht eine **Stufe**. Ist sie zu hoch, wird die Schwelle zur
Kante: Beschäftigte stolpern darüber, und Hubwagen bleiben daran hängen.

| Größe | Wert |
| --- | --- |
| Masse der leeren Kabine | $1000\,\text{kg}$ |
| Masse der Palette | $500\,\text{kg}$ |
| Nennlast der Kabine | $1000\,\text{kg}$ |
| Dehnsteifigkeit $E A$ aller Seile zusammen | $2 \cdot 10^7\,\text{N}$ |
| Länge der Seile im Erdgeschoss | $30\,\text{m}$ |
| Höchstens erlaubte Stufe | $20\,\text{mm}$ |

Gesucht ist, wie hoch die Stufe beim Absetzen der Palette wird und ob der
Aufzug auch mit der vollen Nennlast von $1000\,\text{kg}$ unter
$20\,\text{mm}$ bleibt.
```

Ein Seil verhält sich wie ein Stab aus Kapitel 4.1: Es dehnt sich unter Zug
wie eine Feder mit der Steifigkeit

$$k = \frac{E A}{L}.$$

Je länger das Seil, desto weicher ist es. Die leere Kabine hängt in ihrer
Ruhelage, die Seile sind um $s_\text{leer} = m_\text{K}\,g / k$ gedehnt. Mit
der Palette liegt die Ruhelage tiefer, die Seile sind dann um
$s_\text{beladen} = (m_\text{K} + m_\text{P})\,g / k$ gedehnt. Dabei ist
$m_\text{K}$ die Masse der Kabine und $m_\text{P}$ die Masse der Palette.

Wir nehmen an, dass der Gabelstapler die Palette in einem Moment absetzt. In
diesem Moment steht die Kabine noch still an der alten Stelle, also bündig mit
dem Hallenboden. Wie in Kapitel 11.1 messen wir die Auslenkung $x$ ab der
**neuen** Ruhelage und zählen sie nach unten positiv. Die Kabine startet dann
über der neuen Ruhelage, mit

$$x(0) = s_\text{leer} - s_\text{beladen}, \qquad v(0) = 0.$$

Ab diesem Moment gilt dieselbe DGL wie für die Trommel, mit der Masse von
Kabine und Palette zusammen:

$$(m_\text{K} + m_\text{P})\,\ddot{x}(t) = -k\,x(t).$$

Die Stufe ist der Weg, den die Kabine seit dem Start nach unten zurückgelegt
hat, also $x(t) - x(0)$.

Führen Sie zuerst die folgende Zelle aus. Sie enthält die Daten des Aufzugs
und berechnet daraus die Steifigkeit der Seile und die Masse von Kabine und
Palette.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Massen der leeren Kabine und der Palette in kg
masse_kabine = 1000.0
masse_palette = 500.0

# Dehnsteifigkeit E*A aller Seile in N, Seillänge im Erdgeschoss in m
dehnsteifigkeit = 2.0e7
seillaenge = 30.0

# Erdbeschleunigung in m/s^2 und höchstens erlaubte Stufe in cm
g = 9.81
grenze_stufe = 2.0

# Steifigkeit der Seile in N/m und Masse von Kabine und Palette in kg
steifigkeit = dehnsteifigkeit / seillaenge
masse_beladen = masse_kabine + masse_palette
print(f'Steifigkeit der Seile: {steifigkeit:.0f} N/m')
```

````{admonition} Teil 1: Dehnung der Seile und rechte Seite
:class: tip
Gehen Sie in drei Schritten vor:

1. Berechnen Sie die Dehnungen `dehnung_leer` und `dehnung_beladen` der Seile
   in cm, wie die Absenkung in Kapitel 11.1.
2. Berechnen Sie daraus die Auslenkung `start_auslenkung` beim Start in m,
   also $x(0) = s_\text{leer} - s_\text{beladen}$. Geben Sie alle drei Werte
   aus.
3. Schreiben Sie eine Funktion `aufzug(t, zustand)` für die rechte Seite der
   DGL. Prüfen Sie sie am Startzustand mit
   `print(aufzug(0, [start_auslenkung, 0.0]))`.

Warum ist die Auslenkung beim Start negativ? In welche Richtung wird die
Kabine beim Absetzen beschleunigt?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 1
:class: tip
:class: dropdown
Die Dehnung berechnen Sie wie die Absenkung in Kapitel 11.1, einmal mit der
leeren Kabine und einmal mit `masse_beladen`. Die Funktion `aufzug()` ist
`schwingung()` aus Kapitel 11.1 mit einem anderen Namen für die Masse.
```python
# Dehnung der Seile vor und nach dem Beladen in cm
dehnung_leer = ___
dehnung_beladen = ___

# Auslenkung beim Start ab der neuen Ruhelage in m
start_auslenkung = (___ - ___) / 100

print(f'Dehnung leer: {dehnung_leer:.2f} cm')
print(f'Dehnung beladen: {dehnung_beladen:.2f} cm')
print(f'Auslenkung beim Start: {start_auslenkung:.4f} m')

def aufzug(t, zustand):
    """Änderung des Zustands der beladenen Kabine zum Zeitpunkt t in s."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    beschleunigung = ___
    return [___, ___]

# Änderung des Zustands beim Absetzen der Palette
print(aufzug(0, [start_auslenkung, 0.0]))
```
````

````{admonition} Lösung Teil 1
:class: tip
:class: dropdown
```python
# Dehnung der Seile vor und nach dem Beladen in cm
dehnung_leer = masse_kabine * g / steifigkeit * 100
dehnung_beladen = masse_beladen * g / steifigkeit * 100

# Auslenkung beim Start ab der neuen Ruhelage in m
start_auslenkung = (dehnung_leer - dehnung_beladen) / 100

print(f'Dehnung leer: {dehnung_leer:.2f} cm')
print(f'Dehnung beladen: {dehnung_beladen:.2f} cm')
print(f'Auslenkung beim Start: {start_auslenkung:.4f} m')

def aufzug(t, zustand):
    """Änderung des Zustands der beladenen Kabine zum Zeitpunkt t in s.

    zustand[0] ist die Auslenkung in m, zustand[1] die Geschwindigkeit in m/s.
    Rückgabe in derselben Reihenfolge: Geschwindigkeit, Beschleunigung.
    """
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    beschleunigung = -steifigkeit / masse_beladen * auslenkung
    return [geschwindigkeit, beschleunigung]

# Änderung des Zustands beim Absetzen der Palette
print(aufzug(0, [start_auslenkung, 0.0]))
```
Ausgabe:

```text
Dehnung leer: 1.47 cm
Dehnung beladen: 2.21 cm
Auslenkung beim Start: -0.0074 m
[0.0, 3.27]
```
Die $30\,\text{m}$ langen Seile sind deutlich steifer als die Federn der
Waschmaschine. Trotzdem dehnen sie sich unter der leeren Kabine um
$1.47\,\text{cm}$, mit der Palette um $2.21\,\text{cm}$. Die neue Ruhelage
liegt also $0.74\,\text{cm}$ tiefer. Beim Absetzen ist die Kabine noch an der
alten Stelle, also über der neuen Ruhelage. Weil wir nach unten positiv
zählen, ist die Auslenkung negativ. Die Kabine steht still, die Auslenkung
ändert sich also gerade nicht. Die Seile tragen aber nur das Gewicht der
leeren Kabine, die Palette zieht zusätzlich nach unten. Deshalb wird die
Kabine mit $3.27\,\text{m/s}^2$ nach unten beschleunigt, zur neuen Ruhelage
hin.
````

````{admonition} Teil 2: Wie hoch wird die Stufe mit 500 kg?
:class: tip
Lösen Sie das System mit `solve_ivp()` für die erste Sekunde und lassen Sie
jede Millisekunde einen Wert ausgeben. Zeichnen Sie Auslenkung und
Geschwindigkeit wie in Kapitel 11.1 in zwei Subplots untereinander.

Berechnen Sie dann die Stufe `stufe_cm` zu jedem Zeitpunkt und geben Sie die
größte Stufe aus. Lesen Sie die Schwingungsdauer aus dem Diagramm ab und
vergleichen Sie sie mit der Formel $T_0 = 2\pi\sqrt{m/k}$.

Ist die Stufe kleiner als $20\,\text{mm}$? Wie groß ist sie im Vergleich zur
Absenkung in der neuen Ruhelage aus Teil 1?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 2
:class: tip
:class: dropdown
Der Aufruf von `solve_ivp()` und das Diagramm gehen wie in Kapitel 11.1. Die
Stufe ist die Auslenkung minus die Auslenkung beim Start, also minus den
ersten Eintrag des Arrays. Die größte Stufe liefert `np.max()`.
```python
# Eine Sekunde simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 1, 1001)
loesung = solve_ivp(___, (0, 1), [___, ___], t_eval=zeitpunkte)

# Zeile 0: Auslenkung in cm, Zeile 1: Geschwindigkeit in m/s
auslenkung_cm = ___
geschwindigkeit = ___

# Stufe zwischen Hallenboden und Kabinenboden in cm
stufe_cm = auslenkung_cm - ___
stufe_max = ___

# Schwingungsdauer in s nach der Formel
schwingungsdauer = ___

print(f'Größte Stufe: {stufe_max:.2f} cm')
print(f'Schwingungsdauer nach der Formel: {schwingungsdauer:.3f} s')

# Diagramm wie in Kapitel 11.1
```
````

````{admonition} Lösung Teil 2
:class: tip
:class: dropdown
```python
# Eine Sekunde simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 1, 1001)
loesung = solve_ivp(aufzug, (0, 1), [start_auslenkung, 0.0],
                    t_eval=zeitpunkte)

# Zeile 0: Auslenkung in cm, Zeile 1: Geschwindigkeit in m/s
auslenkung_cm = loesung.y[0] * 100
geschwindigkeit = loesung.y[1]

# Stufe zwischen Hallenboden und Kabinenboden in cm
stufe_cm = auslenkung_cm - auslenkung_cm[0]
stufe_max = np.max(stufe_cm)

# Schwingungsdauer in s nach der Formel
schwingungsdauer = 2 * np.pi * np.sqrt(masse_beladen / steifigkeit)

print(f'Größte Stufe: {stufe_max:.2f} cm')
print(f'Schwingungsdauer nach der Formel: {schwingungsdauer:.3f} s')

# Diagramm: Auslenkung und Geschwindigkeit über der Zeit
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(7, 6))

ax[0].plot(zeitpunkte, auslenkung_cm)
ax[0].set_ylabel('Auslenkung in cm')

ax[1].plot(zeitpunkte, geschwindigkeit, color='tab:orange')
ax[1].set_ylabel('Geschwindigkeit in m/s')

for einzelachse in ax:
    einzelachse.set_xlabel('Zeit in s')
    einzelachse.grid(True)

ax[0].set_title('Lastenaufzug mit 500 kg')
plt.tight_layout()
plt.show()
```
Ausgabe:

```text
Größte Stufe: 1.47 cm
Schwingungsdauer nach der Formel: 0.298 s
```
Die Kabine schwingt zwischen $0.74\,\text{cm}$ über und $0.74\,\text{cm}$
unter der neuen Ruhelage. Ganz unten ist sie an den Hochpunkten der oberen
Kurve, zum ersten Mal nach $0.15\,\text{s}$, dann nach $0.45$ und
$0.75\,\text{s}$. Eine Schwingung dauert also etwa $0.30\,\text{s}$, das passt
zur Formel.

Die größte Stufe beträgt $1.47\,\text{cm}$, also weniger als
$20\,\text{mm}$. Sie ist aber doppelt so groß wie die Absenkung von
$0.74\,\text{cm}$, um die die Kabine in der neuen Ruhelage tiefer hängt. Die
Kabine schießt über die neue Ruhelage hinaus. Ohne Dämpfung schwingt sie
außerdem immer weiter, und die Stufe von $1.47\,\text{cm}$ kommt alle
$0.3\,\text{s}$ wieder.
````

````{admonition} Teil 3: Volle Nennlast
:class: tip
Der Gabelstapler setzt jetzt eine Palette mit der vollen Nennlast von
$1000\,\text{kg}$ ab. Schreiben Sie dazu eine zweite Funktion
`aufzug_voll(t, zustand)` mit der Masse `masse_voll`. Überschreiben Sie
`masse_beladen` nicht. Sonst rechnet `aufzug()` beim nächsten Ausführen der
Zelle aus Teil 2 unbemerkt mit der vollen Last. Verwenden Sie auch für die
Dehnung, die Startauslenkung und die Ergebnisse neue Namen, zum Beispiel
`dehnung_voll`, `start_auslenkung_voll` und `loesung_voll`.

Berechnen Sie die größte Stufe und die Schwingungsdauer nach der Formel.
Zeichnen Sie dann die Stufe für beide Lasten über der Zeit. Das Diagramm ist
schon vorbereitet, Sie ergänzen nur die Lücken:

```python
# Diagramm: Stufe über der Zeit für beide Lasten
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, ___, label='500 kg')
ax.plot(zeitpunkte, ___, label='1000 kg')
ax.axhline(grenze_stufe, color='gray', linestyle='--', label='Grenze')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Stufe in cm')
ax.set_title('Stufe zwischen Hallenboden und Kabinenboden')
ax.legend()
ax.grid(True)
plt.show()
```

Hält der Aufzug die $20\,\text{mm}$ auch mit voller Nennlast ein?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 3
:class: tip
:class: dropdown
Kopieren Sie Ihren Code aus Teil 1 und Teil 2 und ändern Sie die Namen wie
in der Aufgabe beschrieben. Die Dehnung der leeren Kabine bleibt gleich, die
können Sie aus Teil 1 übernehmen.
```python
# Masse von Kabine und voller Last in kg
masse_voll = ___

# Dehnung mit voller Last in cm, Auslenkung beim Start in m
dehnung_voll = ___
start_auslenkung_voll = ___

def aufzug_voll(t, zustand):
    """Änderung des Zustands der voll beladenen Kabine zum Zeitpunkt t."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    beschleunigung = ___
    return [geschwindigkeit, beschleunigung]

loesung_voll = solve_ivp(___, (0, 1), [___, 0.0], t_eval=zeitpunkte)
auslenkung_voll_cm = ___
stufe_voll_cm = ___

stufe_max_voll = ___
schwingungsdauer_voll = ___
print(f'Größte Stufe: {stufe_max_voll:.2f} cm')
print(f'Schwingungsdauer nach der Formel: {schwingungsdauer_voll:.3f} s')
```
````

````{admonition} Lösung Teil 3
:class: tip
:class: dropdown
```python
# Masse von Kabine und voller Last in kg
masse_voll = masse_kabine + 1000.0

# Dehnung mit voller Last in cm, Auslenkung beim Start in m
dehnung_voll = masse_voll * g / steifigkeit * 100
start_auslenkung_voll = (dehnung_leer - dehnung_voll) / 100

def aufzug_voll(t, zustand):
    """Änderung des Zustands der voll beladenen Kabine zum Zeitpunkt t."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    beschleunigung = -steifigkeit / masse_voll * auslenkung
    return [geschwindigkeit, beschleunigung]

loesung_voll = solve_ivp(aufzug_voll, (0, 1), [start_auslenkung_voll, 0.0],
                         t_eval=zeitpunkte)
auslenkung_voll_cm = loesung_voll.y[0] * 100
stufe_voll_cm = auslenkung_voll_cm - auslenkung_voll_cm[0]

stufe_max_voll = np.max(stufe_voll_cm)
schwingungsdauer_voll = 2 * np.pi * np.sqrt(masse_voll / steifigkeit)
print(f'Größte Stufe: {stufe_max_voll:.2f} cm')
print(f'Schwingungsdauer nach der Formel: {schwingungsdauer_voll:.3f} s')

# Diagramm: Stufe über der Zeit für beide Lasten
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, stufe_cm, label='500 kg')
ax.plot(zeitpunkte, stufe_voll_cm, label='1000 kg')
ax.axhline(grenze_stufe, color='gray', linestyle='--', label='Grenze')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Stufe in cm')
ax.set_title('Stufe zwischen Hallenboden und Kabinenboden')
ax.legend()
ax.grid(True)
plt.show()
```
Ausgabe:

```text
Größte Stufe: 2.94 cm
Schwingungsdauer nach der Formel: 0.344 s
```
Mit voller Nennlast wird die Stufe $2.94\,\text{cm}$ hoch, die
$20\,\text{mm}$ sind also deutlich überschritten. Die Last ist doppelt so
groß, deshalb ist auch die Stufe doppelt so groß. Die schwerere Kabine
schwingt außerdem langsamer, mit $0.344$ statt $0.298\,\text{s}$. Im Diagramm
liegt die Kurve für $1000\,\text{kg}$ immer wieder über der grauen Grenze.

In der neuen Ruhelage hinge die voll beladene Kabine nur
$2.94 - 1.47 = 1.47\,\text{cm}$ tiefer als die leere. Das wäre unter der
Grenze. Erst das Überschwingen macht die Stufe zu hoch.
````

```{admonition} Abschlussfrage
:class: tip
1. Warum sinkt die Kabine beim Absetzen doppelt so tief ein, wie sie danach
   in der neuen Ruhelage hängt? Begründen Sie mit dem Diagramm aus Teil 2.
2. Der Betreiber fragt, ob der Gabelstapler die volle Nennlast von
   $1000\,\text{kg}$ in der Kabine absetzen darf. Was raten Sie ihm? Welche
   Annahmen unseres Modells machen das Ergebnis eher zu ungünstig?
```

````{admonition} Lösung Abschlussfrage
:class: tip
:class: dropdown
1. Die Kabine schwingt symmetrisch um die neue Ruhelage. Sie startet
   $0.74\,\text{cm}$ darüber und kehrt deshalb $0.74\,\text{cm}$ darunter
   um. Vom Hallenboden aus gemessen sind das zusammen $1.47\,\text{cm}$, also
   das Doppelte. Im Diagramm aus Teil 2 liegen die Tiefpunkte und die
   Hochpunkte der Auslenkung gleich weit von der Nulllinie entfernt. Beim
   Absetzen beschleunigt die Palette die Kabine nach unten. In der neuen
   Ruhelage ist sie am schnellsten und kann deshalb nicht dort anhalten.
2. Nach unserem Modell sollte der Gabelstapler die volle Nennlast nicht auf
   einmal absetzen, denn die Stufe würde mit $2.94\,\text{cm}$ zu hoch. Setzt
   er die Palette dagegen langsam ab, sinkt die Kabine ohne Schwung in die neue
   Ruhelage. Die Stufe bleibt dann bei $1.47\,\text{cm}$ und damit unter der
   Grenze. Das Modell ist aber in zwei Punkten zu ungünstig. Erstens setzt
   kein Gabelstapler eine Palette in einem einzigen Moment ab. Zweitens fehlt
   die Dämpfung, in Wirklichkeit klingt die Schwingung ab. Viele
   Aufzüge fahren die Kabine außerdem mit dem Antrieb wieder bündig, wenn sie
   absinkt. Wie Dämpfung eine Schwingung abklingen lässt, sehen wir in Kapitel
   11.3.
````

````{admonition} Zusatzaufgabe: Phasenporträt beider Lasten (✩✩✩)
:class: tip
Zeichnen Sie die Phasenporträts für beide Lasten in ein gemeinsames Diagramm,
also jeweils die Geschwindigkeit in m/s über der Auslenkung in cm. Markieren
Sie die beiden Startzustände mit einem Punkt.

An welcher Stelle der Kurven ist die Stufe am größten? Warum ist die Kurve
für $1000\,\text{kg}$ doppelt so breit, aber nicht doppelt so hoch?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Zusatzaufgabe
:class: tip
:class: dropdown
Gehen Sie vor wie beim Phasenporträt in Kapitel 11.1, nur mit zwei Kurven.
Die Geschwindigkeit bei voller Last steht in `loesung_voll.y[1]`.
```python
# Phasenporträt für beide Lasten
fig, ax = plt.subplots(figsize=(6, 5))
ax.plot(___, ___, label='500 kg')
ax.plot(___, ___, label='1000 kg')
ax.plot(___, ___, marker='o', color='red', label='Start')
ax.plot(___, ___, marker='o', color='red')
ax.set_xlabel('Auslenkung in cm')
ax.set_ylabel('Geschwindigkeit in m/s')
ax.set_title('Phasenporträt der Kabine')
ax.legend()
ax.grid(True)
plt.show()
```
````

````{admonition} Lösung Zusatzaufgabe
:class: tip
:class: dropdown
```python
# Phasenporträt für beide Lasten
fig, ax = plt.subplots(figsize=(6, 5))
ax.plot(auslenkung_cm, geschwindigkeit, label='500 kg')
ax.plot(auslenkung_voll_cm, loesung_voll.y[1], label='1000 kg')
ax.plot(auslenkung_cm[0], geschwindigkeit[0], marker='o', color='red',
        label='Start')
ax.plot(auslenkung_voll_cm[0], loesung_voll.y[1][0], marker='o',
        color='red')
ax.set_xlabel('Auslenkung in cm')
ax.set_ylabel('Geschwindigkeit in m/s')
ax.set_title('Phasenporträt der Kabine')
ax.legend()
ax.grid(True)
plt.show()
```
Beide Kurven sind geschlossene Ellipsen um die jeweilige Ruhelage. Die Kabine
startet am linken Rand mit der Geschwindigkeit null, also über der Ruhelage.
Die größte Stufe erreicht sie am rechten Rand. Dort steht sie ganz unten
kurz still und kehrt um.

Mit $1000\,\text{kg}$ startet die Kabine doppelt so weit über der Ruhelage,
die Ellipse ist deshalb doppelt so breit. Die höchste Geschwindigkeit steigt
aber nur von $0.16$ auf $0.27\,\text{m/s}$. Die schwerere Kabine schwingt
langsamer und braucht für den doppelten Weg mehr Zeit.
````
