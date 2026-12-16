---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 11.4 Welche Federn bekommt der Dachventilator?

In Kapitel 11.3 hat die Waschmaschine bei $191$ Umdrehungen pro Minute stark
gewackelt. Bei $400$ Umdrehungen pro Minute lief sie ruhiger, obwohl die
Fliehkraft des Wäscheklumpens viermal so groß war. Dieselbe Überlegung brauchen
Ingenieurinnen und Ingenieure immer dann, wenn sie eine Maschine mit einem
rotierenden Teil auf Federn stellen. Jetzt wählen Sie die Federn für einen
Ventilator. Sie gehen dabei dieselben Schritte wie im letzten Abschnitt von
Kapitel 11.3: Kennzahlen berechnen, die Unwucht in die rechte Seite einbauen und
zwei Drehzahlen vergleichen. Bearbeiten Sie die Teile möglichst zu zweit und
der Reihe nach. Die Abbildung zeigt den Ventilator.

```{figure} pics/chap11_ventilator.svg
:alt: Schematische Frontansicht eines Ventilators auf dem Dach. Das runde hellblaue Gehäuse mit einem Laufrad aus fünf Flügeln steht auf einem hellblauen Grundrahmen. Der Grundrahmen ruht auf zwei Federn, die auf grauen Gummiplatten auf dem Dach stehen. Am Ende eines Flügels rechts unten sitzt ein oranger Punkt, der mit Schmutz beschriftet ist. Ein oranger Pfeil zeigt von ihm nach außen und ist mit Fliehkraft beschriftet. Ein oranger Doppelpfeil links neben dem Gehäuse zeigt, dass der Ventilator auf und ab schwingt.
:align: center
:label: fig_chap11_ventilator

Dachventilator auf Federn mit Schmutz an einem Flügel.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

```{admonition} Projekt: Welche Federn bekommt der Dachventilator? (✩✩)
:class: tip
Auf dem Dach einer Werkshalle saugt ein großer Ventilator die warme Luft aus
der Halle. Er steht auf einem Grundrahmen, und der Grundrahmen ruht auf vier
Stahlfedern. Unter den Federn liegen Gummiplatten. Sie bremsen die Bewegung
wie die Stoßdämpfer der Waschmaschine. Auf einem Flügel des Laufrads hat sich
Schmutz festgesetzt. Er wirkt wie der Wäscheklumpen in der Trommel.

Der Monteur hat zwei Federsätze zur Auswahl. Unter dem Ventilator geben die
weichen Federn fast $1\,\text{cm}$ nach, die harten nur $1\,\text{mm}$. Er
möchte deshalb die harten Federn einbauen.

| Größe | Wert |
| --- | --- |
| Masse von Ventilator, Motor und Grundrahmen | $120\,\text{kg}$ |
| Steifigkeit aller Federn, weicher Federsatz | $1.2 \cdot 10^5\,\text{N/m}$ |
| Steifigkeit aller Federn, harter Federsatz | $1.2 \cdot 10^6\,\text{N/m}$ |
| Dämpfungskonstante aller Gummiplatten | $400\,\text{N}\,\text{s/m}$ |
| Masse des Schmutzes | $0.1\,\text{kg}$ |
| Abstand des Schmutzes zur Achse | $0.5\,\text{m}$ |
| Drehzahl im Betrieb | $960\,\text{U/min}$ |
| Höchstens erlaubter Ausschlag im Betrieb | $2\,\text{mm}$ |
| Höchstens erlaubter Ausschlag beim Anlauf | $10\,\text{mm}$ |

Schwingt der Ventilator im Betrieb mit mehr als $2\,\text{mm}$, verschleißen
seine Lager schnell. Beim Anlauf darf er kurz stärker schwingen. Der flexible
Stutzen zum Lüftungskanal hält bis zu $10\,\text{mm}$ aus.

