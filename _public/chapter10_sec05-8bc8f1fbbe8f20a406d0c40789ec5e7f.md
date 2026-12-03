---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.5 Übungen

Diese Aufgaben sind für das Selbststudium zuhause gedacht und wiederholen den
Stoff der Kapitel 10.1 bis 10.4. Rechnen Sie mit rund 90 Minuten
Bearbeitungszeit. Für die Handrechnungen genügt ein Taschenrechner. Führen Sie
vor den Aufgaben die folgende Zelle aus. Sie lädt NumPy und `solve_ivp()` aus
SciPy und enthält die Funktion `euler()` aus Kapitel 10.1 sowie den Motor aus
Kapitel 10.3. Mehrere Aufgaben verwenden dieselben Namen, zum Beispiel
`zeitpunkte`. Wenn Sie zu einer früheren Aufgabe zurückkehren, führen Sie
deren Zellen deshalb noch einmal der Reihe nach aus.

Der Schwierigkeitsgrad steht im Titel jeder Aufgabe:

* ✩ Verständnis: Code und Ausgaben vorhersagen und erklären (ca. 5 min)
* ✩✩ Anwendung: eigenen Code schreiben und Ergebnisse interpretieren (ca. 10 min)
* ✩✩✩ Mini-Projekt: mehrere Konzepte des Parts kombinieren (ca. 30 min)

Die Zeiten sind reine Bearbeitungszeiten. Dazu kommt Zeit zum Lesen, zum
Prüfen der Ergebnisse und für die Fehlersuche.

```{code-cell} python
import numpy as np
from scipy.integrate import solve_ivp

# Euler-Verfahren aus Kapitel 10.1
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

# Daten des Motors aus Kapitel 10.3
verlust_nennlast = 600.0     # Verlustleistung bei Nennlast in W
waermewiderstand = 0.15      # thermischer Widerstand in K/W
waermekapazitaet = 12000.0   # Wärmekapazität in J/K
umgebung = 25.0              # Umgebungstemperatur in °C

def erwaermung(t, temperatur):
    """Temperaturänderung des Motors in K/s zum Zeitpunkt t in s."""
    abgabe = (temperatur - umgebung) / waermewiderstand
    return (verlust_nennlast - abgabe) / waermekapazitaet
```

````{admonition} Aufgabe 10.1 (✩)
:class: tip
In Kapitel 10.3 hat `solve_ivp()` berechnet, wie sich der Motor bei Nennlast
erwärmt. Ein Kommilitone möchte das Ergebnis mit dem Euler-Verfahren
nachprüfen. Er schreibt die Schleife selbst, statt `euler()` aufzurufen, und
verwendet die Funktion `erwaermung()` aus der Startzelle:

```python
# Schrittweite und Simulationsdauer in s
dt = 60.0
t_ende = 7200.0

# Zeitpunkte und Array für die Temperaturen in °C
anzahl = round(t_ende / dt)
t = np.linspace(0, t_ende, anzahl + 1)
temperatur = np.zeros(anzahl + 1)
temperatur[0] = 25.0

# Euler-Verfahren
for k in range(anzahl):
    temperatur[k + 1] = temperatur[k] + erwaermung(t[k], temperatur[k])

print(f'Nach 1 min: {temperatur[1]:.2f} °C')
print(f'Nach 2 min: {temperatur[2]:.2f} °C')
print(f'Nach 2 h:   {temperatur[-1]:.2f} °C')
```

Notieren Sie Ihre Vermutung in einer Markdown-Zelle, bevor Sie den Code
ausführen.

1. Rechnen Sie die ersten beiden Euler-Schritte mit der Schrittweite
   $60\,\text{s}$ von Hand. Welche Temperatur hat der Motor nach $1$ und nach
   $2\,\text{min}$?
2. Der Code rechnet nicht das, was Sie von Hand gerechnet haben. Welche Zeile
   ist falsch? Welche Werte gibt der Code nach $1$ und nach $2\,\text{min}$
   aus?
3. Schätzen Sie ohne weitere Rechnung, welche Temperatur der Code nach
   $2\,\text{h}$ ausgibt. Überlegen Sie dazu, welcher Schrittweite die falsche
   Zeile entspricht und welche Zeitspanne die 120 Schritte dann abdecken.
4. Korrigieren Sie die Zeile. Welche Temperatur liefert das Euler-Verfahren
   jetzt nach $2\,\text{h}$? Passt sie zu den $113.3\,°\text{C}$ von
   `solve_ivp()` aus Kapitel 10.3?
