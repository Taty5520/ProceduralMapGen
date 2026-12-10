# ProceduralMapGen

Téma: top-down rougelike játék unityben
generálási módszerek:.
1: "négyzetrácsos" generálás: 
- felosztjuk a játékteret n egyenlő(pl 9) téglalap és egy téglalap vagy szoba vagy üres hely(The Binding of Isaac szobageneráláshoz hasonló)
- feltétel: a szobáknak összefüggő térképet kell alakítani
- nincs folyosógenerálás, az egymás melletti szobák között ajtó/átjáró van, ellenőrizni kell hogy összefüggő-e a szoba és ne legyen elérhetetlen szoba


2: "game of life" generálás: 
- egy nagy mátrixba(pl 100x100) random 0(padló) és 1(fal) számokat generálni
- ellenőrizzük a cellákat és ha 4+ szomszédos cella fal akkor ő is fal, ha nem akkor padló
- dinamikusabb pálya, lehet több szabály a változatosság kedvéért(pl bevezethető a 2-es ami árok lenne amin át lehet látni és lőni csak nem lehet rálépni), különböző falformákat lehetne belerakni
- kell egy ellenőrzés az összefüggőség és az elzárt szobák elkerülésére
- állítható lenne a sűrűsége a falaknak(30% fal-70% padló)
- flood fill(az árok falnak minősülne)
- a szobagenerálás után a padló részekre tárgyakat, bútorokat és ellenfeleket is kell generálni, fontos, hogy a szűk helyekre ne rakjon semmit nehogy elzárja a játékos útját

3: "négyzetrácsos extended":
- a négyzetrácsos módszer csak nagyobb térben és nem feltétel, hogy a szobák összefüggő térképet alakítsanak
- a szobák kijáratai folyosókkal lennének összekötve(Enter the Gungeon mintájára)

1.,3.- generálásnál előre kialakított szobák
 
assetpack amit találtam és hasznos lehet:
https://pixelfrog-assets.itch.io/tiny-swords