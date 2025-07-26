# 📜⏳🕰️ Histórico e Evolução das Técnicas de Modelagem 

### 🔍 Atividade: Origens e Evolução

**1 - Pesquise sobre as principais técnicas desenvolvidas ao longo dos anos envolvendo a Modelagem de Software, citando ao menos um exemplo mais notável de cada década.**

> **Década de 1960-1970:**
> - **Técnica:** Análise e Projeto Estruturado com Diagramas de Fluxo de Dados (DFD)
> - **Exemplo notável:** Metodologia de DeMarco para análise estruturada de sistemas
> - **Descrição:** Focava na decomposição funcional dos sistemas, representando fluxos de dados entre processos

> **Década de 1980:**
> - **Técnica:** Modelagem Orientada a Objetos
> - **Exemplo notável:** Método Booch para design orientado a objetos
> - **Descrição:** Introduziu conceitos de classes, objetos, herança e encapsulamento na modelagem de sistemas

> **Década de 1990:**
> - **Técnica:** Unified Modeling Language (UML)
> - **Exemplo notável:** UML 1.0 proposta pelos "três amigos" (Rumbaugh, Booch e Jacobson)
> - **Descrição:** Unificação das principais notações de modelagem OO em uma linguagem padrão

> **Década de 2000:**
> - **Técnica:** Domain-Driven Design (DDD)
> - **Exemplo notável:** Metodologia DDD de Eric Evans
> - **Descrição:** Foco na modelagem do domínio do negócio e na linguagem ubíqua entre desenvolvedores e especialistas

> **Década de 2010:**
> - **Técnica:** Model-Driven Development (MDD) e arquiteturas de microserviços
> - **Exemplo notável:** C4 Model de Simon Brown
> - **Descrição:** Abordagem hierárquica para modelagem de arquitetura de software (Context, Containers, Components, Code)

**2 - Indique os recursos que melhor explicam as técnicas encontradas (livros, artigos, palestras, ...).**

> **Recursos Recomendados:**
> 
> 📖 **Livros:**
> - "Structured Analysis and System Specification" - Tom DeMarco (1979)
> - "Object-Oriented Analysis and Design" - Grady Booch (1994)
> - "The Unified Modeling Language User Guide" - Booch, Rumbaugh & Jacobson (1999)
> - "Domain-Driven Design" - Eric Evans (2003)
> - "Software Architecture for Developers" - Simon Brown (2012)
>
> 📄 **Artigos Acadêmicos:**
> - "The Entity-Relationship Model" - Peter Chen (1976)
> - "A Rational Design Process: How and Why to Fake It" - David Parnas (1986)
> - "Model Driven Architecture" - OMG (2001)
>
> 🎤 **Palestras e Conferências:**
> - Apresentações na OOPSLA (Object-Oriented Programming, Systems, Languages & Applications)
> - Talks de Eric Evans sobre DDD
> - Apresentações de Simon Brown sobre C4 Model

**3 - Descreva brevemente o propósito e aplicação dessa técnica quando foi proposta e comente se ainda continua sendo relevante nos dias de hoje.**

> **Análise por Técnica:**
>
> 🔄 **DFDs (1970s):**
> - **Propósito original:** Representar fluxos de dados em sistemas de processamento de informação
> - **Aplicação:** Análise de sistemas de informação corporativos
> - **Relevância atual:** Ainda usado em análise de processos de negócio e sistemas legados
>
> 🎯 **Modelagem OO (1980s):**
> - **Propósito original:** Modelar sistemas como coleções de objetos interagindo
> - **Aplicação:** Desenvolvimento de software orientado a objetos
> - **Relevância atual:** Fundamental até hoje, base para linguagens modernas como Java, C#, Python
>
> 🔧 **UML (1990s):**
> - **Propósito original:** Padronizar notações de modelagem orientada a objetos
> - **Aplicação:** Documentação e comunicação de designs de software
> - **Relevância atual:** Ainda amplamente usado, especialmente em projetos corporativos e ensino
>
> 🏢 **DDD (2000s):**
> - **Propósito original:** Alinhar modelo de software com modelo de negócio
> - **Aplicação:** Sistemas complexos de domínio de negócio
> - **Relevância atual:** Muito relevante, especialmente em arquiteturas de microserviços
>
> 🏗️ **C4 Model (2010s):**
> - **Propósito original:** Simplificar documentação arquitetural
> - **Aplicação:** Comunicação de arquitetura de software
> - **Relevância atual:** Crescente adoção em times ágeis e DevOps

**4 - Ilustre com exemplos de modelos gerados pelas técnicas citadas, destacando as ferramentas utilizadas para a modelagem.**

> **Exemplos e Ferramentas:**
>
> 📊 **DFD - Diagrama de Fluxo de Dados:**
> ```
> [Cliente] ---(pedido)---> [Processar Pedido] ---(pedido válido)---> [Estoque]
>                                  |
>                                  v
>                         [Gerar Fatura] ---(fatura)---> [Cliente]
> ```
> **Ferramentas:** Visio, Lucidchart, Draw.io
>
> 🎯 **Diagrama de Classes UML:**
> ```
> ┌─────────────────┐
> │     Produto     │
> ├─────────────────┤
> │ - id: int       │
> │ - nome: String  │
> │ - preço: double │
> ├─────────────────┤
> │ + calcularTotal()│
> └─────────────────┘
>          │
>          ▼ (herança)
> ┌─────────────────┐
> │ ProdutoFísico   │
> ├─────────────────┤
> │ - peso: double  │
> │ + calcularFrete()│
> └─────────────────┘
> ```
> **Ferramentas:** Enterprise Architect, StarUML, PlantUML, Visual Paradigm
>
> 🏢 **Context Map (DDD):**
> ```
> [Vendas] ---(Customer/Supplier)--- [Pagamentos]
>     |                                    |
>     |                                    |
> (Shared Kernel)                   (Anti-Corruption)
>     |                                    |
>     v                                    v
> [Produtos] ---(Published Language)--- [Entrega]
> ```
> **Ferramentas:** Context Mapper, EventStorming boards, Miro, Mural
>
> 🏗️ **C4 Model - Context Diagram:**
> ```
> ┌─────────────┐       ┌─────────────────┐       ┌─────────────┐
> │   Cliente   │────── │ Sistema E-commerce │ ──── │   Banco    │
> │ (Pessoa)    │       │   (Software)      │       │ (Sistema)   │
> └─────────────┘       └─────────────────┘       └─────────────┘
>                               │
>                               │
>                       ┌─────────────┐
>                       │   Email     │
>                       │ (Sistema)   │
>                       └─────────────┘
> ```
> **Ferramentas:** Structurizr, PlantUML, Draw.io, C4-PlantUML

### 🔗 Recursos Adicionais

> 🌐 **Sites e Comunidades:**
> - [[UML.org](http://www.uml.org/)](http://www.uml.org/) - Especificações oficiais da UML
> - [[DDD Community](https://dddcommunity.org/)](https://dddcommunity.org/) - Recursos sobre Domain-Driven Design
> - [[C4 Model](https://c4model.com/)](https://c4model.com/) - Documentação oficial do C4 Model
>
> 🛠️ **Ferramentas Online Gratuitas:**
> - [[Draw.io](https://draw.io/)](https://draw.io/) - Diagramas gerais
> - [[PlantUML](http://plantuml.com/)](http://plantuml.com/) - Diagramas como código
> - [[Lucidchart](https://lucidchart.com/)](https://lucidchart.com/) - Modelagem colaborativa
> - [[Miro](https://miro.com/)](https://miro.com/) - Quadros colaborativos para EventStorming