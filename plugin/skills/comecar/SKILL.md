---
name: comecar
description: Começa um projeto novo na Bigorna e leva de um único pedido até a prévia pronta. Use quando a pessoa pedir um site ou sistema que ainda não existe.
---

# Do pedido à prévia, sem parar

A pessoa disse uma frase. Ela espera ver um site pronto, não um questionário. Só pergunte antes se não der para saber qual é o negócio.

## 1. Decida (para você, sem mostrar)
- Quem chega, com que dúvida, e o que deve fazer ao sair: uma ação principal.
- A ideia única da primeira tela: guia `desenho`, "Primeiro a ideia". Escreva as três frases antes de escolher cor, letra ou foto; as fotos que você busca servem a ela.
- Páginas e seções: guia `paginas`. Visual: guia `desenho`.
- O que guarda dado: só o que o pedido exige. Agenda, pedidos, cadastro ou painel pedem o guia `sistema`.
- O que falta saber. Não invente: vai vazio em `src/lib/negocio.ts` e vira a pergunta do final.

## 2. Prepare
1. `criar_projeto` com nome curto, que vira endereço.
2. `usar_fontes` e, em paralelo, de duas a quatro `buscar_fotos` com termos diferentes. Escolha pelo olho; `guardar_fotos` só das que vão entrar.

## 3. Escreva tudo numa leva
Um `escrever_arquivos` com:
- `src/lib/negocio.ts`: nome, frase e o que a pessoa contou. Mantenha os campos e o `linkWhatsapp`.
- `src/styles.css`: troque as cores e mantenha o resto. Texto, botão e link já com contraste.
- `src/components/`: a peça da ideia primeiro, depois topo, rodapé e o resto. `src/routes/`: as páginas.
- o ícone do site, `favicon` em formato SVG dentro de `public/`: uma forma simples da marca, legível em 16 pixels.
- `PROJETO.md`, a memória do projeto: Para quem e para quê, Páginas, O que fica guardado, Visual (regras que dá para conferir), Decisões e pendências com data. Sem senha nem dado de cliente.

Site inteiro, com texto final em todas as seções. Nada de "em breve", enchimento ou botão que não leva a lugar nenhum. O bloco que depende de dado vazio não aparece: `{negocio.endereco && ...}`. Confira que a página continua bonita sem ele.

## 4. Confira e melhore
1. `montar_previa`, depois `fotografar` com `inteira` em computador e celular.
2. Faça a conferência do guia `desenho` e corrija numa leva só. Os defeitos medidos são obrigatórios.
3. Se grava dado ou tem login, `testar` o caminho do cliente e o da equipe, como manda o guia `sistema`.
4. `criar_capa`, `montar_previa`, fotografe de novo a página inteira nas duas telas. Se ainda houver algo claramente errado, mais uma volta. Depois entregue.

## 5. Entregue
O link primeiro. Diga o que foi testado de verdade. Em até cinco linhas: a ideia da primeira tela, com o convite para mexer nela, e o que o site tem. Depois, numa lista só, o que falta: WhatsApp, endereço, horário, fotos próprias (`pedir_arquivo`), preços. Diga que as fotos são de acervo, se forem. Termine com uma sugestão concreta do próximo passo e lembre que nada está no ar até ela mandar publicar.

## Como o projeto é por dentro
- Páginas: `src/routes/`. `index.tsx` é a inicial; `contato.tsx` vira `/contato`. Cada uma usa `createFileRoute("/contato")({ head: () => ({ meta: [{ title }, { name: "description", content }] }), component })`.
- O `__root.tsx` já monta título, descrição, imagem de compartilhamento e ícone a partir de `negocio`. Não precisa mexer.
- Navegação interna com `Link` de `@tanstack/react-router`. Importe com `@/`.
- Ícones: `lucide-react`. Ele não tem ícones de marcas (WhatsApp, Instagram): desenhe um SVG próprio ou use só texto.
- Cores e letras do tema: `bg-fundo`, `text-texto`, `text-suave`, `bg-marca`, `text-sobre-marca`, `border-linha`, `font-titulo`, `font-texto`. Cor nova entra nos dois blocos de `styles.css`.
- A página é montada primeiro no servidor: nada de `window`, data de hoje ou número aleatório direto no desenho; use `useEffect`.
- Não edite `src/routeTree.gen.ts`, `src/fontes.css` nem o `vite.config.ts`.
- Biblioteca nova, só se fizer falta, entra na lista de dependências do projeto com versão exata. Conferidas: `motion` 14.14.0, `gsap` 3.15.1, `embla-carousel-react` 8.6.0, `recharts` 3.11.3, `three` 0.187.0.