5. Führen Sie den Code aus und überprüfen Sie Ihre Vorhersagen.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
```python
# Schrittweite und Simulationsdauer in s
dt = 60.0
t_ende = 7200.0

# Zeitpunkte und Array für die Temperaturen in °C
anzahl = round(t_ende / dt)
t = np.linspace(0, t_ende, anzahl + 1)
temperatur = np.zeros(anzahl + 1)
temperatur[0] = 25.0

# Euler-Verfahren: Steigung mal Schrittweite
for k in range(anzahl):
    temperatur[k + 1] = temperatur[k] + dt * erwaermung(t[k], temperatur[k])

print(f'Nach 1 min: {temperatur[1]:.2f} °C')
print(f'Nach 2 min: {temperatur[2]:.2f} °C')
print(f'Nach 2 h:   {temperatur[-1]:.2f} °C')
```

Ausgabe:

```text
Nach 1 min: 28.00 °C
Nach 2 min: 30.90 °C
Nach 2 h:   113.46 °C
```

1. Zu Beginn hat der Motor Umgebungstemperatur. Es fließt noch keine Wärme ab,
   und die Temperatur steigt um $600 / 12000 = 0.05\,\text{K/s}$. In
   $60\,\text{s}$ sind das $3\,\text{K}$, also $28.0\,°\text{C}$. Bei
   $28\,°\text{C}$ fließen $3 / 0.15 = 20\,\text{W}$ ab. Die Temperatur steigt
   dann um $580 / 12000 = 0.0483\,\text{K/s}$, in $60\,\text{s}$ also um
   $2.9\,\text{K}$ auf $30.9\,°\text{C}$.
2. In der Zeile in der Schleife fehlt die Schrittweite `dt *`. Der Code addiert
   nur die Steigung, also $0.05\,\text{K}$ im ersten Schritt. Er gibt nach
   $1\,\text{min}$ den Wert $25.05\,°\text{C}$ und nach $2\,\text{min}$ den Wert
   $25.10\,°\text{C}$ aus.
3. Ohne `dt *` rechnet jeder Schritt so, als wäre die Schrittweite
   $1\,\text{s}$. Die 120 Schritte decken dann nur $120\,\text{s}$ ab, also
   $2\,\text{min}$ statt $2\,\text{h}$. Der Code gibt deshalb ungefähr die
   Temperatur nach $2\,\text{min}$ aus, knapp $31\,°\text{C}$. Genau sind es
   $30.81\,°\text{C}$. Das ist etwas weniger als die $30.9\,°\text{C}$ aus
   Teilaufgabe 1. Die Steigung sinkt, während sich der Motor erwärmt, und das
   Euler-Verfahren liefert deshalb zu hohe Temperaturen, bei kleiner
   Schrittweite aber weniger zu hohe.
4. Mit `dt *` liefert das Euler-Verfahren nach $2\,\text{h}$ die Temperatur
   $113.46\,°\text{C}$. Das liegt nur etwa $0.1\,\text{K}$ über dem Wert von
   `solve_ivp()`. Der Fehler passt zu Kapitel 10.3, wo das Euler-Verfahren mit
   derselben Schrittweite höchstens $0.56\,\text{K}$ danebenlag.
````

````{admonition} Aufgabe 10.2 (✩)
:class: tip
Eine Kommilitonin probiert aus, wie `solve_ivp()` auf ungewöhnliche Argumente
reagiert. Sie verwendet die Funktion `erwaermung()` aus der Startzelle und
macht drei Versuche:

```python
# Versuch A: Ausgabe nur zu drei Zeitpunkten in s
loesung_a = solve_ivp(erwaermung, (0, 7200), [25.0], t_eval=[0, 1800, 3600])
print('Form von loesung_a.y:', loesung_a.y.shape)
print('Temperaturen in °C:', np.round(loesung_a.y[0], 1))
```

```python
# Versuch B: rechte Seite mit vertauschten Argumenten
def erwaermung_vertauscht(temperatur, t):
    """Wie erwaermung(), aber mit vertauschter Reihenfolge der Argumente."""
    abgabe = (temperatur - umgebung) / waermewiderstand
    return (verlust_nennlast - abgabe) / waermekapazitaet

loesung_b = solve_ivp(erwaermung_vertauscht, (0, 7200), [25.0])
print('Rechnung erfolgreich:', loesung_b.success)
print(f'Temperatur nach 2 h: {loesung_b.y[0, -1]:.0f} °C')
```

