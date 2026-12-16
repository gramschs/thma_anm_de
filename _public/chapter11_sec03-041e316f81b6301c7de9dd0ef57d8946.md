---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 11.3 Bei welcher Drehzahl wackelt die Waschmaschine am stärksten?

In Kapitel 11.1 haben wir die Trommel einer Waschmaschine ohne Stoßdämpfer
schwingen lassen. Sie schwang endlos weiter, immer mit $1\,\text{cm}$
Ausschlag. Auch die Kabine des Lastenaufzugs in Kapitel 11.2 kam nie zur Ruhe.
In einer echten Waschmaschine sitzen unter dem Bottich zwei Stoßdämpfer.
Drücken wir die Trommel bei offener Tür herunter und lassen los, ist sie nach
kurzer Zeit wieder ruhig. *Wie schnell bremsen die Stoßdämpfer die Trommel?*

Beim Schleudern kommt etwas Neues hinzu. Die nasse Wäsche verteilt sich nicht
gleichmäßig in der Trommel, oft klumpt ein Handtuch auf einer Seite zusammen.
Dieser Klumpen läuft mit der Trommel im Kreis und rüttelt dabei am Bottich.
Viele Maschinen rumpeln nur bei einer bestimmten Drehzahl, darüber und darunter
laufen sie ruhig. Die Abbildung zeigt die Waschmaschine mit Stoßdämpfern und
Wäscheklumpen.

```{figure} pics/chap11_waschmaschine_unwucht.svg
:alt: Schematische Frontansicht einer Waschmaschine. Im Gehäuse hängt der runde Bottich mit der Trommel an zwei Federn. Zwei Stoßdämpfer führen vom Bottich schräg zum Gehäuseboden. In der Trommel liegt links unten ein oranger Wäscheklumpen. Ein oranger Pfeil zeigt vom Klumpen nach außen und ist mit Fliehkraft beschriftet, ein gebogener Pfeil zeigt die Drehrichtung der Trommel. Ein oranger Doppelpfeil neben dem Bottich zeigt, dass er auf und ab schwingt.
:align: center
:label: fig_chap11_waschmaschine_unwucht

Waschmaschine mit Stoßdämpfern und einem Wäscheklumpen in der Trommel.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

In diesem Kapitel bauen wir zuerst die Stoßdämpfer in unsere DGL ein und
fragen, wie stark sie sein sollen. Danach lassen wir die Trommel mit dem
Wäscheklumpen rotieren und finden heraus, bei welcher Drehzahl sie am stärksten
wackelt.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können die Kraft eines Stoßdämpfers in die rechte Seite einer
  Schwingungs-DGL einbauen und die Spirale im Phasenporträt deuten.
* [ ] Sie können den **Dämpfungsgrad** berechnen und daran ablesen, ob ein
  System schwingt.
* [ ] Sie können eine Kraft, die sich mit der Zeit ändert, in die rechte Seite
  einbauen und mit **Resonanz** erklären, warum die Waschmaschine bei einer
  bestimmten Drehzahl am stärksten wackelt.
```

## Wie bremst der Stoßdämpfer die Trommel?

Im Stoßdämpfer gleitet ein Kolben in einem Zylinder. Steht der Kolben still,
bremst der Dämpfer nicht. Je schneller sich die Trommel bewegt, desto stärker
bremst er, und zwar immer gegen die Bewegung. Im einfachsten Modell ist die
Kraft des Dämpfers proportional zur Geschwindigkeit:

$$F_\text{D} = -c\,v.$$

Die Zahl $c$ heißt **Dämpfungskonstante**. Sie gibt an, wie viel Kraft pro
Meter pro Sekunde Geschwindigkeit der Dämpfer aufbringt. Das Minuszeichen zeigt,
dass die Kraft gegen die Bewegung wirkt. Beide Dämpfer unserer Waschmaschine
haben zusammen $c = 200\,\text{N}\,\text{s/m}$. In Kapitel 11.1 war die Trommel
höchstens $0.2\,\text{m/s}$ schnell. Bei dieser Geschwindigkeit bremst der
Dämpfer mit $200 \cdot 0.2 = 40\,\text{N}$.

