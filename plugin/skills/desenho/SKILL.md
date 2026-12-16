---
name: desenho
description: Direção visual da Bigorna. Use antes de criar ou mudar qualquer tela, para que o site tenha cara própria e não pareça feito por máquina, e para conferir as fotos da prévia.
---

# Desenho

Esta é a única autoridade de visual do projeto. Se a pessoa tem marca, a marca manda. `frontend-design` aprofunda o método; em conflito, vale o que está aqui.

## Primeiro a ideia
É ela que separa um site que a pessoa mostra para os outros de um site só correto. Cor, letra e enfeite não são ideia.

Olhe para o negócio e procure uma coisa física: um objeto que só existe ali, um gesto que todo cliente faz, o que o nome quer dizer, o que se vê da porta. Escreva três frases assim e fique com a menos óbvia que dê para construir:

> A primeira tela **é** um(a) ___, que ___ quando a pessoa ___.

Como isso soa em outros ofícios (não reaproveite, é só para pegar o jeito):
- Restaurante japonês: a primeira tela é o pano da porta, que o vento balança e a mão levanta para mostrar a comida.
- Costureira: é uma fita métrica que atravessa a tela e corre junto com a rolagem, marcando cada serviço.
- Sebo: é uma prateleira de lombadas, e cada lombada puxada é uma seção.

Provas de que é ideia, e não enfeite:
1. Trocando o nome do negócio por outro do ramo ao lado, deixa de fazer sentido.
2. Ocupa mais da metade da primeira tela e o título faz parte dela, em vez de ficar ao lado.
3. Responde ao toque, ao mouse ou à rolagem, e parada já é bonita e legível.
4. É uma peça só, em `src/components/`, com o nome da coisa (`Noren.tsx`, `FitaMetrica.tsx`), feita com CSS, SVG e fotos. Gaste nela o capricho que pouparia do resto.

Ela reaparece pequena em mais um ou dois lugares (divisória, confirmação, ícone do site). Todo o resto da página fica quieto. Anote-a na primeira linha de Visual do `PROJETO.md`: `Ideia única: ...`. Se a pessoa pediu sobriedade, ou o assunto é delicado (saúde, luto, justiça), a ideia fica calma, mas existe. Sistema interno dispensa.

## Antes do código
Escreva para você, em poucas linhas:
- **Assunto**: material, ferramenta, lugar e ritmo deste negócio.
- **Cores**: de 4 a 6, com função. Uma cor de marca, usada com economia.
- **Letra**: uma ou duas famílias, com motivo. `usar_fontes` põe no projeto qualquer uma do Google Fonts. Fuja das que todo mundo usa: Inter, Roboto, Poppins, Montserrat, Playfair, Fraunces, Instrument Serif, Space Grotesk.

**Cores que funcionam**: duas que combinam ocupam quase tudo; a terceira, inesperada, só aparece no que deve ser clicado. **Pares de letra gratuitos** para começar a pensar, não para repetir: Nunito Sans com Bowlby One, Oswald com uma manuscrita, Familjen Grotesk com Young Serif, Bricolage Grotesque sozinha, Hanken Grotesk com Gloock, Archivo larga com Archivo.

**De onde tirar a cor**: de uma coisa física do negócio, e não do clima que ela dá. O azul do azulejo da padaria, o laranja da lona da oficina, o verde do jaleco. O fundo pode ser branco limpo, cor forte ou tom frio; escolha, não caia no creme.

## Estrutura: monte a ideia e varie o ritmo
Arranjos de abertura que seguram uma ideia. Texto de um lado, foto do outro e dois botões não está na lista: é o que todos fazem, e `fotografar` acusa como defeito.
- **Letra como imagem**: título enorme, de 12 a 18% da largura, cortando ou encostando numa foto.
- **O produto em uso**: cardápio, tabela, agenda ou tela de verdade já no topo, e não uma promessa sobre ela.
- **Mosaico**: de três a cinco fotos em tamanhos diferentes, com o título ocupando uma das casas.
- **Faixa e índice**: título curto e, logo abaixo, os serviços em lista grande que já levam a cada um.
- **Cartaz**: cor da marca chapada, uma forma ou recorte, uma frase.

Nas seções seguintes, nunca repita o mesmo arranjo duas vezes seguidas. Alterne largura cheia e coluna estreita, claro e cor, lista e imagem. Lista com linha fina costuma vencer cartão. Uma seção inteira na cor da marca dá fôlego. Título grande é grande de verdade: `clamp(2.75rem, 7vw, 6rem)`, entrelinha perto de 1. Largura útil até 1200, com margem de 20 no celular e de 48 a 80 no computador: conteúdo colado na borda parece defeito.

## Fotos
`buscar_fotos` em inglês, com a coisa e não o conceito: "sourdough loaf", não "quality". Todas com a mesma luz e temperatura; se destoarem, use menos. Recuse letreiro em outra língua, marca de terceiros, sorriso de banco de imagem e gente apresentada como se fosse da equipe. Têm cerca de 960 de largura: ficam nítidas até uns 1000 pixels, então para largura cheia prefira dividir o espaço. Corte com `object-cover` e proporção escolhida. Texto sobre foto só com fundo que garanta leitura. Sem foto boa, use letra, cor e forma: melhor nenhuma que uma genérica.

Pergunte: este desenho serviria igual para outro negócio qualquer? Se sim, refaça.

## Sinais de site feito por máquina, evite
- Fundo creme, bege ou marfim com título em serifa, com qualquer cor de apoio: é o vício mais comum, principalmente para comida, casa e artesanato. Fundo quase preto com um verde ou laranja aceso; roxo com azul em degradê.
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

## Como as pessoas usam
- Menos opções, decisão mais rápida. Uma ação principal; o resto em segundo plano.
- As pessoas esperam que funcione como os outros sites: carrinho, menu e login onde sempre estão.
- O que está perto parece junto. Separe com espaço antes de usar linha ou caixa.
- Alvo importante é grande e perto do polegar.
- Só um destaque por tela. Dois destaques são nenhum.
- Resposta em menos de 0,4 segundo, ou mostre que está andando.
- O sistema carrega a complexidade: CEP preenche o endereço, telefone aceita qualquer formato.
- Tarefa longa mostra quanto falta. O final (confirmação, obrigado) merece capricho.

## Piso de qualidade
- Desenhe para 390 de largura primeiro. Nada rola para o lado. Alvo de toque com 44 de altura.
- Texto a partir de 16 no celular, contraste de 4,5 para 1, linha com até 75 caracteres.
- Foco visível, campos com rótulo, um só título principal por página.
- Imagem com largura e altura declaradas, em webp ou avif, e só a primeira carrega sem `loading="lazy"`.
- Use as cores do tema (`bg-marca`, `text-suave`, `border-linha`); não espalhe valores soltos.

## Conferir a foto
`fotografar` com `inteira` no computador e no celular. Corrija todos os DEFEITOS medidos. Depois dê nota de 0 a 10, como um diretor de arte que não fez este trabalho:
1. Em três segundos dá para saber o que é, para quem e o que fazer?
2. A ideia única aparece na primeira tela sem precisar explicar? Alguém contaria dela para outra pessoa?
3. Parece deste negócio ou de qualquer um?
4. O ritmo varia ou são blocos iguais empilhados?
5. O celular foi desenhado ou só encolheu?
6. Há espaço morto, texto cortado, foto repetida ou alinhamento torto?

Escreva as três piores coisas que viu e corrija. Abaixo de 8 na primeira tela, refaça a abertura com outra estrutura em vez de remendar. No máximo duas voltas; depois o gosto da pessoa decide.
