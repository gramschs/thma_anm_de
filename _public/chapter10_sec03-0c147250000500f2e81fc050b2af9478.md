---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.3 Erwärmung eines Elektromotors

Ein Elektromotor treibt ein Förderband an. Ein kleiner Teil der aufgenommenen
Leistung geht im Motor verloren und wird zu Wärme. Laut Datenblatt darf die
Wicklung höchstens $130\,°\text{C}$ warm werden, sonst altert ihre Isolierung
schnell. Auf dem Prüfstand dauert ein Erwärmungslauf mehrere Stunden. *Können
wir vorher ausrechnen, wie warm der Motor wird und wie lange er eine Überlast
verträgt?*

Die Temperatur des Motors folgt einer Differentialgleichung, und in Kapitel
10.1 haben wir solche DGL mit dem Euler-Verfahren gelöst. Das Euler-Verfahren
hat aber nur die Fehlerordnung 1 und braucht für genaue Ergebnisse sehr viele
Schritte. In diesem Kapitel lernen wir mit `solve_ivp()` ein Werkzeug aus
SciPy kennen. Es arbeitet mit einem Verfahren höherer Ordnung und wählt die
Schrittweite selbst.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können die rechte Seite einer DGL als Funktion `f(t, y)` schreiben
  und die DGL mit `solve_ivp()` lösen.
* [ ] Sie können mit `t_eval` die Ausgabezeitpunkte festlegen und die Lösung
  aus `loesung.t` und `loesung.y` auslesen.
* [ ] Sie können die Idee des **Runge-Kutta-Verfahrens** und der **adaptiven
  Schrittweite** erklären.
* [ ] Sie können eine **nichtautonome** DGL lösen und begründen, warum dabei
  `max_step` nötig sein kann.
```

## Wie warm wird der Motor im Dauerbetrieb?

Bei Nennlast entsteht im Motor eine Verlustleistung von $600\,\text{W}$. Die
Wärme bleibt zunächst in Eisen und Kupfer gespeichert. Die **Wärmekapazität**
gibt an, wie viel Energie den Motor um ein Kelvin erwärmt. Bei unserem Motor
sind das $12000\,\text{J/K}$. Über das Gehäuse gibt der Motor Wärme an die
Luft ab, und zwar umso mehr, je wärmer er ist. Wie bei der Mehrschichtwand in
Kapitel 3.3 beschreibt das ein **thermischer Widerstand**. Er beträgt
$0.15\,\text{K/W}$: Pro $0.15\,\text{K}$ Temperaturunterschied zur Umgebung
fließt $1\,\text{W}$ ab. Die Umgebung hat $25\,°\text{C}$.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Daten des Motors
verlust_nennlast = 600.0     # Verlustleistung bei Nennlast in W
waermewiderstand = 0.15      # thermischer Widerstand in K/W
waermekapazitaet = 12000.0   # Wärmekapazität in J/K
umgebung = 25.0              # Umgebungstemperatur in °C
```

Vereinfacht nehmen wir an, dass der ganze Motor dieselbe Temperatur hat wie
die Wicklung. In jeder Sekunde entsteht die Verlustleistung $P_V$, und die
Leistung
$(T - T_U)/R_\text{th}$ fließt ab. Die Differenz erwärmt den Motor. Mit der
Wärmekapazität $C$ ergibt sich die DGL

$$C\,\dot{T}(t) = P_V - \frac{T(t) - T_U}{R_\text{th}}, \qquad
T(0) = 25\,°\text{C}.$$

Der Motor startet kalt, also mit Umgebungstemperatur. Auf Dauer wird er nicht
beliebig warm. Er hört auf, sich zu erwärmen, wenn genauso viel Wärme abfließt
wie entsteht. Dann ist $\dot{T} = 0$, und es folgt
$T = T_U + P_V R_\text{th} = 25 + 600 \cdot 0.15 = 115\,°\text{C}$. Das liegt
unter der Grenze von $130\,°\text{C}$. Wie schnell sich der Motor dieser
Temperatur nähert, verrät uns erst die Lösung der DGL.

Für `solve_ivp()` schreiben wir die rechte Seite als Python-Funktion. Dabei
gibt es einen Unterschied zu `euler()` aus Kapitel 10.1. `solve_ivp()` ruft die
rechte Seite immer mit zwei Argumenten auf: zuerst die Zeit `t`, dann die
gesuchte Größe. Die Funktion muss `t` annehmen, auch wenn sie es wie hier gar
nicht braucht. Die Temperatur kommt dabei als Array mit einem Eintrag an.
Weil wir damit nur rechnen, gibt die Funktion ebenfalls ein Array mit einem
Eintrag zurück, und genau das erwartet `solve_ivp()`.

