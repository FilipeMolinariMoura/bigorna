---
name: desenho
description: Direção visual do Canteiro. Use antes de criar ou mudar qualquer tela, para que o site tenha cara própria e não pareça feito por máquina, e para conferir as fotos da prévia.
---

# Desenho

Esta é a única autoridade de visual do projeto. Se a pessoa tem marca, a marca manda. `frontend-design` aprofunda o método; em conflito, vale o que está aqui.

## Antes do código
Escreva para você, em poucas linhas:
- **Assunto**: o que é próprio deste negócio (material, ferramenta, lugar, ritmo). É daí que sai a ideia visual.
- **Cores**: de 4 a 6, com função. Uma cor de marca, usada com economia.
- **Letra**: uma ou duas famílias, com motivo. Hospede em `public/` (woff2) e declare com `@font-face`.
- **Uma coisa memorável**: só uma. O resto fica quieto.

Pergunte: este desenho serviria igual para outro negócio qualquer? Se sim, refaça.

## Sinais de site feito por máquina, evite
- Fundo creme com serifa e terracota; fundo quase preto com um verde ou laranja aceso; roxo com azul em degradê.
- Fileira de três cartões iguais com ícone em quadradinho, em toda seção.
- Etiqueta em maiúsculas em cima de cada título. Uma palavra do título em outra cor ou itálico.
- Tudo centralizado, tudo com o mesmo canto arredondado e a mesma sombra.
- Seção que sobe com transparência a cada rolagem.
- Números grandes sem fonte, depoimentos genéricos, emoji no lugar de ícone.
- Travessão e frases como "soluções inovadoras" ou "leve seu negócio ao próximo nível".

## Texto
Diga o que é, para quem e o que fazer agora. O botão diz o que acontece: "Pedir orçamento", não "Enviar". Frase curta, verbo no presente, o vocabulário do cliente.

## Painéis e sistemas
Aqui a beleza é clareza. Densidade moderada, tabela quando há comparação, uma ação principal por tela. Sempre desenhe quatro estados: vazio, carregando, erro e muitos dados. Vazio ensina o próximo passo.

## Piso de qualidade
- Desenhe para 390 de largura primeiro. Nada rola para o lado. Alvo de toque com 44 de altura.
- Texto a partir de 16 no celular, contraste de 4,5 para 1, linha com até 75 caracteres.
- Foco visível, campos com rótulo, um só título principal por página.
- Imagem com largura e altura declaradas, em webp ou avif, e só a primeira carrega sem `loading="lazy"`.
- Use as cores do tema (`bg-marca`, `text-suave`, `border-linha`); não espalhe valores soltos.

## Conferir a foto
Fotografe computador e celular com altura 3000. Procure: texto cortado ou sobre imagem sem leitura, espaço morto, alinhamento torto, botão principal fora da primeira tela, algo que parece modelo pronto. Corrija no máximo duas rodadas e então mostre para a pessoa: o gosto dela decide.
