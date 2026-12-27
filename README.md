# Felipenor PIX Checkout for Mercado Pago

Plugin independente para WordPress que permite criar e administrar uma loja virtual, cadastrar produtos e receber pagamentos via PIX pelo Mercado Pago, com carrinho e checkout próprios, sem exigir WooCommerce. Não é afiliado nem endossado pelo Mercado Pago.

> **Atenção:** este plugin integra com a API do Mercado Pago. Teste o fluxo completo com credenciais de teste antes de ativar pagamentos em produção.

## Recursos

- Cadastro de produtos físicos e digitais, com preço atual, valor antigo opcional para promoções, imagens, resumo e controle de estoque.
- Exibição automática do desconto e da economia quando o valor antigo for maior que o valor atual.
- Prévia configurável de parcelas por produto para uma futura integração de cartão: o administrador define o máximo e pode deixar o comprador escolher a quantidade. Nesta versão, o pagamento continua exclusivamente por PIX à vista.
- Vitrine de produtos com busca, carrinho rápido e checkout centralizado.
- Geração de QR Code PIX e código copia e cola.
- Atualização do status do pedido por notificações (webhook) e consulta de pagamento.
- Área do cliente refeita como portal de conta: criação de conta, login e acesso aos pedidos vinculados. Para ativar o cadastro, o administrador deve marcar "Qualquer pessoa pode se registrar" em **Configurações > Geral > Membros** do WordPress.
- Página de login exclusiva, bonita e separada para clientes; compradores não são direcionados ao `wp-login.php`.
- Botão amarelo **Esqueci minha senha** com páginas próprias de recuperação e redefinição; clientes não precisam abrir `wp-login.php`.
- As páginas de recuperação e redefinição são recriadas automaticamente quando necessário e avisam claramente se a hospedagem não conseguir enviar o e-mail.
- Alternativa manual para recuperação: se o envio automático falhar, o cliente pode solicitar ajuda ao dono da loja. A guia **Solicitações de senha** permite atualizar o e-mail, gerar ou informar uma senha e copiar uma mensagem pronta para envio manual.
- Acompanhamento de entrega para pedidos físicos, com situação fixa, localização livre, código de rastreio e mensagem ao cliente.
- Campos personalizados no checkout.
- Instruções configuráveis para entrega digital e dados de endereço para produtos físicos.
- Painel administrativo para produtos, pedidos, clientes, páginas da loja e configurações.
- Botão nas configurações para limpar o cache do WordPress e plugins de cache compatíveis após atualizações.
- **Dark Mode opcional**, desativado por padrão: o administrador pode ativá-lo manualmente, definir modo inicial, cores, tamanho, posição desktop/mobile, animações, tooltip, imagens da Biblioteca de Mídia e pré-visualizar o botão antes de salvar.
- Preferência individual de modo claro ou escuro salva no navegador, com botão flutuante alinhado acima do carrinho sem interferir no checkout.
- Modo de teste do Mercado Pago.
- **Aviso de Cookies opcional**: banner flutuante configurável, com mensagem, botão e posição editáveis, que aponta para a página de Política de Privacidade sem alterar o conteúdo dela.

## Requisitos

- WordPress 6.2 ou superior.
- PHP 7.0 ou superior.
- Conta do Mercado Pago com PIX habilitado.
- Site acessível por HTTPS para uso em produção e recebimento confiável das notificações.

## Instalação

### Pelo painel do WordPress

1. Acesse **Plugins > Adicionar novo > Enviar plugin**.
2. Selecione o arquivo ZIP do plugin e clique em **Instalar agora**.
3. Ative **Felipenor PIX Checkout for Mercado Pago**.

### Manualmente

1. Envie a pasta `felipenor-pix-checkout-for-mercado-pago` para `wp-content/plugins/`.
2. No painel do WordPress, acesse **Plugins** e ative o plugin.

Na ativação, o plugin cria as páginas Loja, Carrinho, Checkout e Portal do Cliente, se necessário. O Portal do Cliente usa uma URL nova e independente para evitar conteúdos antigos em cache.

## Configuração do Mercado Pago

1. No painel, acesse **Felipenor PIX Checkout > Configurações**.
2. Ative o modo de teste e informe o **Access Token de teste** para validar a integração.
3. Depois dos testes, desative o modo de teste e informe o **Access Token de produção**.
4. Confira as páginas selecionadas para Carrinho e Checkout.