```python
# Versuch C: Ausgabezeitpunkte bis 2 h, Zeitintervall nur bis 1 h
zeitpunkte = np.linspace(0, 7200, 121)
loesung_c = solve_ivp(erwaermung, (0, 3600), [25.0], t_eval=zeitpunkte)
```

Notieren Sie Ihre Vermutung in einer Markdown-Zelle, bevor Sie den Code
ausführen.

1. Versuch A: Welche Form hat `loesung_a.y`? Welche drei Temperaturen erwarten
   Sie ungefähr? Nutzen Sie die Ergebnisse aus Kapitel 10.3.
2. Versuch B: `solve_ivp()` ruft die rechte Seite immer mit der Zeit an erster
   Stelle auf. Welcher Wert landet deshalb im Argument `temperatur`? Erwarten
   Sie eine Fehlermeldung, eine plausible Temperatur oder eine unsinnige?
   Was gibt `loesung_b.success` aus?
3. Versuch C: Was passiert, und warum?
4. Führen Sie die drei Versuche in getrennten Zellen aus und überprüfen Sie
   Ihre Vorhersagen.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
Ausgabe von Versuch A:

```text
Form von loesung_a.y: (1, 3)
Temperaturen in °C: [ 25.   81.9 102.8]
```

Ausgabe von Versuch B:

```text
Rechnung erfolgreich: True
Temperatur nach 2 h: -13915 °C
```

Ausgabe von Versuch C:

```text
ValueError: Values in `t_eval` are not within `t_span`.
```

1. `loesung_a.y` hat eine Zeile für die Temperatur und eine Spalte für jeden
   der drei Zeitpunkte, also die Form `(1, 3)`. Zu Beginn hat der Motor
   $25\,°\text{C}$, nach einer halben Stunde knapp $82\,°\text{C}$ und nach
   einer Stunde $102.8\,°\text{C}$ wie in Kapitel 10.3. `solve_ivp()` rechnet
   trotzdem bis $7200\,\text{s}$, gibt aber nur die drei gewünschten Werte aus.
2. `solve_ivp()` übergibt zuerst die Zeit. Sie landet im Argument
   `temperatur`, die Temperatur dagegen im Argument `t`, das die Funktion gar
   nicht verwendet. Die Funktion rechnet also mit der Zeit in Sekunden, als
   wäre sie die Temperatur. Nach $2\,\text{h}$ glaubt sie, der Motor hätte
   $7200\,°\text{C}$, und lässt rund $48\,000\,\text{W}$ abfließen. Die
   Temperatur fällt deshalb immer schneller und endet bei
   $-13\,915\,°\text{C}$, weit unter dem absoluten Nullpunkt. Eine
   Fehlermeldung gibt es nicht, denn Python sieht nur zwei Zahlen. Auch
   `loesung_b.success` ist `True`. Es sagt nur, dass die Numerik geklappt hat,
   nicht, dass das Modell stimmt. Ob ein Ergebnis plausibel ist, müssen wir
   selbst prüfen.
3. `solve_ivp()` bricht mit einem `ValueError` ab. `t_eval` verlangt Werte bis
   $7200\,\text{s}$, das Zeitintervall endet aber bei $3600\,\text{s}$. Für
   Zeitpunkte außerhalb des Intervalls kann `solve_ivp()` nichts ausgeben.
   Abhilfe: `t_eval` mit `np.linspace(0, 3600, 61)` an das Intervall anpassen
   oder das Intervall auf `(0, 7200)` verlängern.
````

````{admonition} Aufgabe 10.3 (✩)
:class: tip
Hier stehen vier rechte Seiten aus diesem Part. Die ersten drei kennen Sie aus
den Kapiteln 10.1 bis 10.3. Die vierte beschreibt den Motor aus Kapitel 10.3
in einer Halle, deren Temperatur sich im Lauf eines Tages langsam ändert. Ein
Tag hat $86\,400\,\text{s}$.