Gesucht ist, mit welchem Federsatz der Ventilator im Betrieb unter
$2\,\text{mm}$ bleibt und ob er dann auch beim Anlauf unter $10\,\text{mm}$
bleibt.
```

Die Achse des Laufrads liegt waagerecht wie die Achse der Trommel in Kapitel
11.3. Streng genommen sitzen Federn und Gummiplatten übereinander. Wir fassen
sie vereinfacht zu einer Feder mit der Steifigkeit $k$ und einem Dämpfer mit der
Dämpfungskonstante $c$ zusammen, die nebeneinander wirken wie bei der
Waschmaschine. Für den Ventilator gilt deshalb dieselbe DGL wie für die Trommel
der Waschmaschine. Wir messen die Auslenkung $x$ wie in Kapitel 11.1 ab der
Ruhelage und zählen sie nach unten positiv. Mit der Masse $m_\text{S}$ des
Schmutzes und seinem Abstand $r$ zur Achse lautet sie

$$m\,\ddot{x}(t) = -k\,x(t) - c\,\dot{x}(t)
+ m_\text{S}\,r\,\Omega^2 \sin(\Omega t).$$

Wie in Kapitel 11.3 nehmen wir an, dass der Ventilator zum Zeitpunkt
$t = 0$ in der Ruhelage steht und sofort mit voller Drehzahl läuft.

Führen Sie zuerst die folgende Zelle aus. Sie enthält die Daten des
Ventilators.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Masse von Ventilator, Motor und Grundrahmen in kg
masse = 120.0

# Steifigkeit aller Federn zusammen in N/m, weicher und harter Federsatz
steifigkeit_weich = 1.2e5
steifigkeit_hart = 1.2e6

# Dämpfungskonstante aller Gummiplatten zusammen in N*s/m
daempfung = 400.0

# Masse des Schmutzes in kg und sein Abstand zur Achse in m
masse_schmutz = 0.1
radius = 0.5

# Drehzahl im Betrieb in U/min
drehzahl = 960.0

# Höchstens erlaubter Ausschlag in mm, im Betrieb und beim Anlauf
grenze_betrieb = 2.0
grenze_anlauf = 10.0
```

````{admonition} Teil 1: Kennzahlen der beiden Federsätze
:class: tip
Berechnen Sie für beide Federsätze die Drehzahl in U/min, bei der Resonanz
auftritt, und den Dämpfungsgrad wie in Kapitel 11.3. Verwenden Sie Namen wie
`drehzahl_resonanz_weich` und `daempfungsgrad_hart`.

Berechnen Sie dann die Kreisfrequenz `kreisfrequenz` und die Fliehkraft
`fliehkraft` des Schmutzes bei $960$ Umdrehungen pro Minute. Geben Sie alle
Werte aus.

Mit welchem Federsatz erwarten Sie im Betrieb den größeren Ausschlag?
Begründen Sie Ihre Vorhersage mit den Ergebnissen aus Kapitel 11.3.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 1
:class: tip
:class: dropdown
Resonanz tritt auf, wenn sich das Laufrad so oft pro Minute dreht, wie der
Ventilator von selbst schwingt. Eine Schwingung dauert
$T_0 = 2\pi\sqrt{m/k}$, in einer Minute sind es also $60 / T_0$ Schwingungen.
Der Dämpfungsgrad ist $D = c / (2\sqrt{k\,m})$.
```python
# Resonanzdrehzahl in U/min, 60 s geteilt durch die Schwingungsdauer
drehzahl_resonanz_weich = ___
drehzahl_resonanz_hart = ___

# Dämpfungsgrad beider Federsätze
daempfungsgrad_weich = ___
daempfungsgrad_hart = ___

# Kreisfrequenz in rad/s und Fliehkraft in N im Betrieb
kreisfrequenz = ___
fliehkraft = ___

print(f'Weiche Federn: Resonanz bei {drehzahl_resonanz_weich:.0f} U/min, '
      f'D = {daempfungsgrad_weich:.3f}')
print(f'Harte Federn: Resonanz bei {drehzahl_resonanz_hart:.0f} U/min, '
      f'D = {daempfungsgrad_hart:.3f}')
print(f'Fliehkraft bei {drehzahl:.0f} U/min: {fliehkraft:.1f} N')
```
````

