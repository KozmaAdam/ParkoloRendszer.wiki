# Fejlesztői dokumentáció

## Hardware specifikáció

* Arduino Uno
* Ultrasonic Sensor HC-SR04
* RFID-MFRC522
* Tower Pro Micro Servo SG90
* LCD Kijelző 16x2
* 2 LED

## Software specifikáció

* Arduino IDE
* Tinkercad - https://www.tinkercad.com/

## Tervezési fázis

A tervezési fázis során azt a célt tűztük ki, hogy egy parkoló rendszer beléptetőjét valósítjuk meg. A legelső lépésben ki kellett találnunk, hogy milyen eszközökkel szeretnénk megvalósítani a projektet. Az alap ötlet az volt, hogy egy RFID olvasóval végezzük az azonosítást, illetve mindenképpen szerettük volna, hogy ne csak LED-ek legyenek a visszajelzés formái, hanem egy LCD kijelzőn is követni lehessen a folyamatot. Ezenkívül az autók érkezésének az érzékelését egy ultrahangos seznzor segítségével oldottuk meg. A sorompó nyitását és záródsát pedig egy micro szervómotor végzi.

## Felmerülő problémák

A projekt készítése során többször is előfordult az a probléma, hogy a szervó motor ismeretlen okok miatt jelet kap és 0 pozícióra akar állni, attól függetlenül, hogy már abban van.
Az LCD kijelző használata során előfordult olyan eset, amikor egy írási művelet után beakadt egy ciklus és a kijelzőn memóriaszemét jelent meg.
Az ultrahangos szenzor a fejlesztés során egyes esetekben egyáltalán nem mért távolságot. Ezt többszöri újraindítás segítségével tudtuk csak kiküszöbölni.
Az RFID olvasó néhány esetben nehezen olvassa be a kulcstartót.

## Fejlesztett kódok részletezése

> Fejfájl include-ok

#include <MFRC522.h> -> <br/>
#include <MFRC522Extended.h> <br/>
#include "SPI.h" <br/>
#include <Servo.h> <br/>
#include <Wire.h> <br/>
#include <LiquidCrystal_I2C.h> <br/>
#include <NewPing.h> <br/>

> Változók és konstansok definiálása

```
#define SS_PIN 10 <br/>
#define RST_PIN 9

int green_led = 4; <br/>
int red_led = 5;

int trigPin = 7; <br/>
int echoPin = 8; <br/>
int maxDistance = 20;

const String regiszteredCard = "73:5F:AA:09";
```

> Osztályok példányosítása

```
NewPing sonar(trigPin, echoPin, maxDistance);

LiquidCrystal_I2C lcd(0x27, 16, 2);

MFRC522 rfid(SS_PIN, RST_PIN);

Servo myservo;
```

> Setup metódus

```
void setup() { <br/>
  Serial.begin(9600); <br/>
  SPI.begin();
  
  lcd.begin(); <br/>
  lcd.backlight();
  
  rfid.PCD_Init();
  
  pinMode(green_led, OUTPUT); <br/>
  pinMode(red_led, OUTPUT);
  
  myservo.attach(6); <br/>
  myservo.write(0); <br/>
}
```

> Loop metódus

```
void loop() {
  lcd.clear();
  if (sonar.ping_cm() < 20 && sonar.ping_cm() > 0) // A kód csak akkor fut le ha a szenzor 20 cm távolságon belül érzékel
  {
    lcd.clear();
    lcd.print("Kerem a kartyat");
    delay(500);

    if (!rfid.PICC_IsNewCardPresent() || !rfid.PICC_ReadCardSerial()) // Ha nincs az RFID olvasóhoz érintve kártya akkor újraindul a loop.
    {
      return;
    }
  
    String strID = "";
    for (byte i = 0; i < 4; i++) {
      strID +=
        (rfid.uid.uidByte[i] < 0x10 ? "0" : "") + // Az strID string-ben ha a tag i-edik eleme nagyobb 16 akkor lecseréljük 0-ra.
        String(rfid.uid.uidByte[i], HEX) + // majd itt átváltjuk hexadecimális számmá
        (i != 3 ? ":" : ""); // minden 3. karakter helyére  :-ot írunk.
    }
    strID.toUpperCase();
    delay(500);
   
    if (strID.indexOf(regiszteredCard) >= 0)
    {
      // Ha a beolvasott kártya benne van az strID-ban akkor engedélyezzük a belépést
      // az LCD-re kiírjuk a szöveget, elforgatjuk 90°-kal a szervót felkapcsoljuk a LED-et majd 5 másodperc után vissza állítjuk az állapotukat.
      lcd.clear();
      lcd.print("Kartya elfogadva"); 
      digitalWrite(green_led, HIGH);
      myservo.write(90);
      delay(5000);
      digitalWrite(green_led, LOW);
      myservo.write(0);
    }
    else
    {
      // Ha a beolvasott kártya nincs benne az strID-ban akkor elutasítjuk a belépést
      // a piros ledet felkapcsoljuk 5 másodpercig és az LCD-re kiírjuk a szöveget
      lcd.clear();
      lcd.print("Kartya elutasitva");
      digitalWrite(red_led, HIGH);
      delay(5000);
      digitalWrite(red_led, LOW);
    }
  } 
}
```

## Képek a projektről

![Above](https://github.com/KozmaAdam/ParkoloRendszer/blob/main/wiki_images/Above.jpg)

![Insert Card](https://github.com/KozmaAdam/ParkoloRendszer/blob/main/wiki_images/Insert_card.jpg)

![Access Denied](https://github.com/KozmaAdam/ParkoloRendszer/blob/main/wiki_images/Acces_denied.jpg)

![Access granted](https://github.com/KozmaAdam/ParkoloRendszer/blob/main/wiki_images/Acces_granted.jpg)