```python
# Laden des E-Autos aus Kapitel 10.1, Ladezustand in Prozent
def laderate(ladezustand):
    return ladeleistung(ladezustand) / kapazitaet * 100 / 60

# Tank aus Kapitel 10.2, Füllhöhe in m
def sinkrate(hoehe):
    if hoehe <= 0:
        return 0.0
    else:
        faktor = ausflusszahl * flaeche_ventil / flaeche_tank
        return -faktor * np.sqrt(2 * g * hoehe)

# Motor mit Überlast aus Kapitel 10.3, Zeit in s
def erwaermung_spitze(t, temperatur):
    abgabe = (temperatur - umgebung) / waermewiderstand
    return (verlustleistung(t) - abgabe) / waermekapazitaet

# Motor in einer Halle, Zeit in s
def erwaermung_halle(t, temperatur):
    hallentemperatur = 22.0 + 6.0 * np.sin(2 * np.pi * t / 86400)
    abgabe = (temperatur - hallentemperatur) / waermewiderstand
    return (verlust_nennlast - abgabe) / waermekapazitaet
```

Ein Kommilitone möchte den Motor aus der Startzelle mit dem Euler-Verfahren
berechnen und schreibt:

```python
# Euler-Verfahren für den Motor, Schrittweite 60 s
t_euler, temperatur_euler = euler(erwaermung, 25.0, 60.0, 7200.0)
```

Notieren Sie Ihre Vermutung in einer Markdown-Zelle, bevor Sie den Code
ausführen.

1. Welche der vier DGL sind autonom, welche nichtautonom? Begründen Sie
   jeweils in einem Satz. Ist die DGL zu `erwaermung()` aus der Startzelle
   autonom, obwohl die Funktion ein Argument `t` hat?
2. Welche der vier Funktionen können Sie direkt an `euler()` übergeben?
3. Bei welcher der vier DGL müssen Sie in `solve_ivp()` die Schrittweite mit
   `max_step` begrenzen? Begründen Sie, warum das bei den anderen nicht nötig
   ist.
4. Was passiert beim Aufruf des Kommilitonen? Wie lässt sich das beheben?
5. Führen Sie den Aufruf des Kommilitonen aus und überprüfen Sie Ihre
   Vorhersage zu Teilaufgabe 4.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
```python
# Euler-Verfahren für den Motor, Schrittweite 60 s
t_euler, temperatur_euler = euler(erwaermung, 25.0, 60.0, 7200.0)
```

Ausgabe:

```text
TypeError: erwaermung() missing 1 required positional argument: 'temperatur'
```

1. Die DGL zu `laderate()` und `sinkrate()` sind autonom. Die rechte Seite
   hängt nur vom Ladezustand oder von der Füllhöhe ab. Die DGL zu
   `erwaermung_spitze()` und `erwaermung_halle()` sind nichtautonom. Die Zeit
   `t` steckt in der Verlustleistung oder in der Hallentemperatur und
   verändert die rechte Seite auch dann, wenn die Temperatur gleich bleibt.
   Die DGL zu `erwaermung()` ist autonom. Die Funktion nimmt `t` nur an, weil
   `solve_ivp()` das verlangt, verwendet es aber nicht. Entscheidend ist, ob
   die Zeit in der Formel vorkommt, nicht, ob sie in der Liste der Argumente
   steht.
2. Nur `laderate()` und `sinkrate()`. `euler()` ruft die rechte Seite mit genau
   einem Argument auf, dem aktuellen Wert. Die beiden anderen Funktionen
   erwarten zwei Argumente. `erwaermung_spitze()` und `erwaermung_halle()`
   brauchen außerdem wirklich die Zeit, und die übergibt `euler()` gar nicht.
3. Nur bei `erwaermung_spitze()`. Dort springt die Verlustleistung zu Beginn
   und am Ende der Überlast. Fällt ein Sprung mitten in einen großen Schritt,
   bemerkt die Fehlerschätzung ihn nicht. Bei den autonomen DGL ändert sich die
   rechte Seite nur, wenn sich die gesuchte Größe ändert, und das sieht die
   Fehlerschätzung. Die Hallentemperatur hängt zwar von der Zeit ab, ändert
   sich aber sanft und ohne Sprung über einen ganzen Tag. Auch diese Änderung
   erfasst die Fehlerschätzung. Über einen Tag gerechnet unterscheiden sich
   die Ergebnisse ohne und mit `max_step=60` um weniger als $0.1\,\text{K}$.
