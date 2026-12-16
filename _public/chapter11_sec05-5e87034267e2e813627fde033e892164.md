---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 11.5 Übungen

Diese Aufgaben sind für das Selbststudium zuhause gedacht und wiederholen den
Stoff der Kapitel 11.1 bis 11.4. Rechnen Sie mit rund 90 Minuten
Bearbeitungszeit. Für die Handrechnungen genügt ein Taschenrechner. Führen Sie
vor den Aufgaben die folgende Zelle aus. Sie lädt NumPy, Matplotlib und
`solve_ivp()` und enthält die Waschmaschine aus Kapitel 11.1 und 11.3 sowie die
Funktion `euler_system()` für Aufgabe 11.2. Mehrere Aufgaben verwenden
dieselben Namen, zum Beispiel `zeitpunkte`. Wenn Sie zu einer früheren Aufgabe
zurückkehren, führen Sie deren Zellen deshalb noch einmal der Reihe nach aus.

Der Schwierigkeitsgrad steht im Titel jeder Aufgabe:

* ✩ Verständnis: Code und Ausgaben vorhersagen und erklären (ca. 5 min)
* ✩✩ Anwendung: eigenen Code schreiben und Ergebnisse interpretieren (ca. 10 min)
* ✩✩✩ Mini-Projekt: mehrere Konzepte des Parts kombinieren (ca. 30 min)

Die Zeiten sind reine Bearbeitungszeiten. Dazu kommt Zeit zum Lesen, zum
Prüfen der Ergebnisse und für die Fehlersuche.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Waschmaschine aus Kapitel 11.1 und 11.3: Masse in kg, Federsteifigkeit in
# N/m und Dämpfungskonstante beider Stoßdämpfer in N*s/m
masse = 50.0
steifigkeit = 20000.0
daempfung = 200.0

def schwingung(t, zustand):
    """Änderung des Zustands der Trommel ohne Stoßdämpfer zum Zeitpunkt t in s.

    zustand[0] ist die Auslenkung in m, zustand[1] die Geschwindigkeit in m/s.
    Rückgabe in derselben Reihenfolge: Geschwindigkeit, Beschleunigung.
    """
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    beschleunigung = -steifigkeit / masse * auslenkung
    return [geschwindigkeit, beschleunigung]

# Euler-Verfahren für zwei gesuchte Größen
def euler_system(rechte_seite, anfangswert, dt, t_ende):
    """Löst ein System von zwei DGL 1. Ordnung mit dem Euler-Verfahren.

    rechte_seite(t, zustand) gibt wie bei solve_ivp() eine Liste mit den
    beiden Änderungen zurück. dt muss t_ende ohne Rest teilen. Gibt die
    Zeitpunkte und die Näherungswerte zurück. Die Näherungswerte haben wie
    loesung.y zwei Zeilen.
    """
    anzahl = round(t_ende / dt)
    t = np.linspace(0, t_ende, anzahl + 1)
    werte = np.zeros((2, anzahl + 1))
    werte[0, 0] = anfangswert[0]
    werte[1, 0] = anfangswert[1]
    for k in range(anzahl):
        aenderung = rechte_seite(t[k], [werte[0, k], werte[1, k]])
        werte[0, k + 1] = werte[0, k] + dt * aenderung[0]
        werte[1, k + 1] = werte[1, k] + dt * aenderung[1]
    return t, werte
```

````{admonition} Aufgabe 11.1 (✩)
:class: tip
Ein Kommilitone schreibt die rechte Seite `schwingung_gedaempft()` aus Kapitel
11.3 aus dem Gedächtnis auf. Er braucht drei Versuche, und jeder enthält einen
anderen Fehler. Die Daten der Waschmaschine stehen in der Startzelle.

```python
def versuch_a(t, zustand):
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    beschleunigung = (federkraft + daempferkraft) / masse
    return [beschleunigung, geschwindigkeit]

def versuch_b(t, zustand):
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    federkraft = -steifigkeit * auslenkung
    daempferkraft = daempfung * geschwindigkeit
    beschleunigung = (federkraft + daempferkraft) / masse
    return [geschwindigkeit, beschleunigung]

def versuch_c(t, zustand):
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    beschleunigung = federkraft + daempferkraft / masse
    return [geschwindigkeit, beschleunigung]
```

Er testet alle drei Versuche wie in Kapitel 11.3 an zwei Zuständen:

```python
# Test 1: 1 cm unter der Ruhelage, in Ruhe
print('A:', versuch_a(0, [0.01, 0.0]))
print('B:', versuch_b(0, [0.01, 0.0]))
print('C:', versuch_c(0, [0.01, 0.0]))