```{code-cell} python
def erwaermung(t, temperatur):
    """Temperaturänderung des Motors in K/s zum Zeitpunkt t in s.

    Reihenfolge der Argumente für solve_ivp(): zuerst t, dann die Temperatur.
    """
    abgabe = (temperatur - umgebung) / waermewiderstand
    return (verlust_nennlast - abgabe) / waermekapazitaet
```

`solve_ivp()` erhält die rechte Seite ohne Klammern, das Zeitintervall als
Tupel `(Anfang, Ende)` und den Anfangswert als Liste. Wir rechnen in Sekunden
und simulieren zwei Stunden, also $7200\,\text{s}$. Das Ergebnis ist ein
Objekt mit mehreren Attributen. `loesung.t` enthält die Zeitpunkte und
`loesung.y` die Temperaturen.

```{code-cell} python
# Motor zwei Stunden lang simulieren, Zeit in s
loesung = solve_ivp(erwaermung, (0, 7200), [25.0])

# loesung.success ist True, wenn die Rechnung geklappt hat
print('Rechnung erfolgreich:', loesung.success)
for k in range(len(loesung.t)):
    print(f'{loesung.t[k] / 60:6.1f} min  {loesung.y[0, k]:6.1f} °C')
```

`solve_ivp()` liefert nur neun Zeitpunkte. Nach zwei Stunden hat der Motor
$113.3\,°\text{C}$ und nähert sich langsam den $115\,°\text{C}$. Warum die
Zeitpunkte so ungleichmäßig verteilt sind, klären wir im nächsten Abschnitt.

`loesung.y` ist ein zweidimensionales Array. Es hat eine Zeile für jede
gesuchte Größe und eine Spalte für jeden Zeitpunkt. Hier gibt es nur die
Temperatur, also nur die Zeile `loesung.y[0]`. Mehrere Zeilen brauchen wir in
Kapitel 11, wenn wir mehrere Größen gleichzeitig suchen.

Für ein glattes Diagramm sind neun Punkte zu wenig. Mit dem Argument
**`t_eval`** geben wir vor, zu welchen Zeitpunkten `solve_ivp()` die
Temperatur ausgeben soll, hier einmal pro Minute. Die Rechenschritte bleiben
dieselben. `solve_ivp()` berechnet die Werte zwischen den Schritten mit einer
Interpolation, die zum Verfahren passt.

```{code-cell} python
# Ausgabe einmal pro Minute, Zeit in s
zeitpunkte = np.linspace(0, 7200, 121)
loesung_fein = solve_ivp(erwaermung, (0, 7200), [25.0], t_eval=zeitpunkte)
```

Im Diagramm zeigen wir beide Rechnungen, die Endtemperatur von
$115\,°\text{C}$ und die Grenze von $130\,°\text{C}$.

```{code-cell} python
# Diagramm: Temperatur über der Zeit
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(loesung.t / 60, loesung.y[0], marker='o', label='ohne t_eval')
ax.plot(loesung_fein.t / 60, loesung_fein.y[0], label='mit t_eval')
ax.plot([0, 120], [115, 115], color='gray', linestyle='--',
        label='Endtemperatur')
ax.plot([0, 120], [130, 130], color='red', linestyle='--', label='Grenze')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Temperatur in °C')
ax.set_title('Erwärmung bei Nennlast')
ax.legend()
ax.grid(True)
plt.show()
```

Die Verbindungslinien zwischen den neun Punkten sind eckig, die Kurve mit
`t_eval` ist glatt. Der Motor erwärmt sich anfangs schnell, dann immer
langsamer. Nach einer halben Stunde hat er knapp $82\,°\text{C}$. Im
Dauerbetrieb bei Nennlast bleibt er sicher unter der Grenze.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Welche Temperatur erreicht der Motor auf Dauer,
   wenn seine Verlustleistung $800\,\text{W}$ beträgt?
2. Beantworten Sie ohne Code: Welche Form hat `loesung_fein.y`? Mit welchem
   Index greifen Sie auf die Temperatur nach einer Stunde zu?
