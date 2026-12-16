---
name: movimento
description: Animação e microinteração em sites e sistemas da Bigorna. Use quando a pessoa pedir algo animado, vivo, fluido ou "com cara de caro", e ao criar botões, menus, janelas, listas e transições.
---

# Movimento

Anime para explicar algo: o que mudou, de onde veio, o que responder. Se não explica nada, deixe parado. Quanto mais vezes por dia a pessoa vê, menos movimento.

## Escolha uma personalidade por projeto
| Jeito | Duração | Curva | Para |
|---|---|---|---|
| Sóbrio (padrão) | 150 a 250 ms | `cubic-bezier(0.2,0,0,1)` | sistemas, saúde, serviços |
| Elegante | 300 a 500 ms | `cubic-bezier(0.4,0,0.2,1)` | marca, arquitetura, moda |
| Brincalhão | 150 a 300 ms | `cubic-bezier(0.175,0.885,0.32,1.275)` | infantil, comida, festa |

Guarde a curva e até três durações como variáveis em `src/styles.css` e use só elas.

## Regras
- Resposta ao toque em até 100 ms. Botão pressionado encolhe para 0,97.
- Entrada desacelera, saída acelera e dura menos. Nada linear, exceto barra de progresso e giro.
- O que abre cresce a partir de onde foi tocado (`transform-origin`).
- Lista entra em sequência, 30 a 50 ms entre itens, 400 ms no total, e só na primeira vez.
- Anime apenas `transform` e `opacity`. Nunca largura, altura, margem ou `transition: all`.
- A pessoa pode interromper: prefira transição de CSS, que aceita mudar no meio, a animação com quadros fixos.
- Um momento marcante por página: a ideia única do guia `desenho` se mexendo. O resto é discreto.
- Sob `prefers-reduced-motion`, troque deslocamento por simples aparecer. O modelo inicial já desliga tudo; não remova.
- O conteúdo existe sem a animação. Texto que só aparece quando o script roda some no Google e na foto da prévia.

## O mínimo que todo site leva
Botão e link que respondem ao toque, menu do celular que abre com suavidade, foto que aproxima de leve ao passar o mouse (até 1,03) e a ideia única reagindo à mão ou à rolagem. Para algo ligado à rolagem sem script: `animation-timeline: view()` dentro de `@supports`, partindo de um estado já legível.

## Com o quê
CSS resolve quase tudo. Para narrativa presa à rolagem, `gsap`. Cena 3D com `three` só se o produto pedir, carregada depois do texto e com imagem parada no celular fraco.

## Nomes que ajudam a pedir
Exagero, antecipação, continuidade (os detalhes assentam depois), elástico no limite, arco, ação secundária, pico e fim. Se a pessoa descrever "aquele efeito que…", devolva o nome e mostre na prévia.