````{admonition} Lösung Teil 1
:class: tip
:class: dropdown
```python
# Resonanzdrehzahl in U/min, 60 s geteilt durch die Schwingungsdauer
drehzahl_resonanz_weich = 60 / (2 * np.pi * np.sqrt(masse / steifigkeit_weich))
drehzahl_resonanz_hart = 60 / (2 * np.pi * np.sqrt(masse / steifigkeit_hart))

# Dämpfungsgrad beider Federsätze
daempfungsgrad_weich = daempfung / (2 * np.sqrt(steifigkeit_weich * masse))
daempfungsgrad_hart = daempfung / (2 * np.sqrt(steifigkeit_hart * masse))

# Kreisfrequenz in rad/s und Fliehkraft in N im Betrieb
kreisfrequenz = 2 * np.pi * drehzahl / 60
fliehkraft = masse_schmutz * radius * kreisfrequenz**2

print(f'Weiche Federn: Resonanz bei {drehzahl_resonanz_weich:.0f} U/min, '
      f'D = {daempfungsgrad_weich:.3f}')
print(f'Harte Federn: Resonanz bei {drehzahl_resonanz_hart:.0f} U/min, '
      f'D = {daempfungsgrad_hart:.3f}')
print(f'Fliehkraft bei {drehzahl:.0f} U/min: {fliehkraft:.1f} N')
```
Ausgabe:

```text
Weiche Federn: Resonanz bei 302 U/min, D = 0.053
Harte Federn: Resonanz bei 955 U/min, D = 0.017
Fliehkraft bei 960 U/min: 505.3 N
```
Mit den weichen Federn liegt die Resonanz bei $302$ Umdrehungen pro Minute,
also weit unter der Drehzahl im Betrieb. Das ist wie bei der Waschmaschine,
die bei $400$ oder $1400$ Umdrehungen pro Minute ruhig lief. Mit den harten
Federn liegt die Resonanz bei $955$ Umdrehungen pro Minute, fast genau bei den
$960$ im Betrieb. Wir erwarten deshalb mit den harten Federn den viel größeren
Ausschlag.

Dazu kommt, dass beide Federsätze dieselben Gummiplatten haben. Bei den harten
Federn ist die kritische Dämpfung größer, deshalb ist der Dämpfungsgrad nur
ein Drittel so groß. Die Gummiplatten bremsen eine Resonanz dort also noch
schlechter.
````

````{admonition} Teil 2: Weiche Federn im Betrieb
:class: tip
Schreiben Sie eine Funktion `ventilator_weich(t, zustand)` für die rechte
Seite mit den weichen Federn. Prüfen Sie sie am Zustand `[0.001, 0.0]`, also
$1\,\text{mm}$ unter der Ruhelage in Ruhe. Weil die Unwuchtkraft mit
`np.sin()` berechnet wird, geben Sie die beiden Werte am besten einzeln mit
einem f-String aus:

```python
aenderung = ventilator_weich(0, [0.001, 0.0])
print(f'Geschwindigkeit: {aenderung[0]:.2f} m/s, '
      f'Beschleunigung: {aenderung[1]:.2f} m/s^2')
```

Lösen Sie das System dann mit `solve_ivp()` für fünf Sekunden und lassen Sie
jede Millisekunde einen Wert ausgeben. Zeichnen Sie die Auslenkung in mm über
der Zeit. Markieren Sie die Grenze von $2\,\text{mm}$ nach oben und nach unten
mit zwei gestrichelten Linien wie in Kapitel 11.3.

Wie groß ist der Ausschlag, nachdem der Ventilator eingeschwungen ist? Warum
ist er am Anfang größer? Hält der Ventilator die Grenze ein?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 2
:class: tip
:class: dropdown
Die Funktion ist `schwingung_unwucht()` aus Kapitel 11.3 mit der Steifigkeit
der weichen Federn.
```python
def ventilator_weich(t, zustand):
    """Änderung des Zustands des Ventilators auf weichen Federn."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = ___
    daempferkraft = ___
    unwuchtkraft = ___

    beschleunigung = ___
    return [geschwindigkeit, beschleunigung]

# Test: 1 mm unter der Ruhelage, in Ruhe
aenderung = ventilator_weich(0, [0.001, 0.0])
print(f'Geschwindigkeit: {aenderung[0]:.2f} m/s, '
      f'Beschleunigung: {aenderung[1]:.2f} m/s^2')

# Fünf Sekunden simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 5, 5001)
loesung_weich = solve_ivp(___, (0, 5), [___, ___], t_eval=zeitpunkte)
auslenkung_weich_mm = ___

# Diagramm: Auslenkung in mm mit der Grenze im Betrieb
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(___, ___)
ax.axhline(___, color='gray', linestyle='--', label='Grenze')
ax.axhline(___, color='gray', linestyle='--')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Auslenkung in mm')
ax.set_title('Weiche Federn bei 960 U/min')
ax.legend()
ax.grid(True)
plt.show()
```
````

