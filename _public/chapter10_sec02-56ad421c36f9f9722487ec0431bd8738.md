---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.2 Wie schnell läuft ein Tank leer?

In Kapitel 10.1 haben wir den Ladezustand eines Akkus mit dem Euler-Verfahren
vorausberechnet. Die Funktion `euler()` ist aber nicht auf das Laden
beschränkt: Alles, was zum Laden gehört, steckt in der rechten Seite, die wir
ihr übergeben. Jetzt setzen Sie sie für einen Tank ein, der über ein Ventil am
Boden leerläuft.
Bearbeiten Sie die Teile möglichst zu zweit und der Reihe nach.

````{admonition} Projekt: Reicht die Wartungspause zum Ablassen? (✩✩)
:class: tip
Eine CNC-Fräsmaschine kühlt und schmiert das Werkzeug mit
**Kühlschmierstoff**, einer Emulsion aus Wasser und Öl. Der Kühlschmierstoff
lagert in einem stehenden, zylindrischen Tank neben der Maschine. Bei der
Wartung wird der Tank geleert und gereinigt. Dazu öffnet ein Mitarbeiter das
Ablassventil am Boden, und der Kühlschmierstoff fließt in einen tiefer
stehenden Auffangbehälter.

| Größe | Wert |
| --- | --- |
| Durchmesser des Tanks | $0.8\,\text{m}$ |
| Füllhöhe zu Beginn | $1.0\,\text{m}$, das sind etwa $500\,\text{L}$ |
| Durchmesser des Ablassventils | $25\,\text{mm}$ |
| Ausflusszahl des Ventils | $0.6$ |
| Zeit für das Ablassen laut Wartungsplan | $10\,\text{min}$ |

Gesucht ist, wann der Tank leer ist und ob die $10\,\text{min}$ im
Wartungsplan reichen. Falls nicht, ließe sich ein Ventil mit $32\,\text{mm}$
Durchmesser einbauen.
````

Wie schnell der Kühlschmierstoff ausfließt, hängt von der Füllhöhe $h$ ab. Je
höher der Tank gefüllt ist, desto stärker drückt die Flüssigkeit auf das
Ventil. Nach dem **Ausflussgesetz von Torricelli** strömt sie mit der
Geschwindigkeit $\sqrt{2 g h}$ aus. Durch das Ventil mit der Querschnittsfläche
$a$ fließt deshalb der Volumenstrom

$$Q = \mu \, a \sqrt{2 g h}.$$

Die **Ausflusszahl** $\mu$ berücksichtigt, dass weniger ausfließt als ohne
Verluste, etwa weil sich der Strahl einschnürt und Reibung bremst. Der
Volumenstrom fehlt dem Tank. Mit der Querschnittsfläche $A$ des Tanks sinkt
die Füllhöhe deshalb mit der Rate

$$\dot{h}(t) = -\frac{\mu \, a}{A}\sqrt{2 g\,h(t)}, \qquad h(0) = 1\,\text{m}.$$

Das Minuszeichen zeigt, dass die Füllhöhe abnimmt. Wie beim Laden hängt die
rechte Seite der DGL nur von der gesuchten Größe selbst ab.

Führen Sie zuerst die folgende Zelle aus. Sie enthält die Daten des Tanks und
die Funktion `euler()` aus Kapitel 10.1.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# Erdbeschleunigung in m/s^2
g = 9.81
# Ausflusszahl des Ventils
ausflusszahl = 0.6
# Querschnittsflächen von Tank und Ventil in m^2
flaeche_tank = np.pi * 0.8**2 / 4
flaeche_ventil = np.pi * 0.025**2 / 4
# Füllhöhe zu Beginn in m
hoehe_start = 1.0