Zur Federkraft aus Kapitel 11.1 kommt also die Kraft des Dämpfers hinzu. Nach
dem Newtonschen Gesetz gilt jetzt

$$m\,\ddot{x}(t) = -k\,x(t) - c\,\dot{x}(t).$$

Wie in Kapitel 11.1 nehmen wir die Auslenkung $x$ und die Geschwindigkeit
$v = \dot{x}$ als Zustand und erhalten das System

$$\dot{x}(t) = v(t), \qquad
\dot{v}(t) = \frac{-k\,x(t) - c\,v(t)}{m}.$$

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Schwingende Masse in kg und Federsteifigkeit beider Federn in N/m
masse = 50.0
steifigkeit = 20000.0

# Dämpfungskonstante beider Stoßdämpfer zusammen in N*s/m
daempfung = 200.0
```

Die rechte Seite ist `schwingung()` aus Kapitel 11.1 mit einer zusätzlichen
Kraft. Damit wir sehen, welche Kraft woher kommt, berechnen wir Federkraft und
Dämpferkraft einzeln und teilen ihre Summe durch die Masse.

```{code-cell} python
def schwingung_gedaempft(t, zustand):
    """Änderung des Zustands der Trommel mit Stoßdämpfern zum Zeitpunkt t in s.

    zustand[0] ist die Auslenkung in m, zustand[1] die Geschwindigkeit in m/s.
    Rückgabe in derselben Reihenfolge: Geschwindigkeit, Beschleunigung.
    """
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    # Kräfte in N, beide wirken zurück zur Ruhelage bzw. gegen die Bewegung
    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung * geschwindigkeit

    beschleunigung = (federkraft + daempferkraft) / masse
    return [geschwindigkeit, beschleunigung]
```

Wir prüfen die Funktion an zwei Zuständen: beim Loslassen und beim Durchgang
durch die Ruhelage mit $0.2\,\text{m/s}$ nach oben.

```{code-cell} python
# Beim Loslassen: 1 cm unter der Ruhelage, in Ruhe
print(schwingung_gedaempft(0, [0.01, 0.0]))

# In der Ruhelage mit 0.2 m/s nach oben
print(schwingung_gedaempft(0, [0.0, -0.2]))
```

Beim Loslassen steht die Trommel still. Der Dämpfer bremst dann nicht, und wir
erhalten dasselbe Ergebnis wie in Kapitel 11.1. In der Ruhelage ist es
umgekehrt. Die Feder zieht dort nicht, aber der Dämpfer bremst die Bewegung nach
oben mit $40\,\text{N}$. Die Beschleunigung von $0.8\,\text{m/s}^2$ ist positiv,
zeigt also nach unten, gegen die Bewegung.

Der Aufruf von `solve_ivp()` und das Diagramm sind dieselben wie in Kapitel
11.1. Wir simulieren wieder eine Sekunde und lassen jede Millisekunde einen Wert
ausgeben.

```{code-cell} python
# Eine Sekunde simulieren, Ausgabe jede Millisekunde
zeitpunkte = np.linspace(0, 1, 1001)
loesung = solve_ivp(schwingung_gedaempft, (0, 1), [0.01, 0.0],
                    t_eval=zeitpunkte)

# Zeile 0: Auslenkung in cm, Zeile 1: Geschwindigkeit in m/s
auslenkung_cm = loesung.y[0] * 100
geschwindigkeit = loesung.y[1]
```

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

ax[0].set_title('Trommel mit Stoßdämpfern')
plt.tight_layout()
plt.show()
```

Die Trommel schwingt noch, aber jeder Ausschlag ist kleiner als der vorherige.
Ganz unten ist sie zu Beginn bei $10\,\text{mm}$, nach $0.32\,\text{s}$ nur noch
bei $5.3\,\text{mm}$, dann bei $2.8$ und $1.5\,\text{mm}$. Der Ausschlag halbiert
sich also ungefähr mit jeder Schwingung. Die Schwingungsdauer hat sich dagegen
kaum verändert. Sie liegt wie in Kapitel 11.1 bei gut $0.31\,\text{s}$.

*Wie sieht das im Phasenporträt aus?* Wir zeichnen es wie in Kapitel 11.1.