````{admonition} Lösung Teil 2
:class: tip
:class: dropdown
```python
def ventilator_weich(t, zustand):
    """Änderung des Zustands des Ventilators auf weichen Federn.

    zustand[0] ist die Auslenkung in m, zustand[1] die Geschwindigkeit in m/s.
    Rückgabe in derselben Reihenfolge: Geschwindigkeit, Beschleunigung.
    """
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = -steifigkeit_weich * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    unwuchtkraft = fliehkraft * np.sin(kreisfrequenz * t)

    beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
    return [geschwindigkeit, beschleunigung]

# Test: 1 mm unter der Ruhelage, in Ruhe
aenderung = ventilator_weich(0, [0.001, 0.0])
print(f'Geschwindigkeit: {aenderung[0]:.2f} m/s, '
      f'Beschleunigung: {aenderung[1]:.2f} m/s^2')

# Fünf Sekunden simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 5, 5001)
loesung_weich = solve_ivp(ventilator_weich, (0, 5), [0.0, 0.0],
                          t_eval=zeitpunkte)
auslenkung_weich_mm = loesung_weich.y[0] * 1000

# Diagramm: Auslenkung in mm mit der Grenze im Betrieb
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, auslenkung_weich_mm)
ax.axhline(grenze_betrieb, color='gray', linestyle='--', label='Grenze')
ax.axhline(-grenze_betrieb, color='gray', linestyle='--')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Auslenkung in mm')
ax.set_title('Weiche Federn bei 960 U/min')
ax.legend()
ax.grid(True)
plt.show()
```
Ausgabe:

```text
Geschwindigkeit: 0.00 m/s, Beschleunigung: -1.00 m/s^2
```
Beim Test zieht die Feder mit $120\,\text{N}$ nach oben. Zum Zeitpunkt
$t = 0$ ist der Sinus null, die Unwucht wirkt also noch nicht. Die
Beschleunigung von $1\,\text{m/s}^2$ zeigt nach oben, zur Ruhelage hin.

Am Anfang schwingt der Ventilator mit bis zu $1.8\,\text{mm}$. Wie bei der
Waschmaschine stößt der plötzliche Start den Ventilator an, und er schwingt
zusätzlich mit seiner eigenen Frequenz. Diesen Anteil bauen die Gummiplatten
in etwa zwei Sekunden ab. Danach schwingt der Ventilator nur noch im Takt der
Drehzahl, mit knapp $0.5\,\text{mm}$. Das ist ein Viertel der erlaubten
$2\,\text{mm}$.
````

````{admonition} Teil 3: Harte Federn im Betrieb
:class: tip
Schreiben Sie eine zweite Funktion `ventilator_hart(t, zustand)` für die harten
Federn und prüfen Sie sie wie in Teil 2 am Zustand `[0.001, 0.0]`. Lösen Sie
das System wieder für fünf Sekunden und speichern Sie das Ergebnis unter einem
neuen Namen, zum Beispiel `loesung_hart`.

Zeichnen Sie die Auslenkung beider Federsätze in zwei Subplots untereinander.
Das Diagramm ist schon vorbereitet, Sie ergänzen nur die Lücken:

```python
# Diagramm: Auslenkung in mm für beide Federsätze
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(7, 6))

ax[0].plot(zeitpunkte, ___)
ax[0].set_title('Weiche Federn bei 960 U/min')

ax[1].plot(zeitpunkte, ___, color='tab:orange')
ax[1].set_title('Harte Federn bei 960 U/min')

for einzelachse in ax:
    einzelachse.axhline(grenze_betrieb, color='gray', linestyle='--')
    einzelachse.axhline(-grenze_betrieb, color='gray', linestyle='--')
    einzelachse.set_xlabel('Zeit in s')
    einzelachse.set_ylabel('Auslenkung in mm')
    einzelachse.set_ylim(-15, 15)
    einzelachse.grid(True)

plt.tight_layout()
plt.show()
```

