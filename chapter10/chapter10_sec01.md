---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.1 Ladezustand vorausberechnen

In Kapitel 9.2 hat die Familie aus dem Protokoll der Schnellladesäule
berechnet, wann ihr E-Auto 80 Prozent erreicht hat. Das Protokoll gab es aber
erst nach dem Laden. Auf der nächsten Fahrt soll das Navigationssystem schon
vor der Ankunft anzeigen, wie lange das Laden bis 80 Prozent dauert. Ein
Protokoll gibt es dann noch nicht. Das Navigationssystem kennt nur die
Ladekurve des Autos: Bei welchem Ladezustand lädt der Akku mit welcher
Leistung? *Wie berechnen wir daraus, wie sich der Ladezustand mit der Zeit
entwickelt?*

In Kapitel 9 haben wir eine bekannte Leistung über der Zeit integriert. Jetzt
hängt die Leistung vom Ladezustand ab, und genau den suchen wir. Daraus
entsteht eine Differentialgleichung. In diesem Kapitel lösen wir sie mit dem
einfachsten Verfahren, dem Euler-Verfahren. Die Idee dazu stand schon in der
Abschlussfrage von Kapitel 9.2.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können aus einer Änderungsregel eine **gewöhnliche
  Differentialgleichung 1. Ordnung** mit **Anfangsbedingung** aufstellen.
* [ ] Sie können erklären, warum wir die Ladeleistung nicht wie in Kapitel 9
  über der Zeit integrieren können.
* [ ] Sie können das **Euler-Verfahren** aus dem Vorwärtsdifferenzenquotienten
  herleiten und als Funktion `euler()` programmieren.
* [ ] Sie können begründen, warum das Euler-Verfahren beim Laden einen zu
  hohen Ladezustand liefert.
* [ ] Sie können die Fehlerordnung 1 des Euler-Verfahrens im doppelt
  logarithmischen Diagramm ablesen.
```

## Wie schnell steigt der Ladezustand?

Das E-Auto ist dasselbe wie in Kapitel 9. Sein Akku speichert
$75\,\text{kWh}$, und es kommt mit 10 Prozent Ladezustand an der Säule an. Die
Ladeelektronik regelt die Leistung nach dem Ladezustand $L$ in Prozent:

* Bis 50 Prozent lädt der Akku mit der vollen Leistung von $150\,\text{kW}$.
* Ab 50 Prozent drosselt die Ladeelektronik die Leistung auf
  $P = 150\,\text{kW} \cdot e^{-(L - 50)/30}$.

Nach genau dieser Regel hat die Säule auch in Kapitel 9 geladen. Bei 80
Prozent liefert die Formel zum Beispiel
$150\,\text{kW} \cdot e^{-1} = 55.2\,\text{kW}$. Wir schreiben die Regel als
Python-Funktion. Ladeverluste vernachlässigen wir wie in Kapitel 9.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# Kapazität des Akkus in kWh
kapazitaet = 75.0

def ladeleistung(ladezustand):
    """Ladeleistung in kW beim Ladezustand in Prozent."""
    if ladezustand < 50:
        return 150.0
    else:
        return 150.0 * np.exp(-(ladezustand - 50) / 30)
```

Aus der Leistung folgt, wie schnell der Ladezustand steigt. In einer Minute
nimmt der Akku bei $150\,\text{kW}$ die Energie
$150\,\text{kW} \cdot 1/60\,\text{h} = 2.5\,\text{kWh}$ auf. Das sind 3.33
Prozent von
$75\,\text{kWh}$. Der Ladezustand steigt also um 3.33 Prozentpunkte pro
Minute. Diese Größe nennen wir **Laderate**. Allgemein teilen wir die Leistung
durch die Kapazität, multiplizieren mit 100 für Prozent und teilen durch 60
für Minuten.

