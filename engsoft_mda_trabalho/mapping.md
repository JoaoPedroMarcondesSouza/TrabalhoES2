Mapeamento resumido modelo -> código
-----------------------------------

- Cliente (PIM) -> com.loja.model.Cliente (PSM com @Entity, @Table)
- Produto (PIM) -> com.loja.model.Produto (PSM com @Entity)
- Pedido (PIM) -> com.loja.model.Pedido (PSM com relacionamento ManyToOne para Cliente e OneToMany para PedidoItem)
- PedidoItem (PIM) -> com.loja.model.PedidoItem (PSM com ManyToOne para Produto)

Notas:
- Operações de negócio (ex.: calcularTotal) são implementadas como métodos na classe Pedido.
- Regras de integridade (ex.: não permitir pedido com item quantidade <= 0) devem ser inseridas manualmente após a geração.