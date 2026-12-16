# Bigorna

Crie, publique e mantenha sites e sistemas completos conversando com o Claude em português, sem saber programar.

Um pedido basta. O Claude decide o que o site precisa, escolhe fotos livres e fontes, desenha as telas, cria o banco de dados, o login e o painel, monta uma prévia num endereço próprio, olha o resultado no computador e no celular, testa como um cliente faria, corrige e, quando você disser que pode, põe no ar. Se não gostar, volta para uma versão anterior.

## Instalar
1. No Claude, abra **Personalizar**, **Plugins**, **Adicionar marketplace** e cole `FilipeMolinariMoura/bigorna`. Instale a Bigorna.
2. Conecte o conector Bigorna e digite o código de acesso. O acesso hoje é por convite.
3. Escreva: *quero um site para a minha padaria, com pedidos pelo WhatsApp*.

Prefere só o conector? Em **Personalizar**, **Conectores**, **Adicionar conector personalizado**, cole `https://bigorna.romainsidesales.com/mcp`. Os guias vêm junto.

No Claude Code, abra o menu de plugins, adicione o marketplace `FilipeMolinariMoura/bigorna` e ative a Bigorna.

## Exemplos de pedido
- *Quero um site para a padaria do meu pai, em Jaraguá do Sul. Faz pão de fermentação natural, cuca e aceita encomenda.* Recebe a prévia de um site completo, com fotos e textos, e a lista do que falta informar.
- *Preciso de um site para minha oficina. O cliente pede orçamento pelo site e eu vejo os pedidos num painel.* Recebe site, formulário, banco de dados e painel com login, testados de ponta a ponta.
- *No site da padaria, troca o horário de sábado para 7h às 13h e me mostra antes de publicar.* Recebe a prévia da mudança; o site no ar só muda com o seu sim.

## O que vem dentro
- **Conector**: 27 ferramentas para criar, editar, buscar fotos e fontes, ver, testar, publicar, voltar versão, cuidar do banco, do login e do domínio.
- **Guias em português**: começar, páginas, desenho, referência, movimento, sistema, consertar e pôr no ar.
- **Guias técnicos públicos**: desenho e conferência de telas, Postgres, funções de servidor, acessibilidade e busca. Origem, versão e licença em [TERCEIROS.md](plugin/TERCEIROS.md).
- **Dois revisores** para Claude Code e Cowork: visual e segurança.

## Cuidados embutidos
- Em projeto com banco, função que não exige login nem diz por que é aberta não chega nem à prévia.
- Publicar é recusado se houver chave secreta no código ou texto de enchimento.
- Senhas e chaves entram por um link seguro, nunca pela conversa.
- Cada projeto tem banco e senha próprios.

## Dados e suporte
O conector envia ao servidor da Bigorna os arquivos e pedidos dos seus projetos. Ele também entrega, a partir desse servidor, os mesmos guias que vêm neste plugin, para quem usa só o conector. A busca de fotos manda só o termo buscado ao Openverse; as fontes vêm do Fontsource. [Privacidade](https://bigorna.romainsidesales.com/privacidade). Dúvidas e problemas: [abra um pedido](https://github.com/FilipeMolinariMoura/bigorna/issues).

Licença MIT. As skills de terceiros mantêm as licenças delas.