O plugin envia o Access Token ao Mercado Pago para criar e consultar pagamentos. A tela de configuração também tem campos de Public Key, mas ela não é usada pelas chamadas de pagamento atuais do plugin.

O webhook é enviado nas requisições de pagamento. A URL registrada pelo plugin é:

```text
https://SEU-SITE/wp-json/fpay/v1/webhook
```

Substitua `SEU-SITE` pelo domínio da instalação. O site precisa permitir requisições REST e comunicação de saída com `api.mercadopago.com`.

## Uso

Cadastre produtos em **Felipenor PIX Checkout > Produtos PIX**. As páginas criadas pelo plugin usam estes shortcodes:

| Shortcode | Função |
| --- | --- |
| `[fpay_products]` | Exibe a vitrine de produtos. |
| `[fpay_products limit="12"]` | Exibe até 12 produtos na vitrine. |
| `[fpay_cart]` | Exibe o carrinho. |
| `[fpay_checkout]` | Exibe o checkout do carrinho. |
| `[fpay_checkout_novo]` | Exibe o novo Checkout independente. |
| `[fpay_checkout id="123"]` | Exibe um produto específico com checkout direto; troque `123` pelo ID do produto. |
| `[fpay_portal_cliente]` | Exibe o novo Portal do Cliente: permite criar uma conta, entrar no site e consultar os pedidos vinculados. |
| `[fpay_portal_cliente_novo]` | Exibe o novo Portal do Cliente independente. |
| `[fpay_login_cliente_novo]` | Exibe o login independente para clientes. |
| `[fpay_login_cliente_publico]` | Exibe o login público de clientes criado automaticamente em `/login-cliente/`. |
| `[fpay_recuperar_senha_cliente]` | Exibe a recuperação de senha criada automaticamente em `/recuperar-senha/`. |
| `[fpay_redefinir_senha_cliente]` | Exibe a tela de nova senha criada automaticamente em `/redefinir-senha/`. |

O botão **Esqueci minha senha** abre a recuperação diretamente pela página pública de login, para continuar funcionando mesmo quando o tema ou o cache do site interferir nas páginas auxiliares.

Quando a hospedagem não enviar o link de recuperação, o cliente pode usar **Solicitar nova senha ao dono da loja**. O pedido é registrado em **Felipenor PIX Checkout > Solicitações de senha** e o plugin tenta avisar o e-mail administrativo configurado em **Configurações > Geral**. Nessa tela, o administrador pode manter ou alterar o e-mail, digitar uma senha ou usar **Gerar senha segura**, atualizar a conta e copiar a mensagem pronta para encaminhar ao cliente.

## Atualização 1.15.57

- Adicionada a aba **Lixeira de anotações** no painel, para consultar e restaurar anotações ou excluí-las definitivamente.
- A guia **Comentários** agora permite mover comentários de produtos para a lixeira do WordPress, onde podem ser restaurados ou excluídos definitivamente.

## Atualização 1.15.56

- Adicionada a aba **Anotações** no painel para guardar ideias de produtos, lembretes e links de referência, com opções para editar e mover anotações para a lixeira.
- Uma ideia de produto pode gerar um **rascunho** com título e detalhes, para revisão e definição de preço antes da publicação. A anotação e seu link de referência continuam disponíveis.

## Atualização 1.15.55

- Corrigido o contraste da área de comentários nas páginas de produto em modo escuro, incluindo os fundos adicionados pelo tema e o título das avaliações.
- Melhorada a leitura de comentários, atualizações, widgets, menus, listas e outras telas administrativas compatíveis no modo escuro.

## Atualização 1.15.54

- Melhora a leitura dos botões, campos e avisos na seção de avaliações dos produtos em modo escuro.

## Atualização 1.15.53

- Ajusta o contraste no Painel, nas listas administrativas, nos comentários, na Biblioteca de mídia, nos Temas, nos Menus e no Diagnóstico do WordPress.
- Melhora a leitura do cabeçalho, do rodapé e dos controles nas páginas individuais de produto.

## Atualização 1.15.52

- Ao marcar **Usar também no login e no painel administrativo do WordPress**, o botão flutuante do Dark Mode também aparece no painel.
- O login e as páginas individuais de produto têm cores ajustadas no modo escuro, incluindo links, preços e avaliações.
- As avaliações de produto agora são validadas ao salvar e os itens do menu da loja são sanitizados.

