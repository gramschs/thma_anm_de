---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.4 Paketabwurf von einer Drohne

In Kapitel 10.3 haben wir die Erwärmung eines Motors mit `solve_ivp()`
berechnet und den Zeitpunkt gesucht, an dem eine Grenze überschritten wird.
Jetzt setzen Sie dieselben Werkzeuge für eine neue DGL ein: einen Karton, der
aus einer Drohne fällt.
Bearbeiten Sie die Teile möglichst zu zweit und der Reihe nach.

````{admonition} Projekt: Braucht das Paket einen Fallschirm? (✩✩)
:class: tip
Ein Versandhändler testet die Zustellung mit Drohnen. Die Drohne steht über
dem Garten der Kundschaft still in der Luft und lässt das Paket fallen. Das
Paket ist ein würfelförmiger Karton.

| Größe | Wert |
| --- | --- |
| Masse des Kartons | $2\,\text{kg}$ |
| Kantenlänge des Kartons | $30\,\text{cm}$ |
| Widerstandsbeiwert des Kartons | $1.05$ |
| Abwurfhöhe | $30\,\text{m}$ |
| höchste Aufprallgeschwindigkeit für die Verpackung | $8\,\text{m/s}$ |
| Fläche des Fallschirms | $0.5\,\text{m}^2$ |
| Widerstandsbeiwert des Fallschirms | $1.3$ |

Gesucht ist, ob der Karton den Aufprall ohne Fallschirm übersteht und ob der
Fallschirm ausreicht.
````

Auf den fallenden Karton wirken zwei Kräfte. Die Gewichtskraft $m g$ zieht ihn
nach unten. Der **Luftwiderstand** bremst ihn. Er wächst mit dem Quadrat der
Geschwindigkeit $v$:

$$F_W = \frac{1}{2}\,\rho\,c_W\,A\,v^2.$$

Dabei ist $\rho = 1.2\,\text{kg/m}^3$ die Dichte der Luft und $A$ die Fläche,
die der Karton dem Fahrtwind entgegenhält, hier
$0.3 \cdot 0.3 = 0.09\,\text{m}^2$.
Der **Widerstandsbeiwert** $c_W$ beschreibt die Form. Ein Würfel hat einen
großen Beiwert, ein stromlinienförmiges Auto einen kleinen. Wir zählen die
Geschwindigkeit nach unten positiv. Nach dem Newtonschen Gesetz gilt dann

$$m\,\dot{v}(t) = m g - \frac{1}{2}\,\rho\,c_W\,A\,v(t)^2, \qquad v(0) = 0.$$

Die Drohne steht still, deshalb startet der Karton mit der Geschwindigkeit
null.

Führen Sie zuerst die folgende Zelle aus. Sie enthält die Daten des Projekts.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp, cumulative_trapezoid

# Erdbeschleunigung in m/s^2 und Dichte der Luft in kg/m^3
g = 9.81
dichte_luft = 1.2

# Masse in kg, Widerstandsbeiwert und Fläche in m^2 des Kartons
masse = 2.0
cw_karton = 1.05
flaeche_karton = 0.3 * 0.3

# Widerstandsbeiwert und Fläche in m^2 des Fallschirms
cw_schirm = 1.3
flaeche_schirm = 0.5

# Abwurfhöhe in m und höchste zulässige Aufprallgeschwindigkeit in m/s
hoehe_abwurf = 30.0
grenze = 8.0
```

````{admonition} Teil 1: Wie schnell fällt der Karton?
:class: tip
Schreiben Sie eine Funktion `beschleunigung(t, geschwindigkeit)`, die die
rechte Seite der DGL in m/s² zurückgibt. Teilen Sie dazu beide Seiten der DGL
durch die Masse.

Lösen Sie die DGL mit `solve_ivp()` für die ersten $6\,\text{s}$. Lassen Sie
die Geschwindigkeit alle $0.01\,\text{s}$ ausgeben, also zu den Zeitpunkten
`zeitpunkte = np.linspace(0, 6, 601)`. Nennen Sie das Ergebnis `loesung`.
Geben Sie die Geschwindigkeit nach $6\,\text{s}$ aus.

Beantworten Sie ohne Code: Bei welcher Geschwindigkeit wird der Karton nicht
mehr schneller?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 1
:class: tip
:class: dropdown
Gehen Sie vor wie bei `erwaermung()` und `loesung_fein` in Kapitel 10.3: zuerst
die rechte Seite mit der Zeit als erstem Argument, dann `solve_ivp()` mit
`t_eval`. Den letzten Wert erhalten Sie mit dem Index `-1`. Für die Frage ohne
Code setzen Sie wie bei der Endtemperatur des Motors die rechte Seite gleich
null.
```python
def beschleunigung(t, geschwindigkeit):
    """Beschleunigung des Kartons in m/s^2.

    t in s, Geschwindigkeit in m/s.
    """
    cw_mal_flaeche = ___ * ___
    widerstand = 0.5 * dichte_luft * cw_mal_flaeche * geschwindigkeit**2
    return g - ___ / masse