```{code-cell} python
# Phasenporträt: Geschwindigkeit über der Auslenkung
fig, ax = plt.subplots(figsize=(6, 5))
ax.plot(auslenkung_cm, geschwindigkeit)
ax.plot(auslenkung_cm[0], geschwindigkeit[0], marker='o', color='red',
        label='Start')
ax.set_xlabel('Auslenkung in cm')
ax.set_ylabel('Geschwindigkeit in m/s')
ax.set_title('Phasenporträt der Trommel mit Stoßdämpfern')
ax.legend()
ax.grid(True)
plt.show()
```

Aus der geschlossenen Kurve ist eine **Spirale** geworden. Der Zustand startet
wieder rechts bei $1\,\text{cm}$ und läuft im selben Drehsinn wie in Kapitel
11.1 um, aber mit jeder Runde weiter innen. Der Grund ist die Energie. Der
Dämpfer wandelt bei jeder Bewegung einen Teil der Bewegungsenergie in Wärme um.
Die Trommel hat nach jeder Runde weniger Energie und kann die alte Kurve nicht
mehr erreichen. Die Spirale läuft auf den Ursprung zu. Dort ist die Auslenkung
null und die Geschwindigkeit null, die Trommel ruht in der Ruhelage.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Welche Einheit hat die Dämpfungskonstante $c$?
   Begründen Sie mit der Formel $F_\text{D} = -c\,v$.
2. Sagen Sie voraus, was `schwingung_gedaempft(0, [0.0, 0.2])` zurückgibt. In
   welche Richtung bewegt sich die Trommel, und in welche Richtung bremst der
   Dämpfer? Prüfen Sie Ihre Vorhersage mit `print()`.
3. Wir heben die Trommel $1\,\text{cm}$ an und lassen sie los, also mit dem
   Zustand `[-0.01, 0.0]`. Sagen Sie voraus, wo die Spirale beginnt und wo sie
   endet. Rechnen Sie dann mit diesem Start und zeichnen Sie beide Spiralen in
   ein gemeinsames Phasenporträt.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Die Kraft hat die Einheit $\text{N}$, die Geschwindigkeit $\text{m/s}$. Damit
   $c\,v$ eine Kraft ergibt, muss $c$ die Einheit $\text{N}/(\text{m/s}) =
   \text{N}\,\text{s/m}$ haben. Das ist die Kraft pro Meter pro Sekunde
   Geschwindigkeit.
2. Die Trommel ist in der Ruhelage und bewegt sich mit $0.2\,\text{m/s}$ nach
   unten. Die Feder zieht nicht, der Dämpfer bremst mit $40\,\text{N}$ nach
   oben. Wir erwarten also `[0.2, -0.8]`:

   ```python
   # Teilaufgabe 2: Durchgang durch die Ruhelage nach unten
   print(schwingung_gedaempft(0, [0.0, 0.2]))
   ```

   Die Ausgabe ist `[0.2, -0.8]`. Das ist das Gegenstück zum Test im Text. Die
   Beschleunigung zeigt nach oben, wieder gegen die Bewegung.
3. Die Spirale beginnt links bei $-1\,\text{cm}$ und endet wie die erste im
   Ursprung, denn auch angehoben kommt die Trommel in der Ruhelage zur Ruhe.

   ```python
   # Teilaufgabe 3: Start 1 cm über der Ruhelage
   loesung_oben = solve_ivp(schwingung_gedaempft, (0, 1), [-0.01, 0.0],
                            t_eval=zeitpunkte)

   fig, ax = plt.subplots(figsize=(6, 5))
   ax.plot(auslenkung_cm, geschwindigkeit, label='1 cm heruntergedrückt')
   ax.plot(loesung_oben.y[0] * 100, loesung_oben.y[1], linestyle='--',
           label='1 cm angehoben')
   ax.set_xlabel('Auslenkung in cm')
   ax.set_ylabel('Geschwindigkeit in m/s')
   ax.set_title('Phasenporträt mit zwei Starts')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Die zweite Spirale ist das Spiegelbild der ersten am Ursprung. Wo die erste
   Trommel unten ist, ist die zweite oben. Beide laufen in den Ursprung.
````

## Wie stark soll der Dämpfer sein?

Nach knapp einer Sekunde schwingt die Trommel noch immer mit $1.5\,\text{mm}$.
*Würde ein stärkerer Dämpfer sie schneller beruhigen?* Bis zu einer gewissen
Grenze ja. Ein sehr harter Dämpfer bremst aber jede Bewegung so stark, dass die
Trommel nur noch langsam in die Ruhelage zurückkriecht, wie ein Löffel durch
Honig. Dazwischen liegt eine Grenze. Mit schwächeren Dämpfern schwingt die
Trommel über die Ruhelage hinaus, mit stärkeren kriecht sie zurück. Wo diese
Grenze liegt, sagt eine Kennzahl aus der Physik.

```{admonition} Aus der Physik: Dämpfungsgrad
:class: note
Für eine Masse $m$ an einer Feder mit der Steifigkeit $k$ heißt

