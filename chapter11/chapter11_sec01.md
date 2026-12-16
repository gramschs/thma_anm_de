---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 11.1 Warum wackelt die Waschmaschine?

Beim Schleudern rumpelt eine Waschmaschine oft kräftig, manche wandert dabei
sogar durch das Bad. Im Gehäuse hängt der **Bottich** mit der Trommel an zwei
Federn, von unten stützen ihn Stoßdämpfer ab. Zusammen mit Motor,
Betongewichten und nasser Wäsche schwingen rund $50\,\text{kg}$. Die Abbildung
zeigt den Aufbau.

```{figure} pics/chap11_waschmaschine.svg
:alt: Schematische Frontansicht einer Waschmaschine. Im Gehäuse hängt ein runder Bottich mit der Trommel an zwei Federn, die vom Gehäusedeckel kommen. Oben auf dem Bottich sitzt ein Betongewicht, darunter der Motor. Zwei gestrichelte Stoßdämpfer führen vom Bottich schräg zum Gehäuseboden. Ein oranger Doppelpfeil neben dem Bottich zeigt, dass er auf und ab schwingt.
:align: center
:label: fig_chap11_waschmaschine

Aufbau einer Waschmaschine, alle hellblauen Teile schwingen gemeinsam.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Wir beginnen mit einem einfachen Versuch: Wir öffnen die Tür, drücken die
Trommel $1\,\text{cm}$ nach unten und lassen los. Die Stoßdämpfer, in der
Abbildung gestrichelt, denken wir uns für dieses Kapitel weg. *Wie schnell
schwingt die Trommel dann, und wie weit?*

In Kapitel 10 hatte jede DGL nur eine gesuchte Größe, zum Beispiel die
Temperatur des Motors. Bei der Trommel brauchen wir zwei: wo sie ist und wie
schnell sie sich bewegt. In diesem Kapitel lösen wir eine solche DGL mit
`solve_ivp()` und lernen eine neue Darstellung für das Ergebnis kennen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können eine **DGL 2. Ordnung** als **System** von zwei DGL 1.
  Ordnung schreiben und begründen, warum sie zwei Anfangsbedingungen braucht.
* [ ] Sie können ein System mit `solve_ivp()` lösen und die beiden gesuchten
  Größen aus `loesung.y[0]` und `loesung.y[1]` auslesen.
* [ ] Sie können die **Schwingungsdauer** aus einem Diagramm ablesen und mit
  der Formel $T_0 = 2\pi\sqrt{m/k}$ vergleichen.
* [ ] Sie können ein **Phasenporträt** zeichnen und deuten.
```

## Warum brauchen wir zwei Größen?

Hängt der Bottich in Ruhe, trägt die Kraft der Federn gerade sein Gewicht.
Diese Lage heißt **Ruhelage**. Wir messen die Auslenkung $x$ der Trommel ab der
Ruhelage und zählen sie wie in Kapitel 10.4 nach unten positiv. Drücken wir die
Trommel tiefer, dehnen sich die Federn weiter und ziehen stärker nach oben. Die
zusätzliche Kraft ist proportional zur Auslenkung. Die **Federsteifigkeit** $k$
gibt an, wie viel Kraft pro Meter Auslenkung nötig ist. Beide Federn zusammen
haben $20000\,\text{N/m}$. Für $1\,\text{cm}$ brauchen wir also
$20000 \cdot 0.01 = 200\,\text{N}$. Das ist so viel, als würden wir uns mit
rund $20\,\text{kg}$ auf die Trommel stützen.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Schwingende Masse in kg und Federsteifigkeit beider Federn in N/m
masse = 50.0
steifigkeit = 20000.0

