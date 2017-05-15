# **1. Einführung und Ziele**  
Diese Dokumentation beschreibt die Softwarearchitektur einer verteilten komponentenbasierten Verkehrssimulation. Die beschriebene Architektur wurde von den Erstellern dieses Dokumentes entworfen und berücksichtigt alle notwendigen Anforderungen für diese Simulation.
 
## **1.1 Aufgabenstellung**  
Das Ziel dieses Projekts ist das Entwerfen, Implementieren und Dokumentieren einer Verkeherssimulation, die diverse Anforderungen erfüllen soll, die im Dokument ,,Dokumentation Softwaredesign" in Kapitel 2 zu finden sind.

## **1.2 Qualitätsziele**  

  
## 1.3 Stakeholder

# 2 Randbedingungen
Folgende Randbedingungen sind zusätzlich zu den Punkte aus den Kapiteln 1.1 und 1.2 einzuhalten.

## 2.1 Technische Randbedingungen  
  
![Randbedingungen](https://github.com/sepeiFH/Fahrzeugsimulation/blob/master/sh.PNG)

## 2.2 Organisatorische Randbedingungen  
Für die Erstellung dieser Dokumentation gibt es keine konkrete Vorgabe, ob eine Wikiseite oder ein Worddokument verwendet werden soll, jedoch soll diese laufend versioniert werden (Historie) und die arc42-Template für dieses Projekt soweit wie möglich verwenden. Ebenso gibt es keine Richtlinien für die Erstellung von Graphiken oder für die projektinterne Kommunikation.


## 2.3 Konventionen  
  
# 3. Kontextabgrenzung  
Die folgenden Unterkapitel beschreiben den Aufbau dieser Simulation. Die Softwarearchitektur ist so aufgebaut (abstrakt), dass diese Erweiterungen (Module usw.) zulässt.  

## 3.1 Fachlicher Kontext  
  
## 3.2 Technischer- oder Verteilungskontext 

## 3.3 Externe Schnittstellen
Die Applikation verwendet ein Protokoll, damit eine Kommunikation mit anderen Simulationen (siehe Doku Sofwaredesign Kapitel 2) möglich ist. 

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



  