3. Geben Sie die Temperatur nach einer Stunde mit `print()` aus.
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Der Motor erwärmt sich nicht mehr, wenn genauso viel Wärme abfließt wie
   entsteht. Dann gilt
   $T = 25 + 800 \cdot 0.15 = 145\,°\text{C}$. Das liegt über der Grenze von
   $130\,°\text{C}$.
2. `loesung_fein.y` hat die Form `(1, 121)`: eine Zeile für die Temperatur
   und 121 Spalten für die Minuten 0 bis 120. Die Temperatur nach einer Stunde
   steht in Spalte 60, also in `loesung_fein.y[0, 60]`.
3. Wir geben den Eintrag aus Teilaufgabe 2 aus:

   ```python
   # Teilaufgabe 3: Temperatur nach einer Stunde
   temperatur_1h = loesung_fein.y[0, 60]
   print(f'Temperatur nach 1 h: {temperatur_1h:.1f} °C')
   ```

   Nach einer Stunde hat der Motor $102.8\,°\text{C}$.
````

## Wie genau rechnet solve_ivp()?

Um den Fehler zu messen, brauchen wir wie in Kapitel 10.1 einen exakten
Vergleichswert. Für diese DGL gibt es ihn als Formel.

```{admonition} Aus der Mathematik: exakte Lösung
:class: note
Die Temperatur nähert sich der Endtemperatur
$T_U + P_V R_\text{th} = 115\,°\text{C}$ exponentiell:

$$T(t) = T_U + P_V R_\text{th}\,\bigl(1 - e^{-t/(R_\text{th} C)}\bigr).$$

Das Produkt $R_\text{th} C = 0.15 \cdot 12000 = 1800\,\text{s}$ heißt
**Zeitkonstante**. Nach einer Zeitkonstante, also nach $30\,\text{min}$, hat
der Motor knapp zwei Drittel der Erwärmung hinter sich.
```

Wir schreiben die exakte Lösung als Funktion. Weil `np.exp()` auch mit Arrays
rechnet, können wir sie an allen Zeitpunkten von `loesung` auf einmal
auswerten. Das Attribut `loesung.nfev` zählt, wie oft `solve_ivp()` die rechte
Seite aufgerufen hat. Die Abkürzung steht für *number of function
evaluations*.

```{code-cell} python
def temperatur_exakt(t):
    """Exakte Temperatur des Motors in °C zum Zeitpunkt t in s."""
    zeitkonstante = waermewiderstand * waermekapazitaet
    anstieg = verlust_nennlast * waermewiderstand
    return umgebung + anstieg * (1 - np.exp(-t / zeitkonstante))

# Größter Fehler an den neun Zeitpunkten
fehler_ivp = np.max(np.abs(loesung.y[0] - temperatur_exakt(loesung.t)))
print(f'Größter Fehler: {fehler_ivp:.3f} K')
print(f'Aufrufe der rechten Seite: {loesung.nfev}')
```

Mit 50 Aufrufen der rechten Seite liegt `solve_ivp()` an den neun Zeitpunkten
höchstens $0.015\,\text{K}$ daneben. Zum Vergleich rechnen wir mit dem Euler-Verfahren
aus Kapitel 10.1 und einer Schrittweite von einer Minute. `euler()` erwartet
eine rechte Seite mit nur einem Argument. Wir verpacken `erwaermung()` deshalb
in eine Funktion, die die Zeit weglässt. Weil unsere DGL autonom ist, spielt
die Zeit keine Rolle. Wir übergeben einfach 0.

```{code-cell} python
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

def erwaermung_euler(temperatur):
    """Rechte Seite für euler(): ohne die Zeit als Argument."""
    return erwaermung(0, temperatur)
```

Jeder Euler-Schritt ruft die rechte Seite genau einmal auf.

```{code-cell} python
# Euler-Verfahren mit einer Schrittweite von 60 s
t_euler, temperatur_euler = euler(erwaermung_euler, 25.0, 60.0, 7200.0)

fehler_euler = np.max(np.abs(temperatur_euler - temperatur_exakt(t_euler)))
print(f'Größter Fehler: {fehler_euler:.3f} K')
print(f'Aufrufe der rechten Seite: {len(t_euler) - 1}')
```

Das Euler-Verfahren braucht 120 Aufrufe und liegt trotzdem bis zu
$0.56\,\text{K}$ daneben. Für die Genauigkeit von `solve_ivp()` müssten wir die
Schrittweite auf etwa $1.6\,\text{s}$ verkleinern, das wären 4500 Aufrufe.

