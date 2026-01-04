# mini-van
I want to design and develop a kinda small robotic car (about the size to your knee) to do some automated driving. 
Currently, I'm just taking some notes. For that reason, they're going to be in German. Later i'll polish everything up and engineer a proper system on top of my thoughts. I have to stop working on this project for a short while (3 weeks) because I have class tests currently.

---
Stromversorgung durch eigenes Akku System durch 2 getrennte Werkzeugakkus (Repo seperat). 
Logik: Mini PC für Bildverarbeitung und Lidar verarbeitung sowie Ansteuerung.
Große MCU (Erstmal STM32H750) als Übersetzer von Mini-PC, Sicherheitsgarantie und Echtzeitreaktionen. 
Bremsen im Zugstyle, Fahrradgröße Vermutlich ordentliche Blockbremsen, angesteuert durch Elektromagnet
Dadurch hohe Geschwindigkeiten möglich