```{code-cell} python
def laderate(ladezustand):
    """Laderate in Prozentpunkten pro Minute beim Ladezustand in Prozent."""
    return ladeleistung(ladezustand) / kapazitaet * 100 / 60

# Laderate bei einigen Ladezuständen
for ladezustand in [10, 50, 80, 95]:
    rate = laderate(ladezustand)
    print(f'{ladezustand} Prozent: {rate:.2f} Prozentpunkte pro Minute')
```

Bis 50 Prozent steigt der Ladezustand um 3.33 Prozentpunkte pro Minute, bei
80 Prozent nur noch um 1.23 und bei 95 Prozent um 0.74. Je voller der Akku,
desto langsamer lädt er.

Die Laderate ist die Ableitung des Ladezustands nach der Zeit. Damit können
wir die Ladekurve als Gleichung schreiben. Mit $r(L)$ für die Laderate gilt

$$\dot{L}(t) = r\bigl(L(t)\bigr), \qquad L(0) = 10.$$

Gesucht ist die Funktion $L(t)$. Die Gleichung verknüpft diese unbekannte
Funktion mit ihrer Ableitung. Eine solche Gleichung heißt **gewöhnliche
Differentialgleichung**, kurz DGL. Weil nur die erste Ableitung vorkommt, ist
sie eine DGL **1. Ordnung**. Die DGL allein legt die Lösung noch nicht fest.
Sie gilt genauso für ein Auto, das mit 30 Prozent ankommt. Erst der Wert zu
Beginn macht die Lösung eindeutig. Er heißt **Anfangsbedingung**.

*Warum integrieren wir die Leistung nicht einfach wie in Kapitel 9?* Für das
Integral bräuchten wir die Leistung als Funktion der Zeit. Die Leistung hängt
aber vom Ladezustand ab, und der Ladezustand zu einem späteren Zeitpunkt ist
gerade das, was wir suchen. In Kapitel 9 stand die Leistung im Protokoll.
Jetzt müssen wir sie unterwegs selbst ausrechnen.

Für die Ladedauer allein gibt es allerdings einen Umweg. Bei 3.33
Prozentpunkten pro Minute dauert ein Prozentpunkt $0.3\,\text{min}$,
allgemein $1/r(L)$ Minuten. Addieren wir diese Dauern von 10 bis 80 Prozent
auf, erhalten wir die Ladedauer. Das ist ein Integral wie in Kapitel 9, nur
über den Ladezustand statt über die Zeit. Der Umweg klappt, weil die rechte
Seite der DGL nur vom Ladezustand abhängt und nicht von der Uhrzeit. Solche
DGL heißen **autonom**. Echte Ladeelektronik regelt die Leistung aber auch
nach der Temperatur des Akkus, und die ändert sich beim Laden. Dann suchen wir
zwei Größen, und der Umweg versagt. Das Euler-Verfahren kommt auch damit
zurecht. Wir lernen es hier am einfachen Fall kennen, weil wir das Ergebnis
noch nachprüfen können.