# Test 2: in der Ruhelage mit 0.2 m/s nach oben
print('A:', versuch_a(0, [0.0, -0.2]))
print('B:', versuch_b(0, [0.0, -0.2]))
print('C:', versuch_c(0, [0.0, -0.2]))
```

Notieren Sie Ihre Vermutung in einer Markdown-Zelle, bevor Sie den Code
ausführen.

1. Vergleichen Sie die drei Versuche mit `schwingung_gedaempft()` aus Kapitel
   11.3. Welche Zeile ist jeweils falsch?
2. Sagen Sie voraus, was die sechs Aufrufe ausgeben. Richtig wären
   `[0.0, -4.0]` und `[-0.2, 0.8]` wie in Kapitel 11.3. Welcher Test entdeckt
   welchen Fehler?
3. Beantworten Sie ohne Code: Versuch B besteht Test 1. Was macht sein
   Dämpfer mit der Trommel? Wie sieht das Phasenporträt aus?
4. Führen Sie die Tests aus und überprüfen Sie Ihre Vorhersagen. Rechnen Sie
   dann mit `versuch_b()` eine Sekunde lang ab dem Start `[0.01, 0.0]` und
   zeichnen Sie das Phasenporträt.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
Ausgabe der Tests:

```text
A: [-4.0, 0.0]
B: [0.0, -4.0]
C: [0.0, -200.0]
A: [0.8, -0.2]
B: [-0.2, -0.8]
C: [-0.2, 0.8]
```

1. In Versuch A ist die Reihenfolge in `return` vertauscht. Die erste Änderung
   muss die Änderung der Auslenkung sein, also die Geschwindigkeit. In Versuch
   B fehlt das Minuszeichen vor `daempfung`. In Versuch C fehlen die Klammern.
   Punkt- geht vor Strichrechnung, deshalb wird nur die Dämpferkraft durch die
   Masse geteilt, die Federkraft nicht.
2. Test 1 entdeckt die Fehler in A und C. Beim Loslassen steht die Trommel
   still, der Dämpfer bremst also nicht. Deshalb fällt der Fehler in B nicht
   auf. Test 2 entdeckt die Fehler in A und B. In der Ruhelage zieht die Feder
   nicht, deshalb fallen die fehlenden Klammern in C nicht auf. Erst beide
   Tests zusammen finden alle drei Fehler. Deshalb prüfen wir die rechte Seite
   an zwei Zuständen: einmal mit Auslenkung, einmal mit Geschwindigkeit.
3. Der Dämpfer von Versuch B drückt die Trommel in die Richtung, in die sie
   sich gerade bewegt. Er bremst nicht, sondern schiebt an. Die Trommel
   gewinnt bei jeder Schwingung Energie, und der Ausschlag wächst. Im
   Phasenporträt läuft die Spirale deshalb nicht nach innen, sondern nach
   außen.
4. Wir rechnen wie in Kapitel 11.3, nur mit `versuch_b()`:

   ```python
   # Teilaufgabe 4: eine Sekunde mit dem falschen Vorzeichen
   zeitpunkte = np.linspace(0, 1, 1001)
   loesung_b = solve_ivp(versuch_b, (0, 1), [0.01, 0.0], t_eval=zeitpunkte)

   fig, ax = plt.subplots(figsize=(6, 5))
   ax.plot(loesung_b.y[0] * 100, loesung_b.y[1])
   ax.plot(1.0, 0.0, marker='o', color='red', label='Start')
   ax.set_xlabel('Auslenkung in cm')
   ax.set_ylabel('Geschwindigkeit in m/s')
   ax.set_title('Phasenporträt von Versuch B')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Die Spirale beginnt bei $1\,\text{cm}$ und läuft mit jeder Runde weiter
   nach außen. Schon nach einer Sekunde schwingt die Trommel mit fast
   $7\,\text{cm}$. Auch hier meldet Python keinen Fehler. Nur der Test an zwei
   Zuständen oder ein Blick auf das Ergebnis zeigt, dass etwas nicht stimmt.
````

````{admonition} Aufgabe 11.2 (✩)
:class: tip
In Kapitel 11.1 stand in einer Warnbox, dass der Ausschlag der Trommel mit dem
Euler-Verfahren wächst. Das prüfen Sie jetzt nach. Die Startzelle enthält dafür
die Funktion `euler_system()`. Sie arbeitet wie `euler()` aus Kapitel 10.1, aber
mit zwei gesuchten Größen. Die rechte Seite übergeben Sie wie bei
`solve_ivp()`, und die Näherungswerte haben wie `loesung.y` zwei Zeilen.

```python
# Euler-Verfahren mit der Schrittweite 0.01 s für eine Sekunde
t_euler, werte_euler = euler_system(schwingung, [0.01, 0.0], 0.01, 1.0)

# solve_ivp() zum Vergleich, Ausgabe zu denselben Zeitpunkten
loesung = solve_ivp(schwingung, (0, 1), [0.01, 0.0], t_eval=t_euler)

# Phasenporträt beider Rechnungen
fig, ax = plt.subplots(figsize=(6, 5))
ax.plot(werte_euler[0] * 100, werte_euler[1], label='Euler, dt = 0.01 s')
ax.plot(loesung.y[0] * 100, loesung.y[1], label='solve_ivp()')
ax.set_xlabel('Auslenkung in cm')
ax.set_ylabel('Geschwindigkeit in m/s')
ax.set_title('Trommel ohne Stoßdämpfer')
ax.legend()
ax.grid(True)
plt.show()
```