$$c_\text{krit} = 2\sqrt{k\,m}$$

die **kritische Dämpfung**. Teilen wir die Dämpfungskonstante $c$ durch diesen
Wert, erhalten wir den **Dämpfungsgrad** $D = c / c_\text{krit}$. Er hat keine
Einheit und entscheidet, wie sich das System bewegt, wenn wir es auslenken und
loslassen:

* $0 < D < 1$: Das System schwingt, der Ausschlag nimmt ab (**Schwingfall**).
* $D = 1$: Das System kehrt am schnellsten in die Ruhelage zurück, ohne darüber
  hinauszuschwingen (**aperiodischer Grenzfall**, aperiodisch heißt ohne
  Periode).
* $D > 1$: Das System kriecht langsamer zurück, ohne zu schwingen
  (**Kriechfall**).
```

Wir berechnen die kritische Dämpfung und den Dämpfungsgrad unserer Trommel.

```{code-cell} python
# Kritische Dämpfung in N*s/m und Dämpfungsgrad der Trommel
daempfung_kritisch = 2 * np.sqrt(steifigkeit * masse)
daempfungsgrad = daempfung / daempfung_kritisch

print(f'Kritische Dämpfung: {daempfung_kritisch:.0f} N*s/m')
print(f'Dämpfungsgrad: {daempfungsgrad:.2f}')
```

Unsere Dämpfer haben den Dämpfungsgrad $D = 0.1$. Das ist der Schwingfall,
passend zum Diagramm aus dem letzten Abschnitt. Für den aperiodischen Grenzfall
bräuchten wir zehnmal so starke Dämpfer mit $c = 2000\,\text{N}\,\text{s/m}$.

Um beide Fälle zu vergleichen, schreiben wir wie in Kapitel 10.2 eine zweite
Funktion mit eigenem Namen. `solve_ivp()` kann der rechten Seite zwar auch
zusätzliche Parameter wie die Dämpfung übergeben. Für den Einstieg bleiben
wir aber bei getrennten Funktionen. Die Variable `daempfung` überschreiben
wir nicht. `schwingung_gedaempft()` liest
sie bei jedem Aufruf neu und würde sonst unbemerkt mit dem harten Dämpfer
rechnen.

```{code-cell} python
def schwingung_grenzfall(t, zustand):
    """Änderung des Zustands der Trommel mit kritischer Dämpfung (D = 1)."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung_kritisch * geschwindigkeit

    beschleunigung = (federkraft + daempferkraft) / masse
    return [geschwindigkeit, beschleunigung]
```

```{code-cell} python
# Grenzfall mit demselben Start und denselben Zeitpunkten
loesung_grenzfall = solve_ivp(schwingung_grenzfall, (0, 1), [0.01, 0.0],
                              t_eval=zeitpunkte)
auslenkung_grenzfall_cm = loesung_grenzfall.y[0] * 100
```

Wir zeichnen beide Auslenkungen in ein Diagramm. Zwei gestrichelte Linien
markieren einen Ausschlag von $1\,\text{mm}$ nach oben und nach unten. Wir
sagen, die Trommel ist ruhig, wenn sie zwischen diesen Linien bleibt.

```{code-cell} python
# Diagramm: Auslenkung mit D = 0.1 und D = 1
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(zeitpunkte, auslenkung_cm, label='D = 0.1')
ax.plot(zeitpunkte, auslenkung_grenzfall_cm, label='D = 1')
ax.axhline(0.1, color='gray', linestyle='--', label='± 1 mm')
ax.axhline(-0.1, color='gray', linestyle='--')
ax.set_xlabel('Zeit in s')
ax.set_ylabel('Auslenkung in cm')
ax.set_title('Trommel mit schwachen und mit kritischen Dämpfern')
ax.legend()
ax.grid(True)
plt.show()
```

Mit $D = 1$ schwingt die Trommel nicht mehr über die Ruhelage hinaus. Sie
fällt in einem Zug zurück und ist schon nach etwa $0.2\,\text{s}$ ruhig. Mit
$D = 0.1$ ist sie nach einer Sekunde noch immer nicht ganz ruhig. Am
schnellsten ruhig wäre die Trommel übrigens mit etwas schwächeren Dämpfern,
etwa mit $D = 0.7$. Sie schwingt dann ein wenig über die Ruhelage hinaus,
bleibt dabei aber unter $1\,\text{mm}$ und ist nach $0.13\,\text{s}$ ruhig.

*Warum baut dann kein Hersteller kritische Dämpfer ein?* Der Dämpfer stützt
sich am Gehäuse ab. Jede Kraft, mit der er die Trommel bremst, drückt er auch
auf das Gehäuse und damit auf den Boden. Beim Schleudern bewegt sich die
Trommel nur wenig, aber sehr schnell hin und her. Ein harter Dämpfer würde die
Maschine dann kräftig rütteln. Waschmaschinen haben deshalb Dämpfer deutlich
unter $D = 1$, als Kompromiss zwischen schnellem Beruhigen und ruhigem
Schleudern.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Ein Hersteller baut Dämpfer mit
   $c = 1000\,\text{N}\,\text{s/m}$ ein. Wie groß ist der Dämpfungsgrad? Welcher
   der drei Fälle liegt vor?
2. Beantworten Sie ohne Code: Wie sieht das Phasenporträt der Trommel mit
   $D = 1$ aus? Läuft die Kurve um den Ursprung herum?
3. Zeichnen Sie die Phasenporträts für $D = 0.1$ und $D = 1$ in ein
   gemeinsames Diagramm und prüfen Sie Ihre Vorhersage.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Der Dämpfungsgrad ist $D = 1000 / 2000 = 0.5$. Das ist kleiner als eins,
   also der Schwingfall. Die Trommel schwingt noch über die Ruhelage hinaus,
   aber deutlich weniger als mit $D = 0.1$.
2. Die Auslenkung bleibt immer positiv, die Trommel kommt also nie auf die
   andere Seite der Ruhelage. Die Geschwindigkeit ist negativ, solange die
   Trommel nach oben fährt, und geht am Ende gegen null. Die Kurve beginnt
   rechts bei $1\,\text{cm}$, taucht nach unten ab und läuft dann direkt in den
   Ursprung, ohne ihn zu umrunden.
3. Wir zeichnen beide Lösungen:

   ```python
   # Teilaufgabe 3: Phasenporträts für D = 0.1 und D = 1
   fig, ax = plt.subplots(figsize=(6, 5))
   ax.plot(auslenkung_cm, geschwindigkeit, label='D = 0.1')
   ax.plot(auslenkung_grenzfall_cm, loesung_grenzfall.y[1], label='D = 1')
   ax.set_xlabel('Auslenkung in cm')
   ax.set_ylabel('Geschwindigkeit in m/s')
   ax.set_title('Phasenporträt für zwei Dämpfer')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Die Kurve für $D = 1$ bleibt rechts vom Ursprung und läuft ohne Umlauf
   hinein. Die Trommel ist höchstens etwa $0.07\,\text{m/s}$ schnell, weil der
   harte Dämpfer sie von Anfang an stark bremst.
````

## Warum wackelt die Maschine bei 191 Umdrehungen pro Minute?

Jetzt lassen wir die Trommel rotieren, mit den Dämpfern aus dem ersten
Abschnitt. Ein Wäscheklumpen mit der Masse $m_\text{W} = 0.5\,\text{kg}$ liegt
am Rand der Trommel, im Abstand $r = 0.25\,\text{m}$ von ihrer Achse. Er läuft
mit der Trommel im Kreis und zieht dabei nach außen an ihr.

```{admonition} Aus der Physik: Kraft einer Unwucht
:class: note
Dreht sich die Trommel mit $n$ Umdrehungen pro Minute, läuft der Klumpen mit
der **Kreisfrequenz** $\Omega = 2\pi\,n/60$ im Kreis. $\Omega$ ist der
Drehwinkel pro Sekunde im Bogenmaß. Der Klumpen zieht mit der **Fliehkraft**
$m_\text{W}\,r\,\Omega^2$ nach außen. Die Fliehkraft dreht sich mit dem
Klumpen, mal zeigt sie nach unten, mal nach oben, mal zur Seite. Beginnt der
Klumpen auf halber Höhe, ist ihr senkrechter Anteil
$m_\text{W}\,r\,\Omega^2 \sin(\Omega t)$.
```

Wie bisher betrachten wir nur die Bewegung nach oben und unten. Die DGL lautet
damit

$$m\,\ddot{x}(t) = -k\,x(t) - c\,\dot{x}(t)
+ m_\text{W}\,r\,\Omega^2 \sin(\Omega t).$$

Neu ist, dass die Zeit $t$ selbst in der rechten Seite steht. Das kennen wir
von `verlustleistung(t)` aus Kapitel 10.3. Weil `solve_ivp()` die Zeit immer als
erstes Argument übergibt, müssen wir dafür nichts ändern.

Wir beginnen mit $191$ Umdrehungen pro Minute, der Zahl aus Kapitel 11.1.

```{code-cell} python
# Masse des Wäscheklumpens in kg und sein Abstand zur Trommelachse in m
masse_klumpen = 0.5
radius = 0.25

# Drehzahl in U/min und Kreisfrequenz in rad/s
drehzahl = 191.0
kreisfrequenz = 2 * np.pi * drehzahl / 60

# Fliehkraft des Klumpens in N
fliehkraft = masse_klumpen * radius * kreisfrequenz**2
print(f'Fliehkraft bei {drehzahl:.0f} U/min: {fliehkraft:.1f} N')
```

Die Fliehkraft beträgt $50\,\text{N}$. In der rechten Seite kommt zu Federkraft
und Dämpferkraft die Kraft der Unwucht hinzu.

```{code-cell} python
def schwingung_unwucht(t, zustand):
    """Änderung des Zustands der Trommel mit Wäscheklumpen bei 191 U/min."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    # Senkrechter Anteil der Fliehkraft, ändert sich mit der Zeit t
    unwuchtkraft = fliehkraft * np.sin(kreisfrequenz * t)

    beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
    return [geschwindigkeit, beschleunigung]
