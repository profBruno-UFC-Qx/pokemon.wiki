### Ideias

- [X] Classe Pokemon
* Atributos: nome, apelido, sexo, nivel, hp, numero

- [X] Inventário de pokebolas

* Lista simples ?
* Atributos do inventário já que os tipos são fixos

- [x] Tipos de pokebolas

* `enum` para modelar os tipos de pokebolas existentes
* método abstrato para calcular a chance de capturar um pokemon (parâmetros: pokemon level, pokemon hp e level no treinador?)

- [ ] Pokedex

* Lista de pokemons vistos
* Lista de pokemons capturados
* Quantidade de pokemons capturados
* Usar interfaces para notificar a pokedex sobre pokemons vistos/capturados

- [ ] Inventário 2.0 com diferentes tipos de itens / Bag

* **Design Pattern Builder** para inicializar o inventário
* HashMap ?
* Tipos de itens de acordo com o momento em que podem ser usados ? (Interfaces) ?
  * Itens que podem ser usados nas batalhas x itens que podem ser usados em qualquer momento

- [ ] Máquina de estados para modelar os estados do jogo

* Modo mapa e modo de batalha
* Máquina de estados interno ao modo batalha
* Interface para definir a especificação dos estados

- [ ] Mapa

* Adicionar outros atores
* Implementar movimentação de atores não controlados pelo jogador
* Atualizar função de renderizar para que diversos objetos sejam mostrados no mapa

### Decisões tomadas

- Classe Pokemon
  - v0.0.3 = nome, apelido, sexo(`enum`), nivel
  - v0.0.4 = atributos adicionados: pvAtual, pvMax, velocidade, peso e altura, taxaDeCaptura

- Inventário de pokebolas
  - v0.0.3 = Lista simples (10 itens fixos sem possibilidade de adicionar mais durante o jogo)

- Tipos de pokebolas
  - v0.0.3 = Pokebolas modeladas com herança
  - v0.0.4 = Pokebolas modeladas com classes abstratas
    - Dois subtipos: Pokebolas que afetam a taxa de captura e Pokebolas que afetam o pokemon capturado