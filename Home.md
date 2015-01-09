Apache Tomcat install: http://tomcat.apache.org/download-70.cgi
Apache Tomcat am besten version 7

oder xammpp installieren -> enthält auch tomcat

*.war Datei in webapps Ordner des Tomcats kopieren -> Tomcat starten -- catalina_start.bat(Hauptverzeichnis)

url-Zugriff auf Webservice:
localhost:8080/nameWarFile/vvtTrip?Parameter..
Bsp:http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTrip?fromType=STATION&from=%22Innsbruck%20Hauptbahnhof%22&toType=STATION&to=%22Kufstein%20Bahnhof%22

return: HTTP Status 200 --> OK --> ->> Response Body ist leer !!!
GET Anfrage: /vvtTripCosts möglich
Bsp:http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTripCosts?fromType=STATION&from=%22Innsbruck%20Hauptbahnhof%22&toType=STATION&to=%22Kufstein%20Bahnhof%22
!!!wichtig:fromType=STATION -->ohne""

Zeitdauer:
http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTripDuration?fromType=STATION&from=%22Innsbruck%20Hauptbahnhof%22&toType=STATION&to=%22Kufstein%20Bahnhof%22
42 Minuten

Mögliche Parameter für die GET-Anfragen(immer alle möglich)
(@RequestParam(value = "fromType", required = false, defaultValue = "ANY") final LocationType fromType,
@RequestParam(value = "from", required = false) final String from,
@RequestParam(value = "fromId", required = false) final String fromId,
@RequestParam(value = "toType", required = false, defaultValue = "ANY") final LocationType toType,
@RequestParam(value = "to", required = false) final String to,
@RequestParam(value = "toId", required = false) final String toId) throws IOException

/vvtTrip
/vvtTripCosts
/vvtTripDuration

Es kommt häufig vor, dass Start oder Ziel vom PTE nicht eindeutig identifiziert wird.

Im JSON-Response: 
Status steht im JSON Response und muss abgefragt werden: "status":"AMBIGUOUS","ambiguousFrom": --> heißt mehrere Stationen gefunden
Wenn AMBIGUOUS kann ausgewählt werden welche Station verwendet werden kann : 
[{"type":"STATION","id":"60162188","lat":47388572,"lon":11770420,"place":"Jenbach (Tirol)","name":"Putzsiedlung","identified":true},
{"type":"ADDRESS","id":null,"lat":-89994744,"lon":25034164,"place":"Jenbach (Tirol)","name":"Putzsiedlung","identified":true}]

Auswahl "id":"60162188" --> neue GET-Anfrage erstellen mit toId="60162188"	//wichtig id ist vom Type String
das selbe bei fromId

Sonderfall:
nur eine Haltestelle AMBIGUOUS: z.B.: "ambiguousFrom": ...
dann im JSON Response: "ambiguousTo":null

QueryTripsResult.Status.AMBIGUOUS
http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTrip?from=%22Innsbruck%20Angergasse%22&to=%22Jenbach%20Putzsiedlung%22


Anzeige der in der Nähe liegenden Stationen anhand des Längen- und Breitengrades:
http://localhost:8080/public-transport-service-1.0-SNAPSHOT/location/nearby2?lat=47583140&lon=12166157
Ergebnis:
{"header":{"serverProduct":"efa","serverVersion":"10.0.33.12","serverTime":1420808204585,"context":"0"},"status":"OK","stations":

/////////////////////////////////
Beispiele:

//Bsp:
http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTripCosts?&fromType=STATION&from=%22Innsbruck%20Angergasse%22&to=%22Jenbach%20Putzsiedlung%22&toType=STATION
Erg:10.899999618530273

http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTripCosts?&fromType=STATION&from=%22Innsbruck%20Hauptbahnhof%22&toId=60101169&to=%22W%C3%B6rgl%20Bahnhof%22&toType=STATION
11.699999809265137 euro

http://localhost:8080/public-transport-service-1.0-SNAPSHOT/vvtTripDuration?&fromType=STATION&from=%22Innsbruck%20Hauptbahnhof%22&to=%22W%C3%B6rgl%20Hauptbahnhof%22&toType=STATION
duration: 56min