```{admonition} Mini-Übung (✩)
:class: tip
1. Berechnen Sie mit `laderate()` die Laderate bei 60 und bei 90 Prozent.
2. Beantworten Sie ohne Code: Wie viele Minuten dauert das Laden von 10 auf 50
   Prozent?
3. Beantworten Sie ohne Code: Schätzen Sie die Ladedauer von 50 auf 80 Prozent
   einmal mit der Laderate bei 50 Prozent und einmal mit der Laderate bei 80
   Prozent. Welche Schätzung ist zu kurz, welche zu lang? Begründen Sie in
   einem Satz.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Wir rufen die Funktion mit beiden Ladezuständen auf:

   ```python
   # Teilaufgabe 1: Laderate bei 60 und 90 Prozent
   rate_60 = laderate(60)
   rate_90 = laderate(90)
   print(f'60 Prozent: {rate_60:.2f} Prozentpunkte pro Minute')
   print(f'90 Prozent: {rate_90:.2f} Prozentpunkte pro Minute')
   ```

   Bei 60 Prozent steigt der Ladezustand um 2.39 Prozentpunkte pro Minute,
   bei 90 Prozent nur noch um 0.88.
2. Bis 50 Prozent ist die Laderate konstant 3.33 Prozentpunkte pro Minute. Für
   40 Prozentpunkte braucht der Akku $40 / 3.33 \approx 12\,\text{min}$.
3. Mit der Laderate bei 50 Prozent ergibt sich
   $30 / 3.33 \approx 9\,\text{min}$, mit der Laderate bei 80 Prozent
   $30 / 1.23 \approx 24.4\,\text{min}$. Die erste
   Schätzung ist zu kurz, die zweite zu lang, denn die Laderate sinkt während
   des Ladens von 3.33 auf 1.23 Prozentpunkte pro Minute. Die tatsächliche
   Ladedauer liegt dazwischen. Beide Schätzungen sind der Umweg über die
   Dauer pro Prozentpunkt mit nur einem Rechteck, als Linkssumme und als
   Rechtssumme wie in Kapitel 9.1.
````

## Wie rechnen wir Schritt für Schritt?

Zu Beginn kennen wir den Ladezustand: 10 Prozent. Damit kennen wir auch die
Laderate. Nehmen wir an, dass sie eine kurze Zeit $\Delta t$ lang gleich
bleibt, können wir den Ladezustand nach dieser Zeit berechnen. Daraus folgt
die neue Laderate, daraus der nächste Ladezustand, und so weiter.

Formal steckt dahinter der Vorwärtsdifferenzenquotient aus Kapitel 7.1. Mit
den Zeitpunkten $t_k = k\,\Delta t$ und den Ladezuständen $L_k$ ersetzen wir
die Ableitung durch

$$\frac{L_{k+1} - L_k}{\Delta t} \approx r(L_k).$$

Lösen wir nach $L_{k+1}$ auf, erhalten wir eine Rechenvorschrift für den
nächsten Ladezustand:

$$L_{k+1} = L_k + \Delta t \cdot r(L_k).$$

Dieses Verfahren heißt **explizites Euler-Verfahren**, nach dem Mathematiker
Leonhard Euler. Explizit bedeutet, dass auf der rechten Seite nur bekannte
Werte stehen. Bei impliziten Verfahren steht dort auch der gesuchte neue Wert.
Jeder Schritt entspricht einem Rechteck der Linkssumme aus Kapitel 9.1: Die
Laderate am Anfang des Schritts gilt für den ganzen Schritt.

Den ersten Schritt rechnen wir mit $\Delta t = 5\,\text{min}$ von Hand. Die
Laderate von 3.33 Prozentpunkten pro Minute ist gerundet, genau sind es
$10/3$:

$$L_1 = 10 + 5 \cdot \frac{10}{3} \approx 26.67.$$

Nach $5\,\text{min}$ hat der Akku also 26.67 Prozent. Für die weiteren Schritte
legen wir wie in Kapitel 9.1 die Zeitpunkte und ein Array für die
Ladezustände an. Die Anzahl der Schritte ist die Ladedauer geteilt durch die
Schrittweite. `round()` macht daraus eine ganze Zahl. Damit die Rechnung
wirklich nach $45\,\text{min}$ endet, muss die Schrittweite die Ladedauer
ohne Rest teilen.

```{code-cell} python
# Schrittweite und Ladedauer in min
dt = 5.0
t_ende = 45.0

# Zeitpunkte und Array für die Ladezustände in Prozent
anzahl = round(t_ende / dt)
t = np.linspace(0, t_ende, anzahl + 1)
ladezustand = np.zeros(anzahl + 1)

# Anfangsbedingung
ladezustand[0] = 10.0
```

In der Schleife berechnet jeder Schritt den nächsten Ladezustand aus dem
aktuellen.

```{code-cell} python
# Euler-Verfahren: Laderate am Anfang des Schritts gilt für den ganzen Schritt
for k in range(anzahl):
    ladezustand[k + 1] = ladezustand[k] + dt * laderate(ladezustand[k])

