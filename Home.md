# Alapkód

Az alábbi kódban inicializálásra kerülnek a szükséges alapkönyvtárak.
`#include "FirebaseESP8266.h"
 #include <Adafruit_NeoPixel.h>
 #include <ESP8266WiFi.h>
 #include <DHT.h>`

Meghatározzuk a világításhoz szükséges paramétereket, továbbá, hogy melyik lábra érkezik adat.
`#define PIN       D2
 #define NUMPIXELS 8
 Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);`

Az alábbiakban meghatározzuk a radiátorhoz szükséges paramétereket, melyik lábra érkezik adat.
`#define PINH       D4
 #define NUMPIXELSH 8
 Adafruit_NeoPixel heat(NUMPIXELSH, PINH, NEO_GRB + NEO_KHZ800);`

Hőmérséklet mérő inicializálása:
`#define DHTPIN D3
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);`

Megadjuk a Wifire való csatlakozáshoz a szükséges SSID-t és Wifi jelszót:
`const char* ssid2 = "Vodafone-4DBE";
const char* password2 = "Cc5fvxrdsuEr";

const char* ssid = "Galaxy S10 MrB";
const char* password = "Morvai15";`

Az adatbázis elérését szolgáló objektum:
`FirebaseData firebaseData;`

Megadjuk a lámpa színéhez és fényerősségéhez tartozó értékeket:
`uint8_t redValue = 100;
uint8_t greenValue = 100;
uint8_t blueValue = 100;
uint8_t brightness = 50;
bool isAuto = false;
bool LEDisOn = true;`
