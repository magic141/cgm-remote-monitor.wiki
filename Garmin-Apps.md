List of Garmin Error Codes:
http://developer.garmin.com/downloads/connect-iq/monkey-c/doc/Toybox/Communications.html

****CGM Watch 2 (Nightscout meets Garmin) by andreas-may****

*URL muss ohne http:// und token eingegeben werden
*Zeichen hinter der TLD erzeugen Fehlermeldung. Daher keine Tokenübergabe möglich

Fehlermeldungen:
* Fehler -104
  + wenn keine Bluetooth Verbindung besteht

* Fehler -300
  + Wenn URL mit http:// startet
  + Wenn keine Internetverbindung besteht

* URL? / Nightscout? 
  Wenn URL mit / endet

****Nightscout Widget by Phimby****
*Unter Heroku ist site name ist die subdomain der Nightscoutinstallation: (http:// und .herokuapp.com müssen weggelassen werden)
*Menüpunkte Graphs und Setting sind vertauscht. (Settigs zeigt Graphs an und umgekehrt)
*Übergabe security token nicht möglich, das kein FQDN eingegeben wird

Fehlermeldungen:
* Fehler  -300
   +Wenn bei Heroku FQDN angegeben statt site-name