Wie groß ist der Ausschlag mit den harten Federn? Welchen Federsatz soll der
Monteur einbauen?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 3
:class: tip
:class: dropdown
Kopieren Sie Ihre Funktion aus Teil 2 und ändern Sie den Namen der Funktion und
die Steifigkeit. Die Zeitpunkte aus Teil 2 können Sie übernehmen.
```python
def ventilator_hart(t, zustand):
    """Änderung des Zustands des Ventilators auf harten Federn."""
    ___

# Test: 1 mm unter der Ruhelage, in Ruhe
aenderung = ventilator_hart(0, [0.001, 0.0])
print(f'Geschwindigkeit: {aenderung[0]:.2f} m/s, '
      f'Beschleunigung: {aenderung[1]:.2f} m/s^2')

loesung_hart = solve_ivp(___, (0, 5), [0.0, 0.0], t_eval=zeitpunkte)
auslenkung_hart_mm = ___

# Diagramm wie in der Aufgabe
```
````

````{admonition} Lösung Teil 3
:class: tip
:class: dropdown
```python
def ventilator_hart(t, zustand):
    """Änderung des Zustands des Ventilators auf harten Federn."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = -steifigkeit_hart * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    unwuchtkraft = fliehkraft * np.sin(kreisfrequenz * t)

    beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
    return [geschwindigkeit, beschleunigung]

# Test: 1 mm unter der Ruhelage, in Ruhe
aenderung = ventilator_hart(0, [0.001, 0.0])
print(f'Geschwindigkeit: {aenderung[0]:.2f} m/s, '
      f'Beschleunigung: {aenderung[1]:.2f} m/s^2')

loesung_hart = solve_ivp(ventilator_hart, (0, 5), [0.0, 0.0],
                         t_eval=zeitpunkte)
auslenkung_hart_mm = loesung_hart.y[0] * 1000

# Diagramm: Auslenkung in mm für beide Federsätze
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(7, 6))

ax[0].plot(zeitpunkte, auslenkung_weich_mm)
ax[0].set_title('Weiche Federn bei 960 U/min')

ax[1].plot(zeitpunkte, auslenkung_hart_mm, color='tab:orange')
ax[1].set_title('Harte Federn bei 960 U/min')

for einzelachse in ax:
    einzelachse.axhline(grenze_betrieb, color='gray', linestyle='--')
    einzelachse.axhline(-grenze_betrieb, color='gray', linestyle='--')
    einzelachse.set_xlabel('Zeit in s')
    einzelachse.set_ylabel('Auslenkung in mm')
    einzelachse.set_ylim(-15, 15)
    einzelachse.grid(True)

plt.tight_layout()
plt.show()
```
Ausgabe:

```text
Geschwindigkeit: 0.00 m/s, Beschleunigung: -10.00 m/s^2
```
Die harten Federn ziehen beim Test zehnmal so stark wie die weichen, die
Beschleunigung ist deshalb zehnmal so groß.

Mit den harten Federn schaukelt sich der Ventilator auf. Schon nach gut einer
Zehntelsekunde ist die Grenze von $2\,\text{mm}$ überschritten, nach einer
Sekunde schwingt er mit $10\,\text{mm}$ und nach etwa drei Sekunden mit
$12\,\text{mm}$. Das ist das Sechsfache der Grenze und rund das
Fünfundzwanzigfache des Ausschlags mit den weichen Federn. Der Monteur muss
also die weichen Federn einbauen, auch wenn sie unter dem Ventilator stärker
nachgeben.
````

````{admonition} Teil 4: Anlauf mit den weichen Federn
:class: tip
Beim Einschalten fährt der Motor die Drehzahl von null auf $960$ Umdrehungen
pro Minute hoch. Mit den weichen Federn muss der Ventilator dabei durch die
Resonanz bei $302$ Umdrehungen pro Minute. Wir rechnen den ungünstigsten Fall:
Der Ventilator läuft fünf Sekunden lang mit genau dieser Drehzahl.

Berechnen Sie die Kreisfrequenz `kreisfrequenz_anlauf` und die Fliehkraft
`fliehkraft_anlauf` bei $302$ Umdrehungen pro Minute. Schreiben Sie eine
Funktion `ventilator_anlauf(t, zustand)` mit den weichen Federn und dieser
Fliehkraft. Lösen Sie das System für fünf Sekunden und zeichnen Sie die
Auslenkung in mm mit der Grenze von $10\,\text{mm}$.