# Erdbeschleunigung in m/s^2
g = 9.81
```

Wie weit hängt der Bottich in Ruhe durch? In der Ruhelage gleicht die
Federkraft $k \cdot s$ die Gewichtskraft $m g$ aus. Daraus folgt die Dehnung
$s = m g / k$.

```{code-cell} python
# Dehnung der Federn in der Ruhelage in cm
absenkung = masse * g / steifigkeit * 100
print(f'Absenkung in der Ruhelage: {absenkung:.2f} cm')
```

In der Ruhelage sind die Federn um $2.45\,\text{cm}$ gedehnt. Für die
Schwingung zählt nur die zusätzliche Federkraft $-k\,x$, das Gewicht fällt
heraus. Das Minuszeichen zeigt, dass die Federkraft die Trommel immer zur
Ruhelage zurückzieht.

````{admonition} Aus der Physik: Warum das Gewicht herausfällt
:class: note
Die Gewichtskraft und die Grundkraft, mit der die Federn in der Ruhelage
ziehen, heben sich in jeder Lage auf. Die Abbildung zeigt das an einem
vereinfachten Modell, in dem der Bottich als Masse an einer Feder hängt.

```{figure} pics/chap11_feder_masse.svg
:alt: Drei Zeichnungen einer Feder an der Decke. Links hängt die Feder ohne Last. In der Mitte hängt eine Masse daran, die Feder ist um s gleich 2.45 cm gedehnt, und die Kräfte m g nach unten und k s nach oben sind gleich lang. Rechts ist die Masse weiter heruntergedrückt. Zu den gleichen grauen Kräften kommt eine orange Kraft k x nach oben. Eine Achse x zeigt nach unten und beginnt in der Ruhelage bei null.
:align: center
:label: fig_chap11_feder_masse

Feder ohne Last, in der Ruhelage und heruntergedrückt, Längen nicht maßstäblich.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Die grauen Kräfte sind in beiden Lagen gleich groß und heben sich auf. Nur die
orange Kraft $k\,x$ beschleunigt die Trommel.
````

Nach dem Newtonschen Gesetz gilt

$$m\,\ddot{x}(t) = -k\,x(t).$$

Hier steht die zweite Ableitung $\ddot{x}$, also die Beschleunigung. Die
höchste Ableitung in einer DGL heißt ihre **Ordnung**. Das ist also eine
**DGL 2. Ordnung**. In Kapitel 10.4 hing die Kraft auf den Karton nur von
seiner Geschwindigkeit ab. Deshalb reichte eine DGL für $v$, und die Höhe
haben wir hinterher mit `cumulative_trapezoid()` berechnet. Bei der Trommel
hängt die Kraft dagegen von der Auslenkung ab. *Wie sollen wir die
Geschwindigkeit berechnen, wenn wir dafür schon die Auslenkung brauchen?* Wir
berechnen beide gleichzeitig.

Dazu führen wir die Geschwindigkeit $v = \dot{x}$ als zweite gesuchte Größe ein
und lösen das Newtonsche Gesetz nach der Beschleunigung auf:

$$\dot{x}(t) = v(t), \qquad \dot{v}(t) = -\frac{k}{m}\,x(t).$$

Die erste Gleichung sagt: Die Auslenkung ändert sich mit der Geschwindigkeit.
Die zweite ist das Newtonsche Gesetz. Beide Gleichungen sind von 1. Ordnung,
aber sie hängen voneinander ab. Für $\dot{x}$ brauchen wir $v$, für $\dot{v}$
brauchen wir $x$. Mehrere DGL, die wir gemeinsam lösen müssen, nennen wir ein
**System**. Die gesuchten Größen $x$ und $v$ zusammen beschreiben den
**Zustand** der Trommel. So gehen wir bei jeder DGL 2. Ordnung vor: Wir nehmen
die gesuchte Größe und ihre erste Ableitung als Zustand.

Jede der beiden DGL braucht einen Startwert. Wir brauchen also zwei
Anfangsbedingungen: Wo ist die Trommel am Anfang, und wie schnell ist sie?
Beim Loslassen ist sie $1\,\text{cm}$ ausgelenkt und steht still, also
$x(0) = 0.01\,\text{m}$ und $v(0) = 0$. Die Lage allein reicht nicht. Eine
Trommel, die gerade mit Schwung durch die Ruhelage fährt, und eine, die dort
ruht, sind an derselben Stelle. Was danach passiert, ist aber völlig
verschieden.

Wie in Kapitel 10.3 schreiben wir die rechte Seite als Funktion, mit der Zeit
`t` als erstem Argument. Neu ist der zweite Teil: Der Zustand kommt als Array
mit zwei Einträgen an. `zustand[0]` ist die Auslenkung, `zustand[1]` die
Geschwindigkeit. Die Funktion gibt die beiden Änderungen in derselben
Reihenfolge als Liste zurück.

```{code-cell} python
def schwingung(t, zustand):
    """Änderung des Zustands der Trommel zum Zeitpunkt t in s.

    zustand[0] ist die Auslenkung in m, zustand[1] die Geschwindigkeit in m/s.
    Rückgabe in derselben Reihenfolge: Geschwindigkeit, Beschleunigung.
    """
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]
    beschleunigung = -steifigkeit / masse * auslenkung
    return [geschwindigkeit, beschleunigung]
```

