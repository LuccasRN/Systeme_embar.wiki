# TP1 – Configuration de l'ESP32 et adresse MAC

## 1. Ajouter le lien de l'ESP32 dans l'Arduino IDE

1. Ouvrir **Fichier > Préférences**.
2. Dans **URL de gestionnaire de cartes supplémentaires**, coller :

   ```text
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```

3. Cliquer sur **OK**.

## 2. Installer la bibliothèque ESP32

1. Ouvrir **Outils > Carte > Gestionnaire de cartes**.
2. Chercher **esp32**.
3. Installer **esp32 by Espressif Systems**.

## 3. Choisir la carte et le port

1. **Outils > Carte > esp32** : sélectionner le modèle de la carte (par exemple *ESP32 Dev Module*).
2. Brancher l'ESP32 en USB.
3. **Outils > Port** : sélectionner le port de la carte.

## 4. Trouver l'adresse MAC

Nous avons suivi le tutoriel [[Random Nerd Tutorials](https://randomnerdtutorials.com/get-change-esp32-esp8266-mac-address-arduino/)](https://randomnerdtutorials.com/get-change-esp32-esp8266-mac-address-arduino/).

1. Créer un nouveau croquis avec ce code :

   ```cpp
   #include <WiFi.h>

   void setup() {
     Serial.begin(115200);
     WiFi.mode(WIFI_STA);
     Serial.println(WiFi.macAddress());
   }

   void loop() {}
   ```

2. Cliquer sur **Téléverser**.
3. Ouvrir **Outils > Moniteur série** et choisir **115200 bauds**.
4. Appuyer sur le bouton **EN** de la carte.

## 5. Résultat

L'adresse MAC de notre ESP32 s'affiche dans le moniteur série : c8:f0:9e:e1:50:e8, ec:62:60:65:b9:e8