## Atualização 1.15.51

- Ícones de sol e lua redesenhados, com tamanho padrão maior e a mesma aparência na prévia e no site.

- A guia **Comentários** mostra quantos comentários de produtos aguardam moderação.
- O aviso de apoio fica no painel administrativo. Nas telas do plugin, ele permanece visível. Nas demais telas administrativas, o botão **X** fecha o aviso durante a sessão da aba.
- A mensagem de economia nos produtos tem contraste reforçado no modo escuro.

## Atualização 1.15.50

- Adicionado um link visível para o tutorial no YouTube logo abaixo do vídeo incorporado no readme do WordPress.org. Assim, na janela de instalação do painel WordPress — que não reproduz vídeos — o usuário pode abrir o tutorial diretamente.

## Atualização 1.15.49

- A guia **Comentários** agora permite editar o texto de cada comentário e também definir ou corrigir sua avaliação de **1 a 5 estrelas**, sem sair do painel do plugin.
- O tutorial em vídeo foi preparado para o formato aceito pelo WordPress.org: o vídeo do YouTube passa a aparecer incorporado na página do plugin, permitindo assistir pelo botão de play.

## Atualização 1.15.48

- Corrigida a página completa de produto quando o administrador havia preenchido apenas o campo **Resumo do produto**: esse texto agora aparece automaticamente em **Descrição do produto**, sem precisar editar novamente produtos já cadastrados.
- Adicionada a guia **Comentários** no painel do plugin. Nela, o administrador escolhe se comentários ficam liberados para todos os produtos ou somente para produtos selecionados individualmente.
- A nova guia também permite definir se novas avaliações são publicadas automaticamente ou ficam pendentes para revisão, além de aprovar, deixar pendente e abrir cada comentário para edição no WordPress.

## Atualização 1.15.47

- Corrigido o visual dos controles da imagem em tela cheia: as setas e o botão de fechar agora são circulares, contrastantes e ficam corretamente posicionados dentro da tela, sem receber a formatação do tema do site.

## Atualização 1.15.46

- Corrigida a Política de Privacidade já criada em versões anteriores: se ela ainda não possuir a seção de cookies, o plugin a adiciona automaticamente na exibição da página, sem apagar nem substituir o texto personalizado pelo administrador.
- O link com `#cookies` passa a levar corretamente para a explicação sobre cookies, carrinho, sessão, preferências e serviços externos.

## Atualização 1.15.45

- As imagens dos produtos agora podem ser abertas em **tela cheia**, tanto nos slides da vitrine clássica quanto na página completa do produto.
- A galeria ampliada inclui navegação entre imagens, botão para fechar, clique fora da imagem e suporte às teclas Esc, seta esquerda e seta direita.

## Atualização 1.15.44

- Corrigido o carregamento do visual do tema **Páginas completas de produto**. Como a página do produto usa um modelo próprio, alguns temas e caches exibiam o conteúdo sem carregar os estilos necessários.
- Agora a página completa sempre carrega o CSS do plugin, mantendo galeria, painel de compra, descrição e avaliações organizados mesmo com temas que aplicam regras próprias de layout.
- A vitrine clássica não foi alterada.

## Atualização 1.15.43

- Adicionadas **avaliações de clientes por produto**. O administrador pode marcar, em cada produto, se deseja permitir ou bloquear comentários.
- Quando avaliações estão ativadas, o comprador escolhe uma nota de uma a cinco estrelas e deixa seu comentário. As avaliações podem ser moderadas pela área padrão de Comentários do WordPress.
- A página do tema **Páginas completas de produto** agora inclui uma seção de avaliações elegante, além da galeria, painel de compra e descrição completa.

## Atualização 1.15.42

- A Política de Privacidade criada pelo plugin ganhou uma seção elegante e completa explicando cookies, preferências, carrinho, sessão, navegador e serviços externos.
- A guia **Aviso de Cookies** agora também mostra o botão **Criar página de Política de Privacidade** quando ela não existe.
- Quando a página já existe, a guia oferece o botão para aplicar conscientemente o modelo completo com a seção de cookies, com aviso de que o conteúdo atual será substituído.

## Atualização 1.15.41

- A página do tema **Páginas completas de produto** foi refeita do zero: galeria organizada, painel de compra, preço, estoque e botão ao lado, com a descrição completa em uma seção própria abaixo. O tema **Vitrine clássica** não foi alterado.

## Atualização 1.15.40

