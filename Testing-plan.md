# Testing plan of the application

## Scope
A tesztjeink az általunk megírt kódra fognak vonatkozni, a használt kriptográfiai könyvtárakat (pl. openssl), szervetechnológiát (nodejs és dependenciái) adottnak tekintjük.

## Approach

* Minden megírt kódot 2 olyan csapattag is ellenőriz, akik nem vettek részt a megírásában (az egyes részek külön branch-ben, pull request-ben két review-er elfogadása szükséges)
* A kritikus részekhez unit tesztek
* 

### CAFF parser
* Unit tesztek - minden függvényt
* Blackbox tesztek (előre kreált valid és különböző módon korrupt CAFF fájlokkal)
* valgrind a memóriaszivárgás kiszűrésére (mivel a képeket titkosítani is kell, ezért használni fogunk 3rd party kriptográfiai könyvtárat, amikben szokott lenni memóriaszivárgás, ezért külön a saját kódunkat is ellenőrizzük, mockolva a 3rd party-t és élesben is, mock nélkül)
* Statikus analízis tool-lal - nem maradhat egy warning sem
* Fuzzing - valid és invalid CAFF fájlokból kiindulva