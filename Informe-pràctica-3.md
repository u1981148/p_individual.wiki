## Finalització de la pràctica 3.

En aquesta pràctica hem hagut de treballar amb javaScript i Vue per poder solucionar els requisits de la pràctica.

Bàsicament he hagut de modificar el codi de game_controller, tot i que he fet algunes modificacions en l'HTML i en js options, per tal de fer algunes petites modificacions per millor funcionament de la web.

* En el game_controller(s'ha modificat el següent codi per tal de aconseguir posar el numero de cartes desitgades per l'usuari):

> var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard"}';
> 
> options_data = JSON.parse(json);
> 
> this.num_cards = options_data.cards;

* En el game_controller(s'ha modificat el següent codi per tal d'aconseguir que les cartes es mostrin al cap d'un temps i que el watch no afecti):

> for (var i = 0; i < this.items.length; i++){
> 
>       this.current_card.push({ done: false, texture: this.items[i] });
> 
> }
> 
> mostrant = true;
> 
> setTimeout(() => {
> 
>      for (var i = 0; i < this.current_card.length; i++) {
> 
>               Vue.set(this.current_card, i, { done: false, texture: back });
> 
>               mostrant = false;
> 
>       }
> 
> }, 2000/(this.dificil));

* En el game_controller(s'ha modificat el següent codi per tal de modificar segons la dificultat):

> if (options_data.dificulty == "easy") {
> 
>       this.dificil = 1;
> 
> } else if (options_data.dificulty == "normal") {
> 
>       this.dificil = 2;
> 
> } else {
> 
>       this.dificil = 3;
> 
> }

El problema més gran que he tingut és adonar-me que havia de fer una modificació al afegint un bool watch, ja que he tingut la practica abans d'anar a practiques no tenia molt coneixement de que el watch hem podia afectar alhora de fer el created.

En conclusió he après a codificar millor en vue.