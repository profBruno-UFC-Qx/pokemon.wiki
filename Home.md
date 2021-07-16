### Ideias

- [X] Classe Pokemon
  - [ ] Atributos: nome, apelido, sexo, nivel, hp, numero

- [X] Inventário de pokebolas
  - [X] Lista simples ?
  - [ ] Atributos do inventário já que os tipos são fixos

- [X] Tipos de pokebolas
  - [ ] `enum` para modelar os tipos de pokebolas existentes
  - [X] método abstrato para calcular a chance de capturar um pokemon (parâmetros: pokemon)

- [X] Pokedex
  - [X] Lista de pokemons vistos
  - [X] Lista de pokemons capturados
  - [X] Quantidade de pokemons capturados
  - [X] Usar interfaces para notificar a pokedex sobre pokemons vistos/capturados

- [ ] Inventário 2.0 com diferentes tipos de itens / Bag

* **Design Pattern Builder** para inicializar o inventário
* HashMap ?
* Tipos de itens de acordo com o momento em que podem ser usados ? (Interfaces) ?
  * Itens que podem ser usados nas batalhas x itens que podem ser usados em qualquer momento

- [X] Máquina de estados para modelar os estados do jogo
  - [X] Modo mapa e modo de batalha
  - [X] Interface para definir a especificação dos estados
* Máquina de estados interno ao modo batalha


- [ ] Mapa

* Adicionar outros atores
* Implementar movimentação de atores não controlados pelo jogador
* Atualizar função de renderizar para que diversos objetos sejam mostrados no mapa

- [X] Classe treinador
  - [X] Objeto do tipo Pokedex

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
  - v0.0.5 = Pokebolas podem ser ordenadas já que a classe pokebola passou a implementar a interface **Comparable**

- Máquina de estados
  - v0.0.5 = Máquina de estado baseado em uma pilha (Deque). Modos: Mapa, Batalha e Menu (Pokedex). Estados definidos por meio de uma interface.

- Pokedex
  - v0.0.5 = Utilizando interface e o padrão observer, o estado de batalha notifica a Pokédex do treinador sobre pokemons vistos e capturados.
    - Funcionalidades: Pokemons vistos e Pokemons capturados
  - v0.0.6 = List, Set e HashSet utilizados
    - Funcionalidade de mostrar quantos Pokemons por especie foram capturados incluída

- Treinador
  - v0.0.5 = Inicialmente possui os atributos que determinam sua localização no mapa e um atributo do tipo pokedex