- Corrigido o botão **Entendi e aceitar** do aviso de cookies: o aviso fecha imediatamente e a preferência é salva tanto no navegador quanto em cookie, funcionando mesmo com mudanças na ordem de carregamento ou cache.
- Restaurado o visual original da Política de Privacidade. A atualização remove somente o bloco de cookies inserido pela versão anterior, sem alterar nenhum outro texto ou estilo da página.

## Atualização 1.15.39

- Restaurada e preservada a aparência original da **Política de Privacidade**. O aviso de cookies agora somente aponta para essa página, sem reescrever nem adicionar conteúdo ao texto existente. Caso a seção inserida pela versão anterior exista, somente ela é removida automaticamente.
- Adicionada a escolha de posição do aviso de cookies: **canto inferior direito** ou **canto inferior esquerdo**.

## Atualização 1.15.38

- Corrigido o layout do tema **Páginas completas de produto** em temas que aplicavam coluna lateral, como o PopularFX. A página do produto agora usa uma área isolada de largura total, galeria com tamanho controlado, dados de compra organizados ao lado e visual responsivo para celular.

## Atualização 1.15.37

- Corrigido o tema **Páginas completas de produto** para ficar realmente diferente da vitrine clássica: os cards passam a levar para a página exclusiva do produto pela imagem, título e botão **Ver produto e comprar**. A compra e a descrição completa ficam organizadas nessa página.
- Adicionada a guia **Aviso de Cookies** no painel. O administrador pode ativar ou desativar o aviso flutuante, editar a mensagem e o texto do botão.
- A seção de Cookies é incluída na **Política de Privacidade** já existente e pode ser editada diretamente na guia Aviso de Cookies, sem criar uma segunda página nem substituir conteúdos fora dessa seção.

## Atualização 1.15.36

- Adicionada a guia opcional **Temas da Loja**. A vitrine clássica continua sendo o padrão e permanece como estava.
- Criado o tema **Páginas completas de produto**: ao clicar na imagem, no título ou em **Ver produto completo**, o comprador abre uma página exclusiva com galeria, descrição completa, preço e compra. Assim, textos extensos deixam de deformar a vitrine.
- A **Central do Plugin** agora aparece e funciona somente no site oficial do criador (`consoledevideogame.epizy.com`); ela não fica disponível em outras lojas que usam o plugin.
- Adicionado ao aviso fixo do painel o botão **Conheça a loja do criador**, com link para a loja oficial do Felipenor.

## Atualização 1.15.35

- Corrigidos os nomes exibidos nas novas telas administrativas: o nome completo **Felipenor PIX Checkout for Mercado Pago** passa a ser usado em menus, textos, Central, Sugestões e participação opcional.
- **FPay** permanece apenas como prefixo técnico interno e namespace dos shortcodes, sem aparecer como nome público do plugin.

## Atualização 1.15.34

- O pagamento por cartão deixa de abrir o Checkout Pro em outra página: o checkout passa a usar o formulário seguro integrado do Mercado Pago no próprio site.
- O limite de parcelas configurado em cada produto agora é aplicado de verdade. O Mercado Pago mostra apenas as opções disponíveis para o cartão do comprador e informa os juros, se existirem.
- Removidos textos que prometiam cartão “em breve” ou parcelas “sem juros” sem confirmação do Mercado Pago.
- Adicionada a guia **Central FPay**, com acesso à Central protegida no Supabase para consultar instalações participantes e sugestões. Nenhum e-mail, senha ou credencial administrativa é armazenado no plugin.

## Atualização 1.15.33

- Adicionada a tela **Menu do Site**, desativada por padrão. Ela cria uma barra opcional apenas com páginas gerenciadas pelo FPay, sem substituir nem editar o menu do tema ou páginas de outros plugins.
- Os links selecionados podem ser reorganizados por arrastar e soltar diretamente no painel.
- Adicionada a tela **Sugestões** e o botão **Deixe sua sugestão** no aviso de apoio. As mensagens ficam salvas no próprio WordPress, sem Formspree ou outro formulário externo.
- Adicionada a participação opcional na comunidade FPay, também desativada por padrão. Somente após o aceite explícito do administrador, ela informa ao serviço FPay a URL pública do site e a versão do plugin. Pedidos, clientes, senhas, CPF, endereços e credenciais nunca são enviados.

## Atualização 1.15.32

