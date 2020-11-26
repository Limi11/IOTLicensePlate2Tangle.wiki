### 1. Data from license plate to server (LORA -> TTN -> HTTP)
{
   "s": 0xFF,		// status                          
    "t": 23.5,		// temperatur
    "h": 70,		// humidity
    "p": 1000		// pressure
}
Daten sind verschlüsselt!
payload_raw mit base code 64 decodieren
https://cryptii.com/pipes/base64-to-hex

Anmerlung: welcher status beschreibet belegt und welcher besetzt? 1 & 0 ?


Daten von Server wenn gebucht (HTTP -> TTN -> LORA):
{
  "l": "LB:AB1234",
  “t”: 1234566		// time in unix timestamp
}


Daten für QR code (Kamera Smartphone App)  

LicensePlate2Tangle,uid=E24F43FFFE44C3FC


Daten für message IOTA message (Smartphone App -> IOTA Tangle -> Gateway):
{
“uid”:”E24F43FFFE44C3FC”
"lic": "LB-AB-1234",
“ts”: 1235489,   	// time in unix timestamp  
}

Anmerkung: te berechnen wir uns aus dem Betrag der Überweisung!

Daten für Request IOTA Adresse und Kalenderdaten (Smartphone App -> Gateway):

“uid”:E24F43FFFE44C3FC



Daten für Response IOTA Adresse und Kalender Daten: (Gateway -> Smartphone App)
{
“Adr”: “CVBCQHX9MUZZBZAZGOO9GYHWYBEZRMTWNXKBQHNSFETKUPHKHRGUYWLTSGXYAQEVLNI9XTQPTZAGOIUZH”,
“Tim”: unix
}
Daten für Streams: (Gateway -> IOTA Streams)
{

}