def euler(rechte_seite, anfangswert, dt, t_ende):
    """Löst eine autonome DGL 1. Ordnung mit dem expliziten Euler-Verfahren.

    dt muss t_ende ohne Rest teilen. Gibt die Zeitpunkte und die
    Näherungswerte als Arrays zurück.
    """
    anzahl = round(t_ende / dt)
    t = np.linspace(0, t_ende, anzahl + 1)
    werte = np.zeros(anzahl + 1)
    werte[0] = anfangswert
    for k in range(anzahl):
        werte[k + 1] = werte[k] + dt * rechte_seite(werte[k])
    return t, werte
```

````{admonition} Teil 1: Die rechte Seite der DGL
:class: tip
Schreiben Sie eine Funktion `sinkrate(hoehe)`, die zur Füllhöhe in m die
rechte Seite der DGL in m/s zurückgibt. Ist der Tank leer, also die Füllhöhe
null oder kleiner, fließt nichts mehr ab. Die Funktion gibt dann `0.0`
zurück.

Rufen Sie die Funktion für die Füllhöhen $1.0\,\text{m}$ und
$0.25\,\text{m}$ auf. Um wie viele Millimeter pro Sekunde sinkt der
Flüssigkeitsspiegel jeweils? Warum sinkt er bei einem Viertel der Füllhöhe
genau halb so schnell?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 1
:class: tip
:class: dropdown
Gehen Sie vor wie bei `ladeleistung()` in Kapitel 10.1: Eine Abfrage mit `if`
unterscheidet zwei Fälle. Die Wurzel berechnet `np.sqrt()`.
```python
def sinkrate(hoehe):
    """Änderungsrate der Füllhöhe in m/s bei der Füllhöhe in m."""
    if ___:
        return 0.0
    else:
        return ___

# Sinkrate bei voller und bei einem Viertel der Füllhöhe in mm/s
rate_voll = sinkrate(___) * 1000
rate_viertel = sinkrate(___) * 1000
print(f'Füllhöhe 1.00 m: {rate_voll:.2f} mm/s')
print(f'Füllhöhe 0.25 m: {rate_viertel:.2f} mm/s')
```
````

````{admonition} Lösung Teil 1
:class: tip
:class: dropdown
```python
def sinkrate(hoehe):
    """Änderungsrate der Füllhöhe in m/s bei der Füllhöhe in m."""
    if hoehe <= 0:
        return 0.0
    else:
        faktor = ausflusszahl * flaeche_ventil / flaeche_tank
        return -faktor * np.sqrt(2 * g * hoehe)

# Sinkrate bei voller und bei einem Viertel der Füllhöhe in mm/s
rate_voll = sinkrate(1.0) * 1000
rate_viertel = sinkrate(0.25) * 1000
print(f'Füllhöhe 1.00 m: {rate_voll:.2f} mm/s')
print(f'Füllhöhe 0.25 m: {rate_viertel:.2f} mm/s')
```
Ausgabe:

```text
Füllhöhe 1.00 m: -2.60 mm/s
Füllhöhe 0.25 m: -1.30 mm/s
```
Beim vollen Tank sinkt der Flüssigkeitsspiegel um $2.6\,\text{mm}$ pro
Sekunde, das sind gut $15\,\text{cm}$ pro Minute. Bei einem Viertel der
Füllhöhe sind es nur noch $1.3\,\text{mm/s}$. Die Füllhöhe steht unter der
Wurzel, und $\sqrt{1/4} = 1/2$. Je leerer der Tank, desto langsamer fließt
der Kühlschmierstoff aus.
````

````{admonition} Teil 2: Wann ist der Tank leer?
:class: tip
Berechnen Sie die Füllhöhe mit `euler()` für die ersten $15\,\text{min}$, also
$900\,\text{s}$, mit einer Schrittweite von $10\,\text{s}$. Zeichnen Sie die
Füllhöhe über der Zeit. Das Diagramm ist schon vorbereitet, Sie ergänzen nur
die Lücken:

```python
# Diagramm: Füllhöhe über der Zeit
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(___ / 60, ___, label='Ventil 25 mm')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Füllhöhe in m')
ax.set_title('Ablassen des Kühlschmierstoffs')
ax.legend()
ax.grid(True)
plt.show()
```

Suchen Sie dann den ersten Zeitpunkt, an dem die Füllhöhe null oder kleiner
ist. Wie genau ist dieser Wert? In der Praxis gibt es meist keine exakte
Lösung zum Vergleich. Rechnen Sie deshalb noch einmal mit einer zehnmal
kleineren Schrittweite von $1\,\text{s}$ und suchen Sie wieder den ersten
leeren Zeitpunkt. Meldet das Euler-Verfahren mit $10\,\text{s}$ den leeren
Tank zu früh oder zu spät, und warum?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 2
:class: tip
:class: dropdown
Rufen Sie `euler()` auf wie in Kapitel 10.1 und übergeben Sie `sinkrate` ohne
Klammern. Den ersten leeren Zeitpunkt finden Sie wie die 80 Prozent in Teil 3
von Kapitel 9.2 mit `for`, `if` und `break`. Für die Kontrolle
kopieren Sie beide Schritte und ändern die Schrittweite und die Namen.
```python
# Euler-Verfahren mit einer Schrittweite von 10 s
t, hoehe = euler(___, ___, ___, ___)