*Wie schafft `solve_ivp()` das mit nur 50 Aufrufen?* Das Euler-Verfahren nimmt
die Steigung am Anfang des Schritts und hält sie für den ganzen Schritt fest,
wie die Linkssumme in Kapitel 9.1. **Runge-Kutta-Verfahren** werten die rechte
Seite in jedem Schritt mehrmals aus, zum Beispiel am Anfang, in der Mitte und am
Ende. Die Temperatur in der Mitte und am Ende schätzen sie dafür, vereinfacht
gesagt, mit vorläufigen Euler-Schritten. Aus den Steigungen bilden sie einen
gewichteten Mittelwert. Das ist dieselbe Idee wie bei der Simpson-Regel aus
Kapitel 9.3, die mehrere Funktionswerte gewichtet. Das Verfahren in
`solve_ivp()` heißt **RK45**. Es ruft die rechte Seite pro Schritt sechsmal auf
und hat dafür eine hohe Fehlerordnung: Halbieren wir die Schrittweite, sinkt der
Fehler etwa auf ein Zweiunddreißigstel.

Außerdem schätzt `solve_ivp()` in jedem Schritt den Fehler dieses Schritts ab.
Ist er zu groß, wiederholt es den Schritt mit kleinerer Schrittweite. Ist er
klein, darf der nächste Schritt größer werden. Das nennen wir **adaptive
Schrittweite**. Die Schrittweiten sind die Abstände zwischen den Zeitpunkten in
`loesung.t`. `np.diff()` berechnet diese Abstände.

```{code-cell} python
# Schrittweiten von solve_ivp() in min
schrittweiten = np.diff(loesung.t) / 60
print('Schrittweiten in min:', np.round(schrittweiten, 1))
```

Der erste Schritt dauert nur $0.35\,\text{s}$ und erscheint gerundet als 0.0.
`solve_ivp()` beginnt vorsichtig und vergrößert die Schrittweite dann von
Schritt zu Schritt höchstens um den Faktor 10. Sobald sich die Temperatur nur
noch langsam ändert, werden die Schritte bis zu $33\,\text{min}$ lang. Daher
kommen die ungleichmäßig verteilten neun Punkte im Diagramm.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Das Euler-Verfahren hat mit einer Schrittweite
   von $60\,\text{s}$ einen Fehler von $0.56\,\text{K}$. Welche Schrittweite
   braucht es für einen Fehler von etwa $0.056\,\text{K}$, und wie viele
   Aufrufe der rechten Seite sind das in zwei Stunden?
2. Prüfen Sie Ihre Antwort aus Teilaufgabe 1 mit `euler()`. Geben Sie den
   größten Fehler und die Anzahl der Aufrufe aus.
3. Beantworten Sie ohne Code: Wird die Lösung von `solve_ivp()` genauer, wenn
   wir mit `t_eval` jede Sekunde statt jede Minute ausgeben lassen?
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Das Euler-Verfahren hat die Fehlerordnung 1. Für einen zehnmal kleineren
   Fehler brauchen wir eine zehnmal kleinere Schrittweite, also
   $6\,\text{s}$. In zwei Stunden sind das $7200 / 6 = 1200$ Schritte und
   damit 1200 Aufrufe der rechten Seite.
2. Wir rufen `euler()` mit der Schrittweite $6\,\text{s}$ auf:

   ```python
   # Teilaufgabe 2: Euler-Verfahren mit einer Schrittweite von 6 s
   t_euler_6, temperatur_euler_6 = euler(erwaermung_euler, 25.0, 6.0, 7200.0)

   fehler_euler_6 = np.max(np.abs(temperatur_euler_6
                                  - temperatur_exakt(t_euler_6)))
   print(f'Größter Fehler: {fehler_euler_6:.3f} K')
   print(f'Aufrufe der rechten Seite: {len(t_euler_6) - 1}')
   ```

   Der Fehler beträgt $0.055\,\text{K}$ bei 1200 Aufrufen. Die Schätzung aus
   Teilaufgabe 1 stimmt also. `solve_ivp()` ist mit 50 Aufrufen immer noch
   fast viermal so genau.
3. Nein. `t_eval` legt nur fest, wo `solve_ivp()` Werte ausgibt. Die
   Rechenschritte und damit der Fehler bleiben dieselben. Wir erhalten nur
   mehr Werte zwischen den Schritten.