Notieren Sie Ihre Vermutung in einer Markdown-Zelle, bevor Sie den Code
ausführen.

1. Rechnen Sie die ersten beiden Euler-Schritte mit der Schrittweite
   $0.01\,\text{s}$ von Hand. Die Trommel startet bei $x = 0.01\,\text{m}$ mit
   $v = 0$. Die Beschleunigung ist $-k/m \cdot x = -400\,x$. Welche Auslenkung
   und welche Geschwindigkeit hat die Trommel nach jedem Schritt?
2. Berechnen Sie nach jedem Schritt die Energie
   $\frac{1}{2}k x^2 + \frac{1}{2}m v^2$. Zu Beginn ist sie $1\,\text{J}$. Um
   wie viel Prozent wächst sie pro Schritt?
3. Beantworten Sie ohne Code: Die Energie wächst bei jedem Schritt um denselben
   Faktor. Wie groß ist sie nach 100 Schritten, also nach einer Sekunde? Mit
   welchem Ausschlag schwingt die Trommel dann? Nutzen Sie, dass an den
   Umkehrpunkten die ganze Energie in $\frac{1}{2}k x^2$ steckt.
4. Führen Sie den Code aus. Wie sieht das Phasenporträt mit dem
   Euler-Verfahren aus, und wie mit `solve_ivp()`?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Im ersten Schritt steht die Trommel still, die Auslenkung bleibt also bei
   $0.01\,\text{m}$. Die Geschwindigkeit ändert sich um
   $0.01 \cdot (-400 \cdot 0.01) = -0.04\,\text{m/s}$. Im zweiten Schritt
   ändert sich die Auslenkung um $0.01 \cdot (-0.04) = -0.0004\,\text{m}$ auf
   $0.0096\,\text{m}$. Die Geschwindigkeit ändert sich wieder um
   $-0.04\,\text{m/s}$, denn das Euler-Verfahren nimmt die Beschleunigung am
   Anfang des Schritts, also noch bei $0.01\,\text{m}$. Sie ist dann
   $-0.08\,\text{m/s}$.
2. Nach dem ersten Schritt ist die Energie
   $\frac{1}{2} \cdot 20000 \cdot 0.01^2 + \frac{1}{2} \cdot 50 \cdot 0.04^2
   = 1 + 0.04 = 1.04\,\text{J}$, nach dem zweiten
   $0.9216 + 0.16 = 1.0816\,\text{J}$. Das ist jeweils $4$ Prozent mehr. Ohne
   Stoßdämpfer müsste die Energie aber gleich bleiben.
3. Nach 100 Schritten ist die Energie $1.04^{100} \approx 50.5\,\text{J}$. Aus
   $\frac{1}{2}k x^2 = 50.5\,\text{J}$ folgt
   $x = \sqrt{2 \cdot 50.5 / 20000} \approx 0.071\,\text{m}$. Die Trommel
   schwingt also mit $7.1\,\text{cm}$ statt mit $1\,\text{cm}$, wie in der
   Warnbox in Kapitel 11.1.
4. Mit dem Euler-Verfahren läuft das Phasenporträt als Spirale nach außen, als
   würde ein Dämpfer die Trommel anschieben wie in Aufgabe 11.1. Mit
   `solve_ivp()` entsteht die geschlossene Ellipse aus Kapitel 11.1. Sie liegt
   klein in der Mitte der Spirale.

   Der Faktor $1.04$ hängt von der Schrittweite ab. Bei $0.001\,\text{s}$ wächst
   die Energie nur um $0.04$ Prozent pro Schritt. Nach den 1000 Schritten einer
   Sekunde sind das $1.0004^{1000} \approx 1.49$, also ein Ausschlag von
   $\sqrt{1.49} \approx 1.22\,\text{cm}$. Auch das ist der Wert aus der
   Warnbox. Kleinere Schritte verringern den Fehler, beseitigen ihn aber nicht.
````

````{admonition} Aufgabe 11.3 (✩✩)
:class: tip
Der Fahrersitz eines Gabelstaplers ist gefedert. Fahrer und Sitz schwingen
zusammen auf einer Feder, ein Stoßdämpfer bremst die Bewegung. Fährt der
Stapler über eine Bodenschwelle, bekommen Fahrer und Sitz einen Stoß. Wir
nehmen vereinfacht an, dass sie danach in der Ruhelage starten und sich mit
$0.4\,\text{m/s}$ nach oben bewegen. Nach oben hat der Sitz $25\,\text{mm}$
Federweg. Federt er weiter aus, schlägt er an einen Anschlag, und der Fahrer
spürt einen harten Schlag. Der Hersteller hat zwei Dämpfer zur Auswahl.