Wir prüfen die Funktion am Startzustand.

```{code-cell} python
# Änderung des Zustands beim Loslassen
print(schwingung(0, [0.01, 0.0]))
```

Beim Loslassen steht die Trommel still, die Auslenkung ändert sich also gerade
nicht. Die Federn beschleunigen sie aber mit $4\,\text{m/s}^2$. Das
Minuszeichen zeigt die Richtung: nach oben, zurück zur Ruhelage.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Die Trommel ruht in der Ruhelage. Ein Stoß gibt
   ihr eine Geschwindigkeit von $0.2\,\text{m/s}$ nach oben. Wie lauten die
   beiden Anfangsbedingungen als Liste?
2. Beantworten Sie ohne Code: Welche Einheiten haben die beiden Einträge, die
   `schwingung()` zurückgibt?
3. Sagen Sie voraus, was `schwingung(0, [-0.01, 0.0])` zurückgibt. Wo ist die
   Trommel, und in welche Richtung wird sie beschleunigt? Prüfen Sie Ihre
   Vorhersage mit `print()`.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Die Liste lautet `[0.0, -0.2]`. Die Auslenkung ist null, weil die Trommel
   in der Ruhelage startet. Die Geschwindigkeit ist negativ, weil wir nach
   unten positiv zählen und die Trommel sich nach oben bewegt.
2. Der erste Eintrag ist die Änderung der Auslenkung, also eine
   Geschwindigkeit in $\text{m/s}$. Der zweite ist die Änderung der
   Geschwindigkeit, also eine Beschleunigung in $\text{m/s}^2$.
3. Die Trommel ist $1\,\text{cm}$ über der Ruhelage und steht still. Die
   rückstellende Kraft zeigt jetzt nach unten. Wir erwarten also
   `[0.0, 4.0]`:

   ```python
   # Teilaufgabe 3: Trommel 1 cm über der Ruhelage
   print(schwingung(0, [-0.01, 0.0]))
   ```

   Die Ausgabe ist `[0.0, 4.0]`. Die Trommel wird mit $4\,\text{m/s}^2$ nach
   unten beschleunigt, wieder zur Ruhelage hin.
````

## Wie schnell schwingt die Trommel?

Der Aufruf von `solve_ivp()` sieht aus wie in Kapitel 10.3. Der einzige
Unterschied: Der Anfangswert ist eine Liste mit zwei Einträgen, zuerst die
Auslenkung, dann die Geschwindigkeit. Das ist dieselbe Reihenfolge wie in
`schwingung()`. Wir simulieren eine Sekunde und lassen mit `t_eval` jede
Millisekunde einen Wert ausgeben.

```{code-cell} python
# Eine Sekunde simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 1, 1001)
loesung = solve_ivp(schwingung, (0, 1), [0.01, 0.0], t_eval=zeitpunkte)

print('Rechnung erfolgreich:', loesung.success)
print('Form von loesung.y:', loesung.y.shape)
```

`loesung.y` hat jetzt zwei Zeilen, wie in Kapitel 10.3 angekündigt. Zeile 0
enthält die Auslenkung, Zeile 1 die Geschwindigkeit, jeweils für alle 1001
Zeitpunkte. Wir geben beiden Zeilen eigene Namen und rechnen die Auslenkung in
Zentimeter um.

```{code-cell} python
# Zeile 0: Auslenkung in cm, Zeile 1: Geschwindigkeit in m/s
auslenkung_cm = loesung.y[0] * 100
geschwindigkeit = loesung.y[1]

v_max = np.max(np.abs(geschwindigkeit))
print(f'Höchste Geschwindigkeit: {v_max:.2f} m/s')
```

Auslenkung und Geschwindigkeit haben verschiedene Einheiten. Wie in Kapitel
2.3 zeichnen wir sie deshalb in zwei Subplots untereinander.

```{code-cell} python
# Diagramm: Auslenkung und Geschwindigkeit über der Zeit
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(7, 6))

ax[0].plot(zeitpunkte, auslenkung_cm)
ax[0].set_ylabel('Auslenkung in cm')

ax[1].plot(zeitpunkte, geschwindigkeit, color='tab:orange')
ax[1].set_ylabel('Geschwindigkeit in m/s')

for einzelachse in ax:
    einzelachse.set_xlabel('Zeit in s')
    einzelachse.grid(True)

ax[0].set_title('Trommel ohne Stoßdämpfer')
plt.tight_layout()
plt.show()
```

