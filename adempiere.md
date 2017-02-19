{{Vorlage:Adempiere:Header}}
[[Category:Adempiere|A]]

[http://de.wikipedia.org/wiki/Client-Server-Modell Client-Server-Architektur], bestehend aus zwei oder drei Schichten. Siehe auch [http://de.wikipedia.org/wiki/3-Tier-Architektur#Schichtenarchitekturen_nach_Anzahl_Schichten].

= drei Schichten =
[[Bild:Bcab4 PT image002.gif|thumb|3-Tier-Architektur (SAP)]]
Klassische 3-Tier-Architektur:
* [[Adempiere:GUI]] auf Client-Seite gibt es mehrere Web-GUI Varianten
* [[Adempiere:Applikationsserver]]
* [[Adempiere:DBMS|Datenbank]]-Schicht: [[Adempiere:PostgreSQL]], [[ADempiere:Oracle]], [[ADempiere:MySQL]]

beim [[#swing_Client]] entfällt der Applikationsserver.

Zu einer 3-Tier-Architektur bei Adempiere gab es Überlegungen (http://www.adempiere.com/Adempiere_Architecture_3_tier).

== Web-GUI ==
[[Bild:AdempiereWebUI.PNG|thumb|WebUI admin]]
[[Bild:370LTSmit354aDaten-Server.png|thumb|old UI]]
es gibt mehrere Varianten im Browser ADempiere zu starten
* [http://de.wikipedia.org/wiki/Java_Web_Start WebStart] über das [http://www.oracle.com/technetwork/java/javase/download-spec-142476.html jnlp V.? Protokoll]:  
** adempiere.jnlp 
** adempiereDirect.jnlp
* applet
* Download des [[#swing_Client]]
* Web Application
** ADempiere ZK webUI/Posterita
** ADempiere old UI HTML (alpha) und (alternative adempiere/WStart)

== Applikationsserver ==
mitgeliefert wird ein älterer [[Adempiere:JBoss]]