Bleibt der Ventilator unter der Grenze? Warum schwingt er bei $302$
Umdrehungen pro Minute stärker als bei $960$, obwohl die Fliehkraft viel
kleiner ist?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 4
:class: tip
:class: dropdown
Gehen Sie vor wie bei `schwingung_unwucht_400()` in Kapitel 11.3. Die Variablen
`kreisfrequenz` und `fliehkraft` überschreiben Sie nicht, sonst rechnen die
Funktionen aus Teil 2 und Teil 3 unbemerkt mit der Drehzahl beim Anlauf.
```python
# Kreisfrequenz in rad/s und Fliehkraft in N bei 302 U/min
kreisfrequenz_anlauf = ___
fliehkraft_anlauf = ___
print(f'Fliehkraft bei 302 U/min: {fliehkraft_anlauf:.1f} N')

def ventilator_anlauf(t, zustand):
    """Änderung des Zustands des Ventilators auf weichen Federn bei 302 U/min."""
    ___

loesung_anlauf = solve_ivp(___, (0, 5), [0.0, 0.0], t_eval=zeitpunkte)
auslenkung_anlauf_mm = ___

# Diagramm wie in Teil 2, mit der Grenze beim Anlauf
```
````

````{admonition} Lösung Teil 4
:class: tip
:class: dropdown
```python
# Kreisfrequenz in rad/s und Fliehkraft in N bei 302 U/min
kreisfrequenz_anlauf = 2 * np.pi * 302 / 60
fliehkraft_anlauf = masse_schmutz * radius * kreisfrequenz_anlauf**2
print(f'Fliehkraft bei 302 U/min: {fliehkraft_anlauf:.1f} N')

def ventilator_anlauf(t, zustand):
    """Änderung des Zustands des Ventilators auf weichen Federn bei 302 U/min."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = -steifigkeit_weich * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    unwuchtkraft = fliehkraft_anlauf * np.sin(kreisfrequenz_anlauf * t)

    beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
    return [geschwindigkeit, beschleunigung]

loesung_anlauf = solve_ivp(ventilator_anlauf, (0, 5), [0.0, 0.0],
                           t_eval=zeitpunkte)
auslenkung_anlauf_mm = loesung_anlauf.y[0] * 1000

# Diagramm: Auslenkung in mm mit der Grenze beim Anlauf
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, auslenkung_anlauf_mm)
ax.axhline(grenze_anlauf, color='gray', linestyle='--', label='Grenze')
ax.axhline(-grenze_anlauf, color='gray', linestyle='--')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Auslenkung in mm')
ax.set_title('Weiche Federn bei 302 U/min')
ax.legend()
ax.grid(True)
plt.show()
```
Ausgabe:

```text
Fliehkraft bei 302 U/min: 50.0 N
```
Der Ventilator schaukelt sich auf und schwingt nach etwa drei Sekunden mit
knapp $4\,\text{mm}$. Das ist weniger als die Hälfte der erlaubten
$10\,\text{mm}$. In Wirklichkeit läuft der Motor in wenigen Sekunden durch
diese Drehzahl, der Ausschlag hat dann gar nicht die Zeit, ganz anzuwachsen.

Die Fliehkraft ist bei $302$ Umdrehungen pro Minute nur ein Zehntel so groß
wie im Betrieb, und doch ist der Ausschlag achtmal so groß. Bei $302$
Umdrehungen pro Minute trifft die Unwucht die Eigenfrequenz des Ventilators
auf den weichen Federn. Das ist Resonanz, wie bei der Waschmaschine bei $191$
Umdrehungen pro Minute.
````

```{admonition} Abschlussfrage
:class: tip
1. Der Monteur meint: „Härtere Federn geben weniger nach, also wackelt der
   Ventilator weniger.“ Wann hat er recht, und warum stimmt es für unseren
   Ventilator im Betrieb nicht?
2. Was raten Sie dem Betreiber, außer die weichen Federn einzubauen? Welche
   Annahme unseres Modells macht das Ergebnis beim Anlauf eher zu ungünstig?
```

````{admonition} Lösung Abschlussfrage
:class: tip
:class: dropdown
1. Der Monteur hat recht, solange sich die Kraft nur langsam ändert. Das
   Gewicht des Ventilators drückt die weichen Federn um fast $1\,\text{cm}$
   zusammen, die harten nur um $1\,\text{mm}$. Bei einer schnell wechselnden
   Kraft entscheidet dagegen, wo die Resonanz liegt. Die harten Federn legen
   sie mit $955$ Umdrehungen pro Minute fast genau auf die Drehzahl im
   Betrieb. Die weichen Federn legen sie weit darunter. Oberhalb der Resonanz
   kommt der träge Ventilator der schnell wechselnden Kraft nicht hinterher und
   schwingt nur wenig.