| Größe | Wert |
| --- | --- |
| Masse von Fahrer und Sitz | $100\,\text{kg}$ |
| Federsteifigkeit | $10000\,\text{N/m}$ |
| Dämpfungskonstante, weicher Dämpfer | $400\,\text{N}\,\text{s/m}$ |
| Dämpfungskonstante, harter Dämpfer | $1000\,\text{N}\,\text{s/m}$ |
| Geschwindigkeit nach dem Stoß | $0.4\,\text{m/s}$ nach oben |
| Federweg nach oben | $25\,\text{mm}$ |

Wie bisher zählen wir die Auslenkung ab der Ruhelage und nach unten positiv.

1. Berechnen Sie die kritische Dämpfung und den Dämpfungsgrad beider Dämpfer.
   Welcher der drei Fälle aus Kapitel 11.3 liegt jeweils vor?
2. Schreiben Sie wie in Kapitel 11.3 zwei Funktionen `sitz_weich(t, zustand)`
   und `sitz_hart(t, zustand)`. Wie lautet der Zustand beim Start? Prüfen Sie
   beide Funktionen damit.
3. Lösen Sie beide Systeme für $2\,\text{s}$ und lassen Sie jede Millisekunde
   einen Wert ausgeben. Zeichnen Sie beide Auslenkungen in mm in ein Diagramm
   und markieren Sie den Anschlag mit einer gestrichelten Linie. Wo liegt diese
   Linie? Wie weit federt der Sitz jeweils nach oben aus?
4. Beantworten Sie ohne Code: Direkt nach dem Stoß bremst nur der Dämpfer, denn
   in der Ruhelage zieht die Feder nicht. Wie stark wird der Fahrer in diesem
   Moment beschleunigt, mit dem weichen, mit dem harten und mit einem
   kritischen Dämpfer? Vergleichen Sie mit der Erdbeschleunigung. Welchen
   Dämpfer empfehlen Sie dem Hersteller?
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Wir rechnen wie in Kapitel 11.3:

   ```python
   # Teilaufgabe 1: Daten des Sitzes
   masse_sitz = 100.0
   steifigkeit_sitz = 10000.0
   daempfung_weich = 400.0
   daempfung_hart = 1000.0

   # Teilaufgabe 1: kritische Dämpfung in N*s/m und Dämpfungsgrade
   daempfung_kritisch = 2 * np.sqrt(steifigkeit_sitz * masse_sitz)
   daempfungsgrad_weich = daempfung_weich / daempfung_kritisch
   daempfungsgrad_hart = daempfung_hart / daempfung_kritisch

   print(f'Kritische Dämpfung: {daempfung_kritisch:.0f} N*s/m')
   print(f'Weicher Dämpfer: D = {daempfungsgrad_weich:.2f}')
   print(f'Harter Dämpfer: D = {daempfungsgrad_hart:.2f}')
   ```

   Ausgabe:

   ```text
   Kritische Dämpfung: 2000 N*s/m
   Weicher Dämpfer: D = 0.20
   Harter Dämpfer: D = 0.50
   ```

   Beide Dämpfungsgrade sind kleiner als eins, in beiden Fällen schwingt der
   Sitz also über die Ruhelage hinaus. Mit dem harten Dämpfer klingt die
   Schwingung aber schneller ab.
2. Der Sitz startet in der Ruhelage und bewegt sich nach oben. Weil wir nach
   unten positiv zählen, ist die Geschwindigkeit negativ. Der Zustand beim
   Start lautet also `[0.0, -0.4]`.

   ```python
   # Teilaufgabe 2: rechte Seiten für beide Dämpfer
   def sitz_weich(t, zustand):
       """Änderung des Zustands des Sitzes mit dem weichen Dämpfer."""
       auslenkung = zustand[0]
       geschwindigkeit = zustand[1]

       federkraft = -steifigkeit_sitz * auslenkung
       daempferkraft = -daempfung_weich * geschwindigkeit

       beschleunigung = (federkraft + daempferkraft) / masse_sitz
       return [geschwindigkeit, beschleunigung]

   def sitz_hart(t, zustand):
       """Änderung des Zustands des Sitzes mit dem harten Dämpfer."""
       auslenkung = zustand[0]
       geschwindigkeit = zustand[1]

       federkraft = -steifigkeit_sitz * auslenkung
       daempferkraft = -daempfung_hart * geschwindigkeit

       beschleunigung = (federkraft + daempferkraft) / masse_sitz
       return [geschwindigkeit, beschleunigung]

   # Teilaufgabe 2: Test am Startzustand
   print(sitz_weich(0, [0.0, -0.4]))
   print(sitz_hart(0, [0.0, -0.4]))
   ```

   Ausgabe:

   ```text
   [-0.4, 1.6]
   [-0.4, 4.0]
   ```

   Die Beschleunigung ist positiv, zeigt also nach unten, gegen die Bewegung.