- Corrigidos links de páginas automáticas de instalações antigas que ainda usavam o prefixo anterior: páginas comprovadamente gerenciadas pelo plugin agora passam a usar URLs com `fpay-`.
- A migração é segura: somente páginas com metadado interno do FPay ou shortcode FPay são alteradas; páginas do BuddyPress, de outros plugins e páginas comuns do site permanecem intactas.
- Reformulado o aviso de apoio no painel administrativo, com texto mais claro e botões separados para doação via PIX, informações sobre o criador e avaliação no WordPress.org.

## Atualização 1.15.31

- Renomeação completa da identificação interna para **FPay**: classes PHP, hooks, opções, metadados, post type de produtos, assets, IDs, classes CSS, JavaScript e páginas administrativas adotam o prefixo `fpay`.
- Adicionado o shortcode principal **`[fpay]`** para mostrar a loja. Os demais shortcodes agora também usam o prefixo `fpay_`.
- Os shortcodes antigos não são mais registrados. Na atualização, páginas criadas pelo plugin são migradas com segurança para os shortcodes FPay.
- Configurações, pedidos, produtos, metadados, páginas e identificadores armazenados por instalações anteriores são copiados para o novo padrão sem apagar dados existentes.

## Tutorial em vídeo

Assista ao passo a passo para criar sua loja com o Felipenor PIX Checkout for Mercado Pago: [Tutorial no YouTube](https://www.youtube.com/watch?v=41bkG4qX6qw).

## Atualização 1.15.30

- Adicionadas configurações individuais para **PIX**, **cartão** e **boleto**. O PIX continua no checkout da loja; cartão e boleto seguem para o Checkout Pro oficial do Mercado Pago.
- A forma de pagamento escolhida é validada no servidor. Não é possível usar pelo navegador uma modalidade que o administrador desativou.
- Adicionado limite configurável de parcelas. As parcelas, juros e aprovação são calculados pelo próprio Mercado Pago de acordo com cartão, valor e conta vendedora.
- Dark Mode reformulado com contraste superior, botões modernos e CSS isolado para não modificar cabeçalho, rodapé ou conteúdos de outros temas/plugins.
- O aviso de apoio agora tem botão azul para avaliar o plugin no WordPress.org.

## Atualização 1.15.29

- Corrigido um problema de instalações antigas que podiam associar por engano uma página de outro plugin às configurações do Felipenor PIX. Isso podia fazer a página **Membros** do BuddyPress receber o template, CSS ou redirecionamento da loja.
- Agora o plugin só trata uma página como sua quando ela possui o metadado interno de página gerenciada ou um shortcode próprio. Um ID salvo isoladamente nunca mais é suficiente.
- Durante ativação e atualização, IDs antigos que apontam para páginas externas são descartados com segurança, e o plugin cria sua própria página com URL exclusiva.

## Atualização 1.15.28

- Em **Produtos PIX**, foi adicionada a coluna **Posição**: arraste um produto pela alça `↕` ou digite o número desejado. A Loja passa a exibir os produtos nessa ordem, sem precisar alterar a data de publicação.
- Descrições longas agora são resumidas e limitadas visualmente nos cards da Loja, preservando o layout sem ocultar o conteúdo completo no editor do produto.
- Os campos de preço agora aceitam formatos brasileiros e internacionais, inclusive separador de milhar: `99,90`, `99.90`, `1.299,90` e `1,299.90`.
- Inclui as correções da análise Plugin Check: compatibilidade declarada com WordPress 7.2 e tratamento reforçado das entradas do Dark Mode, carrinho e avisos de cadastro.

## Atualização 1.15.27

- Atualizado o cabeçalho de compatibilidade para WordPress 7.2, eliminando o erro que impedia o plugin de constar como testado na versão atual.
- Corrigidos os avisos do Plugin Check relacionados à sanitização das configurações do Dark Mode, dados JSON do carrinho e mensagem de retorno do cadastro do cliente.
- A versão foi elevada para 1.15.27, permitindo que o WordPress.org anuncie esta correção como uma atualização separada.

## Atualização 1.15.26

- Corrigido o formulário do **Dark Mode**, que era bloqueado porque o campo de arredondamento vinha com `999`, apesar de aceitar no máximo `80`. O valor padrão agora é 80 e instalações que já tinham 999 são corrigidas automaticamente.
- Corrigido o salvamento da ativação do Dark Mode; depois de marcar e salvar, o botão flutuante passa a ser carregado no site.
- Em **Solicitações de senha**, solicitações já concluídas agora exibem o botão seguro **Apagar solicitação**.
- A versão foi atualizada para 1.15.26 para que instalações com 1.15.25 recebam o aviso oficial de atualização no painel do WordPress.

## Atualização 1.15.25

- Corrigida a persistência da ativação do Dark Mode: as preferências agora ficam em uma configuração exclusiva e não podem ser substituídas ao salvar outras telas do plugin.
- Após salvar, a tela informa claramente se o Dark Mode ficou ativado ou desativado.
- Adicionada a guia **Dark Mode** ao painel do plugin, com ativação manual. O recurso começa desativado em instalações novas e atualizações, preservando integralmente a aparência existente do site.
- Adicionado botão flutuante elegante para o visitante alternar entre modo claro e escuro sem recarregar a página; por padrão, ele fica alinhado acima do botão do carrinho.
- O administrador pode configurar modo inicial, preferência persistente no navegador, posição e dimensões para desktop e celular, cores, borda, sombra, formato, ícones, imagens personalizadas, tooltip, animações e velocidade.
- Adicionada pré-visualização interativa do botão Dark Mode no painel e seleção de imagens pela Biblioteca de Mídia do WordPress.
- Adicionado o ícone oficial do plugin para o diretório do WordPress.org.

## Atualização 1.15.24

- A Política de Privacidade ganhou um modelo profissional, completo e organizado, com informações sobre contas, pedidos, entrega, PIX, Mercado Pago, segurança, compartilhamento, retenção e direitos do cliente.
- Em **Páginas e Privacidade**, o administrador pode aplicar explicitamente o novo modelo completo à página de privacidade já criada e depois editá-la normalmente.
- Corrigidos os apontamentos restantes do **Plugin Check**, incluindo escape seguro de saídas na tela de páginas, validação de parâmetros públicos de recuperação de senha e documentação dos usos necessários de APIs nativas do WordPress.
- Melhorada a rotina única de migração de dados legados, mantendo compatibilidade com instalações anteriores sem alterar pedidos, produtos ou configurações existentes.
- Corrigido o carrinho que podia aparecer vazio logo após adicionar produtos: os itens não são mais apagados quando uma resposta temporária de AJAX/cache falhar, e os dados enviados ao servidor são lidos corretamente.
- O painel rápido do carrinho passa a abrir automaticamente após adicionar um produto e mantém uma reserva local segura dos itens para navegação entre páginas.
- A versão permanece **1.15.24**, pois estas são correções de manutenção da mesma versão publicada.

## Atualização 1.15.23

- O Portal do Cliente agora permite editar nome, e-mail, endereço, cidade, CEP e senha.
- Clientes podem solicitar reembolso de pedidos pagos; a solicitação fica registrada para avaliação da loja e não estorna automaticamente pelo Mercado Pago.
- Adicionada a seção **Páginas e Privacidade**: o administrador seleciona a página de cada shortcode ou cria uma nova página exclusiva pelo painel.
- Adicionado botão para criar uma Política de Privacidade editável, explicando os dados de pedidos, contas, entrega e PIX/Mercado Pago.
- A criação automática de páginas foi preservada, mas usa somente slugs exclusivos `fpay-` e nunca altera páginas existentes, inclusive do BuddyPress.

## Atualização 1.15.22

- Todos os identificadores internos foram atualizados para o prefixo exclusivo `fpay`, conforme a revisão do WordPress.org.
- A atualização migra automaticamente dados de instalações anteriores: produtos, pedidos, configurações, páginas gerenciadas e metadados.
- Os estilos e scripts das páginas do cliente e do painel passaram a ser carregados pelas APIs oficiais de enqueue do WordPress.
- Reforçada a autorização administrativa: alterações de conta pela solicitação de senha exigem também a permissão `edit_user` para aquele usuário.

## Atualização 1.15.21

- Adicionado o campo opcional **Valor antigo** aos produtos. Quando ele for maior que o valor atual, a loja mostra o preço anterior riscado, o preço promocional e quanto o cliente economiza em reais e percentual.
- Adicionada a configuração por produto de parcelas para a futura forma de pagamento por cartão de crédito: escolha o máximo de 2 a 12 parcelas e se a vitrine deve mostrar o máximo ou deixar o comprador escolher.
- A configuração de parcelas ainda é uma prévia: o checkout desta versão processa somente PIX à vista e não cobra cartão de crédito.

## Atualização 1.15.20

- A solicitação de nova senha agora envia um aviso para o e-mail administrativo do WordPress e informa claramente ao cliente se o e-mail foi enviado ou se o pedido ficou somente registrado no painel.
- Corrigida a prioridade do aviso: após solicitar ajuda, o cliente vê o resultado do envio ao dono mesmo quando a URL ainda contém o erro anterior de recuperação.
- Adicionado o botão para gerar uma senha segura automaticamente; o administrador também continua podendo digitar a senha manualmente.
- O menu administrativo mostra um contador ao lado de **Pedidos** para pedidos novos e ao lado de **Solicitações de senha** para pedidos pendentes de atendimento.

## Atualização 1.15.19

- Quando a hospedagem não consegue enviar a recuperação por e-mail, o cliente pode solicitar uma nova senha ao dono da loja na própria tela.
- Adicionada a guia **Solicitações de senha** no painel: o administrador pode trocar o e-mail, definir uma nova senha e copiar uma mensagem pronta para enviar ao cliente.

## Atualização 1.15.18

- A recuperação de senha agora usa o mesmo fluxo nativo de envio do WordPress usado por `wp-login.php`, mas o link recebido abre a página pública de redefinição do cliente.

## Atualização 1.15.17

- Atualizada a página informativa `index.html` com o novo nome público, versão, requisitos e funcionamento atual das contas de clientes.

## Atualização 1.15.16

- Corrigido o botão **Esqueci minha senha**: o formulário de recuperação é aberto pela página pública de login do cliente, sem encaminhar compradores ao `wp-login.php`.
- As páginas de login, recuperação e redefinição de senha, com seus respectivos shortcodes, são criadas na ativação e reparadas automaticamente quando necessário.
- Adicionada uma mensagem clara caso o serviço de e-mail da hospedagem não consiga enviar o link de redefinição.
- A ativação não altera mais páginas existentes: quando um slug necessário estiver ocupado, o plugin cria uma página própria com prefixo `fpay-` e preserva integralmente o conteúdo do site.
- Revisadas as leituras de pedidos, a invalidação do cache e a proteção de ações administrativas.

## Histórico de versões anteriores

### 1.5.16

- A recuperação de senha saiu da tela padrão do WordPress e passou a usar páginas próprias de recuperação e redefinição para clientes.

### 1.5.15

- Adicionado o botão amarelo **Esqueci minha senha** ao login do cliente, usando o fluxo seguro de recuperação do WordPress.

### 1.5.14

- Garantida a criação e o reparo automático da página `/login-cliente/`.
- O acesso do Portal do Cliente passou a ser um botão direcionado à página de login própria.

### 1.5.13

- Adicionado o shortcode `[fpay_login_cliente_publico]` e a criação automática da página de login do cliente.
- O visual de cadastro e login passou a funcionar de forma independente do tema.

### 1.5.12

- Aplicados os templates independentes de Checkout, Portal do Cliente e Login também nas páginas que ainda usavam shortcodes antigos.
- Corrigidos links de menu e destinos antigos que ainda exibiam o layout limitado pelo tema.

### 1.5.11

- Checkout, Portal do Cliente e Login foram refeitos como páginas independentes e os destinos antigos passaram a redirecionar para elas.

### 1.5.10

- Links de menu da antiga Área do Cliente passaram a ser migrados automaticamente para o Portal do Cliente.
- Adicionada a URL atual do portal nas configurações.

### 1.5.9

- Corrigido o deslocamento do Portal do Cliente e do login causado pelo template de largura total.

### 1.5.8

- Portal do Cliente redesenhado com visual responsivo e página de login exclusiva para compradores.

### 1.5.7

- Criada uma nova URL independente para o Portal do Cliente, contornando conteúdo antigo em cache.

### 1.5.6

- Adicionado botão para limpar cache do WordPress e de plugins compatíveis, além de orientações sobre CDN.

### 1.5.5

- Área do Cliente refeita para usar contas padrão do WordPress, sem o antigo JavaScript de verificação por e-mail.

### 1.5.4

- Removidas as configurações SMTP, e-mails de teste e códigos de verificação. O acesso aos pedidos passou a ser somente por conta de cliente.

### 1.5.3

- Forçado o uso das interfaces atuais de Checkout e Área do Cliente e adicionado template protegido contra barras laterais do tema.

### 1.5.2

- A criação de conta tornou-se o fluxo principal da Área do Cliente; adicionadas instruções para habilitar o cadastro de membros no WordPress.

### 1.5.1

- Adicionado checkout independente e centralizado, além do acompanhamento de entrega de produtos físicos.

### 1.5.0

- Adicionada criação de conta sem exigir SMTP, pedidos vinculados à conta, busca na loja e melhorias de visual e centralização para Loja, Carrinho, Checkout e Área do Cliente.

### 1.4.9

- Adicionadas configurações SMTP e ferramenta de teste de e-mail para os códigos de verificação da Área do Cliente.

### 1.4.8

- Adicionado acesso à Área do Cliente pela conta já conectada e melhorada a mensagem de erro de envio de e-mail.

### 1.4.7

- Adicionados controles administrativos para editar dados de clientes ou remover permanentemente um cliente e seus pedidos associados.

### 1.4.6

- Corrigidas páginas existentes da Loja, adicionado carrinho rápido e melhorada a vitrine.

### 1.4.5

- Corrigidos os apontamentos de segurança, internacionalização, sanitização e tabela personalizada reportados pelo Plugin Check.

### 1.4.4

- Adicionados controles para marcar pedidos como pagos, cancelados, reembolsados, pendentes ou rejeitados; pedidos pagos passaram a compor o faturamento do painel.

### 1.4.3

- Adicionados controles de exclusão permanente de pedidos no painel e na tela de Pedidos; restaurado o aviso de doação no administrativo.

### 1.4.2

- Corrigido um erro crítico no painel do WordPress causado por um callback removido.

### 1.4.1

- A Área do Cliente passou a exigir código temporário enviado por e-mail para exibir pedidos.
- Adicionadas informações sobre os dados armazenados e compartilhados com o Mercado Pago.

### 1.4.0

- Produtos passaram a poder ser físicos ou digitais, com endereço de entrega para físicos e entrega pelo site para digitais.
- Adicionados endereço da loja, instruções de entrega digital, rótulos de produto e atualização do link de credenciais Mercado Pago.

### 1.3.1

- Corrigida a criação de páginas Loja, Carrinho e Checkout com seus shortcodes e atualizado o link de credenciais Mercado Pago.

### 1.3.0

- Criado painel administrativo com produtos, pedidos, clientes, páginas, checkout, carrinho, Área do Cliente e campos personalizados.
- Adicionado `[fpay_area_cliente]`, campos personalizados salvos com pedidos e correção de páginas de produto com erro 404.

### 1.2.0

- Criadas automaticamente as páginas Loja, Carrinho e Checkout; adicionado o shortcode `[fpay_checkout]` e a configuração de página de checkout.

### 1.1.0

- Adicionadas galerias de imagens, resumo curto, quantidade e estoque, carrinho e shortcode `[fpay_cart]`.

### 1.0.0

- Lançamento inicial com catálogo de produtos, checkout PIX Mercado Pago, gerenciamento de pedidos e webhook.

## Dados e privacidade

Para processar pedidos, o plugin armazena no banco de dados do WordPress informações como itens, valor, status do pedido, nome, e-mail, CPF e, quando aplicável, dados de entrega e campos extras do checkout. Quando o cliente cria uma conta, o WordPress armazena a senha de forma protegida (hash) e os novos pedidos são vinculados a essa conta. Solicitações manuais de nova senha armazenam o e-mail da conta, data e situação do pedido no banco do WordPress até que o administrador o conclua. Para criar e consultar pagamentos, o plugin envia ao Mercado Pago os dados necessários à transação.

O administrador do site deve revisar sua política de privacidade e informar os clientes sobre o tratamento e compartilhamento desses dados. Nunca publique Access Tokens em repositórios, capturas de tela ou arquivos de configuração versionados.

## Compatibilidade e suporte

O cabeçalho atual do plugin declara compatibilidade mínima com WordPress 6.2 e PHP 7.0. A compatibilidade com versões mais recentes do WordPress deve ser confirmada em testes antes de cada lançamento.

Para relatar um problema ou sugerir uma melhoria, abra uma issue no repositório GitHub onde este plugin estiver publicado e inclua as versões do WordPress, PHP e do plugin. **Não inclua credenciais nem dados pessoais** no relato.

## Licença

GPL-2.0-or-later, conforme declarado no cabeçalho do plugin. Consulte o [texto da licença GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).
