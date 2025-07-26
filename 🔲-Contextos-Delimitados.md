Nesta seção, aprofundamos o conceito de Contextos Delimitados (Bounded Contexts), um dos pilares fundamentais do Domain-Driven Design. Os Bounded Contexts estabelecem fronteiras claras onde modelos específicos do domínio são válidos e consistentes, evitando ambiguidades e conflitos conceituais que frequentemente surgem em sistemas complexos.Esta abordagem facilita a organização de equipes, a manutenção do código e a evolução do sistema ao longo do tempo. As atividades práticas apresentadas a seguir foram desenvolvidas para consolidar esses conceitos através da análise de casos reais:

## 🏢 Identificar e Classificar Subdomínios (1) - Gigmaster

**1. Identifique o domínio de negócios da Gigmaster.**

A Gigmaster atua no domínio de marketplace de trabalhos freelance e projetos temporários, conectando profissionais independentes (gigs) com clientes que necessitam de serviços especializados. O negócio central é facilitar a contratação de talentos para projetos pontuais.

**2. Identifique e classifique os subdomínios associados, justificando.**

**Core Domain (Domínio Central):**
- Matching de profissionais e projetos - diferencial competitivo principal
- Sistema de avaliações e reputação - gera confiança no marketplace
- Gerenciamento de contratos e pagamentos - essencial para o modelo de negócio

**Supporting Subdomains (Subdomínios de Apoio):**
- Comunicação entre clientes e freelancers - importante mas não diferenciador
- Portfolio e perfis profissionais - suporta o core mas pode usar soluções existentes
- Sistema de notificações - necessário mas não estratégico

**Generic Subdomains (Subdomínios Genéricos):**
- Autenticação e autorização - pode usar soluções de mercado
- Sistema de pagamento - integração com gateways existentes
- Relatórios financeiros - funcionalidade comum de mercado

**3. Quais decisões de design podem ser consideradas?**

- Separar o matching engine como microsserviço independente
- Integrar sistema de pagamentos terceirizados (Stripe, PayPal)
- Implementar comunicação assíncrona entre contextos
- Criar APIs bem definidas entre os bounded contexts
- Considerar event sourcing para auditoria de transações

## 🚌 Identificar e Classificar Subdomínios (2) - BusVNext

**1. Identifique o domínio de negócios da BusVNext.**

BusVNext opera no domínio de transporte público urbano inteligente, oferecendo soluções tecnológicas para otimizar rotas, gerenciar frotas, monitorar veículos em tempo real e melhorar a experiência dos passageiros através de sistemas integrados de informação.

**2. Identifique e classifique os subdomínios associados, justificando.**

**Core Domain (Domínio Central):**
- Otimização de rotas e horários - algoritmo proprietário que gera vantagem competitiva
- Monitoramento em tempo real da frota - diferencial tecnológico principal
- Análise preditiva de demanda - capacidade estratégica única

**Supporting Subdomains (Subdomínios de Apoio):**
- Gestão de passageiros e bilhetagem - importante mas não exclusivo
- Manutenção preventiva de veículos - suporta operação mas não é core
- Interface mobile para usuários - necessário mas pode usar frameworks padrão

**Generic Subdomains (Subdomínios Genéricos):**
- Sistema de cobrança e faturamento - funcionalidade comum
- Gestão de recursos humanos - não relacionado ao core business
- Relatórios regulatórios - obrigatório mas genérico

**3. Quais decisões de design podem ser consideradas?**

- Arquitetura de microserviços com comunicação event-driven
- Implementação de CQRS para separar comandos de consultas
- Sistema de cache distribuído para dados de tempo real
- API Gateway para integração com sistemas externos
- Implementação de circuit breakers para resiliência
- Data lake para análise de big data de transporte público