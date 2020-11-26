The intelligent parking sign consists of a STM32-L152RE Nucleo Board with a Lora Shield and an antenna. An E-Paper Display is used for the display to save energy. The energy will be provided by solar cells and a Lizium Ion battery. <br>
The parking sign communicates via LoRA with a public LoRA Gateway belonging to the Things Network. There is already a broad Things Network in Germany. Via HTTP the data is forwarded to a server (in our case AWS). The server runs a Python program that collects all data, checks the license plates iota addresses for bookings and sends the whole information via Keppy and the HTTP Streams gateway to IOTA streams. The Python server manages the parking calendar. As soon as a booking is available, he will send a message over the Thing Network back to the parking meter which will show the new license which is allowed to park. <br>
If the parking lot is free, there will be a QR-Code shown on the IOT license plate. There is already a simple prototype app available which can scan the code and request the server for the iota address. The user can choose a parking time, pay for it and gets the feedback from the IOT license plate. It will show the license of the costumer for the payed time.  



![](https://i.postimg.cc/FHZV1hvW/Big-Concept-2.png)

![](https://i.postimg.cc/RZyV7HvN/licensep.jpg)