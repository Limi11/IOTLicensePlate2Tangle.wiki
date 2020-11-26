### 1. Data from license plate to server (LORA -> TTN -> HTTP)<br>
{<br>
   "s": 0xFF,		// status<br>                      
    "t": 23.5,		// temperatur<br>
    "h": 70,		// humidity<br>
    "p": 1000		// pressure<br>
}<br>
Data is encrypted!<br>
encrypt payload_raw with base code 64<br>
https://cryptii.com/pipes/base64-to-hex<br><br>

### Data from server to license plate when a booking is detected (HTTP -> TTN -> LORA):<br>
{<br>
  "l": "LB:AB1234",<br>
  “t”: 1234566		// time in unix timestamp<br>
}<br><br>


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
