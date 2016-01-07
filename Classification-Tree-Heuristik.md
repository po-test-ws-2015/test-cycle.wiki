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