````

## Darf der Motor kurz überlastet werden?

Das Förderband läuft eine Stunde mit Nennlast. Dann kommt eine schwere
Ladung, und der Motor muss $8\,\text{min}$ lang mit 1.5-fachem Strom
arbeiten. Danach läuft er wieder mit Nennlast. *Bleibt die Wicklung unter
$130\,°\text{C}$?*

Die Verluste entstehen vor allem im Kupfer der Wicklung und wachsen mit dem
Quadrat des Stroms. Vereinfacht nehmen wir an, dass das für alle Verluste
gilt. Bei 1.5-fachem Strom steigt die Verlustleistung dann auf das
$1.5^2 = 2.25$-fache, also auf $2.25 \cdot 600 = 1350\,\text{W}$. Hielte die
Überlast an, würde der Motor auf Dauer
$25 + 1350 \cdot 0.15 = 227.5\,°\text{C}$ erreichen. Wir müssen also wissen,
wie weit er in den $8\,\text{min}$ kommt.

Jetzt hängt die Verlustleistung von der Zeit ab. Wir beschreiben sie mit einer
eigenen Funktion `verlustleistung()`. Die Überlast gilt, solange `t` zwischen
dem Beginn und dem Ende der Überlast liegt. Beginn und Dauer legen wir als
Variablen fest, damit wir sie später leicht ändern können.

```{code-cell} python
# Verlustleistung bei Überlast in W
verlust_ueberlast = 1350.0

# Beginn und Dauer der Überlast in s
beginn = 3600.0
dauer = 480.0

def verlustleistung(t):
    """Verlustleistung des Motors in W zum Zeitpunkt t in s."""
    if t >= beginn and t < beginn + dauer:
        return verlust_ueberlast
    else:
        return verlust_nennlast
```

Die rechte Seite ruft `verlustleistung()` mit der aktuellen Zeit auf. Hier
brauchen wir das Argument `t` zum ersten Mal wirklich.

```{code-cell} python
def erwaermung_spitze(t, temperatur):
    """Temperaturänderung in K/s mit zeitweiser Überlast, t in s."""
    abgabe = (temperatur - umgebung) / waermewiderstand
    return (verlustleistung(t) - abgabe) / waermekapazitaet
```

Bisher hing die rechte Seite nur von der Temperatur ab. Jetzt hängt sie auch
direkt von der Zeit ab. Eine solche DGL heißt **nichtautonom**. Der Umweg über
die gesuchte Größe aus Kapitel 10.1 funktioniert dann nicht mehr,
`solve_ivp()` dagegen schon. Wir lassen die Temperatur jede Sekunde ausgeben,
damit uns die höchste Temperatur nicht entgeht.

```{code-cell} python
# Zwei Stunden mit Überlast, Ausgabe in jeder Sekunde
sekunden = np.linspace(0, 7200, 7201)
loesung_spitze = solve_ivp(erwaermung_spitze, (0, 7200), [25.0],
                           t_eval=sekunden)

hoechste = np.max(loesung_spitze.y[0])
print(f'Höchste Temperatur: {hoechste:.1f} °C')
print(f'Aufrufe der rechten Seite: {loesung_spitze.nfev}')
```

$125.7\,°\text{C}$ liegt unter der Grenze. Die Überlast wäre also erlaubt.
*Stimmt das?* Wir lassen uns die Zeitpunkte ausgeben, an denen `solve_ivp()`
tatsächlich einen Schritt gemacht hat. Dazu rechnen wir noch einmal ohne
`t_eval`.

```{code-cell} python
# Rechenschritte ohne t_eval, Zeitpunkte in min
loesung_schritte = solve_ivp(erwaermung_spitze, (0, 7200), [25.0])
for zeitpunkt in loesung_schritte.t:
    print(f'{zeitpunkt / 60:6.1f} min')
```

Ein Schritt reicht von $57.6$ bis $71.1\,\text{min}$ und überdeckt damit die
ganze Überlast von $60$ bis $68\,\text{min}$. `solve_ivp()` kennt die rechte
Seite nur an den sechs Stellen, an denen es sie in diesem Schritt aufruft.
Seine Fehlerschätzung beruht auf denselben Aufrufen und bemerkt nicht, dass
die Überlast nur teilweise erfasst ist. Bei einer autonomen DGL kann das kaum
passieren: Die rechte Seite ändert sich dort nur, wenn sich die gesuchte Größe
ändert, und das sieht die Fehlerschätzung. Bei einer nichtautonomen DGL kann
die rechte Seite dagegen plötzlich springen, während die Temperatur vorher
ganz ruhig verlief.