# Fall über 6 s, Ausgabe alle 0.01 s
zeitpunkte = np.linspace(0, 6, 601)
loesung = solve_ivp(___, (___, ___), [___], t_eval=___)

geschwindigkeit_6s = loesung.y[0, ___]
print(f'Geschwindigkeit nach 6 s: {geschwindigkeit_6s:.1f} m/s')
```
````

````{admonition} Lösung Teil 1
:class: tip
:class: dropdown
```python
def beschleunigung(t, geschwindigkeit):
    """Beschleunigung des Kartons in m/s^2.

    t in s, Geschwindigkeit in m/s.
    """
    cw_mal_flaeche = cw_karton * flaeche_karton
    widerstand = 0.5 * dichte_luft * cw_mal_flaeche * geschwindigkeit**2
    return g - widerstand / masse

# Fall über 6 s, Ausgabe alle 0.01 s
zeitpunkte = np.linspace(0, 6, 601)
loesung = solve_ivp(beschleunigung, (0, 6), [0.0], t_eval=zeitpunkte)

geschwindigkeit_6s = loesung.y[0, -1]
print(f'Geschwindigkeit nach 6 s: {geschwindigkeit_6s:.1f} m/s')
```
Ausgabe:

```text
Geschwindigkeit nach 6 s: 18.5 m/s
```
Könnte der Karton so lange fallen, hätte er nach $6\,\text{s}$
$18.5\,\text{m/s}$, das sind rund $67\,\text{km/h}$. Schneller wird er nicht
mehr, wenn der Luftwiderstand so
groß ist wie die Gewichtskraft. Dann ist die rechte Seite null, und aus
$m g = \frac{1}{2}\,\rho\,c_W\,A\,v^2$ folgt

$$v = \sqrt{\frac{2 m g}{\rho\,c_W\,A}}
= \sqrt{\frac{2 \cdot 2 \cdot 9.81}{1.2 \cdot 1.05 \cdot 0.09}}
= 18.6\,\text{m/s}.$$

Diese Geschwindigkeit heißt **Endgeschwindigkeit**. Der Karton nähert sich ihr
wie der Motor in Kapitel 10.3 seiner Endtemperatur, erreicht sie aber nie
ganz.
````

````{admonition} Teil 2: Mit welcher Geschwindigkeit schlägt der Karton auf?
:class: tip
Der Karton schlägt auf, sobald sein Fallweg die Abwurfhöhe erreicht. Den
Fallweg erhalten wir, indem wir die Geschwindigkeit über der Zeit integrieren.
In Kapitel 9.1 hat `np.trapezoid()` ein Integral mit der Trapezregel
berechnet, aber nur einen einzigen Wert für das ganze Intervall. Wir brauchen
den Fallweg zu jedem Zeitpunkt. Das liefert `cumulative_trapezoid()` aus
SciPy. Der Eintrag `weg[k]` ist die Trapezregel von $0$ bis `zeitpunkte[k]`.
Mit `initial=0` beginnt das Array mit dem Fallweg null und ist genauso lang
wie `zeitpunkte`. Übernehmen Sie diese Zeile:

```python
weg = cumulative_trapezoid(loesung.y[0], x=zeitpunkte, initial=0)
```

Suchen Sie dann den ersten Zeitpunkt, an dem der Fallweg mindestens die
Abwurfhöhe beträgt. Speichern Sie ihn als `t_aufprall` und die Geschwindigkeit
zu diesem Zeitpunkt als `v_aufprall`. Übersteht die Verpackung den Aufprall?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 2
:class: tip
:class: dropdown
Gehen Sie vor wie bei der Grenztemperatur des Motors in Kapitel 10.3:
`for`, `if` und `break`. Diesmal prüfen Sie den Fallweg, merken sich aber auch
die Geschwindigkeit mit demselben Index.
```python
# Fallweg in m zu jedem Zeitpunkt
weg = cumulative_trapezoid(loesung.y[0], x=zeitpunkte, initial=0)

