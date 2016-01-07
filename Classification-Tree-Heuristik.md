Für die Erstellung eines Classification Trees einer Anwendung gibt es einige Herangehensweisen für gewisse Zustände und Zustandsübergänge.
Im Folgenden führen wir einige Erkenntnisse aus unserer Arbeit mit den Classification Trees in Testona auf, welche die Erstellung von Teilbäumen in den jeweiligen Situationen erleichtern sollen.

Als Beispielanwendung ziehen wir die Android Version der HAW App heran.

### Fall 1

**Es existiere eine Auswahl, welche auf mindestens 2 unterschiedliche Ansichten der Anwendung führt.**

Man erstelle eine Classification mit n - wobei n die Anzahl der Auswahlmöglichkeiten - Classes. Dies stellt sicher, dass nur einer der n Teilbäume zur Zeit getestet wird.

**Beispiel:** Die HAW App bietet die Auswahl zwischen `HELIOS Login` und `Gast Login`. Diese Buttons führen zu zwei unterschiedlichen Ansichten.

[![HAW App - Startbildschirm](images/haw-start-screen.png)](images/haw-start-screen.png)

Der daraus resultierende Teilbaum könnte somit eine Classification `Loginauswahl` besitzen mit den Classes `HELIOS Login Button geklickt` und `Gast Login Button geklickt`.

[![HAW App - Startbildschirm als Baum](images/haw-start-screen-tree.png)](images/haw-start-screen-tree.png)

### Fall 2

**Es existiere mindestens ein Eingabefeld, dessen Eingaben nur unter bestimmten Voraussetzungen gültig sind.**

Für jedes Eingabefeld erstelle man eine Classification mit den Classes `korrekt ausgefüllt` und `inkorrekt ausgefüllt`. Alternativ könnten auch gültige und ungültige Eingaben Teil der Classes sein z.B. `a`, `ab`, `ab1`, `+-#`. 

**Beispiel:** Der HELIOS Login der HAW App besitzt zwei Eingabefelder `Benutzername` und `Passwort`.

[![HAW App - Login](images/haw-login-screen.png)](images/haw-login-screen.png)

Man erstellt nun zwei Classifications für diese mit den oben genannten Classes. Zudem für den Loginbutton eine Classification mit der Class `geklickt`.

[![HAW App - Login als Baum](images/haw-login-screen-tree.png)](images/haw-login-screen-tree.png)

### Fall 3

**Es existiere die Möglichkeit einen Schritt zurück zu gehen.**

Hier stößt man auf das Problem, dass es keine Möglichkeit gibt innerhalb eines Classification Trees zurück zu gehen. Somit müsste mindestens der vorherige Teilbaum dupliziert & eingefügt werden, alle vorherigen Teilbäume dupliziert & eingefügt werden oder der Zweig für diesen Fall enden.

Dieses Problem existiert auch, wenn nach dem Absenden oder Speichern von Daten wieder die gleiche Ansicht gezeigt wird. Da ein Zustandsübergang stattgefunden hat, muss jedoch im Baum weitergegangen werden.

**Beispiel:** Der Login der HAW App kann fehlschlagen. Dies kann verschiedene Gründe haben. Z.B. falsche Kombination aus Benutzername und Passwort oder auch eine fehlende Verbindung.

[![HAW App - Login mit Fehlschlag als Baum](images/example-back-or-incorrect-data.png)](images/example-back-or-incorrect-data.png)


### Fall 5

**Es existiere eine Eingabe, welche auf Korrektheit geprüft werden soll und unterschiedliche Zielansichten aufweist.**

Hierfür werden Dependency Rules benötigt. Es muss eine Regel erstellt werden, welche die möglichen gültigen und ungültigen Kombinationen überprüft und je nachdem den Teilbaum der jeweiligen Zielansicht erlaubt.

**Beispiel:** Wieder der Login der HAW App. Sind die Logindaten korrekt, so gelangt man zur Fakultäts- und Departmentauswahl. Sind diese inkorrekt, so bleibt man auf der Loginansicht.

Wir erstellen nun nach dem Klick auf den Loginbutton einen neuen Teilbaum mit der Classification `Loginüberprüfung`, welche die Classes `Login korrekt` und `Login inkorrekt` besitzt. Mit einer Dependency Rule überprüfen wir für die einzelnen Testcases, welcher Teilbaum gewählt werden darf (Alles was auf `Login korrekt` oder `Login inkorrekt` folgt).

# TODO: Dependency Rule für Login kopieren und erklären

```
(
    Helios Login AND 
    (
        (
            Loginname#inkorrekt ausgefüllt
            OR Passwort#inkorrekt ausgefüllt
        )
        AND Login inkorrekt
        AND NOT Login korrekt
    )
    XOR 
    (
        (
            Loginname#korrekt ausgefüllt
            AND Password#korrekt ausgefüllt
        )
        AND Login korrekt
        AND NOT Login inkorrekt
    )
)
XOR Gast Login;
```

[![HAW App - Login mit Fehlschlag als Baum](images/example-back-or-incorrect-data.png)](images/example-back-or-incorrect-data.png)
