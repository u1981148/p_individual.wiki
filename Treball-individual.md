## 1. Introducció
L'objectiu d'aquesta pràctica és tractar amb la implementació de Phaser, tot en conjunt amb Vue, HTML i CSS. Fent servir aquestes eines per a desenvolupar un joc de memòria senzill.

## 2. Descripció del disseny del joc
Dins la web podem trobar dos modes de joc:
* El primer mode de joc consisteix en una única pantalla de memory, és una reconstrucció del joc que vam crear en la pràctica anterior en Vue però en aquest cas codificat per funcionar en Phaser.
* El segon joc consisteix en la mecànica principal del primer mode de joc, però amb la funcionalitat que la partida no acaba fins que no perds, el joc es configura a partir de la dificultat que tinguis seleccionada en les opcions, una vegada superis un nivell canviarà a un més difícil, si està en fàcil passarà a mitja, si està en mitja passarà a difícil, en el cas que estigui en difícil, es reduirà el temps que es mostren les cartes i s'augmentarà la penalització per error. Cada vegada que superis un nivell et donarà una puntuació depenent dels errors i de la quantitat de penalització del nivell, i en perdre es mostrarà el score obtingut que s'afegirà a un rànquing de puntuacions.

## 3. Descripció de les parts més rellevants de la implementació
Dins el codi tenim algunes parts rellevants, que es podrien treballar més tot i que al no tindre un gran coneixement en JavaScript no se si es pot implementar d'una altre forma. Com per exemple:
>let l_partida = null;
if (sessionStorage.idPartida && localStorage.partides){
let arrayPartides = JSON.parse(localStorage.partides);
if (sessionStorage.idPartida < arrayPartides.length)
l_partida = arrayPartides[sessionStorage.idPartida];
}
if (l_partida){
this.level=l_partida.nivell;
this.user=l_partida.username;
...	
else{
var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard","rPunts":10}';
this.user = sessionStorage.getItem("playerName","unknown");
var options_data = JSON.parse(json);
var cartes_d = options_data.cards;

## 4. Conclusions i problemes trobats