print('Ladezustand in Prozent:', np.round(ladezustand, 1))
```

Nach $45\,\text{min}$ liefert das Euler-Verfahren 99.0 Prozent. In Kapitel 9.2
hat das Auto nach $45\,\text{min}$ aber nur 96 Prozent angezeigt. *Rechnet das
Euler-Verfahren falsch?* Es rechnet genau das, was wir vorgegeben haben: Die
Laderate am Anfang eines Schritts gilt für den ganzen Schritt. Ab 50 Prozent
sinkt die Laderate aber mit jedem Prozentpunkt. Der Wert am Anfang ist deshalb
der größte im Schritt, und der Ladezustand wächst zu stark. Das ist dieselbe
Beobachtung wie bei der Linkssumme in Kapitel 9.1, die bei fallender Leistung
zu viel Energie liefert.

Kleinere Schritte sollten das verbessern. Damit wir die Schleife nicht für
jede Schrittweite neu schreiben, packen wir sie in eine Funktion. Wie
`zentral()` in Kapitel 7.2 erhält `euler()` eine Funktion als Argument, hier
die rechte Seite der DGL. Alles, was zum Laden gehört, steckt in dieser
rechten Seite. Deshalb funktioniert `euler()` für jede DGL der Form
$\dot{y} = f(y)$.

```{code-cell} python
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

Beim Aufruf übergeben wir `laderate` ohne Klammern, denn `euler()` soll die
Funktion selbst erhalten und sie in jedem Schritt aufrufen. Wir rechnen jetzt
mit einer Schrittweite von einer Minute.

```{code-cell} python
# Euler-Verfahren mit einer Schrittweite von 1 min
t_fein, ladezustand_fein = euler(laderate, 10.0, 1.0, 45.0)
print(f'Ladezustand nach 45 min: {ladezustand_fein[-1]:.1f} Prozent')
```

Mit $\Delta t = 1\,\text{min}$ sind es nach $45\,\text{min}$ noch 96.8
Prozent. Das Diagramm zeigt beide Rechnungen und die Anzeige des Autos aus
Kapitel 9.2.

```{code-cell} python
# Diagramm: Euler-Verfahren mit zwei Schrittweiten und Anzeige des Autos
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t, ladezustand, marker='o', label='Euler, $\\Delta t = 5$ min')
ax.plot(t_fein, ladezustand_fein, marker='.',
        label='Euler, $\\Delta t = 1$ min')
ax.plot(45, 96, marker='D', color='gray', label='Anzeige (Kapitel 9.2)')
ax.plot([0, 45], [80, 80], color='gray', linestyle='--', label='80 Prozent')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Ladezustand in Prozent')
ax.set_title('Ladezustand mit dem Euler-Verfahren')
ax.legend()
ax.grid(True)
plt.show()
```

Bis $10\,\text{min}$ liegen beide Rechnungen genau aufeinander, denn dort ist
die Laderate konstant. Danach liegen die Punkte für
$\Delta t = 5\,\text{min}$ sichtbar höher. Die Kurve für
$\Delta t = 1\,\text{min}$ kommt der Anzeige schon nahe. Für den Zeitpunkt, an
dem der Akku 80 Prozent erreicht, ist $\Delta t = 5\,\text{min}$ zu grob: Die
Werte liegen zu hoch, und es gibt nur alle fünf Minuten einen.

