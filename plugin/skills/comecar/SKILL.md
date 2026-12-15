---
name: comecar
description: Começa um projeto novo no Canteiro, da conversa inicial à primeira prévia. Use quando a pessoa pedir um site ou sistema que ainda não existe.
---

# Começar um projeto

## Descubra quatro coisas
Pergunte só o que ainda não foi dito, de preferência numa mensagem só:
1. O que é o negócio e para quem.
2. O que a pessoa que entra deve conseguir fazer (chamar no WhatsApp, pedir orçamento, agendar, comprar, entrar no painel).
3. O que já existe: logo, cores, fotos, textos, site ou Instagram atual.
4. Quem vai cuidar disso no dia a dia e o que essa pessoa precisa ver.

Se ela já contou o bastante, não pergunte: comece.

## Devolva o combinado em linguagem comum
De quatro a oito linhas: páginas, o que cada uma faz, o que fica guardado, quem entra no painel e o que fica para depois. Peça um sim. Sugira uma primeira versão pequena que já serve para usar.

## Monte
1. `criar_projeto` com nome curto, que vira endereço.
2. Logo e fotos: `pedir_arquivo`. Não trave por isso; siga e encaixe depois.
3. Leia o guia `desenho` e defina cores e fontes em `src/styles.css` antes da primeira tela.
4. Troque título e descrição em `src/routes/__root.tsx`. Crie `public/favicon.svg`.
5. Escreva a página principal com o conteúdo verdadeiro.
6. `montar_previa`, `fotografar`, corrija, mostre.

## Como o projeto é por dentro
- Páginas: `src/routes/`. `index.tsx` é a inicial; `contato.tsx` vira `/contato`. Cada uma usa `createFileRoute("/contato")` com `head` próprio (título e descrição).
- Navegação interna com `Link` de `@tanstack/react-router`.
- Peças repetidas: `src/components/`. Ícones: `lucide-react`.
- Não edite `src/routeTree.gen.ts` nem troque o `vite.config.ts`.
- Pacote novo: acrescente em `package.json` com versão exata, e só se fizer falta de verdade.
