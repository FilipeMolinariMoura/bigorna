---
name: sistema
description: Banco de dados, login, formulários, painel, pagamento, e-mail e WhatsApp na Bigorna. Use antes de guardar qualquer dado ou criar área restrita.
---

# Sistema

## Regra que não se quebra
O navegador nunca fala com o banco. Todo dado passa por função de servidor, que confere a entrada e a permissão.

```ts
// src/lib/pedidos.ts
import { createServerFn } from "@tanstack/react-start";
import { z } from "zod";

// publico: o visitante envia o próprio pedido pelo site
export const criarPedido = createServerFn({ method: "POST" })
  .inputValidator(z.object({ nome: z.string().trim().min(2).max(120), telefone: z.string().trim().min(10).max(20) }))
  .handler(async ({ data }) => {
    const { banco } = await import("./banco.server");
    await banco()`insert into pedidos (nome, telefone) values (${data.nome}, ${data.telefone})`;
    return { ok: true };
  });

export const listarPedidos = createServerFn({ method: "GET" }).handler(async () => {
  await (await import("./acesso.server")).exigirPessoa();
  const { banco } = await import("./banco.server");
  return banco()<{ id: string; nome: string }[]>`select id::text, nome from pedidos order by criado_em desc limit 200`;
});
```

- Toda função de servidor ou começa com `exigirPessoa()` ou leva na linha de cima `// publico: motivo`. Sem um dos dois a prévia não monta. `publico` só para o que um estranho pode ver ou fazer: enviar formulário, ver horário livre. Nunca para lista de clientes, pedidos ou pessoas, mesmo que assim a trava passe.
- Valores sempre dentro de `${}` do `` sql`` ``. Nunca junte texto para formar consulta.
- Arquivo com segredo ou banco termina em `.server.ts` e é importado dentro do `handler`.
- Esconder o botão não protege. Quem protege é `exigirPessoa()` na função, inclusive para editar e apagar.
- Se cada pessoa só vê o que é dela, filtre por `pessoa.id` na consulta, vindo da sessão e nunca do navegador.

## Antes de dar por pronto, tente quebrar
Troque o número do registro na chamada e veja se vem o dado de outra pessoa (é a falha mais comum). Chame a função sem entrar na conta. Mande texto com `<script>`, aspas e 10 mil letras. Envie o formulário vinte vezes. Nada disso pode vazar, gravar lixo ou derrubar. Não use `dangerouslySetInnerHTML` com texto que veio de alguém.

## Banco
`banco_alterar` cria tabelas e guarda o histórico em `banco/`. Toda tabela com `id bigint generated always as identity primary key`, `criado_em timestamptz not null default now()`, `not null` e `check` onde couber, e índice nas colunas de busca. Datas em `timestamptz`, dinheiro em centavos (`bigint`).

A prévia e o site usam o mesmo banco. Com o site no ar, só acrescente; para remover coluna, primeiro publique o código que não a usa.

## Receitas
- **Formulário público**: campo invisível para robô (se vier preenchido, responda ok e não grave), limite de envios por hora contado no banco, aviso de sucesso claro, e o dado aparece no painel.
- **Login e painel**: `adicionar_login`, depois `convidar_pessoa`. Não há cadastro aberto; se o negócio precisar, converse antes.
- **Agenda**: restrição única no horário no banco, não só na tela. Grave com fuso `America/Sao_Paulo`.
- **Pagamento**: página hospedada do provedor (Stripe, Mercado Pago). Nunca receba número de cartão. Só marque como pago pelo aviso do provedor com assinatura conferida, e trate aviso repetido. Comece no modo de teste.
- **E-mail**: serviço próprio (Resend, por exemplo) com a chave em `pedir_segredo`. Se o envio falhar, o dado já tem de estar salvo.
- **WhatsApp**: o mais simples é um link `https://wa.me/55DDDNUMERO?text=...`. Envio automático exige serviço contratado.

## Provar que funciona
Nunca entregue dizendo "falta testar". `testar` clica e preenche como uma pessoa:
1. O cliente: preencha com nome "Teste Bigorna", envie e espere o texto de sucesso.
2. A equipe: `como_equipe: true`, caminho `/painel`, e espere "Teste Bigorna" aparecer. Faça também a ação principal do painel.
3. O erro: envie vazio, ou repita o mesmo horário, e veja se a mensagem ajuda.
4. Sem login, `/painel` tem de mandar para a entrada.

Apague o que o teste gravou, pelo nome exato. Se falhar, `ver_registros`. A foto do painel também passa pela conferência do guia `desenho`.