```

Zum Vergleich nehmen wir eine Drehzahl deutlich über $191$, zum Beispiel
$400$ Umdrehungen pro Minute. Wie im letzten Abschnitt bekommt sie eigene
Variablen und eine eigene Funktion.

```{code-cell} python
# Kreisfrequenz in rad/s und Fliehkraft in N bei 400 U/min
kreisfrequenz_400 = 2 * np.pi * 400 / 60
fliehkraft_400 = masse_klumpen * radius * kreisfrequenz_400**2
print(f'Fliehkraft bei 400 U/min: {fliehkraft_400:.1f} N')

def schwingung_unwucht_400(t, zustand):
    """Änderung des Zustands der Trommel mit Wäscheklumpen bei 400 U/min."""
    auslenkung = zustand[0]
    geschwindigkeit = zustand[1]

    federkraft = -steifigkeit * auslenkung
    daempferkraft = -daempfung * geschwindigkeit
    unwuchtkraft = fliehkraft_400 * np.sin(kreisfrequenz_400 * t)

    beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
    return [geschwindigkeit, beschleunigung]
```

Die Trommel ruht am Anfang in der Ruhelage, der Start ist also `[0.0, 0.0]`.
Wir nehmen vereinfacht an, dass sie sofort mit voller Drehzahl läuft, und
simulieren fünf Sekunden.

```{code-cell} python
# Fünf Sekunden simulieren, Ausgabe jede Millisekunde
zeitpunkte_lang = np.linspace(0, 5, 5001)
loesung_191 = solve_ivp(schwingung_unwucht, (0, 5), [0.0, 0.0],
                        t_eval=zeitpunkte_lang)