2. Der Betreiber sollte das Laufrad reinigen lassen. Die Fliehkraft ist
   proportional zur Masse des Schmutzes. Ohne Schmutz verschwindet die Ursache
   der Schwingung, und auch die Lager werden geschont. Beim Anlauf haben wir
   angenommen, dass der Ventilator fünf Sekunden lang genau mit der
   Resonanzdrehzahl läuft. In Wirklichkeit fährt der Motor schnell hoch, und
   der Ausschlag bleibt unter den knapp $4\,\text{mm}$ aus Teil 4.
````

````{admonition} Zusatzaufgabe: Kraft auf das Dach (✩✩✩)
:class: tip
Federn und Gummiplatten stützen sich auf dem Dach ab. Schwingt der Ventilator,
drücken sie zusätzlich zu seinem Gewicht mit der Kraft

$$F_\text{Dach} = k\,x + c\,v$$

auf das Dach. Diese Kraft spürt man im Gebäude als Brummen.

1. Berechnen Sie die Kraft auf das Dach für beide Federsätze im Betrieb. Nutzen
   Sie dazu die Lösungen aus Teil 2 und Teil 3. Geben Sie jeweils den größten
   Betrag in der letzten Sekunde aus, also ab dem Index $4000$.
2. Vergleichen Sie beide Werte mit der Fliehkraft des Schmutzes und mit dem
   Gewicht des Ventilators.
3. Beantworten Sie ohne Code: Warum geben die weichen Federn weniger Kraft an
   das Dach weiter, als die Fliehkraft am Laufrad zieht?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung Zusatzaufgabe
:class: tip
:class: dropdown
1. Wir berechnen die Kraft mit den Arrays der beiden Lösungen:

   ```python
   # Teilaufgabe 1: Kraft auf das Dach in N zu jedem Zeitpunkt
   kraft_dach_weich = (steifigkeit_weich * loesung_weich.y[0]
                       + daempfung * loesung_weich.y[1])
   kraft_dach_hart = (steifigkeit_hart * loesung_hart.y[0]
                      + daempfung * loesung_hart.y[1])

   # Teilaufgabe 1: größter Betrag in der letzten Sekunde
   kraft_max_weich = np.max(np.abs(kraft_dach_weich[4000:]))
   kraft_max_hart = np.max(np.abs(kraft_dach_hart[4000:]))

   print(f'Kraft auf das Dach, weiche Federn: {kraft_max_weich:.0f} N')
   print(f'Kraft auf das Dach, harte Federn: {kraft_max_hart:.0f} N')
   ```

   Ausgabe:

   ```text
   Kraft auf das Dach, weiche Federn: 59 N
   Kraft auf das Dach, harte Federn: 14452 N
   ```

2. Die Fliehkraft beträgt $505\,\text{N}$, das Gewicht des Ventilators
   $120 \cdot 9.81 \approx 1177\,\text{N}$. Die weichen Federn geben nur
   $59\,\text{N}$ an das Dach weiter, also rund 12 Prozent der Fliehkraft. Die
   harten Federn drücken mit über $14\,\text{kN}$ auf das Dach, das ist fast
   das Dreißigfache der Fliehkraft und mehr als das Zwölffache des Gewichts.
   In Ruhe sind die harten Federn nur um $1\,\text{mm}$ zusammengedrückt, der
   Ventilator schwingt aber mit $12\,\text{mm}$. Die Federn müssten ihn also
   nach unten ziehen. Sind sie nicht fest verschraubt, hebt der Ventilator ab
   und schlägt bei jeder Umdrehung auf das Dach. Unser lineares Modell gilt
   dann nicht mehr. Für die Entscheidung reicht es trotzdem, denn die harten
   Federn kommen ohnehin nicht in Frage.
3. Der Ventilator schwingt mit den weichen Federn nur knapp $0.5\,\text{mm}$.
   Die weichen Federn werden dabei kaum zusammengedrückt und drücken nur mit
   $1.2 \cdot 10^5 \cdot 0.00046 \approx 55\,\text{N}$ auf das Dach. Den Rest
   der Fliehkraft braucht der Ventilator, um seine eigene Masse hin und her zu
   beschleunigen. Er nimmt die Fliehkraft also mit seiner Trägheit auf, und
   nur wenig davon kommt im Gebäude an.
````