Die Trommel schwingt gleichmäßig zwischen $1\,\text{cm}$ unter und
$1\,\text{cm}$ über der Ruhelage. Ohne Stoßdämpfer wird der Ausschlag nicht
kleiner. An den Umkehrpunkten ist die Geschwindigkeit null. Beim Durchgang
durch die Ruhelage ist sie mit $0.2\,\text{m/s}$ am größten.

*Wie lange dauert eine Schwingung?* Weil wir nach unten positiv zählen, ist
die Trommel an den Hochpunkten der oberen Kurve ganz unten. Zum dritten Mal
nach dem Start ist sie dort nach knapp $0.95\,\text{s}$. Eine Schwingung
dauert also etwa $0.95 / 3 \approx 0.32\,\text{s}$. Diese Zeit heißt
**Schwingungsdauer**. Für einen Schwinger aus Masse und Feder gibt es dafür
eine Formel.

```{admonition} Aus der Physik: Schwingungsdauer
:class: note
Eine Masse $m$ an einer Feder mit der Federsteifigkeit $k$ schwingt ohne
Dämpfung mit der Schwingungsdauer

$$T_0 = 2\pi\sqrt{\frac{m}{k}}.$$

Der Kehrwert $f_0 = 1/T_0$ gibt an, wie viele Schwingungen pro Sekunde es
sind. Er heißt **Eigenfrequenz** und hat die Einheit Hertz.
```

```{code-cell} python
# Schwingungsdauer in s und Eigenfrequenz in Hz nach der Formel
schwingungsdauer = 2 * np.pi * np.sqrt(masse / steifigkeit)
eigenfrequenz = 1 / schwingungsdauer

print(f'Schwingungsdauer: {schwingungsdauer:.3f} s')
print(f'Eigenfrequenz: {eigenfrequenz:.2f} Hz')
```

Die Formel liefert $0.314\,\text{s}$, das passt zu unserem abgelesenen Wert.
Die Trommel schwingt $3.18$ Mal pro Sekunde, also
$3.18 \cdot 60 \approx 191$ Mal pro Minute. Diese Zahl wird in Kapitel 11.3
wichtig, wenn sich die Trommel dreht.

```{admonition} Warum nicht das Euler-Verfahren?
:class: warning
Rechnen wir die Trommel mit dem Euler-Verfahren aus Kapitel 10.1 und einer
Schrittweite von $0.01\,\text{s}$, schwingt sie nach einer Sekunde nicht mehr
mit $1\,\text{cm}$, sondern mit $7.1\,\text{cm}$. Bei $0.001\,\text{s}$ sind es
immer noch $1.22\,\text{cm}$. Bei Schwingungen wächst der Ausschlag mit dem
Euler-Verfahren von Schritt zu Schritt. Für Schwingungen verwenden wir deshalb
`solve_ivp()`.
```

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Mit mehr nasser Wäsche schwingen $60\,\text{kg}$
   statt $50\,\text{kg}$. Schwingt die Trommel schneller oder langsamer?
   Schätzen Sie die neue Schwingungsdauer mit der Formel.
2. Prüfen Sie Ihre Antwort: Setzen Sie `masse = 60.0`, rechnen Sie mit
   `solve_ivp()` und zeichnen Sie die Auslenkung über der Zeit. Setzen Sie
   `masse` danach wieder auf `50.0`.
3. Beantworten Sie ohne Code: Wir drücken die Trommel $2\,\text{cm}$ statt
   $1\,\text{cm}$ nach unten. Ändert sich die Schwingungsdauer? Begründen Sie
   mit der DGL.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Die Trommel schwingt langsamer, weil die größere Masse träger ist. Die
   Masse steht in der Formel unter der Wurzel. Sie wächst um den Faktor
   $60/50 = 1.2$, die Schwingungsdauer also um $\sqrt{1.2} \approx 1.095$. Wir
   erwarten $0.314 \cdot 1.095 \approx 0.344\,\text{s}$.