3. Der Anschlag liegt $25\,\text{mm}$ über der Ruhelage. Weil wir nach unten
   positiv zählen, zeichnen wir die Linie bei $-25\,\text{mm}$. Wie weit der
   Sitz nach oben ausfedert, liefert deshalb der kleinste Wert der Auslenkung.

   ```python
   # Teilaufgabe 3: zwei Sekunden simulieren, Ausgabe jede Millisekunde
   zeitpunkte = np.linspace(0, 2, 2001)
   loesung_weich = solve_ivp(sitz_weich, (0, 2), [0.0, -0.4],
                             t_eval=zeitpunkte)
   loesung_hart = solve_ivp(sitz_hart, (0, 2), [0.0, -0.4],
                            t_eval=zeitpunkte)

   # Teilaufgabe 3: Auslenkung in mm
   auslenkung_weich_mm = loesung_weich.y[0] * 1000
   auslenkung_hart_mm = loesung_hart.y[0] * 1000

   print(f'Weicher Dämpfer: {-np.min(auslenkung_weich_mm):.1f} mm nach oben')
   print(f'Harter Dämpfer: {-np.min(auslenkung_hart_mm):.1f} mm nach oben')

   # Teilaufgabe 3: Diagramm mit dem Anschlag
   fig, ax = plt.subplots(figsize=(7, 4))
   ax.plot(zeitpunkte, auslenkung_weich_mm, label='weicher Dämpfer')
   ax.plot(zeitpunkte, auslenkung_hart_mm, label='harter Dämpfer')
   ax.axhline(-25, color='gray', linestyle='--', label='Anschlag')
   ax.set_xlabel('Zeit in s')
   ax.set_ylabel('Auslenkung in mm')
   ax.set_title('Fahrersitz nach einer Bodenschwelle')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Ausgabe:

   ```text
   Weicher Dämpfer: 30.2 mm nach oben
   Harter Dämpfer: 21.8 mm nach oben
   ```

   Mit dem weichen Dämpfer würde der Sitz $30.2\,\text{mm}$ nach oben
   ausfedern. Er schlägt also an, schon nach weniger als einer Zehntelsekunde.
   Was danach passiert, beschreibt unser Modell nicht mehr, denn es kennt
   keinen Anschlag. Die Kurve im Diagramm gilt deshalb nur bis zur gestrichelten
   Linie. Mit dem harten Dämpfer bleibt der Sitz mit $21.8\,\text{mm}$ unter
   dem Anschlag. Er schwingt nur einmal um knapp $4\,\text{mm}$ über die
   Ruhelage hinaus und kommt dann zur Ruhe.
4. Direkt nach dem Stoß bremst der Dämpfer mit der Kraft $c \cdot 0.4$. Geteilt
   durch die Masse von $100\,\text{kg}$ ergibt das mit dem weichen Dämpfer
   $1.6\,\text{m/s}^2$ und mit dem harten $4.0\,\text{m/s}^2$, wie im Test aus
   Teilaufgabe 2. Mit einem kritischen Dämpfer von $2000\,\text{N}\,\text{s/m}$
   wären es $8.0\,\text{m/s}^2$, fast die Erdbeschleunigung von
   $9.81\,\text{m/s}^2$. Je härter der Dämpfer, desto direkter gibt er den Stoß
   an den Fahrer weiter.

   Wir empfehlen den harten Dämpfer. Mit ihm schlägt der Sitz nicht an, und der
   Fahrer ist schnell wieder ruhig. Noch härter sollte der Dämpfer aber nicht
   sein, sonst spürt der Fahrer jede Bodenschwelle als harten Stoß.
````

````{admonition} Aufgabe 11.4 (✩✩✩) Mini-Projekt: Wie stark müssen die Stoßdämpfer sein?
:class: tip
In Kapitel 11.3 haben wir nur in Worten begründet, warum Waschmaschinen keine
kritischen Dämpfer haben. Jetzt rechnen Sie nach. In der Trommel klumpt diesmal
ein großes Handtuch mit $1\,\text{kg}$ zusammen, doppelt so viel wie in Kapitel
11.3. Der Bottich hat ringsum einen Spalt von $20\,\text{mm}$ zum Gehäuse.
Schwingt er stärker, schlägt er an das Gehäuse.

Federn und Stoßdämpfer stützen sich am Gehäuse ab. Schwingt die Trommel,
drücken sie zusätzlich zum Gewicht mit der Kraft

$$F_\text{Boden} = k\,x + c\,v$$

auf das Gehäuse und damit auf den Boden. Ist diese Kraft zu groß, kann die
Maschine durch das Bad wandern.

| Größe | Wert |
| --- | --- |
| Masse des Wäscheklumpens | $1\,\text{kg}$ |
| Abstand des Klumpens zur Trommelachse | $0.25\,\text{m}$ |
| Spalt zwischen Bottich und Gehäuse | $20\,\text{mm}$ |
| Drehzahl in der Resonanz | $191\,\text{U/min}$ |
| Drehzahl beim Schleudern | $1400\,\text{U/min}$ |
| höchste Kraft auf den Boden beim Schleudern | $300\,\text{N}$ |

Beim Hochfahren durchläuft die Maschine die Resonanz in wenigen Sekunden.
Dort zählt nur der Spalt, die Kraft auf den Boden darf kurz größer sein. Das
Schleudern dauert dagegen mehrere Minuten, dort zählt die Kraft auf den Boden.
Masse und Federn sind dieselben wie in der Startzelle, die heutigen Dämpfer
haben $c = 200\,\text{N}\,\text{s/m}$.

Sie brauchen in diesem Projekt fünf Rechnungen mit verschiedenen Dämpfern und
Drehzahlen. Statt fünf Funktionen schreiben Sie diesmal nur eine.
`solve_ivp()` kann der rechten Seite nämlich weitere Parameter übergeben. Sie
stehen in der Funktion hinter `t` und `zustand`:

```python
def waschmaschine(t, zustand, daempfung, drehzahl):
```

Beim Aufruf von `solve_ivp()` geben Sie ihre Werte mit `args` an, in runden
Klammern und in derselben Reihenfolge:

```python
loesung = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0], t_eval=zeitpunkte,
                    args=(200.0, 191.0))