loesung_400 = solve_ivp(schwingung_unwucht_400, (0, 5), [0.0, 0.0],
                        t_eval=zeitpunkte_lang)
```

Wir zeichnen die Auslenkung für beide Drehzahlen in zwei Subplots untereinander.
Mit `set_ylim()` aus Kapitel 2.3 geben wir beiden dieselbe Skala, damit wir die
Ausschläge direkt vergleichen können.

```{code-cell} python
# Diagramm: Auslenkung bei 191 und bei 400 U/min in mm
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(7, 6))

ax[0].plot(zeitpunkte_lang, loesung_191.y[0] * 1000)
ax[0].set_title('191 U/min')

ax[1].plot(zeitpunkte_lang, loesung_400.y[0] * 1000, color='tab:orange')
ax[1].set_title('400 U/min')

for einzelachse in ax:
    einzelachse.set_xlabel('Zeit in s')
    einzelachse.set_ylabel('Auslenkung in mm')
    einzelachse.set_ylim(-15, 15)
    einzelachse.grid(True)

plt.tight_layout()
plt.show()
```

Bei $191$ Umdrehungen pro Minute schaukelt sich die Trommel auf, bis sie nach
etwa drei Sekunden mit $12.5\,\text{mm}$ schwingt. Bei $400$ Umdrehungen pro
Minute ist die Fliehkraft mit $219\,\text{N}$ mehr als viermal so groß, und doch
bleibt der Ausschlag bei $3.2\,\text{mm}$. Dass er am Anfang größer ist, liegt
am plötzlichen Start. Er stößt die Trommel an, und sie schwingt zusätzlich mit
ihrer eigenen Frequenz. Diesen Anteil bauen die Dämpfer in zwei bis drei
Sekunden ab.

*Warum wackelt die Trommel gerade bei 191 Umdrehungen pro Minute so stark?* In
Kapitel 11.1 haben wir gesehen, dass die Trommel von selbst $3.18$ Mal pro
Sekunde schwingt, also $191$ Mal pro Minute. Bei dieser Drehzahl kommt der
Klumpen nach jeder Schwingung genau im richtigen Moment wieder unten an und
schiebt die Trommel weiter, wie beim Anschubsen einer Schaukel. Der Ausschlag
wächst, bis die Dämpfer bei jeder Schwingung so viel Energie in Wärme umwandeln,
wie die Unwucht nachliefert. Trifft eine äußere Anregung die Eigenfrequenz eines
Systems, sprechen wir von **Resonanz**.

Bei $400$ Umdrehungen pro Minute wechselt die Kraft dagegen so schnell die
Richtung, dass die träge Trommel nicht hinterherkommt. Beim Schleudern mit
$1400$ Umdrehungen pro Minute schwingt sie nur noch mit etwa $2.6\,\text{mm}$,
obwohl die Fliehkraft dann über $2600\,\text{N}$ beträgt. Damit erklärt sich
das Rumpeln vom Anfang. Auf dem Weg zur Schleuderdrehzahl muss jede Maschine
durch die Resonanz bei $191$ Umdrehungen pro Minute.

```{admonition} Mini-Übung (✩)
:class: tip
1. Rechnen Sie ohne Code die Fliehkraft bei $400$ Umdrehungen pro Minute nach.
2. Beantworten Sie ohne Code: Mit mehr nasser Wäsche schwingen $60\,\text{kg}$
   statt $50\,\text{kg}$. Liegt die Drehzahl, bei der die Maschine am stärksten
   wackelt, über oder unter $191$ Umdrehungen pro Minute? Schätzen Sie sie mit
   der Formel für die Schwingungsdauer aus Kapitel 11.1.
