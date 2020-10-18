Welcome to the PictoGraphy wiki!

# Design (based on SDL)

A követelmények értelmezését követően két use case-t tudunk megkülönböztetni a rendszerben. Az első, amikor egy sima felhasználó lehetséges tevékenységeit vesszük szemügyre. A második esetben pedig egy adminisztrátor tevékenyégeit vizsgáljuk. Úgy véljük, hogy az adminisztrátor igazából egy többletfunkciókkal rendelkező felhasználó, így közel azonos lehetőségei vannak. Lényegi eltérés, hogy adminisztrátor felhasználót nyilván nem lehet regisztrálni, és az adminisztrátor tud adatokat módosítani, törölni, valamint hogy "mezei" felhasználó csak a saját képét törölheti, másét nem. Ezen funkcióktól eltekintve a két use case lényegében megegyezik, hisz szemléletünk szerint az adminisztrátor ugyanúgy véleményezhet képeket, és feltölthet saját képeket, vagy akár másokét letöltheti (mint ahogy ez a valóságban is nagy fórumokon szokás). Mindezek alapján a két elkészült use case-ünk az alábbiak szerint néz ki:
<figure><img src="images/User_use-case.png"><figcaption>Felhasználó use case</figcaption></figure>
<figure><img src="images/Admin_use-case.png"><figcaption>Adminisztrátor use case</figcaption></figure>


<figure><img src="images/Adatfolyam.png"><figcaption>Adatfolyam ábra</figcaption></figure>

A kérések az interneten keresztül érkeznek a webszerver felé. Ez az első számú veszélyzóna, mivel itt a rendszer határán átmenő kérések érkeznek. Ezért, minden kérést, még a feldolgozás előtt authentikálni kell, hogy a kérő megfelelő jogosultsággal rendelkezik-e a kérés végrehajtására, a kérés tárgya létezik-e, stb.

A kérések közül a legkomplexebb a CAFF fájl feltöltése, mivel ott egy összetett bemenetről van szó, ami korrupt lehet, ezért először teljes vizsgálat szükséges, hogy a feltölteni kívánt bájtsorozat megfelel-e a CAFF fájl specifikációjának. Amennyiben megfelel, előnézetet kell generálni hozzá, ami megjeleníthető lesz a webes interfészen. Mindezek után, az előnézettel együtt le kell tárolni a CAFF adatbázisban.

Az adatbázis-kérések között is határvonal húzódik, bár a terveink szerint az adatbázis a rendszer része lesz, viszont az adatbázis kéréseket, mivel felhasználói inputok is szereplnek bennük, mindenképpen ellenőrizni kell. Ezért ezt is kritikus résznek ítéltük meg.

<figure><img src="images/Login_admin_user.png"><figcaption>Bejelentkezés admin és user fiókkal</figcaption></figure>

A továbbiakban mind a felhasználót, mind az adminisztrátort bejelentkezettnek tekintjük, így a fenti szekvenciát nem másoltuk be az összes többi szekvencia elejére.

<figure><img src="images/Adat_modositas_torles.png"><figcaption>Adatok módosítása és törlése</figcaption></figure>
<figure><img src="images/CAFF_feltoltes.png"><figcaption>CAFF fájl feltöltése</figcaption></figure>
<figure><img src="images/CAFF_letoltes.png"><figcaption>CAFF fájl letöltése</figcaption></figure>
<figure><img src="images/CAFF_torles.png"><figcaption>CAFF fájl törlése</figcaption></figure>
<figure><img src="images/CAFF_kereses.png"><figcaption>CAFF fájl keresése</figcaption></figure>
<figure><img src="images/Megjegyzes_CAFF_fajlhoz.png"><figcaption>Megjegyzés fűzése egy CAFF fájlhoz</figcaption></figure>

## Architektúra tervek
Komponens diagram:
<figure><img src="images/komponens_d.png"><figcaption></figure>

Az interface-ek leírása:
* **Felhasználói fiók létrehozása:** ezen az interface-n hozunk létre felhasználói fiókokat, amelyek segítségével a felhasználó késobb be tud jelentkezni a webáruházba.
* **Bejelentkezés:** itt tud a felhasználónév és jelszó megadása után bejelentkezni a webáruházba a felhasználó, ezek megadása után a rendszer ellenőrzi, hogy jogosult-e a felhasználó a belépésre.
* **Felhasználói adatok módosítása:** ezen keresztül lehet változtatni a felhasználói adatokat.
* **Felhasználói fiók törlése:** ezen az interface-n keresztül lehet egy felhasználói fiókot annak minden adatával együtt törölni, a rendszer integritása érdekében (mivel van aki az adott felhasználó képeit megvásárolta) az általa feltöltött képek megmaradnak.
* **Kijelentkezés:** a bejelentkezett felhasználó ezen az interface-n keresztül tud kijelentkezni a rendszerből.
* **CAFF állomány feltöltése:** a felhasználó vagy az adminisztrátor ezen az interface-n keresztül tud CAFF állományokat feltöltetni. A feltöltendő állományokat minden esetben a Caff Parser ellenőrzi.
* **CAFF állomány keresése:** ezen keresztül lehet egy konkrét CAFF állományt név szerint keresni.
* **CAFF állomány törlése:** a felhasználó (amennyiben ő töltötte fel) vagy az adminisztrátor törölhet a rendszerből a kiválasztott CAFF állományt.
* **CAFF állomány letöltése:** ezen az interface-n keresztül lehet CAFF állományt vásárolni, és letölteni.
* **CAFF állományok listázása:** ezen keresztül érhetik el és böngészhetik a felhasználók a CAFF állományok előnézeti képeit.
* **megjegyzés írása CAFF állományokhoz:** a kiválasztott CAFF állományhoz a felhasználó és az adminisztrátor megjegyzéseket írhat.
* **CAFF állományhoz írt megjegyzés törlése:** a CAFF állományhoz írt bármelyik megjegyzést csak az admin törölheti.

A komponensek leírása:
* **Felhasználó menedzsment:** a felhasználói adatbázist kezeli.
* **Felhasználói adatbázis:** a regisztrált felhasználók és adminok adatait tárolja.
* **CAFF állomány menedzsment:** az összes CAFF állománnyal kapcsolatos műveletet (beleéertve a CAFF állomány validálását és feldolgozását a CAFF Parser segítségével) hajtja végre.
* **CAFF Parser:** feltöltéskor a CAFF állományokat dolgozza fel, validálja őket, kiszedi a META adatokat, előnézeti képet generál.  
* **Naplózás:** egy központi naplózást valósít meg, amelybe a rendszerben történt eseményeket menti.
* **CAFF adatbázis:** a rendszerben megtalálható CAFF állományokat tárolja.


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
  * Felhasználó adminisztrátori jogosultságokhoz jut - authorizáció minden kérés előtt + session control (lásd feljebb) + újabb adminisztrátort nem lehet létrehozni