# Design (based on SDL)

<figure><img src="images/User_use-case.png"><figcaption>Felhasználó use case</figcaption></figure>
<figure><img src="images/Admin_use-case.png"><figcaption>Adminisztrátor use case</figcaption></figure>
<figure><img src="images/Adatfolyam.png"><figcaption>Adatfolyam ábra</figcaption></figure>

## Threat modeling

### Lehetséges támadások:

* Megszemélyesítés
  * Egy felhasználó egy másik felhasználónak adja ki magát - jelszóra vonatkozó követelmények (legalább 8 karakter, tartalmazzon legalább egy kisbetűt, legalább egy nagybetűt, legalább egy számot és legalább egy speciális karaktert); session control
     * Explicit kijelentkezik, akkor vége a session-nek
     * Ha becsukja az oldalt, vége a session-nek, de ez nem triviális, ezért időlimitet adunk: ha 5 percig nem aktív, akkor kijelentkeztetjük
     * Minden session új random session id-t kap
* Hamisítás
  * Képfeltöltésnél (megjegyzésnél, letöltésnél, törlésnél...) a feltöltést a támadó elkapja és módosítva küldi tovább a szervernek - SSL kapcsolat
  * Regisztrációnál módosított adatok beküldése - SSL kapcsolat
  * Adminisztrátor tevékenységét elkapják és módosítják - SSL kapcsolat
  * Regisztrációnál lehetséges olyan e-mailt megadni, ami nem az övé - e-mail verifikáció ezt megoldaná, de ettől eltekintünk a megvalósítás során
* Tevékenységek letagadása
  * Adminisztrátor indokolatlanul letöröl valakit - naplózás (read only)
  * "Nem én írtam azt a megjegyzést", "nem én töltöttem fel az a képet", "nem én töltöttem le"... - naplózás (időbélyeg, IP cím, tevékenység); naplózott tevékenységek:
     * Regisztráció
     * Bejelentkezés
     * Tranzakció
     * CAFF letöltés
     * CAFF feltöltés
     * CAFF törlés
     * Felhasználó törlés
     * Felhasználó adat módosítás/törlés
     * Megjegyzés írása
     * Megjegyzés törlése
* Információ szivárgás
  * Jelszavakhoz hozzáférés, ha valaki feltöri az adatbázist - jelszavakat nem tárolunk (csak hash + salt, salt kriptográfiailag biztonságos random szám generátorral előállítva és mentve az adatbázisba)
  * Képekhez való hozzáférés, ha valaki feltöri az adatbázist - titkosítás (egy master kulccsal, pl AES használatával)
* Szolgáltatás megtagadás
  * DDoS támadás az egyes komponensek ellen - túl sok kérés egységnyi időn belül, azonos IP címről -> captcha, de a router beállításaival és a szerver konfigurálásával nem foglalkozunk
* Jogosultsági szint emelése
  * Felhasználó adminisztrátori jogosultságokhoz jut - autorizációs komponens + session control + újabb adminisztrátort nem lehet létrehozni

### Amik még kellenek:
* Use case diagramok - Zsolti - 2020.10.11.
* Adatfolyam ábra - Ádám - 2020.10.11.
* Komponens diagram - TBD
* Szekvencia diagram - TBD

**Következő meeting: legkésőbb 2020.10.13. 20:00**