```

`solve_ivp()` ruft die Funktion dann als
`waschmaschine(t, zustand, 200.0, 191.0)` auf. Weil die Werte beim Aufruf
übergeben werden, können Dämpfung und Drehzahl nicht mehr versehentlich
überschrieben werden.

Wie in Kapitel 11.3 starten wir vereinfacht sofort mit voller Drehzahl. Der
plötzliche Start stößt die Trommel zusätzlich an. Simulieren Sie deshalb fünf
Sekunden mit einer Ausgabe jede Millisekunde und werten Sie nur die letzte
Sekunde aus, also ab dem Index $4000$. Dann haben die Dämpfer diesen Anteil
abgebaut. Die Auslenkungen der letzten Sekunde erhalten Sie zum Beispiel mit
`loesung.y[0, 4000:]`.

**Teil 1:** Beantworten Sie ohne Code: Wie groß ist die Fliehkraft des
Klumpens bei $191$ und bei $1400$ Umdrehungen pro Minute? In Kapitel 11.3
schwang die Trommel bei $191$ Umdrehungen pro Minute mit $12.5\,\text{mm}$.
Mit welchem Ausschlag rechnen Sie mit dem doppelt so schweren Klumpen? Passt
der Bottich noch in den Spalt?

**Teil 2:** Schreiben Sie die Funktion `waschmaschine()`. Sie berechnet
Kreisfrequenz und Fliehkraft aus der Drehzahl selbst. Prüfen Sie sie mit
`waschmaschine(0, [0.01, 0.0], 200.0, 191.0)` und geben Sie die beiden Werte
wie in Kapitel 11.4 einzeln mit einem f-String aus. Schreiben Sie außerdem
eine Funktion `auswerten(loesung, daempfung)`. Sie gibt für die letzte Sekunde
den größten Ausschlag in mm und die größte Kraft auf den Boden in N zurück.
Rechnen Sie dann mit den heutigen Dämpfern bei $191$ Umdrehungen pro Minute
und prüfen Sie Ihre Antwort aus Teil 1. Zeichnen Sie die Auslenkung in mm über
der Zeit mit dem Spalt als zwei gestrichelte Linien.

**Teil 3:** Ein Entwickler schlägt Dämpfer mit $c = 300\,\text{N}\,\text{s/m}$
vor. Rechnen Sie bei $191$ und bei $1400$ Umdrehungen pro Minute. Hält die
Maschine den Spalt und die Grenze für die Kraft auf den Boden ein?

**Teil 4:** Eine Kollegin möchte sicherheitshalber noch stärkere Dämpfer mit
$c = 500\,\text{N}\,\text{s/m}$ einbauen. Rechnen Sie wieder bei beiden
Drehzahlen.

**Abschlussfrage:**

1. Warum verkleinert ein stärkerer Dämpfer den Ausschlag bei $191$
   Umdrehungen pro Minute, bei $1400$ Umdrehungen pro Minute aber nicht?
   Warum wächst dort trotzdem die Kraft auf den Boden?
2. Welchen Dämpfer empfehlen Sie? Rechnen Sie zum Schluss mit kritischen
   Dämpfern von $c = 2000\,\text{N}\,\text{s/m}$ beim Schleudern. Mit
   `waschmaschine()` brauchen Sie dafür nur einen weiteren Aufruf.
````

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
**Teil 1:** Bei $191$ Umdrehungen pro Minute ist die Kreisfrequenz
$2\pi \cdot 191 / 60 = 20.0\,\text{rad/s}$, die Fliehkraft also
$1 \cdot 0.25 \cdot 20.0^2 = 100\,\text{N}$, doppelt so viel wie in Kapitel
11.3. Bei $1400$ Umdrehungen pro Minute ist die Kreisfrequenz
$146.6\,\text{rad/s}$ und die Fliehkraft
$1 \cdot 0.25 \cdot 146.6^2 \approx 5370\,\text{N}$. Die DGL ist linear: Bei
doppelter Kraft verdoppelt sich auch der Ausschlag. Wir rechnen also mit
$25\,\text{mm}$ bei $191$ Umdrehungen pro Minute. Das ist mehr als der Spalt
von $20\,\text{mm}$, der Bottich schlägt an das Gehäuse.

**Teil 2:** Die Funktion berechnet Kreisfrequenz und Fliehkraft bei jedem
Aufruf aus der übergebenen Drehzahl:

```python
# Masse des Wäscheklumpens in kg und sein Abstand zur Trommelachse in m
masse_klumpen = 1.0
radius = 0.25

