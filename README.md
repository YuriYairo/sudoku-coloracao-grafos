# Sudoku como coloração de grafos

Atividade 4 – resolução de Sudoku 9×9 por coloração de grafos, com interface web que funciona no computador e no celular.

**Acesse o produto:** `https://yuriyairo.github.io/sudoku-coloracao-grafos/`

## Funcionalidades

- Escolha da quantidade de pistas iniciais (de 17 a 81).
- Geração de um tabuleiro válido com as pistas sorteadas aleatoriamente.
- Resolução por algoritmo de coloração de grafos, com um clique.
- Pistas (fundo escuro) e números encontrados pelo algoritmo (fundo colorido) visualmente distintos.
- Tempo de execução e número de tentativas de cor exibidos.
- Animação opcional da ordem em que os vértices são coloridos.
- Visualização do grafo (81 vértices, 810 arestas); ao tocar numa célula, seus 20 vizinhos são destacados.
- Verificação de unicidade da solução.
- Níveis com cronômetro regressivo: Fácil (45 pistas, 20 min), Médio (35, 15 min), Difícil (28, 12 min) e Hardcore (22, 10 min). O modo Livre mantém o controle de pistas e um cronômetro progressivo.
- Preenchimento manual: selecione uma célula e digite 1–9 (0 ou Backspace apaga), use as setas ou o teclado numérico na tela. Números em conflito ficam em vermelho e, ao completar um tabuleiro válido, o jogo termina com uma comemoração.
- Linhas mais grossas separam os nove blocos 3×3.
- Geração de novos tabuleiros e novas simulações quantas vezes quiser.
- Cinco paletas (Azul, Escuro, Papel, Floresta e Rosa), salvas no navegador; o tema escuro é escolhido automaticamente se o aparelho usa modo escuro.
- Sons gerados pela Web Audio API (sem arquivos de áudio): cada número tem uma nota, com efeitos ao gerar, resolver e trocar de paleta. Dá para desligar o som.
- Animações: células "viram" ao gerar o tabuleiro, crescem ao receber um número, uma onda de pulsos mostra os vizinhos ao tocar numa célula e uma onda de celebração marca o fim da resolução (respeita `prefers-reduced-motion`).

## Modelagem

Um Sudoku é um grafo `G = (V, E)`:

- **Vértices:** as 81 células.
- **Arestas:** ligam células na mesma linha, coluna ou bloco 3×3. Cada vértice tem grau 20, então `|E| = 81·20/2 = 810`.
- **Cores:** os números de 1 a 9.
- **Pistas:** vértices pré-coloridos, que não podem mudar.

Resolver o Sudoku é encontrar uma coloração própria do grafo com 9 cores que respeite as cores pré-definidas.

## Algoritmo

Usa **DSATUR com backtracking**:

1. Escolhe o vértice não colorido com maior grau de saturação (número de cores distintas já usadas pelos vizinhos). Empate: maior número de vizinhos ainda não coloridos.
2. Tenta cada cor ainda livre para esse vértice (cada tentativa é contada).
3. Se um vértice fica sem cor disponível, desfaz a última atribuição e tenta outra cor.

## Geração do tabuleiro

1. Sorteia permutações de 1–9 em três blocos diagonais.
2. Completa o tabuleiro com o próprio algoritmo de coloração (resultado: uma solução completa válida).
3. Mantém apenas `k` células sorteadas como pistas. Como as pistas vêm de uma solução válida, o tabuleiro tem pelo menos uma solução.

A unicidade não é garantida automaticamente; o botão **Verificar unicidade** executa o algoritmo procurando até duas soluções.

## Validação

Após resolver, o programa confere que todas as células têm valor de 1 a 9, que nenhuma aresta liga dois vértices de mesma cor e que as pistas originais foram mantidas.

## Como executar

Não há dependências. Abra o arquivo `index.html` no navegador, ou publique com GitHub Pages.

## Estrutura

```
index.html   # interface, geração e algoritmo (HTML + CSS + JavaScript)
README.md
```
