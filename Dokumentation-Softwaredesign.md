                                                  **SOFTWARE-ARCHITEKTUREN**
                                               **DOKUMENTATION SOFTWAREDESIGN**
                                                **PROJEKT VERKEHRSSIMULATION**
                                               
                               durchgeführt am Studiengang Informationstechnik & Systemmanagement  
                                                             an der  
                                                   Fachhochschule Salzburg GmbH  
                
                                                         vorgelegt von
                          Sebastian Unterhitzenberger, Sebastian Buchegger, Johannes Probst, Zeljko Crnogocevic
                                                          

# 1.  Einführung
Dieses Dokument dient zur Beschreibung des Softwaredesigns im Rahmen des Projekts Verkehrssimulation. Inhalte dieses Dokuments sind detailliertere Erklärungen zur Dokumentation der Softwarearchitektur dieses Projektes (siehe Dokumentation Architekturdokumentation Verteilte komponentenbasierte Verkehrssimulation Kapitel 5.1). Darunter wird die Kommunikation zwischen den jeweiligen Komponenten beschrieben und zur Visualisierung der Relationen zwischen den Klassen dazugehörige Klassendiagramme der einzelnen Module dargestellt.  

# 2. Aufgabenstellung  
Folgende Punkte soll die Simulation unterstützen:
* Mikroskopische Simulation der Fahrzeuge (PKW und LKW) und Ampelanlagen
* Zusammenhängendes Verkehrs-/Straßennetz
* Geregelte und ungeregelte Kreuzungen
* Verhalten der Verkehrsteilnehmer sollte weitgehend parametrisierbar sein (variabel/zufällig/individuell)
* Verhalten der Lichtsteueranlage parametrisierbar, Regelung über eigenen Prozess
* Anzahl der Einfahrtsstraßen in das System zufahrenden Fahrzeuge regelbar
* Grafische Darstellung und einfache Benutzerschnittstelle; Konfiguration-GUI nicht unbedingt notwendig

Als Erweiterung müssen zusätzlich folgende Punkte realisiert werden:
* Die Simulationen sollen untereinander vernetzt werden, d.h. dass Fahrzeuge bei einer Straße einer Simulation ausfahren und dann in der anderen Simulation über eine Straße wieder einfahren können. Dafür müssen zumindest zwei der Laborgruppen miteinander arbeiten und ein Handover-Protokoll definieren, welches es erlaubt, ein Auto aus der Simulation auszufahren und bei der Simulation der anderen Gruppe wieder einzufahren.  
* Ebenfalls muss es möglich sein, beliebige Hindernisse auf der Straße ein/ausschaltbar zu machen, z.B. per Mausklick defekte Autos bzw. Baustellen zu positionieren/definieren. Ein Umfahren der Hindernisse mit eigens dafür definierten Straßen ich nicht erlaubt.  


# 3. Komponentenüberblick
Die Architektur samt Komponenten/Module und deren Aufgaben ist in der Dokumentation Architekturdokumentation Verteilte komponentenbasierte Verkehrssimulation im Kapitel 5.1 dargestellt. In den folgenden Abschnitten werden zur besseren Nachvollziehbarkeit der innere Aufbau der einzelnen Komponenten mittels Klassendiagrammen näher erläutert.

## 3.1 Fahrzeug
Zu dieser Komponente gehören die geplanten Fahrzeugarten, wie Autos, LKWs und Motorräder. Die Fahrzeuge bewegen sich unter Beachtung von Verkehrsregeln, diverser Kreuzungen und anderen Verkehrsteilnehmer selbstständig auf der definierten Straßenkarte (siehe Kapitel 3.4 GUI). Dies führt dazu, dass die Fahrzeuge selbst entscheiden, ob sie beschleunigen, bremsen oder in eine bestimmte Straße abhängig vom Ampelstatus und Kreuzungsart abbiegen. Dieses Modul kommuniziert laut Architekuturdiagramm mit einer von der Simulationskomponente angebotenen Schnittstelle.  
Das folgende Klassendiagramm zeigt die Klassen des Fahrzeugkomponente, wobei die einzelnen Klassenparamter- und funktionen in der Dokumentation Implementierung zu finden sind:  

![Klassendiagramm Fahrzeug](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/Simulation_Vehicle.PNG)  
## 3.2 Ampelsteuerung (TrafficLight)
![Ampelsteuerung](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/TrafficLight.png)

## 3.3 Verkehrssimulation  
### 3.3.1 Klasse Base  
![Base](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/Simulation_Base.png)

### Klasse Utilities  

## 3.4 GUI
![GUI](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/Game.PNG)