# Spalt in mm und höchste Kraft auf den Boden beim Schleudern in N
spalt = 20.0
grenze_boden = 300.0

def waschmaschine(t, zustand, daempfung, drehzahl):
    """Änderung des Zustands der Trommel mit Wäscheklumpen zum Zeitpunkt t.

    daempfung ist die Dämpfungskonstante in N*s/m, drehzahl die Drehzahl in
    U/min.
    """
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    # Kreisfrequenz in rad/s und Fliehkraft in N
    kreisfrequenz = 2 * np.pi * drehzahl / 60
    fliehkraft = masse_klumpen * radius * kreisfrequenz**2

    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    unwuchtkraft = fliehkraft * np.sin(kreisfrequenz * t)

    beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
    return [geschwindigkeit, beschleunigung]

def auswerten(loesung, daempfung):
    """Größter Ausschlag in mm und größte Kraft auf den Boden in N.

    Ausgewertet wird nur die letzte Sekunde, ab dem Index 4000.
    """
    auslenkung = loesung.y[0, 4000:]
    geschwindigkeit = loesung.y[1, 4000:]
    kraft_boden = steifigkeit * auslenkung + daempfung * geschwindigkeit
    ausschlag_mm = np.max(np.abs(auslenkung)) * 1000
    kraft_max = np.max(np.abs(kraft_boden))
    return ausschlag_mm, kraft_max

# Test: 1 cm unter der Ruhelage, in Ruhe
aenderung = waschmaschine(0, [0.01, 0.0], 200.0, 191.0)
print(f'Geschwindigkeit: {aenderung[0]:.2f} m/s, '
      f'Beschleunigung: {aenderung[1]:.2f} m/s^2')
```

Ausgabe:

```text
Geschwindigkeit: 0.00 m/s, Beschleunigung: -4.00 m/s^2
```

Zum Zeitpunkt null ist der Sinus null, die Unwucht wirkt also noch nicht. Wir
erhalten dasselbe Ergebnis wie in Kapitel 11.1. Jetzt rechnen wir mit den
heutigen Dämpfern:

```python
# Fünf Sekunden simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 5, 5001)
loesung_200_191 = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0],
                            t_eval=zeitpunkte, args=(200.0, 191.0))

ausschlag, kraft = auswerten(loesung_200_191, 200.0)
print(f'c = 200, 191 U/min: {ausschlag:.1f} mm, {kraft:.0f} N')

# Diagramm: Auslenkung in mm mit dem Spalt
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, loesung_200_191.y[0] * 1000)
ax.axhline(spalt, color='gray', linestyle='--', label='Spalt')
ax.axhline(-spalt, color='gray', linestyle='--')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Auslenkung in mm')
ax.set_title('Heutige Dämpfer bei 191 U/min')
ax.legend()
ax.grid(True)
plt.show()
```

Ausgabe:

```text
c = 200, 191 U/min: 25.0 mm, 509 N
```

Die Rechnung bestätigt Teil 1. Nach knapp einer Sekunde überschreitet der
Ausschlag den Spalt, und nach etwa drei Sekunden schwingt die Trommel mit
$25\,\text{mm}$. Diese $25\,\text{mm}$ gelten aber nur im Modell, das kein
Gehäuse kennt. In Wirklichkeit schlägt der Bottich schon nach knapp einer
Sekunde an das Gehäuse.

**Teil 3:** Mit `waschmaschine()` brauchen wir für jede Rechnung nur einen
Aufruf von `solve_ivp()`:

```python
# Teil 3: Dämpfer mit c = 300 N*s/m bei beiden Drehzahlen
loesung_300_191 = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0],
                            t_eval=zeitpunkte, args=(300.0, 191.0))
loesung_300_1400 = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0],
                             t_eval=zeitpunkte, args=(300.0, 1400.0))

