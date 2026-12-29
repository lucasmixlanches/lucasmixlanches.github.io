# Lucas Mix: cardápio e pedidos

Site estático do cardápio digital, com pedido enviado pelo WhatsApp.

- `index.html`: página, preços e taxas. Os dados ficam no bloco `DADOS DA LOJA`.
- Horário, tempo de entrega e pedido mínimo: constantes `HORARIO`, `TEMPO` e `MINIMO` no mesmo bloco. Com `null`, não aparecem. O horário também está escrito no rodapé, no quadro de retirada, no JSON-LD (`openingHoursSpecification`) e no `llms.txt`. O ponto no mapa é a constante `MAPA`.
- `img/sec/`: imagens das seções. Para trocar, substitua o arquivo de mesmo nome.

Os itens do pedido ficam só no aparelho de quem compra. Nome, telefone e endereço só são guardados ali se a pessoa marcar a opção. Não há senhas nem chaves neste repositório.
- Tema claro e escuro: segue o sistema, com troca no topo. As cores ficam em `:root` (escuro) e `:root[data-t=l]` (claro).
- Povoados distantes: const `LONGE` (taxa a partir da qual vale a regra, pedido mínimo, tempo e horário da pizza). Sabores de bebidas: `REFRI`, `SUCO` e `SUCOG`.