3. Schreiben Sie eine Funktion `schwingung_unwucht_150()` für $150$ Umdrehungen
   pro Minute und zeichnen Sie die Auslenkung über fünf Sekunden. Lesen Sie den
   Ausschlag nach dem Einschwingen ab. Wie passt er zu den Ergebnissen bei
   $191$ und $400$ Umdrehungen pro Minute?
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Die Kreisfrequenz ist $\Omega = 2\pi \cdot 400 / 60 \approx
   41.9\,\text{rad/s}$. Die Fliehkraft ist
   $0.5 \cdot 0.25 \cdot 41.9^2 \approx 219\,\text{N}$, wie im Text ausgegeben.
2. Mehr Masse schwingt langsamer, die Eigenfrequenz sinkt. Die Schwingungsdauer
   ist $T_0 = 2\pi\sqrt{60/20000} \approx 0.344\,\text{s}$. Das sind
   $1/0.344 \approx 2.91$ Schwingungen pro Sekunde oder rund $174$ pro Minute.
   Die Maschine wackelt also bei etwa $174$ Umdrehungen pro Minute am stärksten.
3. Wir gehen vor wie bei $400$ Umdrehungen pro Minute:

   ```python
   # Teilaufgabe 3: Kreisfrequenz in rad/s und Fliehkraft in N bei 150 U/min
   kreisfrequenz_150 = 2 * np.pi * 150 / 60
   fliehkraft_150 = masse_klumpen * radius * kreisfrequenz_150**2

   def schwingung_unwucht_150(t, zustand):
       """Änderung des Zustands der Trommel mit Wäscheklumpen bei 150 U/min."""
       auslenkung = zustand[0]
       geschwindigkeit = zustand[1]

       federkraft = -steifigkeit * auslenkung
       daempferkraft = -daempfung * geschwindigkeit
       unwuchtkraft = fliehkraft_150 * np.sin(kreisfrequenz_150 * t)

       beschleunigung = (federkraft + daempferkraft + unwuchtkraft) / masse
       return [geschwindigkeit, beschleunigung]

   loesung_150 = solve_ivp(schwingung_unwucht_150, (0, 5), [0.0, 0.0],
                           t_eval=zeitpunkte_lang)

   fig, ax = plt.subplots(figsize=(7, 4))
   ax.plot(zeitpunkte_lang, loesung_150.y[0] * 1000)
   ax.set_xlabel('Zeit in s')
   ax.set_ylabel('Auslenkung in mm')
   ax.set_title('150 U/min')
   ax.set_ylim(-15, 15)
   ax.grid(True)
   plt.show()
   ```

   Nach dem Einschwingen schwingt die Trommel mit etwa $3.7\,\text{mm}$. Das
   ist deutlich weniger als die $12.5\,\text{mm}$ bei $191$ Umdrehungen pro
   Minute, obwohl die Drehzahl nur gut 20 Prozent darunter liegt. Der Ausschlag
   ist also nur in der Nähe der Eigenfrequenz groß und fällt zu beiden Seiten
   schnell ab.