ausschlag, kraft = auswerten(loesung_300_191, 300.0)
print(f'c = 300, 191 U/min: {ausschlag:.1f} mm, {kraft:.0f} N')
ausschlag, kraft = auswerten(loesung_300_1400, 300.0)
print(f'c = 300, 1400 U/min: {ausschlag:.1f} mm, {kraft:.0f} N')
```

Ausgabe:

```text
c = 300, 191 U/min: 16.7 mm, 348 N
c = 300, 1400 U/min: 5.1 mm, 246 N
```

In der Resonanz schwingt die Trommel mit $16.7\,\text{mm}$ und bleibt im Spalt.
Beim Schleudern drückt sie mit $246\,\text{N}$ auf den Boden, unter der Grenze
von $300\,\text{N}$. Die Dämpfer mit $c = 300\,\text{N}\,\text{s/m}$ erfüllen
also beide Bedingungen. Dass die Kraft in der Resonanz mit $348\,\text{N}$
größer ist, stört nicht, denn dort ist die Maschine nur wenige Sekunden.

**Teil 4:**

```python
# Teil 4: Dämpfer mit c = 500 N*s/m bei beiden Drehzahlen
loesung_500_191 = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0],
                            t_eval=zeitpunkte, args=(500.0, 191.0))
loesung_500_1400 = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0],
                             t_eval=zeitpunkte, args=(500.0, 1400.0))

ausschlag, kraft = auswerten(loesung_500_191, 500.0)
print(f'c = 500, 191 U/min: {ausschlag:.1f} mm, {kraft:.0f} N')
ausschlag, kraft = auswerten(loesung_500_1400, 500.0)
print(f'c = 500, 1400 U/min: {ausschlag:.1f} mm, {kraft:.0f} N')
```

Ausgabe:

```text
c = 500, 191 U/min: 10.0 mm, 223 N
c = 500, 1400 U/min: 5.1 mm, 386 N
```

In der Resonanz schwingt die Trommel nur noch mit $10\,\text{mm}$. Beim
Schleudern drückt sie aber mit $386\,\text{N}$ auf den Boden, über der Grenze.
Die stärkeren Dämpfer schützen den Spalt, überschreiten aber beim Schleudern
die Grenze für die Kraft auf den Boden.

**Abschlussfrage:**

1. In der Resonanz heben sich Federkraft und Trägheit gerade auf. Nur die
   Dämpfer begrenzen dort den Ausschlag, und er sinkt im selben Verhältnis,
   wie die Dämpfung steigt: $25$, $16.7$ und $10\,\text{mm}$ für $200$, $300$
   und $500\,\text{N}\,\text{s/m}$. Bei $1400$ Umdrehungen pro Minute liegt
   die Drehzahl weit über der Resonanz. Wie der Ventilator in Kapitel 11.4
   kommt die träge Trommel der schnell wechselnden Kraft kaum hinterher. Der
   Ausschlag von $5.1\,\text{mm}$ hängt dort fast nur von Masse und Unwucht
   ab, nicht von Federn und Dämpfern. Die Trommel bewegt sich aber sehr
   schnell, mit bis zu $146.6 \cdot 0.0051 \approx 0.75\,\text{m/s}$. Die
   Kraft des Dämpfers wächst mit der Geschwindigkeit, also auch mit $c$. Bei
   $c = 500\,\text{N}\,\text{s/m}$ sind das bis zu $370\,\text{N}$, dazu kommt
   die Federkraft.
2. Wir empfehlen die Dämpfer mit $c = 300\,\text{N}\,\text{s/m}$. Sie sind
   stark genug für den Spalt und schwach genug für den Boden. Kritische
   Dämpfer wären beim Schleudern viel zu hart:

   ```python
   # Abschlussfrage: kritische Dämpfer beim Schleudern
   loesung_2000_1400 = solve_ivp(waschmaschine, (0, 5), [0.0, 0.0],
                                 t_eval=zeitpunkte, args=(2000.0, 1400.0))

   ausschlag, kraft = auswerten(loesung_2000_1400, 2000.0)
   print(f'c = 2000, 1400 U/min: {ausschlag:.1f} mm, {kraft:.0f} N')
   ```

   Ausgabe:

   ```text
   c = 2000, 1400 U/min: 4.9 mm, 1443 N
   ```

   Mit kritischen Dämpfern drückt die Trommel beim Schleudern mit über
   $1400\,\text{N}$ auf den Boden, fast fünfmal so viel wie erlaubt. Der
   Ausschlag sinkt dabei nur von $5.1$ auf $4.9\,\text{mm}$. Beim Schleudern
   bringen starke Dämpfer also fast nur Nachteile. Das ist die Antwort auf die
   Frage aus Kapitel 11.3: Die Dämpfer einer Waschmaschine sind ein Kompromiss
   zwischen Resonanz und Schleudern.
````
