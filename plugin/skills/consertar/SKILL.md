---
name: consertar
description: Método para achar e corrigir defeitos em projetos do Canteiro. Use quando algo não funciona, a prévia não monta, uma tela aparece quebrada ou a pessoa diz que "parou".
---

# Consertar

1. **Entenda o sintoma.** O que a pessoa fez, o que esperava, o que viu. Um print ajuda.
2. **Veja com seus olhos.** `fotografar` a página, `ver_registros` do lugar certo (prévia ou site), `banco_consultar` se envolve dado.
3. **O que mudou?** Compare com a última versão boa em `ver_projeto`.
4. **Uma hipótese por vez.** Diga para você qual é a causa e qual evidência a prova. Sem evidência, não mude código.
5. **Conserte a causa**, no menor trecho possível. Não aproveite para reescrever.
6. **Prove.** Monte, repita o caminho que falhava e só então diga que resolveu.

Se o site no ar está quebrado e afeta clientes, primeiro volte: `voltar_versao` para a última boa, mostre, publique com o sim da pessoa. Depois investigue com calma.

Depois de três tentativas sem sucesso, pare. Reveja a hipótese do zero e conte para a pessoa, em linguagem comum, o que já descartou.

Enganos comuns: banco criado depois da prévia (monte de novo); segredo salvo depois da prévia (monte de novo); página nova com caminho diferente do nome do arquivo; código de servidor importado no topo de uma tela.
