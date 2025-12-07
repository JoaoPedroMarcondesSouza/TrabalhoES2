# Trabalho Prático – Engenharia de Software II
## Tema: Aplicando Arquitetura Orientada por Modelos (MDA) em um Projeto Java Existente

### Introdução e objetivo do trabalho
Este trabalho demonstra a aplicação dos conceitos de Model Driven Architecture (MDA) em um projeto Java simples já desenvolvido. O objetivo é construir modelos nos níveis CIM, PIM e PSM, gerar código a partir do modelo PSM para as principais classes e discutir as vantagens e limitações da abordagem.

---

### Etapa 1 – Descrição resumida do sistema (máx. 1 página)

**Nome do sistema:** LojaOnline (exemplo)

**Objetivo:** Gerenciar clientes, produtos e pedidos de uma pequena loja online, permitindo cadastro de clientes e produtos, criação de pedidos e consulta do histórico de pedidos.

**Público-alvo:** Professores/turmas de Engenharia de Software, estudantes, ou pequenos lojistas que necessitam de um sistema básico de vendas.

**Principais funcionalidades:**
- Cadastro e consulta de clientes (nome, email, telefone, endereço).
- Cadastro e consulta de produtos (nome, descrição, preço, estoque).
- Criação de pedidos com itens (produto, quantidade) e cálculo do total.
- Consulta de pedidos por cliente e status do pedido.

**Estrutura mínima (classes principais):**
- `Cliente` — dados pessoais e contato.
- `Produto` — informações do produto e estoque.
- `Pedido` — itens, data, cliente, total.

---

### Diagramas (Modelos em PlantUML incluídos nos arquivos: CIM.puml, PIM_class.puml, PIM_seq.puml, PSM_class.puml)

Os arquivos PlantUML (.puml) acompanham este documento. Use PlantUML (jar ou online) ou StarUML/Modelio para abrir e exportar PNG/SVG.

---

### Trechos de código gerado automaticamente (classe `Cliente` e `PedidoItem` como exemplo)

Arquivo gerado: `src/main/java/com/loja/model/Cliente.java`

```java
package com.loja.model;

import javax.persistence.*;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "clientes")
public class Cliente {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nome;
    private String email;
    private String telefone;
    private String endereco;

    @OneToMany(mappedBy = "cliente", cascade = CascadeType.ALL)
    private List<Pedido> pedidos = new ArrayList<>();

    // getters e setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getTelefone() { return telefone; }
    public void setTelefone(String telefone) { this.telefone = telefone; }
    public String getEndereco() { return endereco; }
    public void setEndereco(String endereco) { this.endereco = endereco; }
    public List<Pedido> getPedidos() { return pedidos; }
    public void setPedidos(List<Pedido> pedidos) { this.pedidos = pedidos; }
}
```

Trecho gerado: `src/main/java/com/loja/model/PedidoItem.java`

```java
package com.loja.model;

import javax.persistence.*;

@Entity
@Table(name = "pedido_items")
public class PedidoItem {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    private Produto produto;

    private Integer quantidade;
    private Double precoUnitario;

    // getters e setters...
}
```

---

### Mapeamento modelo → código (resumo)
- Elemento PIM: classe `Cliente` → PSM: classe Java `Cliente` com anotações JPA (`@Entity`, `@Table`, `@OneToMany`).
- Associação 1:N entre `Cliente` e `Pedido` no PIM → `List<Pedido>` com `@OneToMany(mappedBy="cliente")` no PSM.
- Operação `calcularTotal()` no modelo → método em `Pedido` que soma `quantidade * precoUnitario` para cada `PedidoItem`.

**Ajustes manuais típicos após geração automática:**
- Inclusão de validações (e.g., checagem de email).
- Tratamento de exceções e regras de negócio.
- Ajustes em mapeamentos ORM (fetchType, cascade).
- Inserção de construtores, toString(), equals() e hashCode().

---

### Etapa 3 – Ferramenta e passos usados (exemplo)
Sugestão rápida com PlantUML + geração manual:
1. Abra os arquivos `.puml` no StarUML ou Visual Paradigm; se usar StarUML com plugin Java Code Generation, importe o modelo e gere código Java.
2. Alternativa: usar Acceleo (Eclipse) para transformar modelos EMF/UML em Java.
3. Para gerar imagens dos diagramas com PlantUML: `java -jar plantuml.jar CIM.puml` etc.

---

### Etapa 4 – Análise crítica (1 página)

**Vantagens observadas:**
- A MDA favorece a comunicação entre analistas e desenvolvedores: modelos são artefatos legíveis que documentam decisões.
- Geração automática acelera a criação de boilerplate (entidades, getters/setters, mapeamentos).
- Facilita portabilidade: PIMs independem da tecnologia, permitindo direcionar o sistema para diferentes plataformas.

**Limitações encontradas:**
- Geradores nem sempre produzem código "pronto para produção": há necessidade de ajustes manuais (validações, regras de negócio, tratamento de transações).
- Complexidade das ferramentas MDA (curva de aprendizado alta) e necessidade de configuração dos templates.
- Mapeamento de comportamentos complexos (algoritmos, integrações externas) nem sempre é automático.

**Tipos de projeto mais vantajosos para MDA:**
- Sistemas empresariais com regras de domínio bem definidas e muitas classes de domínio (CRUD pesado).
- Projetos que requerem portabilidade entre plataformas ou geração de múltiplas visões (web, mobile, microservices).
- Menos vantajoso para protótipos extremamente rápidos ou para lógica fortemente algorítmica.

---

### Entrega – Conteúdo do ZIP
- `Documento.md` (este arquivo).
- `models/CIM.puml`, `models/PIM_class.puml`, `models/PIM_seq.puml`, `models/PSM_class.puml`.
- `src/...` Java classes (`Cliente.java`, `Produto.java`, `Pedido.java`, `PedidoItem.java`).
- `README.md` com instruções de uso e como exportar PDF e imagens.

---

