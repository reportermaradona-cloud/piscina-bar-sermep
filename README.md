# Piscina Bar • SERMEP

Cardápio digital estático para GitHub Pages. O cliente informa nome, telefone, mesa/quiosque, seleciona produtos e abre o WhatsApp do bar com o pedido preenchido.

## Publicar no GitHub Pages
1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha **main** e **/(root)** e salve.
4. Aguarde a publicação. O endereço esperado será https://reportermaradona-cloud.github.io/piscina-bar-sermep/

## Como funciona
- Não precisa de PHP, banco de dados ou instalação no site atual.
- O botão abre o WhatsApp do bar (47 99953-4746) com o pedido montado.
- O cliente ainda precisa tocar em **Enviar** no WhatsApp para o pedido chegar.
- Esta primeira versão não guarda pedidos em painel nem registra histórico.
- Para alterar produtos/preços, edite a lista `groups` no fim do `index.html`.

## Observações
Produtos sem preço definido aparecem como consulta e não podem ser adicionados ao carrinho.