2. `schwingung()` liest `masse` bei jedem Aufruf neu. Wir ändern also nur die
   Variable und rechnen noch einmal:

   ```python
   # Teilaufgabe 2: Trommel mit 60 kg
   masse = 60.0
   loesung_60 = solve_ivp(schwingung, (0, 1), [0.01, 0.0],
                          t_eval=zeitpunkte)

   fig, ax = plt.subplots(figsize=(7, 4))
   ax.plot(zeitpunkte, loesung_60.y[0] * 100)
   ax.set_xlabel('Zeit in s')
   ax.set_ylabel('Auslenkung in cm')
   ax.set_title('Trommel mit 60 kg')
   ax.grid(True)
   plt.show()

   # Masse wieder auf 50 kg zurücksetzen
   masse = 50.0
   ```

   Die Trommel ist nach $0.344$ und $0.688\,\text{s}$ wieder ganz unten, die
   Schätzung stimmt. Am Ende setzen wir `masse` zurück. Sonst rechnet
   `schwingung()` auch in den folgenden Zellen mit $60\,\text{kg}$.
3. Nein. Nach der DGL ist die Beschleunigung proportional zur Auslenkung. Bei
   doppelter Auslenkung ist auch die Beschleunigung doppelt so groß. Die
   Trommel legt den doppelten Weg also in derselben Zeit zurück. Deshalb
   kommt die Anfangsauslenkung in der Formel für $T_0$ nicht vor.
````

## Was zeigt ein Phasenporträt?

Bisher haben wir Auslenkung und Geschwindigkeit getrennt über der Zeit
gezeichnet. Zusammen beschreiben sie den Zustand der Trommel. Wir können sie
deshalb auch gegeneinander auftragen: die Auslenkung nach rechts, die
Geschwindigkeit nach oben. Jeder Punkt im Diagramm ist dann ein Zustand. Im
Lauf der Zeit wandert der Zustand durch das Diagramm und zeichnet dabei eine
Kurve. Dieses Diagramm heißt **Phasenporträt**. Die Zeit sehen wir darin nicht
mehr, dafür auf einen Blick alle Zustände, die die Trommel durchläuft. Den
Startzustand markieren wir mit einem Punkt.

```{code-cell} python
# Phasenporträt: Geschwindigkeit über der Auslenkung
fig, ax = plt.subplots(figsize=(6, 5))
ax.plot(auslenkung_cm, geschwindigkeit)
ax.plot(auslenkung_cm[0], geschwindigkeit[0], marker='o', color='red',
        label='Start')
ax.set_xlabel('Auslenkung in cm')
ax.set_ylabel('Geschwindigkeit in m/s')
ax.set_title('Phasenporträt der Trommel')
ax.legend()
ax.grid(True)
plt.show()
```

Die Kurve ist geschlossen. Mathematisch ist sie eine Ellipse, wegen der
Skalierung der Achsen sieht sie hier fast wie ein Kreis aus. Die Trommel startet
rechts bei $1\,\text{cm}$ mit der Geschwindigkeit null. Dann bewegt sie sich
nach oben, die Geschwindigkeit wird negativ, und der Zustand wandert nach links
unten. Nach einer Schwingungsdauer ist er wieder am Startpunkt. In einer
Sekunde läuft er gut dreimal um, und alle Umläufe liegen genau übereinander.

*Warum ist die Kurve geschlossen?* Ohne Stoßdämpfer geht keine Energie
verloren. In der Bewegung steckt die Energie $\frac{1}{2}m v^2$. Dazu kommt die
Energie der Lage. Die Feder ist schon in der Ruhelage gedehnt, und beim Heben
und Senken ändert sich auch die Lageenergie der Schwerkraft. Wie bei den
Kräften fällt das Gewicht heraus: Ab der Ruhelage gemessen stecken in Feder und
Schwerkraft zusammen $\frac{1}{2}k x^2$. Ganz außen steckt die ganze Energie in
der Lage, beim Durchgang durch die Ruhelage alles in der Bewegung. Die Summe
bleibt gleich. Das prüfen wir mit der Lösung.

```{code-cell} python
# Energie der Lage (Feder und Schwerkraft) und Bewegungsenergie in J
energie_lage = 0.5 * steifigkeit * loesung.y[0]**2
energie_bewegung = 0.5 * masse * loesung.y[1]**2
energie = energie_lage + energie_bewegung

print(f'Kleinste Gesamtenergie: {np.min(energie):.3f} J')
print(f'Größte Gesamtenergie: {np.max(energie):.3f} J')
```