Abhilfe schafft das Argument **`max_step`**. Es legt die größte erlaubte
Schrittweite fest. Mit `max_step=60` macht `solve_ivp()` höchstens
einminütige Schritte und kann die Überlast nicht mehr übergehen.

```{code-cell} python
# Schrittweite auf höchstens 60 s begrenzen
loesung_begrenzt = solve_ivp(erwaermung_spitze, (0, 7200), [25.0],
                             t_eval=sekunden, max_step=60)

hoechste_begrenzt = np.max(loesung_begrenzt.y[0])
print(f'Höchste Temperatur: {hoechste_begrenzt:.1f} °C')
print(f'Aufrufe der rechten Seite: {loesung_begrenzt.nfev}')
```

Das Diagramm zeigt beide Rechnungen.

```{code-cell} python
# Diagramm: Temperatur mit Überlast, ohne und mit max_step
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(sekunden / 60, loesung_spitze.y[0], label='ohne max_step')
ax.plot(sekunden / 60, loesung_begrenzt.y[0], label='max_step = 60 s')
ax.plot([0, 120], [130, 130], color='red', linestyle='--', label='Grenze')
ax.set_xlabel('Zeit in min')
ax.set_ylabel('Temperatur in °C')
ax.set_title('Erwärmung mit 8 min Überlast')
ax.legend()
ax.grid(True)
plt.show()
```

Mit begrenzter Schrittweite steigt die Temperatur während der Überlast steil
an und erreicht $132.0\,°\text{C}$. Die Überlast ist also zu lang. Ohne
`max_step` hätten wir das Gegenteil entschieden. Ein Warnsignal ist im
Diagramm zu sehen: Die Kurve ohne `max_step` steigt schon vor der 60. Minute
an, obwohl die Überlast erst dann beginnt. Der Preis sind 740 statt 68
Aufrufe der rechten Seite, für einen Rechner immer noch eine Kleinigkeit. Als
Faustregel gilt: Springt die rechte Seite zu bestimmten Zeiten, sollte
`max_step` deutlich kürzer sein als die kürzeste Phase. Eine Garantie für ein
genaues Ergebnis ist das aber nicht, wie wir gleich sehen.

*Wann genau wird die Wicklung zu heiß?* Wie in Kapitel 9.2 durchlaufen wir die
Werte mit einer Schleife und brechen mit `break` ab, sobald die Temperatur
mindestens $130\,°\text{C}$ beträgt. Mit `t_eval` im Sekundentakt suchen wir
in einem Raster von einer Sekunde. Wie genau der gefundene Zeitpunkt ist,
hängt aber von der Rechnung selbst ab, nicht vom Raster der Ausgabe.

```{code-cell} python
# Erster Zeitpunkt mit mindestens 130 °C
for k in range(len(loesung_begrenzt.t)):
    if loesung_begrenzt.y[0, k] >= 130:
        t_grenze = loesung_begrenzt.t[k]
        break

# Zeit seit Beginn der Überlast in min
zeit_in_ueberlast = (t_grenze - beginn) / 60
print(f'Grenze überschritten nach {t_grenze / 60:.1f} min')
print(f'Das sind {zeit_in_ueberlast:.1f} min nach Beginn der Überlast')
```

Nach $67.5\,\text{min}$ überschreitet die Wicklung die Grenze, also
$7.5\,\text{min}$ nach Beginn der Überlast. Sie bleibt danach noch einige
Minuten darüber, weil der Motor die Wärme erst langsam abgibt.

Auch mit Überlast lässt sich die exakte Lösung abschnittsweise als Formel
angeben. Danach erreicht die Wicklung die Grenze schon nach
$7.4\,\text{min}$ Überlast. `solve_ivp()` meldet den Zeitpunkt also etwa
$10\,\text{s}$ zu spät. Der Schritt über den Lastsprung bei $60\,\text{min}$
bleibt auch mit `max_step=60` ungenau, und danach liegt die berechnete
Temperatur um etwa $0.5\,\text{K}$ zu niedrig. Für die Entscheidung, dass
$8\,\text{min}$ Überlast zu lang sind, reicht diese Genauigkeit.

