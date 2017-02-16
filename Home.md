# Planung

## Hardware (Nodes)

TODO

## Software (auf den Nodes)

TODO

## Backend (Luftdaten API)

Die Sensordaten müssen von TTN in Richtung [[luftdaten.ino API|https://github.com/opendata-stuttgart/meta/wiki/APIs]] geschickt werden. Dazu brauchen wir einen Service, der die Daten aus dem MQTT Stream rausholt und in Richtung luftdaten.info schickt.

Es bietet sich an, **eine** TTN Application dafür anzulegen und alle Teilnehmer als Collaboratoren hinzuzufügen. 

Und dann wären das die Möglichkeiten, um die Daten nach luftdaten.info zu verschicken:

* Eigener Service, der auf den MQTT subscribed und die Daten periodisch via HTTP verschickt
* via [[TTN Integrations|https://www.thethingsnetwork.org/docs/platforms/]] 
* ...?

Aktuell sind die TTN Integrations der vermutlich beste Weg, aber das müsste noch genauer diskutiert und evaluiert werden.