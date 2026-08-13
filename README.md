# Distancia entre dois pontos

## Enunciado

Peca ao utilizador as coordenadas de dois pontos P1(x1, y1) e P2(x2, y2) e calcule a distancia entre eles.

## Formato de entrada e saida

Output: `Distancia: <resultado com 2 casas decimais>`

## Notas de implementacao

- Formula: distancia = sqrt((x2-x1)^2 + (y2-y1)^2).
- Requer sqrt() de math.h - incluir #include <math.h> (a compilacao ja usa -lm).

## Avaliacao

Este exercicio e corrigido automaticamente a cada `push` para `main` (ver
separador **Actions** e depois **Releases** do repositorio para o resultado
detalhado). A pontuacao e composta por:

- **compiles** (10 pts) - o programa tem de compilar sem erros com `gcc main.c -o main -lm -Wall`.
- 4 casos de teste (10 pts cada) - o valor apresentado na saida tem de corresponder ao resultado esperado.

Se o compilador assinalar um aviso de formato (-Wformat), isso aparece
explicado na pagina de resultados - normalmente quer dizer que falta um `&`
antes de uma variavel no `scanf`, ou que o especificador (`%d`/`%f`) nao
corresponde ao tipo da variavel.

Podes submeter tantas vezes quantas quiseres antes do prazo; cada `push` gera
uma nova avaliacao.
