### Ideias

- [X] Classe Pokemon
* Atributos: nome, apelido, sexo, nivel, hp, numero

- [X] Inventário de pokebolas

* Lista simples ?
* Atributos do inventário já que os tipos são fixos

- [ ] Tipos de pokebolas

* `enum` para modelar os tipos de pokebolas existentes
* método abstrato para calcular a chance de capturar um pokemon (parâmetros: pokemon level, pokemon hp e level no treinador?)

- [ ] Pokedex

* Lista de pokemons vistos
* Lista de pokemons capturados
* Quantidade de pokemons capturados

- [ ] Inventário 2.0 com diferentes tipos de itens / Bag

* **Design Pattern Builder** para inicializar o inventário
* HashMap ?


### Decisões tomadas

- Classe Pokemon
  - v0.0.3 = nome, apelido, sexo(`enum`), nivel

- Inventário de pokebolas
  - v0.0.3 = Lista simples (10 itens fixos sem possibilidade de adicionar mais durante o jogo)

- Tipos de pokebolas
  - v0.0.3 = Pokebolas modeladas com herança