```{admonition} Mini-Übung (✩)
:class: tip
1. Suchen Sie in der Rechnung mit $\Delta t = 1\,\text{min}$ den ersten
   Zeitpunkt, an dem der Ladezustand mindestens 80 Prozent beträgt. Verwenden
   Sie wie in Kapitel 9.2 eine Schleife mit `if` und `break`.
2. Beantworten Sie ohne Code: Welchen Wert hat `ladezustand[3]` in der
   Rechnung mit $\Delta t = 5\,\text{min}$, und zu welchem Zeitpunkt gehört
   er?
3. Beantworten Sie ohne Code: Die ersten beiden Euler-Schritte mit
   $\Delta t = 5\,\text{min}$ sind exakt, der dritte nicht. Warum?
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Wir durchlaufen die Rechnung mit $\Delta t = 1\,\text{min}$ und brechen
   beim ersten Treffer ab:

   ```python
   # Teilaufgabe 1: erster Zeitpunkt mit mindestens 80 Prozent
   for k in range(len(ladezustand_fein)):
       if ladezustand_fein[k] >= 80:
           t_80 = t_fein[k]
           break
   print(f'80 Prozent nach {t_80:.0f} min')
   ```

   Nach dem Euler-Verfahren erreicht der Akku 80 Prozent nach
   $27\,\text{min}$. Nach $26\,\text{min}$ sind es erst 78.8 Prozent.
2. `ladezustand[3]` ist der Ladezustand nach drei Schritten, also zum
   Zeitpunkt `t[3]`, nach $15\,\text{min}$. Er beträgt 60.0 Prozent.
3. In den ersten beiden Schritten bleibt der Ladezustand unter 50 Prozent, die
   Laderate ist also wirklich konstant 3.33 Prozentpunkte pro Minute. Der
   dritte Schritt beginnt bei 43.3 Prozent und rechnet fünf Minuten lang mit
   der vollen Leistung. Tatsächlich erreicht der Akku aber schon nach
   $12\,\text{min}$ 50 Prozent, und ab dann drosselt die Ladeelektronik. Der
   Euler-Schritt sieht davon nichts und liefert zu viel.
````

## Wie genau ist das Euler-Verfahren?

Um den Fehler des Euler-Verfahrens zu messen, brauchen wir einen exakten
Vergleichswert. Für diese DGL gibt es ihn als Formel.

```{admonition} Aus der Mathematik: exakte Lösung
:class: note
Bis $12\,\text{min}$ ist die Laderate konstant, der Ladezustand steigt
gleichmäßig. Danach führt der Umweg aus dem ersten Abschnitt zur Lösung: Wir
integrieren $1/r(L)$ über den Ladezustand und lösen nach $L$ auf. In der
Mathematik heißt diese Methode **Trennung der Variablen**. Mit $t$ in Minuten
und $L$ in Prozent ergibt sich

$$L(t) = \begin{cases}
10 + \dfrac{10}{3}\,t & \text{für } t \leq 12, \\[2ex]
50 + 30 \ln\Bigl(1 + \dfrac{t - 12}{9}\Bigr) & \text{für } t > 12.
\end{cases}$$

Die Herleitung brauchen wir hier nicht. Für die meisten DGL aus der Praxis
gibt es keine solche Formel. Dann bleibt nur die Numerik.
```

Wir schreiben die exakte Lösung als Funktion und werten sie nach
$45\,\text{min}$ aus.

```{code-cell} python
def ladezustand_exakt(t):
    """Exakter Ladezustand in Prozent zum Zeitpunkt t in min."""
    if t <= 12:
        return 10 + 10 / 3 * t
    else:
        return 50 + 30 * np.log(1 + (t - 12) / 9)