Die Gesamtenergie bleibt bei $1\,\text{J}$. Sie schwankt nur in der dritten
Nachkommastelle, so genau rechnet `solve_ivp()`. Weil die Energie gleich
bleibt, kann der Zustand nur auf der Kurve wandern, auf der alle Zustände mit
$1\,\text{J}$ liegen. Jeder Zustand mit derselben Energie liegt auf derselben
Kurve. Eine Trommel mit mehr Energie läuft eine größere Kurve ab.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: An welchen Stellen des Phasenporträts ist die
   Trommel am schnellsten? Wo steht sie kurz still, und wo ist sie in diesem
   Moment?
2. Beantworten Sie ohne Code: Die Trommel startet in der Ruhelage mit
   $0.2\,\text{m/s}$ nach oben, also mit dem Zustand `[0.0, -0.2]`. Welche
   Kurve erwarten Sie im Phasenporträt? Wo liegt der Startpunkt?
3. Rechnen Sie mit diesem Start und zeichnen Sie beide Kurven in ein
   gemeinsames Phasenporträt.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Am schnellsten ist die Trommel am oberen und am unteren Rand der Ellipse,
   mit $0.2\,\text{m/s}$. Dort ist die Auslenkung null, die Trommel fährt also
   gerade durch die Ruhelage. Still steht sie am linken und am rechten Rand.
   Dort ist sie $1\,\text{cm}$ über oder unter der Ruhelage und kehrt um.
2. Am Start steckt die ganze Energie in der Bewegung:
   $\frac{1}{2} \cdot 50 \cdot 0.2^2 = 1\,\text{J}$. Das ist dieselbe Energie
   wie beim Loslassen aus $1\,\text{cm}$. Wir erwarten also dieselbe Ellipse.
   Der Startpunkt liegt an ihrem unteren Rand.
3. Wir rechnen mit dem neuen Start und zeichnen beide Kurven:

   ```python
   # Teilaufgabe 3: Start in der Ruhelage mit 0.2 m/s nach oben
   loesung_stoss = solve_ivp(schwingung, (0, 1), [0.0, -0.2],
                             t_eval=zeitpunkte)

   fig, ax = plt.subplots(figsize=(6, 5))
   ax.plot(auslenkung_cm, geschwindigkeit, label='losgelassen aus 1 cm')
   ax.plot(loesung_stoss.y[0] * 100, loesung_stoss.y[1], linestyle='--',
           label='Stoß in der Ruhelage')
   ax.set_xlabel('Auslenkung in cm')
   ax.set_ylabel('Geschwindigkeit in m/s')
   ax.set_title('Phasenporträt mit zwei Starts')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Die beiden Kurven liegen genau übereinander. Die Trommel durchläuft also
   dieselben Zustände, nur beginnt sie an einer anderen Stelle der Ellipse.
````

## Zusammenfassung und Ausblick

Die Trommel einer Waschmaschine folgt der DGL 2. Ordnung $m\ddot{x} = -k x$.
Wir schreiben sie als System von zwei DGL 1. Ordnung, indem wir die
Geschwindigkeit als zweite gesuchte Größe einführen. Auslenkung und
Geschwindigkeit bilden zusammen den Zustand, und jede der beiden braucht eine
Anfangsbedingung. `solve_ivp()` löst das System ohne weitere Änderungen. Die
rechte Seite gibt zwei Werte zurück, der Anfangswert ist eine Liste mit zwei
Einträgen, und `loesung.y` hat zwei Zeilen. Die Trommel schwingt mit der
Schwingungsdauer $T_0 = 2\pi\sqrt{m/k} = 0.314\,\text{s}$. Im Phasenporträt
zeichnen wir die Geschwindigkeit über der Auslenkung. Ohne Stoßdämpfer bleibt
die Energie erhalten, und die Kurve ist geschlossen.

In Kapitel 11.2 gehen Sie dieselben Schritte mit einem Lastenaufzug, dessen
Kabine beim Beladen an den Seilen nachschwingt. In Kapitel 11.3 bauen wir die
Stoßdämpfer wieder ein. Dann verliert die
Trommel bei jeder Schwingung Energie, und aus der geschlossenen Kurve im
Phasenporträt wird eine Spirale. Danach lassen wir die Trommel mit nasser
Wäsche rotieren und sehen, warum die Maschine bei rund 190 Umdrehungen pro
Minute am stärksten wackelt.