# Erster Zeitpunkt, an dem der Karton den Boden erreicht
for k in range(len(weg)):
    if ___ >= ___:
        t_aufprall = ___
        v_aufprall = ___
        break

print(f'Aufprall nach {t_aufprall:.2f} s mit {v_aufprall:.1f} m/s')
```
````

````{admonition} Lösung Teil 2
:class: tip
:class: dropdown
```python
# Fallweg in m zu jedem Zeitpunkt
weg = cumulative_trapezoid(loesung.y[0], x=zeitpunkte, initial=0)

# Erster Zeitpunkt, an dem der Karton den Boden erreicht
for k in range(len(weg)):
    if weg[k] >= hoehe_abwurf:
        t_aufprall = zeitpunkte[k]
        v_aufprall = loesung.y[0, k]
        break

print(f'Aufprall nach {t_aufprall:.2f} s mit {v_aufprall:.1f} m/s')
```
Ausgabe:

```text
Aufprall nach 2.84 s mit 16.8 m/s
```
Der Karton schlägt nach $2.84\,\text{s}$ mit $16.8\,\text{m/s}$ auf. Das ist
mehr als doppelt so schnell, wie die Verpackung aushält. Ohne Fallschirm geht
es also nicht. Die Endgeschwindigkeit von $18.6\,\text{m/s}$ erreicht der
Karton auf den $30\,\text{m}$ noch nicht ganz. Ohne Luftwiderstand wäre er mit
$\sqrt{2 g h} = 24.3\,\text{m/s}$ noch deutlich schneller.
````

````{admonition} Teil 3: Reicht der Fallschirm?
:class: tip
Der Fallschirm öffnet sich vereinfacht sofort beim Abwurf. Der Luftwiderstand
von Karton und Schirm addiert sich: In der Formel für $F_W$ steht dann statt
$c_W A$ die Summe der Produkte aus Widerstandsbeiwert und Fläche von Karton und
Schirm.

Schreiben Sie eine zweite Funktion `beschleunigung_schirm(t, geschwindigkeit)`.
Wiederholen Sie damit die Teile 1 und 2, aber für die ersten $10\,\text{s}$,
denn mit Schirm dauert der Fall länger. Verwenden Sie neue Namen:
`zeitpunkte_schirm`, `loesung_schirm`, `weg_schirm`, `t_aufprall_schirm` und
`v_aufprall_schirm`. So bleiben die Ergebnisse ohne Schirm erhalten.

Mit welcher Geschwindigkeit schlägt der Karton jetzt auf, und wie lange
dauert der Fall?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Tipp Teil 3
:class: tip
:class: dropdown
Kopieren Sie Ihren Code aus Teil 1 und Teil 2 und ändern Sie den Widerstand,
die Zeitspanne und die Namen. Endet die Zeitspanne, bevor der Karton den Boden
erreicht, findet die Schleife keinen Aufprall, und `t_aufprall_schirm` bekommt
keinen Wert.
```python
def beschleunigung_schirm(t, geschwindigkeit):
    """Beschleunigung mit Fallschirm in m/s^2.

    t in s, Geschwindigkeit in m/s.
    """
    cw_mal_flaeche = cw_karton * flaeche_karton + ___ * ___
    widerstand = 0.5 * dichte_luft * cw_mal_flaeche * geschwindigkeit**2
    return g - widerstand / masse

# Fall über 10 s, Ausgabe alle 0.01 s
zeitpunkte_schirm = np.linspace(0, 10, ___)
loesung_schirm = solve_ivp(___, (___, ___), [___], t_eval=___)