# Erster Zeitpunkt, an dem der Tank leer ist
for k in range(len(hoehe)):
    if ___:
        t_leer = ___
        break

# Zur Kontrolle: Schrittweite 1 s
t_fein, hoehe_fein = euler(___, ___, ___, ___)
for k in range(len(hoehe_fein)):
    if ___:
        t_leer_fein = ___
        break

print(f'Schrittweite 10 s: leer nach {t_leer:.0f} s')
print(f'Schrittweite  1 s: leer nach {t_leer_fein:.0f} s')
```
````

````{admonition} Lösung Teil 2
:class: tip
:class: dropdown
```python
# Euler-Verfahren mit einer Schrittweite von 10 s
t, hoehe = euler(sinkrate, hoehe_start, 10.0, 900.0)

# Erster Zeitpunkt, an dem der Tank leer ist
for k in range(len(hoehe)):
    if hoehe[k] <= 0:
        t_leer = t[k]
        break

# Zur Kontrolle: Schrittweite 1 s
t_fein, hoehe_fein = euler(sinkrate, hoehe_start, 1.0, 900.0)
for k in range(len(hoehe_fein)):
    if hoehe_fein[k] <= 0:
        t_leer_fein = t_fein[k]
        break

print(f'Schrittweite 10 s: leer nach {t_leer:.0f} s')
print(f'Schrittweite  1 s: leer nach {t_leer_fein:.0f} s')