```{admonition} Mini-Übung (✩)
:class: tip
1. Beantworten Sie ohne Code: Wie lange darf die Überlast nach dem Ergebnis
   der Schleife höchstens dauern? Begründen Sie in einem Satz, warum Sie dafür
   nicht neu rechnen müssen.
2. Prüfen Sie Ihre Antwort: Ändern Sie `dauer` auf $7\,\text{min}$ und
   rechnen Sie mit `max_step=60`. Wie warm wird der Motor höchstens?
3. Beantworten Sie ohne Code: Warum genügt `max_step=600` nicht, um eine
   Überlast von $8\,\text{min}$ sicher zu erfassen?
```

```{code-cell} python
# Code-Zelle
```

````{admonition} Lösung
:class: tip
:class: dropdown
1. Etwa $7.5\,\text{min}$. Bis die Überlast endet, verläuft die Temperatur
   genau gleich, egal wie lange die Überlast danach noch gedauert hätte. Endet
   sie früher, hat die Wicklung die Grenze also noch nicht erreicht, und
   danach kühlt der Motor wieder ab. Weil auch die Simulation nicht exakt ist,
   planen wir mit etwas Abstand, zum Beispiel mit $7\,\text{min}$.
2. Weil `dauer` eine Variable außerhalb der Funktion ist, verwendet
   `verlustleistung()` beim nächsten Aufruf von `solve_ivp()` den neuen Wert:

   ```python
   # Teilaufgabe 2: Überlast von 7 min
   dauer = 420.0
   loesung_7min = solve_ivp(erwaermung_spitze, (0, 7200), [25.0],
                            t_eval=sekunden, max_step=60)
   hoechste_7min = np.max(loesung_7min.y[0])
   print(f'Höchste Temperatur: {hoechste_7min:.1f} °C')

   # Überlast wieder auf 8 min zurücksetzen
   dauer = 480.0
   ```

   Bei $7\,\text{min}$ Überlast erreicht der Motor höchstens
   $128.8\,°\text{C}$ und bleibt unter der Grenze. Am Ende setzen wir `dauer`
   wieder auf $8\,\text{min}$. Sonst rechnet `verlustleistung()` auch in
   späteren Rechnungen mit $7\,\text{min}$.
3. Ein Schritt von $10\,\text{min}$ kann die ganze Überlast von
   $8\,\text{min}$ enthalten. Dann trifft `solve_ivp()` die Überlast wieder nur
   mit einem Teil seiner Aufrufe. Tatsächlich liefert `max_step=600` nur
   $124.9\,°\text{C}$, also wieder die falsche Entscheidung. Erst Schritte, die
   deutlich kürzer sind als die Überlast, lösen den Anstieg auf. Zur Kontrolle
   können wir `max_step` halbieren: Mit `max_step=30` ändert sich das Ergebnis
   nur noch um $0.1\,\text{K}$.
````

## Zusammenfassung und Ausblick

`solve_ivp()` aus SciPy löst eine DGL mit Anfangsbedingung. Die rechte Seite
schreiben wir als Funktion `f(t, y)`, bei der die Zeit immer an erster Stelle
steht. Dazu kommen das Zeitintervall und der Anfangswert als Liste. Die
Lösung steht in `loesung.t` und `loesung.y[0]`, und mit `t_eval` legen wir
fest, wann Werte ausgegeben werden. Mit `t_eval` im Sekundentakt und einer
Schleife mit `break` finden wir den Zeitpunkt, an dem eine Grenze
überschritten wird. `solve_ivp()` arbeitet mit dem
Runge-Kutta-Verfahren RK45. Es wertet die rechte Seite in jedem Schritt
mehrmals aus und wählt die Schrittweite adaptiv. Beim Motor erreicht es mit 50
Aufrufen eine Genauigkeit, für die das Euler-Verfahren mehrere tausend
Schritte bräuchte. Hängt die rechte Seite direkt von der Zeit ab, ist die DGL
nichtautonom. Springt sie dabei, begrenzen wir die Schrittweite mit
`max_step`, sonst kann `solve_ivp()` eine kurze Phase übergehen.

In Kapitel 10.4 lösen Sie mit `solve_ivp()` eine neue DGL: Eine Drohne wirft
ein Paket ab, und Sie berechnen, wie schnell es am Boden aufschlägt und ob die
Verpackung das aushält.
