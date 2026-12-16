# Canteiro

Crie, publique e mantenha sites e sistemas completos conversando com o Claude em português, sem saber programar.

Um pedido basta. O Claude decide o que o site precisa, escolhe fotos livres e fontes, desenha as telas, cria o banco de dados, o login e o painel, monta uma prévia num endereço próprio, olha o resultado no computador e no celular, testa como um cliente faria, corrige e, quando você disser que pode, põe no ar. Se não gostar, volta para uma versão anterior.

## Instalar
1. No Claude, abra **Personalizar**, **Plugins**, **Adicionar marketplace** e cole `FilipeMolinariMoura/canteiro`. Instale o Canteiro.
2. Conecte o conector Canteiro e digite o código de acesso. O acesso hoje é por convite.
3. Escreva: *quero um site para a minha padaria, com pedidos pelo WhatsApp*.

Prefere só o conector? Em **Personalizar**, **Conectores**, **Adicionar conector personalizado**, cole `https://canteiro.romainsidesales.com/mcp`. Os guias vêm junto.

No Claude Code: `/plugin marketplace add FilipeMolinariMoura/canteiro` e `/plugin install canteiro@canteiro`.

## O que vem dentro
- **Conector**: 27 ferramentas para criar, editar, buscar fotos e fontes, ver, testar, publicar, voltar versão, cuidar do banco, do login e do domínio.
- **Guias em português**: começar, páginas, desenho, referência, movimento, sistema, consertar e pôr no ar.
- **Guias técnicos públicos**: desenho e conferência de telas, Postgres, funções de servidor, acessibilidade e busca. Origem, versão e licença em [TERCEIROS.md](plugin/TERCEIROS.md).
- **Dois revisores** para Claude Code e Cowork: visual e segurança.

## Cuidados embutidos
- Publicar é recusado se houver chave secreta no código ou texto de enchimento.
- Senhas e chaves entram por um link seguro, nunca pela conversa.
- Cada projeto tem banco e senha próprios.

## Dados e suporte
O conector envia ao servidor do Canteiro os arquivos e pedidos dos seus projetos. A busca de fotos manda só o termo buscado ao Openverse; as fontes vêm do Fontsource. [Privacidade](https://canteiro.romainsidesales.com/privacidade). Dúvidas e problemas: [abra um pedido](https://github.com/FilipeMolinariMoura/canteiro/issues).

Licença MIT. As skills de terceiros mantêm as licenças delas.