wert_exakt = ladezustand_exakt(45.0)
print(f'Exakter Ladezustand nach 45 min: {wert_exakt:.2f} Prozent')
```

Die exakte Lösung liefert 96.21 Prozent. Das passt zur Anzeige von 96 Prozent
und zur Trapezregel aus Kapitel 9.2. Aus der Formel folgt auch der genaue
Zeitpunkt für 80 Prozent: $12 + 9\,(e - 1) = 27.46\,\text{min}$. Das
Euler-Verfahren mit $\Delta t = 1\,\text{min}$ liefert dagegen schon nach
$27\,\text{min}$ einen Ladezustand von 80.1 Prozent. Es meldet die 80 Prozent
also etwas zu früh. Mit $\Delta t = 5\,\text{min}$ käme die Meldung dagegen
erst nach $30\,\text{min}$, obwohl auch diese Werte zu hoch liegen: Nach
$25\,\text{min}$ fehlen noch knapp 0.04 Prozentpunkte, und den nächsten Wert
gibt es erst fünf Minuten später.

Jetzt messen wir den Fehler nach $45\,\text{min}$ für verschiedene
Schrittweiten. Wie in Kapitel 9.3 halbieren wir die Schrittweite immer wieder,
beginnend bei $5\,\text{min}$. In einer Schleife rufen wir `euler()` für jede
Schrittweite auf und sammeln die Fehler in einem Array. Den Ladezustand nach
$45\,\text{min}$ liefert jeweils der letzte Eintrag mit dem Index `-1`.

```{code-cell} python
# Schrittweiten in min, jedes Mal halbiert
schrittweiten = np.array([5.0, 2.5, 1.25, 0.625, 0.3125, 0.15625])

# Fehler nach 45 min in Prozentpunkten für jede Schrittweite
fehler = np.zeros(len(schrittweiten))
for k in range(len(schrittweiten)):
    t_k, ladezustand_k = euler(laderate, 10.0, schrittweiten[k], 45.0)
    fehler[k] = ladezustand_k[-1] - wert_exakt

print('Fehler in Prozentpunkten:', np.round(fehler, 3))
```

Alle Fehler sind positiv, das Euler-Verfahren liefert also bei jeder
Schrittweite einen zu hohen Ladezustand. Von Wert zu Wert halbiert sich der
Fehler ungefähr. Wie in Kapitel 7.2 und 9.3 zeichnen wir ihn doppelt logarithmisch
über der Schrittweite.

```{code-cell} python
# Diagramm: Fehler über der Schrittweite, doppelt logarithmisch
fig, ax = plt.subplots(figsize=(7, 5))
ax.loglog(schrittweiten, fehler, marker='o', label='Euler-Verfahren')
ax.set_xlabel('Schrittweite in min')
ax.set_ylabel('Fehler in Prozentpunkten')
ax.set_title('Fehler des Ladezustands nach 45 min')
ax.legend()
ax.grid(True, which='both')
plt.show()
```

Die Schrittweite wird von $5$ auf $0.16\,\text{min}$ um den Faktor 32
kleiner, das sind anderthalb Zehnerpotenzen. Der Fehler fällt von 2.8 auf
0.086 Prozentpunkte, also ebenfalls um anderthalb Zehnerpotenzen. Die
Steigung der Geraden ist 1. Das Euler-Verfahren hat die **Fehlerordnung 1**:
Halbieren wir die Schrittweite, halbiert sich auch der Fehler ungefähr. Das
passt dazu,
dass es auf dem Vorwärtsdifferenzenquotienten beruht, der in Kapitel 7.2
ebenfalls die Fehlerordnung 1 hatte.

Anschaulich lässt sich das so verstehen: Jeder Schritt, in dem sich die
Laderate ändert, macht einen kleinen Fehler, weil die Laderate am Anfang nicht
für den ganzen Schritt gilt. Dieser
Fehler ist die Schrittweite mal der Fehler des Vorwärtsdifferenzenquotienten.
Beide sind proportional zur Schrittweite, der Fehler pro Schritt sinkt deshalb
mit dem Quadrat der Schrittweite. Halbieren wir die Schrittweite,
brauchen wir aber doppelt so viele Schritte, und die Fehler summieren sich.
Übrig bleibt ein Fehler, der proportional zur Schrittweite ist.

```{admonition} Achtung: Fehlerordnung 1 ist teuer
:class: warning
Für eine zehnmal so genaue Lösung braucht das Euler-Verfahren zehnmal so viele
Schritte. Ist die rechte Seite der DGL aufwendig zu berechnen oder die
Simulationsdauer lang, kostet das schnell zu viel Rechenzeit.
```

```{admonition} Mini-Übung (✩)
:class: tip
1. Berechnen Sie mit `euler()` den Fehler nach $45\,\text{min}$ für die
   Schrittweite $\Delta t = 0.1\,\text{min}$. Wie viele Schritte rechnet das
   Euler-Verfahren dabei?