# Diagramm: Füllhöhe über der Zeit
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t / 60, hoehe, label='Ventil 25 mm')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Füllhöhe in m')
ax.set_title('Ablassen des Kühlschmierstoffs')
ax.legend()
ax.grid(True)
plt.show()
```
Ausgabe:

```text
Schrittweite 10 s: leer nach 750 s
Schrittweite  1 s: leer nach 767 s
```
Mit der Schrittweite $10\,\text{s}$ ist der Tank nach
$750\,\text{s} = 12.5\,\text{min}$ leer, mit $1\,\text{s}$ erst nach
$767\,\text{s}$. Mit kleinerer Schrittweite rechnet das Euler-Verfahren
genauer. Mit $10\,\text{s}$ meldet es den leeren Tank also zu früh. Jeder
Schritt rechnet mit der Sinkrate am Anfang des Schritts. Weil der Spiegel
immer langsamer sinkt, sinkt er am Anfang des Schritts am schnellsten, und die
Füllhöhe fällt zu schnell. Das ist dieselbe Ursache wie beim Laden in Kapitel
10.1, nur dass dort der Ladezustand zu schnell stieg.

Weil auch diese DGL autonom ist, funktioniert der Umweg aus Kapitel 10.1. Hier
lässt sich das Integral sogar von Hand lösen. Danach ist der Tank nach der
Zeit

$$T = \frac{A}{\mu\,a}\sqrt{\frac{2 h_0}{g}} = 771\,\text{s}$$

leer, wobei $h_0$ die Füllhöhe zu Beginn ist. Mit $10\,\text{s}$ liegt das
Euler-Verfahren also $21\,\text{s}$ daneben, mit $1\,\text{s}$ nur noch
$4\,\text{s}$. Der Unterschied der beiden Rechnungen von $17\,\text{s}$ war
schon ein guter Hinweis auf den Fehler.

Die Kurve fällt zu Beginn steil und wird dann immer flacher. Im letzten
Schritt rutscht die Füllhöhe minimal unter null, auf $-0.2\,\text{mm}$. Danach
gibt `sinkrate()` null zurück, und die Füllhöhe bleibt stehen. Im Diagramm
ist davon nichts zu sehen.
````

````{admonition} Teil 3: Ein größeres Ventil
:class: tip
Berechnen Sie die Füllhöhe noch einmal für das Ventil mit $32\,\text{mm}$
Durchmesser. Es hat dieselbe Ausflusszahl wie das jetzige Ventil. Schreiben
Sie dazu eine zweite Funktion `sinkrate_32(hoehe)` mit der Querschnittsfläche
`flaeche_ventil_32` des größeren Ventils. Überschreiben
Sie `flaeche_ventil` nicht. Sonst rechnet `sinkrate()` beim nächsten Ausführen
der Zelle aus Teil 2 unbemerkt mit dem größeren Ventil. Speichern Sie auch die
Ergebnisse unter neuen Namen, damit die Werte aus Teil 2 erhalten bleiben.

Wann ist der Tank mit dem größeren Ventil leer? Rechnen Sie wieder mit einer
Schrittweite von $10\,\text{s}$ und zeichnen Sie beide Ventile in ein
gemeinsames Diagramm.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 3
:class: tip
:class: dropdown
Kopieren Sie `sinkrate()` aus Teil 1 und ändern Sie den Namen und die
Querschnittsfläche des Ventils. Kopieren Sie dann Ihren Code aus Teil 2 für
die Schrittweite $10\,\text{s}$ und ändern Sie die Namen der Ergebnisse. Im
Diagramm zeichnen Sie mit zwei Aufrufen von `ax.plot()` beide Kurven.
```python
# Querschnittsfläche des größeren Ventils in m^2
flaeche_ventil_32 = ___

def sinkrate_32(hoehe):
    """Änderungsrate der Füllhöhe in m/s beim Ventil mit 32 mm."""
    if hoehe <= 0:
        return 0.0
    else:
        faktor = ausflusszahl * ___ / flaeche_tank
        return -faktor * np.sqrt(2 * g * hoehe)

# Euler-Verfahren für das größere Ventil
t_32, hoehe_32 = euler(___, ___, ___, ___)

# Erster Zeitpunkt, an dem der Tank leer ist
for k in range(len(hoehe_32)):
    if ___:
        t_leer_32 = ___
        break

print(f'Ventil 32 mm: leer nach {t_leer_32:.0f} s')

# Diagramm: Füllhöhe über der Zeit für beide Ventile
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t / 60, hoehe, label='Ventil 25 mm')
ax.plot(___, ___, label='Ventil 32 mm')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Füllhöhe in m')
ax.set_title('Ablassen des Kühlschmierstoffs')
ax.legend()
ax.grid(True)
plt.show()
```
````

````{admonition} Lösung Teil 3
:class: tip
:class: dropdown
```python
# Querschnittsfläche des größeren Ventils in m^2
flaeche_ventil_32 = np.pi * 0.032**2 / 4

