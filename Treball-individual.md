## 1. Introducció
L'objectiu d'aquesta pràctica és tractar amb la implementació de Phaser, tot en conjunt amb Vue, HTML i CSS. Fent servir aquestes eines per a desenvolupar un joc de memòria senzill.

## 2. Descripció del disseny del joc
Dins la web podem trobar dos modes de joc:
* El primer mode de joc consisteix en una única pantalla de memory, és una reconstrucció del joc que vam crear en la pràctica anterior en Vue però en aquest cas codificat per funcionar en Phaser.
* El segon joc consisteix en la mecànica principal del primer mode de joc, però amb la funcionalitat que la partida no acaba fins que no perds, el joc es configura a partir de la dificultat que tinguis seleccionada en les opcions, una vegada superis un nivell canviarà a un més difícil, si està en fàcil passarà a mitja, si està en mitja passarà a difícil, en el cas que estigui en difícil, es reduirà el temps que es mostren les cartes i s'augmentarà la penalització per error. Cada vegada que superis un nivell et donarà una puntuació depenent dels errors i de la quantitat de penalització del nivell, i en perdre es mostrarà el score obtingut que s'afegirà a un rànquing de puntuacions.

## 3. Descripció de les parts més rellevants de la implementació
Dins el codi tenim algunes parts rellevants, que es podrien treballar més tot i que com que no tinc un gran coneixement en JavaScript no sé si hi ha una altra forma millor d'implementar-ho. Com per exemple:

	let l_partida = null;
	if (sessionStorage.idPartida && localStorage.partides){
		let arrayPartides = JSON.parse(localStorage.partides);
		if (sessionStorage.idPartida < arrayPartides.length)
			l_partida = arrayPartides[sessionStorage.idPartida];
	}if (l_partida){
		this.level=l_partida.nivell;
		this.user=l_partida.username;
		var cartes_d = l_partida.nCartes;
		...
	else{
		var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard","rPunts":10}';
		this.user = sessionStorage.getItem("playerName","unknown");
		var options_data = JSON.parse(json);
		var cartes_d = options_data.cards;
		...
Aquest codi pertany a **game_infinite.js** on si el joc entra per partida nova carregarà d'una forma diferent a si entra per una partida guardada.

També he modificat el codi de **index.html** canviant tot el codi dels botons a accions de Vue, per poder facilitar la feina a l'hora de treballar amb Vue a fer el botó d'escollir joc dinàmic:

	<button class="menu-object" v-on:click="divideGame()">Phaser Game</button>
	<div  v-if="divided" class="menu-object">
		<button class="menu-object" id="mig_boto" v-on:click="mode1()">Mode únic</button>
		<button class="menu-object" id="mig_boto" v-on:click="mode2()">Mode infinit</button>
	</div>
	<button class="menu-object" v-on:click="load()">Load Game</button>
	<button class="menu-object" v-on:click="scoreboard()">Score Board</button>
	<button class="menu-object" v-on:click="options()">Options</button>
	<button class="menu-object" v-on:click="exit()">Exit</button>

Remarcar el fet de quan guanyes un nivell en el mode infinit:

	if (this.correct >= cartes_d){
		this.totalPunts+=this.score;
		this.score=100;
		this.level++;
		this.correct=0;
		if (cartes_d < 6) cartes_d++;
		if (dificultat == "easy"){dificultat = "normal";}
		else if (dificultat == "normal"){dificultat = "hard";}
		restaPunts += 1;
		console.log(options_data);
		sessionStorage.idPartida=null;
		var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard","rPunts":10}';
		var options_data = JSON.parse(json);
		options_data.cards = cartes_d;
		options_data.dificulty = dificultat;
		options_data.rPunts = restaPunts;	
		localStorage.setItem("config", JSON.stringify(options_data));
		this.scene.restart();
	}
En aquest codi podem veure com tracto de canviar les opcions, per tal de quan es torni a obrir l'escena agafi els nous valors desitjats, també en fer el sessionStorage.idPartida=null aconsegueixo dir-li al programa que no ha de tornar a obrir la partida, ja que ara no estem fent referència a la partida que havíem obert des de les partides guardades.

Una altra part important és el botó que he creat de guardat des de Phaser, la seva funció és comunicar al servidor que ha de guardar la partida amb les característiques actual del Phaser:

	const button = this.add.sprite(this.cameras.main.centerX , this.cameras.main.height - 200, 'boton');
	button.scaleX = .2;
	button.scaleY = .2;
        button.setInteractive();
        const buttonText = this.add.text(0, 0, 'SAVE', { fontSize: '64px', fill: '#000', fontWeight: 'bold'});
        Phaser.Display.Align.In.Center(buttonText, button);
        button.on('pointerdown', () => {
		let cards_p = {};
		let i=0;
		this.cards.children.iterate((card) => {
			cards_p[i] = card.active;
			i++;
		});
		let partida = {
			username: this.user,
			arraycards_s:arraycards,
			nCartes:cartes_d,
			restaPunts_s:restaPunts,
			temps_s:temps,
			cards_s: cards_p,
			correct:this.correct,
			score: this.score,
			totalP: this.totalPunts,
			nivell: this.level,
			infinite: true
		 };
		 let arrayPartides = [];
		 if (localStorage.partides) {
		   arrayPartides = JSON.parse(localStorage.partides);
		   if (!Array.isArray(arrayPartides)) {
			 arrayPartides = [];
		   } else {
			 let partidaExistente = arrayPartides.find(partida => this.user === partida.username);
			 if (partidaExistente) {
			   Object.assign(partidaExistente, partida);
			 } else {
			   arrayPartides.push(partida);
			 }
		   }
		 } else {
		   arrayPartides.push(partida);
		 }
		localStorage.partides = JSON.stringify(arrayPartides);
		loadpage("../");
        });
## 4. Conclusions i problemes trobats
El problema més gran ha sigut entendre ben bé com funcionava el Phaser i com havia de tractar els temps de la funció **setTimeout()**, una vegada vaig entendre com funcionava vaig poder avançar ràpidament cap al guardat de partides. Un cop començat amb el guardat de partides vaig tindre molts problemes per entendre com poder guardar les cartes que ja tenia eliminades, un cop vaig provar de fer un array de booleans vaig poder solucionar el problema poc a poc, tot i que cada vegada que aconseguia un petit avanç sortia un inconvenient, fins a arribar a la solució actual.

## 5. Enllaç a Bas
[https://bas.udg.edu/~u1981148/PracticaWeb/index.html](https://bas.udg.edu/~u1981148/PracticaWeb/index.html)