# Fallweg in m zu jedem Zeitpunkt
weg_schirm = cumulative_trapezoid(___, x=___, initial=0)

# Erster Zeitpunkt, an dem der Karton den Boden erreicht
for k in range(len(weg_schirm)):
    if ___ >= ___:
        t_aufprall_schirm = ___
        v_aufprall_schirm = ___
        break

print(f'Aufprall nach {t_aufprall_schirm:.2f} s '
      f'mit {v_aufprall_schirm:.1f} m/s')
```
````

````{admonition} Lösung Teil 3
:class: tip
:class: dropdown
```python
def beschleunigung_schirm(t, geschwindigkeit):
    """Beschleunigung mit Fallschirm in m/s^2.

    t in s, Geschwindigkeit in m/s.
    """
    cw_mal_flaeche = cw_karton * flaeche_karton + cw_schirm * flaeche_schirm
    widerstand = 0.5 * dichte_luft * cw_mal_flaeche * geschwindigkeit**2
    return g - widerstand / masse

# Fall über 10 s, Ausgabe alle 0.01 s
zeitpunkte_schirm = np.linspace(0, 10, 1001)
loesung_schirm = solve_ivp(beschleunigung_schirm, (0, 10), [0.0],
                           t_eval=zeitpunkte_schirm)

# Fallweg in m zu jedem Zeitpunkt
weg_schirm = cumulative_trapezoid(loesung_schirm.y[0], x=zeitpunkte_schirm,
                                  initial=0)

# Erster Zeitpunkt, an dem der Karton den Boden erreicht
for k in range(len(weg_schirm)):
    if weg_schirm[k] >= hoehe_abwurf:
        t_aufprall_schirm = zeitpunkte_schirm[k]
        v_aufprall_schirm = loesung_schirm.y[0, k]
        break

print(f'Aufprall nach {t_aufprall_schirm:.2f} s '
      f'mit {v_aufprall_schirm:.1f} m/s')
```
Ausgabe:

```text
Aufprall nach 5.00 s mit 6.6 m/s
```
Mit Fallschirm schlägt der Karton nach $5.00\,\text{s}$ mit $6.6\,\text{m/s}$
auf. Das liegt unter den $8\,\text{m/s}$, die Verpackung übersteht den
Aufprall. Nach knapp zwei Sekunden fällt der Karton fast mit seiner neuen
Endgeschwindigkeit von $6.6\,\text{m/s}$. Den Rest des Wegs legt er
gleichmäßig zurück, deshalb dauert der Fall fast doppelt so lange wie ohne
Schirm.
````

Führen Sie die folgende Zelle aus. Sie zeichnet die Geschwindigkeit ohne und
mit Fallschirm und markiert jeweils den Aufprall mit einem Punkt. Dazu
verwendet sie die Namen, die in den Teilen 1 bis 3 vorgegeben waren. Nach dem
Aufprall gilt die Rechnung natürlich nicht mehr.

```{code-cell} python
:tags: [skip-execution]
# Diagramm: Geschwindigkeit ohne und mit Fallschirm, Aufprall als Punkt
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, loesung.y[0], label='ohne Fallschirm')
ax.plot(zeitpunkte_schirm, loesung_schirm.y[0], label='mit Fallschirm')
ax.plot(t_aufprall, v_aufprall, marker='o', linestyle='', color='black')
ax.plot(t_aufprall_schirm, v_aufprall_schirm, marker='o', linestyle='',
        color='black', label='Aufprall')
ax.plot([0, 10], [grenze, grenze], color='red', linestyle='--',
        label='Grenze der Verpackung')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Geschwindigkeit in m/s')
ax.set_title('Fall aus 30 m Höhe')
ax.legend(loc='center right')
ax.grid(True)
plt.show()
```

```{admonition} Abschlussfrage
:class: tip
1. Ein doppelt so großer Fallschirm mit $1\,\text{m}^2$ wäre teurer und
   schwerer. Halbiert er die Aufprallgeschwindigkeit? Begründen Sie mit der
   Endgeschwindigkeit aus Teil 1.
2. Wir haben die Geschwindigkeit nur alle $0.01\,\text{s}$ ausgegeben. Ist
   das für die Entscheidung genau genug?