def sinkrate_32(hoehe):
    """Änderungsrate der Füllhöhe in m/s beim Ventil mit 32 mm."""
    if hoehe <= 0:
        return 0.0
    else:
        faktor = ausflusszahl * flaeche_ventil_32 / flaeche_tank
        return -faktor * np.sqrt(2 * g * hoehe)

# Euler-Verfahren für das größere Ventil
t_32, hoehe_32 = euler(sinkrate_32, hoehe_start, 10.0, 900.0)

# Erster Zeitpunkt, an dem der Tank leer ist
for k in range(len(hoehe_32)):
    if hoehe_32[k] <= 0:
        t_leer_32 = t_32[k]
        break

print(f'Ventil 32 mm: leer nach {t_leer_32:.0f} s')

# Diagramm: Füllhöhe über der Zeit für beide Ventile
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t / 60, hoehe, label='Ventil 25 mm')
ax.plot(t_32 / 60, hoehe_32, label='Ventil 32 mm')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Füllhöhe in m')
ax.set_title('Ablassen des Kühlschmierstoffs')
ax.legend()
ax.grid(True)
plt.show()
```
Ausgabe:

```text
Ventil 32 mm: leer nach 450 s
```
Mit dem größeren Ventil meldet das Euler-Verfahren den leeren Tank nach
$450\,\text{s} = 7.5\,\text{min}$. Wie in Teil 2 ist das etwas zu früh. Die
exakte Formel aus der Lösung von Teil 2 liefert $470\,\text{s}$, also knapp
$7.9\,\text{min}$. Die Querschnittsfläche des Ventils wächst mit dem Quadrat
des Durchmessers, also um den Faktor $(32/25)^2 = 1.64$. Bei jeder Füllhöhe
fließt deshalb 1.64-mal so viel ab, und um genau diesen Faktor sinkt die Zeit
bis zum leeren Tank: $771 / 1.64 = 470\,\text{s}$.
````

```{admonition} Abschlussfrage
:class: tip
1. Reichen die $10\,\text{min}$ im Wartungsplan mit dem jetzigen Ventil? Lohnt
   sich der Umbau auf das größere Ventil? Ist die Schrittweite von
   $10\,\text{s}$ für diese Entscheidung genau genug?
2. Lesen Sie aus Ihrem Diagramm für das Ventil mit $25\,\text{mm}$ ab, nach
   welcher Zeit die Füllhöhe auf $0.5\,\text{m}$ gesunken ist. Warum dauert die
   zweite Hälfte so viel länger als die erste?