4. `euler()` ruft `erwaermung()` mit nur einem Argument auf, der Temperatur.
   Sie landet im Argument `t`, und für `temperatur` fehlt ein Wert. Python
   bricht mit einem `TypeError` ab. Abhilfe schafft wie in Kapitel 10.3 eine
   Funktion mit nur einem Argument, die für die Zeit einfach 0 einsetzt. Das
   geht, weil die DGL autonom ist:

   ```python
   # Teilaufgabe 4: rechte Seite ohne die Zeit als Argument
   def erwaermung_euler(temperatur):
       """Rechte Seite für euler(): ohne die Zeit als Argument."""
       return erwaermung(0, temperatur)

   t_euler, temperatur_euler = euler(erwaermung_euler, 25.0, 60.0, 7200.0)
   print(f'Temperatur nach 2 h: {temperatur_euler[-1]:.1f} °C')
   ```

   Ausgabe:

   ```text
   Temperatur nach 2 h: 113.5 °C
   ```
````

````{admonition} Aufgabe 10.4 (✩✩)
:class: tip
Ein Hersteller wirbt damit, dass sein Smartphone in 30 Minuten von 0 auf 50
Prozent lädt. Bis 80 Prozent lädt das Ladegerät mit konstantem Strom, der
Ladezustand steigt also gleichmäßig. Ab 80 Prozent hält das Ladegerät die
Spannung konstant, und der Strom sinkt. Dann ist die Laderate proportional zum
fehlenden Ladezustand. Mit dem Ladezustand $L$ in Prozent und der Zeit $t$ in
Minuten gilt in dieser Phase

$$\dot{L}(t) = \frac{100 - L(t)}{\tau}, \qquad \tau = 12\,\text{min}.$$

1. Schreiben Sie die rechte Seite als Funktion `laderate(t, ladezustand)` für
   `solve_ivp()`. Sie gibt die Laderate in Prozentpunkten pro Minute zurück.
   Die Laderate bis 80 Prozent folgt aus der Werbung. Prüfen Sie Ihre Funktion
   bei 50 und bei 90 Prozent.
2. Lösen Sie die DGL für $90\,\text{min}$ ab 0 Prozent mit `solve_ivp()`.
   Lassen Sie den Ladezustand mit `t_eval` alle $0.1\,\text{min}$ ausgeben.
   Bestimmen Sie wie in Kapitel 10.3 mit einer Schleife und `break`, wann das
   Smartphone 80 und wann es 95 Prozent erreicht.
3. Beantworten Sie ohne Code: Vergleichen Sie die Dauer der 15 Prozentpunkte
   von 80 auf 95 Prozent mit der Dauer der ersten 50 Prozentpunkte. Warum wirbt
   der Hersteller wohl mit 50 Prozent in 30 Minuten?
4. Beantworten Sie ohne Code: Bei 80 Prozent wechselt die Formel für die
   Laderate. Zeigen Sie, dass die Laderate dort nicht springt. Brauchen Sie
   für diese DGL `max_step`?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Bis 80 Prozent steigt der Ladezustand gleichmäßig um 50 Prozentpunkte in
   $30\,\text{min}$, also um $50/30 = 1.67$ Prozentpunkte pro Minute. Das
   Argument `t` braucht die Funktion nicht, `solve_ivp()` verlangt es aber:

   ```python
   # Teilaufgabe 1: Laderate in Prozentpunkten pro Minute, Zeit t in min
   def laderate(t, ladezustand):
       """Laderate des Smartphones in Prozentpunkten pro Minute."""
       if ladezustand < 80:
           return 50 / 30
       else:
           return (100 - ladezustand) / 12

   # Teilaufgabe 1: Laderate bei 50 und bei 90 Prozent
   rate_50 = laderate(0, 50.0)
   rate_90 = laderate(0, 90.0)
   print(f'50 Prozent: {rate_50:.2f} Prozentpunkte pro Minute')
   print(f'90 Prozent: {rate_90:.2f} Prozentpunkte pro Minute')
   ```

   Ausgabe:

   ```text
   50 Prozent: 1.67 Prozentpunkte pro Minute
   90 Prozent: 0.83 Prozentpunkte pro Minute
   ```

   Bei 90 Prozent fehlen noch 10 Prozent, und $10 / 12 = 0.83$. Das Smartphone
   lädt dort nur noch halb so schnell wie zu Beginn.
