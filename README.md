# madlibhu
Madlib party játék helyi csatlakozással és pár ai generált sztorival

**Játék indítása: https://vergilcd.github.io/madlibhu/**

[![A játék három képernyője: főoldal, QR-kódos csatlakozás és egy kész sztori](kepernyokep.png)](https://vergilcd.github.io/madlibhu/)


## Szókitöltő partijáték v1.7.0

Magyar Mad Libs játék társaságoknak, telefonra. Egyetlen fájl: `index.html`.

### Játékmenet

1. Valaki megnyitja az oldalt, és elindít egy játékot.
2. A többiek beolvassák a QR-kódot, és beírják a nevüket.
3. Mindenki válaszol a neki jutó kérdésekre.
4. A játék kisorsolja a mesélőt, aki felolvassa a sztorit. A nevek egy részét nem kérdezi meg, oda véletlenszerűen valamelyik játékos kerül.

Internet nélkül, egyetlen körbeadott telefonnal is játszható. A főoldalról a sztorik véletlen szavakkal kitöltve is végignézhetők.

### Közzététel GitHub Pagesen

1. Töltsd fel az `index.html` fájlt a repository gyökerébe.
2. Settings > Pages > Source: Deploy from a branch, Branch: `main`, mappa: `/ (root)`, Save.

### Hogyan működik?

A telefonok egy nyilvános MQTT-közvetítőn át üzennek egymásnak (`broker.emqx.io`, tartalékként `broker.hivemq.com`), saját szerver nem kell. A nevek és szavak AES-GCM titkosítással mennek, a kulcs a QR-kódban lévő link `#` utáni részében van. Akinek megvan a link, be tud lépni a szobába. A telefonok pár másodpercenként egyeztetik az állást, így aki rövid időre kiesik, visszatérve magától felzárkózik.

A közvetítők ingyenes tesztszolgáltatások, elérhetőségükre nincs garancia. A címek az `index.html` `BROKERS` sorában cserélhetők.

### Felhasznált könyvtárak

- [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.18.1, MIT
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4, MIT
