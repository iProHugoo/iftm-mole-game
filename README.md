# Mole Game

> Jogo de acertar a toupeira no navegador, com cadastro, três níveis e ranking.

| | |
|---|---|
| **Origem** | Faculdade (IFTM), disciplinas de Projeto Front-End Web JavaScript e Projeto Back-End Monolítico com ORM |
| **Situação** | Concluído (2021); fora do ar |
| **Tecnologias** | HTML · CSS · JavaScript · jQuery · Axios |
| **Servidor** | [iftm-mole-game-api](https://github.com/iProHugoo/iftm-mole-game-api) |

<img src="docs/print.jpg" alt="Jogo no nível fácil" width="760">

*Jogo no nível fácil.*

## Sobre o projeto

Versão para navegador do jogo de acertar a toupeira. A toupeira aparece num buraco sorteado, o jogador clica nela antes que mude de lugar e soma pontos até o tempo acabar.

O projeto juntou duas disciplinas: esta parte são as telas e o jogo, e a [API](https://github.com/iProHugoo/iftm-mole-game-api) guarda os jogadores e o ranking.

## Funcionalidades

- Entrada e cadastro de jogador.
- Três níveis de dificuldade, com tabuleiros de tamanhos diferentes.
- Botões para iniciar, pausar, parar e sair.
- Cronômetro e pontuação na tela.
- Ranking com os cinco melhores de cada nível.

| Nível | Tabuleiro | Buracos |
|---|---|---|
| Fácil | 3 × 3 | 9 |
| Médio | 5 × 5 | 25 |
| Difícil | 8 × 8 | 64 |

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| HTML e CSS | Telas e aparência |
| JavaScript | Regras do jogo |
| jQuery | Monta o tabuleiro e trata os cliques |
| Axios | Conversa com a API |
| `localStorage` | Lembra o jogador entre uma tela e outra |

## Como funciona

1. O jogador escolhe o nível, e o tabuleiro é montado com o número certo de buracos.
2. Ao iniciar, começam 10 segundos de jogo. A cada 1,18 segundo a toupeira aparece em outro buraco sorteado.
3. Cada clique na toupeira vale 1 ponto e troca a imagem, para o mesmo acerto não contar duas vezes.
4. No fim, a pontuação aparece na tela e vai para a API, junto com o nível e o jogador.

```mermaid
flowchart LR
    A[index.html<br>entrada] --> C[game.html<br>jogo]
    B[cadastro.html] --> A
    C --> D[ranking.html]
    A & B & C & D <--> E[Mole Game API]
```

## Estrutura de pastas

```
index.html      entrada
cadastro.html   cadastro de jogador
game.html       o jogo
ranking.html    ranking por nível
js/game.js      regras do jogo
js/login.js     entrada e cadastro
js/ranking.js   lista dos melhores
css/            aparência
img/            buraco, toupeira e toupeira acertada
```

## Como rodar

**Só para jogar:** baixe o projeto e abra o `game.html` no navegador. Não precisa instalar nada, e a pontuação aparece no fim, mas não é salva.

**Com cadastro e ranking:** ligue a [Mole Game API](https://github.com/iProHugoo/iftm-mole-game-api) no seu computador e, nos arquivos `game.js`, `login.js` e `ranking.js` da pasta `js/`, troque o endereço da API por `http://localhost:8080`.

## Limitações

- O servidor original saiu do ar. Sem trocar o endereço, entrada, cadastro e ranking não funcionam.
- A conferência da senha é feita no navegador, o que só serve para estudo.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
