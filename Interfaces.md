### 1. Data from license plate to server (LORA -> TTN -> HTTP)
{ 
   <br> "s": 0xFF,		// status                     
    "t": 23.5,		// temperatur<br>
    "h": 70,		// humidity<br>
    "p": 1000		// pressure<br>
}<br>
Data is encrypted!<br>
encrypt payload_raw with base code 64<br>
https://cryptii.com/pipes/base64-to-hex<br><br>

### 2. Data from server to license plate when a booking is detected (HTTP -> TTN -> LORA):<br>
{<br>
  "l": "LB:AB1234",<br>
  “t”: 1234566		// time in unix timestamp<br>
}<br><br>


### 3. Data for QR code (Kamera Smartphone App)  <br>
LicensePlate2Tangle, uid=E24F43FFFE44C3FC<br><br>


### 4. Data for IOTA payment message (Smartphone App -> IOTA Tangle -> Gateway):<br>
{<br>
“uid”:”E24F43FFFE44C3FC”<br>
"lic": "LB-AB-1234",<br>
“ts”: 1235489,   	// time in unix timestamp  <br>
}<br>
Note: we calculate te from the amount of the transfer!<br><br>

### 5. Data from App to Server to get back IOTA address (Smartphone App -> Gateway):<br>
“uid”:E24F43FFFE44C3FC<br><br>


### 6. Response data from Server to App: (Gateway -> Smartphone App)<br>
{<br>
“Adr”: “CVBCQHX9MUZZBZAZGOO9GYHWYBEZRMTWNXKBQHNSFETKUPHKHRGUYWLTSGXYAQEVLNI9XTQPTZAGOIUZH”,<br>
“Tim”: unix<br>
}br><br>

### 7. Data for Streams: (Gateway -> IOTA Streams)<br>
{<br>
{'iot2tangle': [{'sensor': 'Temperature', 'data': [{'temp': '21.7'}]}, {'sensor': 'Humidity', 'data': [{'hum': '56.29'}]}, {'sensor': 'Pressure', 'data': [{'pres': '981.46'}]}, {'sensor': 'Status', 'data': [{'stat': '0x00'}]}, {'sensor': 'Bookings', 'data': [{'book': '[]'}]}, {'sensor': 'Address', 'data': [{'addr': 'OIJQLOQOSNQARUPBXRFZNUBMKQWCFDFIJEUATPUFRS9DTHFAMGFQNP9URLT9MRCP9XYVVMPIVNPULABHC'}]}], 'device': 'E24F43FFFE44C3FC', 'timestamp': '1606281388'}
}<br><br>
Note: We have forgotten to send our location information, this will be added soon!<br>
In the status field there is the information if there is a car detected by our sensor, but there can also be information about battery power or system failures, ... .
