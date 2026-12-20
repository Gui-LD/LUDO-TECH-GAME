# 🎲 LUDO.EXE — Ludo Tech

Um jogo de Ludo desenvolvido em HTML, CSS e JavaScript, com interface tecnológica, visual neon e funcionamento diretamente no navegador.

O jogo permite partidas com até quatro cores, combinando jogadores humanos e CPU. Possui movimentação animada das peças, rolagem de dados, capturas, casas seguras, efeitos sonoros e música procedural.

## 🎮 Como jogar

1. Abra o arquivo `index(3).html` em um navegador moderno.
2. Na tela inicial, escolha quem jogará com cada cor:
   - Vermelho
   - Verde
   - Amarelo
   - Azul
3. Para cada cor, selecione:
   - **Humano:** jogador controlado pela pessoa.
   - **CPU:** jogador controlado pelo computador.
   - **Desligado:** cor que não participará da partida.
4. É necessário selecionar pelo menos dois participantes.
5. Clique em **INICIAR**.
6. Quando chegar sua vez, clique em **ROLAR DADO**.
7. Se houver mais de uma peça disponível para movimentar, clique em uma das peças destacadas no tabuleiro.

## 📜 Regras do jogo

- É necessário tirar 6 no dado para retirar um chip da base.
- Ao tirar 6, o jogador ganha outra jogada.
- Capturar um chip adversário concede outra jogada.
- Levar um chip ao centro também concede outra jogada.
- Casas com estrelas e casas de saída são seguras.
- Para chegar ao centro, é necessário obter o número exato no dado.
- Ao tirar três números 6 consecutivos, o jogador perde a vez.
- Se não houver movimentos possíveis, a vez passa ao próximo participante.

## 🏁 Objetivo

O objetivo é levar os quatro chips da sua cor até o centro do tabuleiro.

O primeiro participante que conseguir colocar todos os seus quatro chips no centro vence a partida.

## 🤖 Inteligência artificial

O jogo possui jogadores controlados pela CPU, que escolhem seus movimentos automaticamente.

A lógica de decisão considera:
- Prioridade para levar chips ao centro.
- Retirada de chips da base.
- Possibilidade de capturar adversários.
- Utilização de casas seguras.
- Risco de ser capturado por outros jogadores.
- Avanço dos chips pelo percurso.

## 🧰 Funcionalidades

- **Até quatro participantes:** combina jogadores humanos e CPU.
- **Configuração de participantes:** permite ativar ou desativar cada cor.
- **Rolagem animada do dado:** apresenta a sequência da rolagem antes do resultado.
- **Movimentação animada:** os chips percorrem as casas individualmente.
- **Captura de adversários:** chips capturados retornam à base.
- **Casas seguras:** protegem os chips contra capturas.
- **Jogadas extras:** concedidas em situações específicas.
- **Indicador de turno:** mostra qual participante está jogando.
- **Progresso individual:** exibe quantos dos quatro chips chegaram ao centro.
- **Registro de eventos:** apresenta mensagens sobre rolagens, capturas e chegadas.
- **Tela de vitória:** informa qual cor venceu a partida.
- **Novo jogo:** permite voltar à configuração dos participantes.

## 🔊 Áudio

O jogo utiliza a Web Audio API para produzir efeitos sonoros e música diretamente no navegador.

Inclui:
- Som durante a rolagem do dado.
- Efeitos de movimentação dos chips.
- Som ao retirar um chip da base.
- Efeito de captura.
- Som ao chegar ao centro.
- Música eletrônica procedural.
- Controles independentes para ativar ou desativar música e efeitos sonoros.

## 🎨 Interface

A interface apresenta um estilo tecnológico inspirado em terminais e sistemas digitais.

Características visuais:
- Tema escuro.
- Cores neon para diferenciar os quatro participantes.
- Tabuleiro desenhado com Canvas.
- Chips com efeitos de brilho e sombra.
- Animações de movimentação.
- Destaque para o participante da vez.
- Layout responsivo para diferentes tamanhos de tela.

## ⌨️ Controles

| Ação | Controle |
|---|---|
| Rolar o dado | Botão ou barra de espaço |
| Rolar o dado (alternativo) | Enter |
| Escolher um chip | Clique sobre o chip destacado |
| Novo jogo | Botão no cabeçalho |
| Ativar/desativar música | Botão Música |
| Ativar/desativar efeitos | Botão Sons |

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** interface, cores e responsividade.
- **JavaScript:** regras, lógica e inteligência artificial.
- **Canvas API:** desenho do tabuleiro e dos chips.
- **Web Audio API:** música e efeitos sonoros.
- **requestAnimationFrame:** animações e atualização visual.
- **DOM API:** gerenciamento dos controles e informações da partida.

## 🚀 Como executar

Não é necessário instalar bibliotecas ou configurar um servidor.

1. Baixe ou copie o arquivo `index(3).html`.
2. Abra o arquivo em um navegador moderno.
3. Escolha os participantes.
4. Clique em **INICIAR** e comece a jogar.

## 📁 Estrutura do projeto

```text
LUDO/
│
└── index(3).html
```

Toda a aplicação está concentrada em um único arquivo HTML, contendo estrutura, estilos, regras, inteligência artificial, áudio e renderização do tabuleiro.

## 📌 Observações

- O jogo funciona diretamente no navegador.
- Não depende de bibliotecas externas.
- A música e os efeitos sonoros dependem do suporte do navegador à Web Audio API.
- As partidas são executadas localmente.
- É possível jogar contra a CPU ou com outras pessoas no mesmo dispositivo.

---

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

---

Desenvolvido como uma experiência de Ludo para navegador, combinando diversão, estratégia, animações e uma identidade visual inspirada no universo tecnológico.
