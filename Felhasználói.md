# Felhasználói dokumentáció

Ebben a rövid ismertetőben bemutatjuk, hogy kell megfelelően működtetni a parkoló rendszer modelljét.

### Új kártya felvétele
A parkoló rendszer RFID kártyákkat használ az azonosításhoz. A rendszerhez új kártyákat lehet hozzáadni. Ehhez nyomja meg a kék gombot majd mikor megjelenik a "Kérem érintse a kártyát az érzékelőhöz..." felirat érintse a hozzáadni kívánt kártyát a kártyolvasó érzékelőjéhez. Ha az új kártya bekerült a rendszerbe azt a zöld lámpa felvillanása jelzi, illetve a kijelzőn megjelenik a "A kártya regisztrálása sikeresen megtörtént!" szöveg. Ellenkező esetben a piros lámpa villan fel és a kijelzőn "A kártya regisztrálása sikertelen volt!" szöveg látható. Abban az esetben ha a felvenni kívánt kártya már regisztrálva van a rendszerbe akkor azt a kijelzőn az "A kártya már regisztrálva van!" felirat és a piros lámpa felvillanása jelzi.


### Regisztrált kártya törlése
A rendszerben regisztrált kártyákat a piros gomb megnyomásával lehet törölni. Ehhez nyomja meg a piros gombot majd mikor a kijelzőn megjeleni a "Kérem érintse a kártyát az érzékelőhöz..." felirat érintse a törölni kívánt kártyát az olvasó érzékelőjéhez. Amint a törlés sikeresen megtörtént a kijelzőn az "A kártya törlése sikresen megtörtént!" felirat jelenik meg és felvillan a zöld lámpa, ellenkező esetben az "A kártya törlése sikertelen volt!" szöveg lesz látható a kijelzőn és a piros lámpa villan fel.

### A kapu használata
Amikor a rendszer érzékeli, hogy egy jármű megözelítette a sorompót a kijelzőn a "Kérem érintse a kártyát az érzékelőhöz..." felirat lesz látható. Ha olyan kártáyt érintünk az olvasóhoz, ami regisztrálva van a rendszerbe akkor a zöld lámpa felveillan a sorompó kinyílik, és addig nyitva marad, amíg a jármű ki nem ért a távolságérzékelő hatásköréből. Amikor olyan kártyát érintünk az olvasóhoz, ami még nincs regisztrálva a rendszerbe akkor a piros lámpa felvillan, a kijelzőn a "Nem regisztrált kártya! kérem regisztrálja a kártyát majd próbálja újra." felirat lesz látható és a sorompó csukva marad.