````

## Zusammenfassung und Ausblick

Ein Stoßdämpfer bremst mit der Kraft $-c\,v$, also umso stärker, je schneller
sich die Trommel bewegt. In der rechten Seite kommt diese Kraft einfach zur
Federkraft hinzu. Der Dämpfer wandelt Bewegungsenergie in Wärme um. Der
Ausschlag nimmt deshalb ab, und im Phasenporträt wird aus der geschlossenen
Kurve eine Spirale, die auf den Ursprung zuläuft. Der Dämpfungsgrad
$D = c / (2\sqrt{k\,m})$ zeigt, ob das System schwingt. Für $D < 1$ schwingt
es, bei $D = 1$ kommt es am schnellsten ohne Überschwingen zur Ruhe, für
$D > 1$ kriecht es zurück. Eine rotierende Unwucht bringt eine Kraft in die
rechte Seite, die sich mit der Zeit ändert. Trifft ihre Frequenz die
Eigenfrequenz, wächst der Ausschlag stark an. Das ist Resonanz. Bei unserer
Trommel liegt sie bei $191$ Umdrehungen pro Minute.

Ob eine Maschine im Betrieb ruhig läuft, hängt also davon ab, wo ihre Resonanz
liegt. Das gilt für jede Maschine mit einem rotierenden Teil, die auf Federn
steht. In Kapitel 11.4 wählen Sie die Federn für einen Ventilator auf dem
Hallendach und prüfen, ob er im Betrieb und beim Anlauf ruhig genug läuft.