2. Für $90\,\text{min}$ im Takt von $0.1\,\text{min}$ brauchen wir 901
   Zeitpunkte. Für jede Grenze durchlaufen wir die Werte mit einer eigenen
   Schleife:

   ```python
   # Teilaufgabe 2: 90 min laden, Ausgabe alle 0.1 min
   zeitpunkte = np.linspace(0, 90, 901)
   loesung = solve_ivp(laderate, (0, 90), [0.0], t_eval=zeitpunkte)

   # Teilaufgabe 2: erster Zeitpunkt mit mindestens 80 Prozent
   for k in range(len(loesung.t)):
       if loesung.y[0, k] >= 80:
           t_80 = loesung.t[k]
           break

   # Teilaufgabe 2: erster Zeitpunkt mit mindestens 95 Prozent
   for k in range(len(loesung.t)):
       if loesung.y[0, k] >= 95:
           t_95 = loesung.t[k]
           break

   print(f'80 Prozent nach {t_80:.1f} min')
   print(f'95 Prozent nach {t_95:.1f} min')
   ```

   Ausgabe:

   ```text
   80 Prozent nach 48.1 min
   95 Prozent nach 64.7 min
   ```

   Genau sind es $80 / 1.67 = 48\,\text{min}$. Bei $48.0\,\text{min}$ liefert
   `solve_ivp()` aber 79.999 Prozent, ein winziges Stück zu wenig. Deshalb
   meldet die Schleife den nächsten Zeitpunkt. Die 95 Prozent erreicht das
   Smartphone nach knapp $65\,\text{min}$.
3. Die 15 Prozentpunkte von 80 auf 95 Prozent dauern
   $64.7 - 48.1 = 16.6\,\text{min}$. Das ist mehr als halb so lang wie die
   ersten 50 Prozentpunkte, obwohl es nicht einmal ein Drittel davon sind.
   Je voller der Akku, desto langsamer lädt er. Die Zeit bis 50 Prozent liegt
   ganz in der schnellen Phase und klingt deshalb in der Werbung am besten.
   Bis 100 Prozent kommt der Akku nach diesem Modell nie ganz, er nähert sich
   nur immer langsamer.
4. Bei 80 Prozent liefert die erste Formel $50/30 = 1.67$ und die zweite
   $(100 - 80)/12 = 20/12 = 1.67$ Prozentpunkte pro Minute. Die Laderate ist
   also stetig. Sie knickt bei 80 Prozent nur ab und fällt danach, statt
   konstant zu bleiben. `max_step` brauchen wir
   nicht. Die DGL ist autonom, denn die rechte Seite hängt nur vom
   Ladezustand ab. Die Formel wechselt deshalb nicht zu einer festen Uhrzeit,
   sondern wenn der Ladezustand 80 Prozent erreicht, und den verfolgt die
   Fehlerschätzung von `solve_ivp()` ohnehin.
````

````{admonition} Aufgabe 10.5 (✩✩✩) Mini-Projekt: Wann darf das Gehäuse auf die Messmaschine?
:class: tip
Ein Getriebegehäuse aus Aluminium kommt mit $45\,°\text{C}$ aus der
Waschanlage. Danach prüft eine Koordinatenmessmaschine die Abstände der
Bohrungen. Sie steht in einem klimatisierten Messraum mit $20\,°\text{C}$.
Aluminium dehnt sich pro Kelvin um $23\,\mu\text{m}$ je Meter aus. Das
$200\,\text{mm}$ lange Gehäuse ist also pro Kelvin um $4.6\,\mu\text{m}$
länger. Damit die Messung genau genug ist, darf das Gehäuse höchstens
$20.5\,°\text{C}$ warm sein.

Wie der Motor in Kapitel 10.3 gibt das Gehäuse Wärme an die Luft ab, und zwar
umso mehr, je wärmer es ist. Mit der Temperatur $T$ in $°\text{C}$, der
Raumtemperatur $T_R$ und der Zeit $t$ in Minuten gilt

$$\dot{T}(t) = -\frac{T(t) - T_R}{\tau}, \qquad T(0) = 45\,°\text{C}.$$

Die Zeitkonstante $\tau$ hängt davon ab, wie stark die Luft um das Gehäuse
strömt:

| Größe | Wert |
| --- | --- |
| Raumtemperatur | $20\,°\text{C}$ |
| Zeitkonstante in ruhender Luft | $20\,\text{min}$ |
| Zeitkonstante mit Druckluftdüse | $5\,\text{min}$ |
| höchste Temperatur für die Messung | $20.5\,°\text{C}$ |

