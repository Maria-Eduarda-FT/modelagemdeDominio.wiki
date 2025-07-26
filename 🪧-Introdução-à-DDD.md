### 🧩 Atividade: Analogia

**1. Compare e comente como se dá a construção de estradas: feitas sobre caminhos antigos de carroças; planejadas para atender diversas demandas de uma cidade (meio ambiente, fluxo, eficiência, economia, ...)**

> A construção de estradas sobre caminhos antigos é como desenvolver software sem planejamento adequado - aproveita infraestrutura existente mas pode gerar limitações futuras. Já o planejamento considerando múltiplas demandas é similar ao DDD, que analisa o domínio completo antes de modelar a solução, resultando em arquiteturas mais robustas e flexíveis.

**2. Quais modelos/projetos podem ser pensados para cada situação?**

> Para caminhos antigos: modelos incrementais e adaptativos. Para planejamento completo: modelos estratégicos que consideram análise de tráfego, impacto ambiental, crescimento urbano e integração com outros sistemas de transporte.

**3. Qual dará o melhor resultado aos interessados? Analise os impactos das opções.**

> O planejamento estratégico oferece melhores resultados a longo prazo, pois considera todos os stakeholders e cenários futuros, mesmo exigindo maior investimento inicial. É a essência do DDD: investir tempo no entendimento do domínio para criar soluções mais eficazes.

### 📋 Exemplos Práticos

**1. Estude os exemplos anteriores e faça um breve resumo sobre seu entendimento dos casos;**

> Os casos apresentados demonstram como o DDD facilita a criação de sistemas que refletem fielmente as regras de negócio, estabelecendo uma linguagem comum entre desenvolvedores e especialistas de domínio.

**2. Identifique conceitos e elementos de DDD citados nesses exemplos;**

> Bounded Contexts, Ubiquitous Language, Domain Models, Aggregates e a separação clara entre Core Domain e Supporting Subdomains.

**3. Pesquise e cite outros dois casos de sucesso e aplicação da DDD em sistemas conhecidos.**

> Netflix (microserviços baseados em contextos de negócio) e Amazon (domínios bem definidos para e-commerce, logística e cloud computing).

### ⚠️ Limitações

**1. Pesquise casos em que a DDD não foi aplicada com sucesso;**

> Projetos pequenos onde a complexidade do DDD superou os benefícios, equipes sem conhecimento adequado da metodologia, e domínios simples que não justificavam a abordagem.

**2. Comente as causas apontadas para a falha;**

> Falta de comprometimento da equipe, ausência de especialistas de domínio, over-engineering em problemas simples, e má definição dos bounded contexts.

**3. Indique qual foi a alternativa para lidar com a situação.**

Adoção de arquiteturas mais simples (MVC tradicional), maior foco em prototipagem rápida, ou aplicação gradual dos conceitos DDD conforme o sistema evolui.

### 🎯 Domínio Central

**1. Considerando o desenvolvimento de um sistema para um Serviço de Entrega de Comidas, indique quais conceitos poderiam ser considerados para seu Domínio Central;**

> Pedidos, Cardápios, Entregadores, Restaurantes, Clientes, Rotas de Entrega, Status de Pedido, Formas de Pagamento, Avaliações.

**2. Justifique as motivações para incluir estes elementos;**

> São os conceitos que definem a essência do negócio e geram valor direto. Sem eles, o serviço não consegue operar ou diferenciarse no mercado.

**3. Indique conceitos importantes para esse domínio, mas que ficariam de fora do Domínio Central. Justifique.**

> Sistema de notificações, relatórios gerenciais, integração com redes sociais - são importantes mas não fazem parte do core business, podendo ser tratados como supporting domains.

### 🗣️ Linguagem Ubíqua

**Considere o conceito de Voo, no contexto de uma empresa do setor de transporte aéreo.**

**1. Defina e caracterize os possíveis usos desse termo, levando em conta seu uso por diferentes áreas como Controle de Tráfego, Aquisição de Passagens, Faturamento e Manutenção.**

> Controle de Tráfego: rota, horários, autorizações. Aquisição: disponibilidade, preços, assentos. Faturamento: receitas, custos operacionais. Manutenção: horas de voo, desgaste de equipamentos.

**2. Quais seriam os possíveis domínios onde esse termo seria aplicado?**

> Operações Aéreas, Vendas e Reservas, Financeiro, Manutenção de Aeronaves - cada um com sua perspectiva específica sobre o conceito de "voo".

### 🤔 Estudo de Caso: Reflexão

**1. Estaria a equipe caindo em uma armadilha?**

> Sim, ao não estabelecer uma linguagem ubíqua clara e permitir que conceitos se misturem sem fronteiras bem definidas.

**2. Houve desvio dos conceitos originais associados a projetos Scrum?**

> Possível confusão entre terminologias do framework e do domínio de negócio, gerando ambiguidade na comunicação.

**3. O que dizer sobre a linguagem? É clara ou confusa? É consistente? É funcional?**

> A linguagem parece confusa e inconsistente, dificultando a comunicação entre equipe técnica e stakeholders.

**4. Ainda, haverá mais conceitos de suporte a cada conceito nomeado...**

> Sim, a falta de organização pode levar a uma explosão de conceitos interdependentes sem estrutura clara.

**5. Caminhamos para uma "Grande Bola de Lama"?**

Exatamente, onde todos os conceitos se misturam sem separação de responsabilidades ou contextos bem definidos.

**6. Como lidar com isso?**

Aplicar DDD: estabelecer bounded contexts, definir linguagem ubíqua, identificar aggregates e criar modelos de domínio bem estruturados.