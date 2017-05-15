# **1. Einführung und Ziele**  
Diese Dokumentation beschreibt die Softwarearchitektur einer verteilten komponentenbasierten Verkehrssimulation. Die beschriebene Architektur wurde von den Erstellern dieses Dokumentes entworfen und berücksichtigt alle notwendigen Anforderungen für diese Simulation.
 
## **1.1 Aufgabenstellung**  
Das Ziel dieses Projekts ist das Entwerfen, Implementieren und Dokumentieren einer Verkeherssimulation.  

Folgende Punkte soll die Simulation unterstützen:
* Mikroskopische Simulation der Fahrzeuge (PKW und LKW) und Ampelanlagen
* Zusammenhängendes Verkehrs-/Straßennetz
* Geregelte und ungeregelte Kreuzungen
* Verhalten der Verkehrsteilnehmer sollte weitgehend parametrisierbar sein (variabel/zufällig/individuell)
* Verhalten der Lichtsteueranlage parametrisierbar, Regelung über eigenen Prozess
* Anzahl der Einfahrtsstraßen in das System zufahrenden Fahrzeuge regelbar
* Grafische Darstellung und einfache Benutzerschnittstelle; Konfiguration-GUI nicht unbedingt notwendig
  
## **1.2 Qualitätsziele**  

Hier gehört eine Tabelle mit drei bis fünf wichtigsten Qualitätszielen.
 Wie kann man hier eine Tabelle einfügen (außer Screenshot aus einem Wordfile z.B.)
Siehe: http://lmgtfy.com/?q=github+wiki+table erster Eintrag unter dem Eintrag Table.
  
## 1.3 Stakeholder

 siehe 1.2

# 2 Randbedingungen
Folgende Randbedingungen sind zusätzlich zu den Punkte aus den Kapiteln 1.1 und 1.2 unbedingt einzuhalten.

## 2.1 Technische Randbedingungen  
  
![Randbedingungen](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/sh.PNG)

## 2.2 Organisatorische Randbedingungen  
Für die Erstellung dieser Dokumentation gibt es keine konkrete Vorgabe, ob eine Wikiseite oder ein Worddokument verwendet werden soll, jedoch soll diese laufend versioniert werden (Historie) und die arc42-Template als Vorlage verwenden.
Ebenso gibt es keine Richtlinien für die Erstellung von Graphiken oder für die projektinterne Kommunikation.


## 2.3 Konventionen  
  
# 3. Kontextabgrenzung  
  
## 3.1 Fachlicher Kontext  
  
## 3.2 Technischer- oder Verteilungskontext  
  
# 4. Lösungsstrategie  
  
# 5. Bausteinsicht  
  
## 5.1 Whitebox Gesamtsystem  
  
![Softwarearchitektur der Simulation](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/Architektur.PNG)

Die gezeigte Abbildung stellen die drei doppelt linierten Bereiche jeweils eigene Prozesse/Executables dar. Den Kern bildet dabei der mittlere Prozess, in dem die beiden Module Fahrzeug und Simulation enthalten sind. Das Modul Fahrzeug enthält alle notwendigen Komponenten und Klassen, die notwendig sind, um alle Funktionalitäten (siehe unten) bereitzustellen. Es bedient die vom Modul Simulation angebotene Schnittstelle. Das Modul Simulation bietet zwei weitere Schnittstellen für Verkehrsregelung und das GUI Modul. Zudem hat die Simulation noch eine Verbindung zum Konfigurationsspeicher in Form eines XML Files.

Es werden vier Module verwendet:  
**1) GUI**    
* Stellt einen eigenen Prozess dar  
* Anwendung wird grafisch dargestellt  
* Pollt die Aktualisierung der darzustellenden Teile von der Simulation
 
**2) Verkehrsregelung**  
* Stellt einen eigenen Prozess dar  
* Es gibt eine Instanz der Verkehrsregelung für die Anwendung, die zentral alle (auf den Kreuzungen verteilten) Lichtanlagen und Verkehrszeichen steuert  
* Die Verkehrszeichen sind parametrisierbar  
* Regelt die Lichtsteueranlage, so dass alle Ampeln synchron laufen  
* Übernimmt zudem die Verteilung der passiven/statischen Verkehrszeichen auf die Kreuzungen.

Folgende Module laufen in einen Prozess:  
**3) Fahrzeug** 
* Fahrzeuge sind parametrisierbar.  
	    - Fahrzeugverhalten: variabel, zufällig, individuell  
	    - Fahrzeuganzahl  
* Verschiedene Typen: 
	    - PKW 
	    - LKW  
* Gibt Verhalten vor (Agent)  
* Pollt Umgebung, andere Fahrzeuge und Verkehrsregelungen/Ampel von der Simulation  
  
**4) Simulation**
* Sorgt für zusammenhängendes Straßennetz 
* Gibt den Simulationstakt vor
* Nimmt die verschiedenen Typen (Kreuzungen/Fahrzeuge) auf
* Regelt die Anzahl der zufahrenden Fahrzeuge
* Verwaltet die Konfigurationsdaten
* Stellt die Schnittstellen zu den drei anderen Modulen


## 5.2 Ebene 1  
  
## 5.3 Ebene 2  
  
## 5.4 Ebene 3  
  
# 6. Laufzeitsicht

## 6.1 Szenario 1

## 6.2 Szenario 2

# 7.Verteilungssicht  
  
## 7.1 Infrastruktur Ebene 1  
  
## 7.2 Infrastruktur Ebene 2  
  
# 8. Querschnittliche Konzepte  
  
# 9. Entwurfsentscheidungen  
  
# 10. Qualitätsanforderungen  
 
## 10.1 Qualitätsbaum  
  
## 10.2 Qualitätszsenarien 
 
# 11. Risiken  
  
# 12. Glossar



  