```

````{admonition} Lösung Abschlussfrage
:class: tip
:class: dropdown
1. Mit dem jetzigen Ventil dauert das Ablassen knapp $13\,\text{min}$, die
   $10\,\text{min}$ im Wartungsplan reichen also nicht. Mit dem Ventil mit
   $32\,\text{mm}$ ist der Tank nach $7.5$ bis knapp $8\,\text{min}$ leer, es
   bleiben gut $2\,\text{min}$ Reserve. Der Umbau lohnt sich, wenn der
   Wartungsplan nicht verlängert werden soll. Die Schrittweite von
   $10\,\text{s}$ reicht für diese Entscheidung. Die zehnmal kleinere
   Schrittweite hat den Zeitpunkt in Teil 2 nur um $17\,\text{s}$ verschoben.
   Die Ergebnisse für beide Ventile liegen aber mehr als $2\,\text{min}$ von
   den $10\,\text{min}$ entfernt.
2. Nach knapp $4\,\text{min}$ steht der Kühlschmierstoff noch
   $0.5\,\text{m}$ hoch, exakt nach $226\,\text{s}$. Für die zweite Hälfte
   braucht der Tank noch einmal etwa $9\,\text{min}$, also mehr als doppelt so
   lange. Je niedriger der Spiegel, desto geringer ist der Druck auf das
   Ventil und desto langsamer fließt der Kühlschmierstoff aus. In beiden
   Hälften fließt dieselbe Menge ab, aber in der zweiten Hälfte mit einem viel
   kleineren Volumenstrom.
````

````{admonition} Zusatzaufgabe: Nachspeisung vergessen (✩✩✩)
:class: tip
Der Tank wird aus der zentralen Kühlschmierstoffversorgung der Halle
nachgefüllt. Während der Wartung hat der Mitarbeiter vergessen, diese
Nachspeisung abzuschalten. Sie speist weiter $30\,\text{L}$ Kühlschmierstoff
pro Minute in den Tank. Das Ablassventil hat wieder $25\,\text{mm}$
Durchmesser.

1. Ergänzen Sie die rechte Seite der DGL um den Zulauf. Der Zulauf erhöht die
   Füllhöhe mit der Rate $Q_\text{zu}/A$. Schreiben Sie dazu eine neue
   Funktion `sinkrate_mit_zulauf(hoehe)`.
2. Berechnen Sie die Füllhöhe mit dem Euler-Verfahren für $30\,\text{min}$ mit
   einer Schrittweite von $10\,\text{s}$ und zeichnen Sie sie.
3. Beantworten Sie ohne Code: Auf welche Füllhöhe läuft der Tank zu? Berechnen
   Sie sie aus der Bedingung, dass Zulauf und Ablauf gleich groß sind, und
   vergleichen Sie mit Ihrem Diagramm.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung Zusatzaufgabe
:class: tip
:class: dropdown
1. Der Zulauf von $30\,\text{L/min}$ sind $0.0005\,\text{m}^3/\text{s}$. Er
   kommt als positiver Summand zur bisherigen Sinkrate hinzu:

   ```python
   # Teilaufgabe 1: Zulauf in m^3/s
   zulauf = 30 / 1000 / 60

   def sinkrate_mit_zulauf(hoehe):
       """Änderungsrate der Füllhöhe in m/s mit Zulauf der Nachspeisung."""
       return zulauf / flaeche_tank + sinkrate(hoehe)
   ```

2. Wir rechnen $1800\,\text{s}$ mit derselben Schrittweite wie bisher:

   ```python
   # Teilaufgabe 2: Euler-Verfahren für 30 min
   t_zu, hoehe_zu = euler(sinkrate_mit_zulauf, hoehe_start, 10.0, 1800.0)
   print(f'Füllhöhe nach 30 min: {hoehe_zu[-1]:.3f} m')

   # Teilaufgabe 2: Diagramm
   fig, ax = plt.subplots(figsize=(7, 4))
   ax.plot(t_zu / 60, hoehe_zu, label='mit Zulauf 30 L/min')
   ax.set_xlabel('Zeit in min')
   ax.set_ylabel('Füllhöhe in m')
   ax.set_title('Ablassen bei laufender Nachspeisung')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Ausgabe:

   ```text
   Füllhöhe nach 30 min: 0.152 m
   ```

   Der Tank wird nicht leer. Die Füllhöhe sinkt immer langsamer und nähert
   sich einem festen Wert.
3. Die Füllhöhe ändert sich nicht mehr, wenn genauso viel abfließt wie
   zufließt: $Q_\text{zu} = \mu\,a\sqrt{2 g h}$. Aufgelöst nach $h$ ergibt
   sich

   $$h = \frac{1}{2g}\Bigl(\frac{Q_\text{zu}}{\mu\,a}\Bigr)^2
   = \frac{1}{2 \cdot 9.81}\Bigl(\frac{0.0005}{0.6 \cdot 0.000491}\Bigr)^2
   \approx 0.147\,\text{m}.$$

   Das passt zum Diagramm, das sich nach $30\,\text{min}$ mit
   $0.152\,\text{m}$ diesem Wert von oben nähert. Solange die Nachspeisung läuft,
   bleiben also etwa $15\,\text{cm}$ Kühlschmierstoff im Tank, das sind rund
   $74\,\text{L}$.
````