**Teil 1:** Das Gehäuse kühlt in ruhender Luft ab. Schreiben Sie die rechte
Seite als Funktion `abkuehlung_luft(t, temperatur)` und lösen Sie die DGL für
$120\,\text{min}$ mit `solve_ivp()`. Lassen Sie die Temperatur mit `t_eval`
alle $0.1\,\text{min}$ ausgeben. Schreiben Sie außerdem eine Funktion
`wartezeit(loesung)`, die den ersten Zeitpunkt zurückgibt, an dem die
Temperatur höchstens $20.5\,°\text{C}$ beträgt. Sie brauchen sie in Teil 2
und 3 wieder. Wann darf das Gehäuse auf die Messmaschine?

**Teil 2:** Um Zeit zu sparen, bläst eine Druckluftdüse das Gehäuse die ersten
$10\,\text{min}$ lang an. Danach kühlt es in ruhender Luft weiter. Legen Sie
die Dauer als Variable `dauer` fest und schreiben Sie die rechte Seite
`abkuehlung(t, temperatur)`, die mit `if` die passende Zeitkonstante wählt.
Lösen Sie die DGL einmal ohne `max_step` und einmal mit `max_step=0.1`. Wie
lange müssen Sie jeweils warten? Warum unterscheiden sich die Ergebnisse?

**Teil 3:** Berechnen Sie in einer Schleife die Wartezeit, wenn die Düse $5$,
$15$ oder $20\,\text{min}$ lang bläst. Rechnen Sie mit `max_step=0.1`. Weil
`abkuehlung()` die Variable `dauer` von außerhalb der Funktion liest, können
Sie `dauer` direkt als Schleifenvariable verwenden.

**Abschlussfrage:** Wie viele Minuten Wartezeit spart jede Minute Druckluft?
Warum gilt das bei $20\,\text{min}$ nicht mehr? Druckluft muss ein Kompressor
wie in Kapitel 9.4 erzeugen, und das kostet viel elektrische Energie. Was
empfehlen Sie der Fertigung?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
**Teil 1:** Wir legen die Daten fest und schreiben die rechte Seite. Die
Funktion `wartezeit()` beendet die Schleife mit `return`, sobald sie den
ersten passenden Zeitpunkt gefunden hat:

```python
# Raumtemperatur in °C und Zeitkonstanten in min
raum = 20.0
tau_luft = 20.0
tau_druckluft = 5.0

# Teil 1: Abkühlung in ruhender Luft, Zeit t in min
def abkuehlung_luft(t, temperatur):
    """Temperaturänderung des Gehäuses in K/min in ruhender Luft."""
    return -(temperatur - raum) / tau_luft

def wartezeit(loesung):
    """Erster Zeitpunkt in min mit höchstens 20.5 °C."""
    for k in range(len(loesung.t)):
        if loesung.y[0, k] <= 20.5:
            return loesung.t[k]

# Teil 1: zwei Stunden simulieren, Ausgabe alle 0.1 min
zeitpunkte = np.linspace(0, 120, 1201)
loesung_luft = solve_ivp(abkuehlung_luft, (0, 120), [45.0],
                         t_eval=zeitpunkte)

wartezeit_luft = wartezeit(loesung_luft)
print(f'Ruhende Luft: Messung nach {wartezeit_luft:.1f} min')
```

Ausgabe:

```text
Ruhende Luft: Messung nach 78.3 min
```

In ruhender Luft muss das Gehäuse fast $80\,\text{min}$ warten. Die exakte
Lösung lautet $T(t) = 20 + 25\,e^{-t/20}$ wie beim Motor in Kapitel 10.3, nur
abfallend. Der Abstand zur Raumtemperatur muss von $25$ auf $0.5\,\text{K}$
sinken. Das dauert exakt $20 \cdot \ln(25 / 0.5) = 78.24\,\text{min}$.

**Teil 2:** Die rechte Seite wählt die Zeitkonstante nach der Zeit:

