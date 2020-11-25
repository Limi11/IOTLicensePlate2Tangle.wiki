The intelligent parking sign consists of a STM32-L152RE Nucleo Board with a Lora Shield and an antenna. An E-Paper Display is used for the display to save energy. The energy will be provided by solar cells and a Lizium Ion battery. 
The parking sign communicates via LoRA with a public LoRA Gateway belonging to the Things Network. There is already a broad Things Network in Germany. Via HTTP the data is forwarded to a server (in our case AWS). The server runs a Python program that collects all data and sends it via HTTP gateway to IOTA streams. The Python server manages the parking calendar. As soon as a booking is available. ...

Translated with www.DeepL.com/Translator (free version)


![](https://i.postimg.cc/FHZV1hvW/Big-Concept-2.png)

![](https://i.postimg.cc/RZyV7HvN/licensep.jpg)