```

````{admonition} Lösung Abschlussfrage
:class: tip
:class: dropdown
1. Nein. Mit Schirm erreicht der Karton seine Endgeschwindigkeit lange vor dem
   Boden. Die Endgeschwindigkeit hängt aber nur über die Wurzel von der Fläche
   ab: $v = \sqrt{2 m g / (\rho\,c_W A)}$. Doppelte Fläche ergibt deshalb nur
   das $1/\sqrt{2} \approx 0.71$-fache der Geschwindigkeit. Weil auch der
   Karton selbst bremst, sind es hier etwa $4.8$ statt $6.6\,\text{m/s}$, also
   das 0.73-fache. Der Schirm mit $0.5\,\text{m}^2$ hält die Grenze schon ein.
   Ein größerer Schirm bringt Reserve, aber keine Halbierung.
2. Ja. In $0.01\,\text{s}$ ändert sich die Geschwindigkeit kurz vor dem
   Aufprall ohne Schirm um weniger als $0.02\,\text{m/s}$, mit Schirm fast gar
   nicht mehr. Die Ergebnisse liegen aber mit $16.8$ und $6.6\,\text{m/s}$
   weit von der Grenze von $8\,\text{m/s}$ entfernt. Zur Kontrolle: Für den
   Fall ohne Schirm gibt es eine exakte Formel. Sie liefert den Aufprall nach
   $2.834\,\text{s}$ mit $16.82\,\text{m/s}$. Die Rechnung mit
   `solve_ivp()` und `cumulative_trapezoid()` trifft das bis auf
   $0.01\,\text{s}$ und $0.02\,\text{m/s}$.
````

````{admonition} Zusatzaufgabe: Abwurf aus geringerer Höhe (✩✩✩)
:class: tip
Statt einen Fallschirm zu verwenden, könnte die Drohne vor dem Abwurf tiefer
sinken. Aus welcher Höhe darf sie den Karton ohne Fallschirm höchstens fallen
lassen?

1. Sie müssen dafür nicht neu rechnen. Suchen Sie in `loesung` aus Teil 1 den
   ersten Zeitpunkt, an dem der Karton mindestens $8\,\text{m/s}$ schnell ist.
   Welchen Fallweg hat er bis dahin zurückgelegt?
2. Beantworten Sie ohne Code: Was spricht in der Praxis dagegen, die Drohne
   so tief über dem Garten schweben zu lassen?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung Zusatzaufgabe
:class: tip
:class: dropdown
1. Wir suchen diesmal in der Geschwindigkeit und lesen den Fallweg mit
   demselben Index ab:

   ```python
   # Teilaufgabe 1: erster Zeitpunkt mit mindestens 8 m/s
   for k in range(len(zeitpunkte)):
       if loesung.y[0, k] >= grenze:
           t_grenze = zeitpunkte[k]
           weg_grenze = weg[k]
           break

   print(f'8 m/s nach {t_grenze:.2f} s und {weg_grenze:.1f} m Fallweg')
   ```

   Ausgabe:

   ```text
   8 m/s nach 0.88 s und 3.7 m Fallweg
   ```

   Zwischen $0.87$ und $0.88\,\text{s}$, also nach $3.6$ bis $3.7\,\text{m}$
   Fallweg, erreicht der Karton $8\,\text{m/s}$. Bei $0.88\,\text{s}$ ist er
   schon etwas schneller. Die Drohne darf ihn also aus höchstens etwa
   $3.5\,\text{m}$ Höhe fallen lassen, knapp unter der Grenze. In diesem
   kurzen Stück bremst die Luft noch kaum. Ohne
   Luftwiderstand wären es $v^2 / (2g) = 3.3\,\text{m}$.
2. Der Abwind der Rotoren wirbelt in dieser Höhe Laub, Staub und kleine
   Gegenstände auf. Menschen und Tiere im Garten kommen den Rotoren nahe, und
   Bäume, Leinen oder Spielgeräte werden zu Hindernissen. Viele Lieferdrohnen
   bleiben deshalb in größerer Höhe und setzen einen Fallschirm ein oder
   lassen das Paket an einer Leine herab.
````