```python
# Teil 2: Druckluft in den ersten 10 min
dauer = 10.0

def abkuehlung(t, temperatur):
    """Temperaturänderung in K/min, erst mit Druckluft, dann in ruhender Luft."""
    if t < dauer:
        zeitkonstante = tau_druckluft
    else:
        zeitkonstante = tau_luft
    return -(temperatur - raum) / zeitkonstante

# Teil 2: ohne und mit begrenzter Schrittweite
loesung_ohne = solve_ivp(abkuehlung, (0, 120), [45.0], t_eval=zeitpunkte)
loesung_mit = solve_ivp(abkuehlung, (0, 120), [45.0], t_eval=zeitpunkte,
                        max_step=0.1)

wartezeit_ohne = wartezeit(loesung_ohne)
wartezeit_mit = wartezeit(loesung_mit)
print(f'Ohne max_step: Messung nach {wartezeit_ohne:.1f} min')
print(f'Mit max_step:  Messung nach {wartezeit_mit:.1f} min')
```

Ausgabe:

```text
Ohne max_step: Messung nach 49.5 min
Mit max_step:  Messung nach 48.3 min
```

Mit Druckluft darf das Gehäuse nach gut $48\,\text{min}$ auf die
Messmaschine, eine halbe Stunde früher als in ruhender Luft. Exakt sind es
$48.24\,\text{min}$. Die DGL ist nichtautonom: Nach $10\,\text{min}$ springt
die rechte Seite auf ein Viertel, obwohl sich die Temperatur gar nicht
sprunghaft ändert. Ohne `max_step` liegt dieser Sprung mitten in einem großen
Schritt, und `solve_ivp()` übersieht ihn wie die Überlast in Kapitel 10.3. Das
Ergebnis ist mehr als eine Minute falsch.

Warum so ein kleines `max_step`? Bei $20.5\,°\text{C}$ sinkt die Temperatur
nur noch um $0.5 / 20 = 0.025\,\text{K}$ pro Minute. Ein Fehler von
$0.01\,\text{K}$ verschiebt die Wartezeit also schon um fast eine halbe
Minute. Mit `max_step=1` liefert `solve_ivp()` hier zum Beispiel
$47.2\,\text{min}$, also sogar einen zu frühen Zeitpunkt.

**Teil 3:** Die Schleifenvariable `dauer` ersetzt in jedem Durchlauf die Dauer
der Druckluftkühlung:

```python
# Teil 3: Wartezeit für verschiedene Dauern der Druckluftkühlung
for dauer in [5.0, 15.0, 20.0]:
    loesung = solve_ivp(abkuehlung, (0, 120), [45.0], t_eval=zeitpunkte,
                        max_step=0.1)
    wartezeit_dauer = wartezeit(loesung)
    print(f'Druckluft {dauer:4.1f} min: Messung nach {wartezeit_dauer:.1f} min')
```

Ausgabe:

```text
Druckluft  5.0 min: Messung nach 63.3 min
Druckluft 15.0 min: Messung nach 33.3 min
Druckluft 20.0 min: Messung nach 19.6 min
```

Zusammen mit Teil 1 und 2 sinkt die Wartezeit von $78.3$ über $63.3$, $48.3$
und $33.3$ auf $19.6\,\text{min}$.

**Abschlussfrage:** Von $0$ bis $15\,\text{min}$ Druckluft sinkt die
Wartezeit alle $5\,\text{min}$ um $15\,\text{min}$. Jede Minute Druckluft
spart also $3\,\text{min}$ Wartezeit. Das folgt aus den Zeitkonstanten: Mit
Druckluft kühlt das Gehäuse viermal so schnell ab. Eine Minute Druckluft
ersetzt deshalb vier Minuten in ruhender Luft, und die eine Minute, die sie
selbst dauert, geht davon ab.

Bei $20\,\text{min}$ gilt das nicht mehr. Schon nach $19.6\,\text{min}$ ist
das Gehäuse allein durch die Druckluft auf $20.5\,°\text{C}$ abgekühlt. Es
ist messbereit, bevor die Düse abschaltet, und jede weitere Minute Druckluft
ist verschwendet.

Die Empfehlung hängt davon ab, was knapp ist. Wartet die Messmaschine auf das
nächste Gehäuse, lohnt sich die Druckluft: Etwa $20\,\text{min}$ Blasen
verkürzt die Wartezeit von fast $80$ auf $20\,\text{min}$. Läuft die
Messmaschine dagegen ohnehin ausgelastet, ist es billiger, die Gehäuse in
ruhender Luft auf einem Regal im Messraum abkühlen zu lassen. Liegen dort
immer mehrere Gehäuse, steht trotzdem stets eins bereit, das kalt genug ist,
und der Kompressor bleibt aus. Eine kurze Druckluftphase ist ein Kompromiss:
Schon $10\,\text{min}$ halbieren fast die Wartezeit.
````