2. Beantworten Sie ohne Code: Das Navigationssystem soll den Ladezustand nach
   $45\,\text{min}$ auf 0.01 Prozentpunkte genau vorhersagen. Schätzen Sie mit
   dem Ergebnis aus Teilaufgabe 1, welche Schrittweite das Euler-Verfahren
   dafür braucht und wie viele Schritte das sind.
3. Beantworten Sie ohne Code: Die Trapezregel aus Kapitel 9.3 hat die
   Fehlerordnung 2. Um welchen Faktor würde der Fehler eines Verfahrens mit
   Fehlerordnung 2 sinken, wenn wir die Schrittweite durch zehn teilen? Und
   beim Euler-Verfahren?
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Wir rufen `euler()` mit der neuen Schrittweite auf:

   ```python
   # Teilaufgabe 1: Fehler nach 45 min für dt = 0.1 min
   t_01, ladezustand_01 = euler(laderate, 10.0, 0.1, 45.0)
   fehler_01 = ladezustand_01[-1] - wert_exakt
   print(f'Fehler: {fehler_01:.3f} Prozentpunkte')
   print(f'Anzahl der Schritte: {len(t_01) - 1}')
   ```

   Der Fehler beträgt 0.055 Prozentpunkte bei 450 Schritten.
2. Der Fehler soll um den Faktor $0.055 / 0.01 = 5.5$ kleiner werden. Bei
   Fehlerordnung 1 muss dafür auch die Schrittweite um den Faktor 5.5 kleiner
   werden, also $0.1 / 5.5 \approx 0.018\,\text{min}$. Das sind etwa
   $450 \cdot 5.5 \approx 2500$ Schritte.
3. Bei Fehlerordnung 2 sinkt der Fehler um den Faktor $10^2 = 100$, beim
   Euler-Verfahren nur um den Faktor 10. Ein Verfahren höherer Ordnung kommt
   also mit viel weniger Schritten zur selben Genauigkeit.
````

## Zusammenfassung und Ausblick

Eine gewöhnliche Differentialgleichung 1. Ordnung verknüpft eine unbekannte
Funktion mit ihrer ersten Ableitung. Beim Laden hängt die Änderungsrate des
Ladezustands vom Ladezustand selbst ab. Deshalb können wir die Leistung nicht
wie in Kapitel 9 über der Zeit integrieren. Weil die DGL autonom ist, gibt es
hier noch einen Umweg über den Ladezustand. Hängt die Laderate auch von der
Akkutemperatur ab, versagt er. Für unsere Laderate legen DGL und
Anfangsbedingung die Lösung eindeutig fest. Das explizite
Euler-Verfahren ersetzt die Ableitung durch den Vorwärtsdifferenzenquotienten
und rechnet Schritt für Schritt: $L_{k+1} = L_k + \Delta t \cdot r(L_k)$.
Weil die Laderate am Anfang jedes Schritts für den ganzen Schritt gilt,
liefert das Verfahren bei sinkender Laderate einen zu hohen Ladezustand. Das
Euler-Verfahren hat die Fehlerordnung 1: Halbieren wir die Schrittweite,
halbiert sich der Fehler ungefähr.

In Kapitel 10.2 wenden Sie die Funktion `euler()` auf einen Tank an, der
leerläuft. Sie müssen dafür nur eine neue rechte Seite schreiben. In Kapitel
10.3 lernen wir mit `solve_ivp()` ein Werkzeug aus SciPy kennen, das mit einem
Verfahren höherer Ordnung arbeitet und die Schrittweite selbst wählt.
