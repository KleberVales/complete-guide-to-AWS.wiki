# 1. AWS Deployment and Operation 

## 1.1 O que é provisionamento e operação? 
## 1.2 Maneiras de acessar os serviços da AWS
## 1.3 Tipos de modelos de implantação na nuvem
## 1.4 Operações únicas ou processos repetíveis

# 2. AWS Global Infrastructure 

## 2.1 Infraestrutura global da AWS
## 2.2 Principais pontos da infraestrutura
## 2.3 Alta disponibilidade
## 2.4 Várias Regiões 

# 3. Compute Services 

## 3.1 Serviços computacionais da AWS 

# 4. Database Services 

## 4.1 Serviços de banco de dados da AWS
## 4.2 Migração de banco de dados 

# 5. Network Services 

## 5.1 Serviços de rede da AWS

# 6. Storage Services 

## 6.1 Serviços de armazenamento da AWS 

# 7. AI, Machine Learning Services and Analytics Services 

## 7.1 Serviços de IA/de ML da AWS
## 7.2 Serviços de analytics da AWS

# 8. Other AWS Services

## 8.1 Serviços de integração de aplicações
## 8.2 Serviços de aplicações empresariais
## 8.3 Serviços de capacitação de clientes da AWS
## 8.4 Principais serviços e recursos de ferramentas do desenvolvedor
## 8.5 Serviços de computação para usuários finais
## 8.6 Serviços de frontend da AWS
## 8.7 Serviços de IoT da AWS


---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. AWS Deployment and Operation 

## 1.1 O que é provisionamento e operação? 

**🌐 Provisionamento na AWS**

Na AWS, provisionamento significa criar e configurar recursos de nuvem (como servidores, bancos de dados e redes) de forma automatizada e consistente.

   - Criação de recursos: Instâncias EC2, bancos de dados RDS, buckets S3, entre outros.

   - Automação: Uso de Infrastructure as Code (IaC) com ferramentas como AWS CloudFormation ou Terraform para evitar erros manuais.

   - Escalabilidade: Permite replicar ambientes de forma rápida e consistente, seja para desenvolvimento, teste ou produção.

   - Governança: Garante conformidade e segurança sem sacrificar agilidade.

**Formas de provisionamento**

Na AWS, existem várias formas de provisionamento de recursos, que vão desde interfaces gráficas simples até automação avançada com código. Cada método atende a diferentes níveis de experiência, escala e necessidade de governança.

🚀 Principais formas de provisionamento na AWS

- AWS Management Console:  
Interface gráfica baseada em navegador. Ideal para iniciantes ou tarefas pontuais. Permite criar instâncias EC2, buckets S3, bancos RDS etc. de forma manual e visual.

- AWS CLI (Command Line Interface):  
Ferramenta de linha de comando que interage com as APIs da AWS. Boa para automação simples, scripts e integração com pipelines.

- SDKs e APIs:  
Programadores podem usar bibliotecas oficiais (Python boto3, Java, Node.js  etc.) para criar e gerenciar recursos diretamente em aplicações.

- AWS CloudFormation:  
Infraestrutura como código (IaC). Permite definir toda a arquitetura em arquivos YAML/JSON e provisionar ambientes completos de forma repetível e escalável.

- Terraform (ferramenta de terceiros):  
Muito usado em multi-cloud. Também segue o conceito de IaC, com sintaxe declarativa para criar e gerenciar recursos AWS e de outros provedores.

- AWS Service Catalog:  
Permite que administradores criem catálogos de recursos pré-aprovados para que equipes façam autoatendimento com governança e segurança.

- Auto Scaling:  
Provisionamento dinâmico de instâncias EC2 conforme demanda. Garante elasticidade e otimização de custos.

⚠️ Pontos de atenção

- Console é ótimo para aprender, mas não escala bem em ambientes grandes.

- IaC (CloudFormation/Terraform) é considerado melhor prática para consistência e governança.

- Auto Scaling não substitui IaC, mas complementa ao ajustar capacidade dinamicamente.

- Service Catalog é essencial em empresas que precisam controlar quem pode criar o quê.

**⚙️ Operação na AWS**

Já operação envolve monitorar, gerenciar e manter esses recursos em funcionamento seguro e eficiente.

   - Monitoramento: Uso de serviços como Amazon CloudWatch para acompanhar métricas de desempenho e alertas.

   - Gerenciamento de configuração: Ajuste de parâmetros, patches e atualizações de software.

   - Segurança e conformidade: Aplicação de políticas de acesso (IAM), auditoria e controles de segurança.

   - Otimização de custos: Avaliar uso de instâncias reservadas, escalonamento automático e desligamento de recursos ociosos.

   - Continuidade operacional: Backup, recuperação de desastres e alta disponibilidade.

## 1.2 Maneiras de acessar os serviços da AWS

Você pode acessar os serviços da AWS de quatro maneiras principais: pelo Console de Gerenciamento (web), pela AWS CLI (linha de comando), por SDKs/APIs em linguagens de programação e pelo AWS CloudShell.

**🌐 Maneiras de acessar a AWS**

- Console de Gerenciamento da AWS:  
Interface web gráfica, acessada pelo navegador. Ideal para iniciantes e para gerenciar recursos de forma visual.

- AWS CLI (Command Line Interface):  
Ferramenta de linha de comando que permite executar operações em serviços AWS e automatizar tarefas com scripts.

- SDKs (Software Development Kits):  
Bibliotecas para linguagens como Python (boto3), Java, JavaScript etc. Facilitam a integração de serviços AWS em aplicações.

- APIs da AWS:  
Chamadas diretas às APIs dos serviços, oferecendo flexibilidade máxima para desenvolvedores avançados.

- AWS CloudShell:  
Shell baseado em navegador, já autenticado com suas credenciais. Permite rodar comandos sem sair do console.

⚠️ Pontos de atenção

- O Console é ótimo para aprender, mas não escala bem em ambientes grandes.

- A CLI e os SDKs são recomendados para automação e integração contínua.

- O CloudShell é prático, mas limitado em comparação com a CLI instalada localmente.

- O acesso deve sempre ser protegido com IAM e autenticação multifator (MFA).

## 1.3 Tipos de modelos de implantação na nuvem

Os principais modelos de implantação na nuvem são: nuvem pública, nuvem privada, nuvem híbrida, nuvem comunitária e, mais recentemente, multi-nuvem. Cada modelo define quem gerencia a infraestrutura, como os recursos são acessados e qual nível de controle e segurança é oferecido.

**On-Premises (local)**

Além dos modelos de implantação em nuvem (pública, privada, híbrida, comunitária e multi-nuvem), também existe o modelo on-premises, que é importante para entender o cenário completo.

- Definição: Toda a infraestrutura de TI (servidores, armazenamento, rede) é instalada e mantida dentro da própria organização, geralmente em data centers próprios.

- Controle: Máximo, já que a empresa gerencia hardware, software, segurança e atualizações.

- Custos: Elevados, pois exigem investimento inicial em equipamentos, manutenção contínua e equipe especializada.

- Escalabilidade: Limitada; aumentar capacidade demanda compra de novos equipamentos e tempo de instalação.

- Exemplo de uso: Bancos, órgãos governamentais ou empresas com requisitos regulatórios muito rígidos que não permitem uso de nuvem pública.

**Nuvem pública:**
 
Infraestrutura compartilhada entre vários clientes, oferecida por provedores como AWS, Azure ou Google Cloud.

   - Vantagem: Escalabilidade e custo reduzido.

   - Desvantagem: Menor controle e personalização.

**Nuvem privada:**
  
Infraestrutura dedicada a uma única organização, podendo ser hospedada internamente ou por terceiros.

   - Vantagem: Maior segurança e controle.

   - Desvantagem: Custo mais alto e menor elasticidade.

**Nuvem híbrida:**
  
Combina nuvem pública e privada, permitindo mover cargas de trabalho entre elas.

   - Vantagem: Flexibilidade e otimização de custos.

   - Desvantagem: Complexidade de gerenciamento.

**Nuvem comunitária:**
  
Compartilhada por várias organizações com interesses comuns (ex.: órgãos governamentais ou instituições de pesquisa).

   - Vantagem: Colaboração e custos divididos.

   - Desvantagem: Menor flexibilidade que a nuvem pública.

**Multi-nuvem:**
  
Uso de múltiplos provedores de nuvem ao mesmo tempo (ex.: AWS + Azure + Google Cloud).

   - Vantagem: Evita dependência de um único fornecedor (vendor lock-in).

   - Desvantagem: Maior complexidade técnica e de integração.

## 1.4 Operações únicas ou processos repetíveis

Na prática de gestão de TI e nuvem (como na AWS), decidir entre operações únicas e processos repetíveis depende de avaliar requisitos técnicos, de negócio e de governança.

**🔍 Critérios para avaliação**

- Frequência da atividade

   - Se a tarefa ocorre uma vez ou raramente (ex.: migração inicial de dados), pode ser operação única.

   - Se ocorre regularmente (ex.: criação de instâncias para novos projetos), deve virar processo repetível.

- Complexidade e risco

   - Operações complexas ou críticas (ex.: configuração de segurança) devem ser padronizadas em processos repetíveis para reduzir erros.

   - Atividades simples e pontuais podem ser únicas.

- Escalabilidade

   - Se a organização precisa crescer rápido, processos repetíveis (IaC, automação) são essenciais.

   - Operações únicas não escalam bem.

- Governança e conformidade

   - Requisitos regulatórios (ex.: LGPD, HIPAA) exigem consistência → processos repetíveis.

   - Se não há exigência formal, operações únicas podem ser aceitáveis.

- Custo e tempo

   - Processos repetíveis reduzem custo operacional a longo prazo.

   - Operações únicas podem ser mais baratas no curto prazo, mas caras se repetidas várias vezes.

⚙️ Exemplos práticos na AWS

- Operação única: Criar manualmente um bucket S3 para um projeto piloto.

- Processo repetível: Provisionar ambientes completos (EC2, RDS, IAM) via CloudFormation ou Terraform para cada novo cliente.


# 2. AWS Global Infrastructure 

## 2.1 Infraestrutura global da AWS

A infraestrutura global da AWS é composta por Regiões, Zonas de Disponibilidade, Zonas Locais, Wavelength Zones e Pontos de Presença (CloudFront). Essa arquitetura distribuída garante alta disponibilidade, baixa latência e resiliência para aplicações em escala mundial

## 2.2 Principais pontos da infraestrutura

**🌍 Regiões AWS**

- O que são: Conjuntos de data centers localizados em uma área geográfica específica (ex.: São Paulo, Virgínia, Frankfurt).

- Características: Cada região é independente das outras, oferecendo redundância e soberania de dados.

- Uso: Você escolhe a região mais próxima dos seus usuários ou que atende requisitos legais/regulatórios.

**🏢 Zonas de Disponibilidade (AZs)**

- O que são: Conjuntos de um ou mais data centers dentro de uma mesma região, mas fisicamente separados (com energia, rede e conectividade independentes).

- Características: Projetadas para tolerância a falhas. Se uma AZ tiver problema, outra continua funcionando.

- Uso: Aplicações críticas devem ser distribuídas em múltiplas AZs para alta disponibilidade.

**🌐 Locais da Borda (Edge Locations)**

- O que são: Pontos de presença espalhados pelo mundo, usados principalmente pelo Amazon CloudFront (CDN) e serviços de cache.

- Características: Servidores próximos dos usuários finais para entregar conteúdo com latência mínima.

- Uso: Streaming de vídeo, distribuição de sites e aplicações globais que precisam ser rápidas em qualquer lugar.

**Benefícios dos locais de borda**

Os locais de borda (Edge Locations) da AWS são pontos de presença distribuídos globalmente que funcionam como “mini data centers” próximos dos usuários finais. Eles são usados principalmente pelo Amazon CloudFront (CDN) e outros serviços de cache e rede.

🌐 Benefícios principais dos locais de borda

Baixa latência:  
Conteúdo é entregue a partir do servidor mais próximo do usuário, reduzindo tempo de resposta.

Melhor desempenho:  
Sites, vídeos e aplicações ficam mais rápidos, já que dados estáticos (imagens, scripts, vídeos) são armazenados em cache nos locais de borda.

Escalabilidade global:  
Permite que aplicações alcancem usuários em qualquer parte do mundo sem precisar replicar toda a infraestrutura em cada região.

Resiliência:  
Se um local de borda estiver indisponível, outro assume automaticamente, garantindo continuidade.

Segurança:  
Serviços como AWS Shield e AWS WAF podem ser aplicados nos locais de borda, protegendo contra ataques DDoS e outras ameaças antes que cheguem ao backend.

Otimização de custos:  
Reduz tráfego direto aos servidores de origem, economizando largura de banda e processamento.

**📊 Comparação rápida**

Elemento | Localização | Função principal | Exemplo de uso
-- | -- | -- | --
Regiões | Áreas geográficas (ex.: São Paulo, Virgínia) | Hospedar workloads | Escolher onde rodar sua aplicação
Zonas de Disponibilidade | Data centers dentro da região | Alta disponibilidade | Replicar instâncias EC2
Locais da Borda | Pontos de presença globais | Baixa latência | Distribuição de conteúdo via CloudFront

## 2.3 Alta disponibilidade

Alta disponibilidade (HA) é a capacidade de um sistema de TI, aplicação ou serviço permanecer acessível e confiável quase 100% do tempo, mesmo diante de falhas, manutenções ou desastres.

**🌐 Definição**

- Alta disponibilidade significa que um sistema é projetado para minimizar ou eliminar o downtime (tempo fora do ar).

- Isso envolve redundância (múltiplos servidores, redes e fontes de energia) e resiliência (capacidade de se recuperar rapidamente de falhas).

- O objetivo é garantir que os serviços estejam sempre acessíveis aos usuários, atendendo expectativas de desempenho e confiabilidade.

## 2.4 Várias Regiões 

O uso de várias Regiões na AWS é uma estratégia de arquitetura que aproveita a infraestrutura global da nuvem para aumentar resiliência, disponibilidade e proximidade com usuários.

**🌍 O que significa usar várias Regiões**

- Distribuição geográfica: Hospedar aplicações em diferentes regiões (ex.: São Paulo, Virgínia, Frankfurt).

- Redundância: Se uma região tiver falha ou indisponibilidade, outra pode assumir.

- Latência reduzida: Usuários acessam a região mais próxima, melhorando desempenho.

- Compliance: Atender requisitos legais de soberania de dados (ex.: manter dados na União Europeia).


# 3. Compute Services 


## 3.1 Serviços computacionais da AWS 

### 🔐 Principais famílias de instâncias EC2 e seus usos

O uso adequado das instâncias Amazon EC2 depende do tipo de carga de trabalho. Existem famílias otimizadas para computação, memória, armazenamento e uso geral, cada uma projetada para cenários específicos.

- Instâncias de uso geral

   - Balanceiam CPU, memória e rede.

   - Ideais para aplicações web, ambientes de desenvolvimento e bancos de dados pequenos.

   - Exemplo: família t3 ou m6i.

- Instâncias otimizadas para computação

   - Oferecem alta performance de CPU.

   - Usadas em processamento intensivo, simulações científicas, análise de dados e jogos.

   - Exemplo: família c7g (Graviton3) ou c6i.

- Instâncias otimizadas para memória

   - Grande quantidade de RAM em relação ao CPU.

   - Ideais para bancos de dados em memória (Redis, SAP HANA) e análises em tempo real.

   - Exemplo: família r6g ou x2idn.

- Instâncias otimizadas para armazenamento

   - Alta capacidade de armazenamento local e throughput de I/O.

   - Usadas em sistemas de arquivos distribuídos, data lakes e big data.

   - Exemplo: família i4i ou d2.

- Instâncias otimizadas para aceleração de GPU

   - Projetadas para machine learning, renderização gráfica e HPC.

   - Exemplo: família p4d ou g5.

📊 Comparação prática

Família | Uso adequado | Exemplo de instância
-- | -- | --
Uso geral | Aplicações web, dev/teste | t3, m6i
Computação | Processamento intensivo | c7g, c6i
Memória | Bancos de dados em memória | r6g, x2idn
Armazenamento | Big data, sistemas distribuídos | i4i, d2
GPU | Machine learning, renderização | p4d, g5

🚨 Pontos de atenção

  - Escolher instância errada pode gerar custos altos sem ganho de desempenho.

  - Sempre avaliar requisitos de CPU, memória, armazenamento e rede antes da escolha.

  - Usar o AWS Compute Optimizer para recomendações automáticas.

  - Considerar modelos de preço (sob demanda, reservada, spot) para otimizar custos.

### 🚀 Principais opções de contêiner na AWS

- Amazon ECS (Elastic Container Service)

   - Serviço de orquestração de contêineres nativo da AWS.

   - Ideal para quem quer simplicidade e integração direta com outros serviços AWS.

   - Suporta execução em EC2 ou AWS Fargate (sem servidor).

   - Uso adequado: aplicações que precisam de gestão simplificada e forte integração com a AWS.

- Amazon EKS (Elastic Kubernetes Service)

   - Serviço gerenciado de Kubernetes.

   - Ideal para quem já usa Kubernetes ou precisa de portabilidade entre nuvens.

   - Suporta execução em EC2 ou Fargate.

   - Uso adequado: aplicações que exigem flexibilidade, padrões abertos e ecossistema Kubernetes.

- AWS Fargate

   - Serviço de execução serverless para contêineres.

   - Elimina necessidade de gerenciar servidores ou clusters.

   - Uso adequado: workloads que precisam de escala automática e sem gerenciamento de infraestrutura.

- Amazon App Runner

   - Serviço totalmente gerenciado para rodar aplicações em contêineres ou código diretamente.

   - Ideal para desenvolvedores que querem focar apenas no código.

   - Uso adequado: aplicações web e APIs que precisam de deploy rápido e simplificado.


📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
ECS | Orquestração nativa AWS | Simplicidade e integração direta
EKS | Kubernetes gerenciado | Portabilidade e ecossistema Kubernetes
Fargate | Execução serverless | Escala sem gerenciar servidores
App Runner | Deploy simplificado | Aplicações web e APIs rápidas

🚨 Pontos de atenção

  - ECS é ótimo para quem quer simplicidade e não precisa de Kubernetes.

  - EKS é indicado para equipes que já usam Kubernetes ou querem padrões abertos.

  - Fargate reduz complexidade, mas pode ter custo maior em cargas contínuas.

  - App Runner é ideal para desenvolvedores que querem abstrair infraestrutura.

### 🚀 Principais opções de computação serverless na AWS

Na AWS, existem várias opções de computação sem servidor (serverless), e reconhecer o uso adequado de cada uma é essencial para escolher a solução certa para sua aplicação.

- AWS Lambda

   - Executa código em resposta a eventos (event-driven).

   - Suporta diversas linguagens (Python, Node.js, Java, Go, etc.).

   - Escala automaticamente conforme a demanda.

   - Uso adequado: funções pequenas e independentes, processamento de eventos, automação, APIs serverless.

   - Exemplo: processar uploads em um bucket S3 ou responder a requisições HTTP via API Gateway.

- AWS Fargate

   - Serviço para executar contêineres sem gerenciar servidores.

   - Funciona com Amazon ECS e Amazon EKS.

   - Escala automaticamente os contêineres conforme a carga.

   - Uso adequado: aplicações em contêiner que precisam rodar continuamente ou em escala, sem gerenciar infraestrutura.

   - Exemplo: rodar uma aplicação web em contêiner ou um microserviço em Kubernetes.

- Amazon API Gateway (com Lambda ou Fargate)

   - Cria e gerencia APIs sem servidor.

   - Uso adequado: expor endpoints REST ou WebSocket sem precisar de servidores dedicados.

- Step Functions

   - Orquestração de fluxos serverless.

   - Uso adequado: coordenar múltiplas funções Lambda ou serviços em workflows complexos.

- App Runner

   - Executa aplicações web e APIs diretamente a partir de código ou contêiner.

   - Uso adequado: deploy rápido de aplicações sem precisar configurar ECS/EKS.

📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
Lambda | Executar código sob demanda | Processamento de eventos, automação
Fargate | Executar contêineres sem servidor | Aplicações contínuas em contêiner
API Gateway | Gerenciar APIs serverless | Expor endpoints REST/WebSocket
Step Functions | Orquestrar workflows | Coordenação de múltiplas funções
App Runner | Deploy simplificado | Aplicações web e APIs rápidas

🚨 Pontos de atenção

- Lambda é ideal para cargas curtas e event-driven, mas não para processos longos.

- Fargate é melhor para workloads contínuos ou complexos em contêineres.

- App Runner abstrai infraestrutura, mas tem menos flexibilidade que ECS/EKS.

- Sempre considerar custos e tempo de execução: Lambda cobra por invocação e tempo de execução, Fargate cobra por recursos provisionados.

### Como o Auto Scaling proporciona elasticidade

- Escalabilidade automática: aumenta ou diminui o número de instâncias EC2 de acordo com métricas (CPU, memória, tráfego).

- Resiliência: substitui instâncias com falha para manter disponibilidade.

- Eficiência de custos: evita pagar por recursos ociosos, ajustando capacidade conforme necessário.

- Integração com outros serviços: funciona com EC2, ECS, DynamoDB, Aurora e mais.

O Auto Scaling da AWS é um recurso fundamental para garantir elasticidade, ou seja, a capacidade de ajustar automaticamente os recursos de computação conforme a demanda muda.

🔐 O que significa elasticidade

- Elasticidade é a habilidade de aumentar ou reduzir recursos de forma automática e dinâmica.

- Permite que aplicações mantenham desempenho consistente sem desperdício de custos.

- É um dos pilares da computação em nuvem.

📊 Exemplos práticos

Cenário | Elasticidade com Auto Scaling
-- | --
Aplicação web com picos de acesso | Escala horizontalmente adicionando instâncias EC2
Banco de dados Aurora | Ajusta capacidade de leitura conforme número de consultas
Fila de processamento de mensagens | Aumenta workers quando há acúmulo de mensagens
E-commerce em datas sazonais | Escala para lidar com Black Friday e reduz após o evento

🚨 Pontos de atenção

- Definir métricas corretas (CPU, latência, throughput) para acionar o scaling.

- Usar políticas de scaling bem configuradas para evitar oscilações excessivas.

- Combinar com Elastic Load Balancer (ELB) para distribuir tráfego entre instâncias.

### Finalidades principais dos balanceadores de carga

Os balanceadores de carga (Load Balancers) na AWS — como o Elastic Load Balancing (ELB) — têm finalidades essenciais para garantir disponibilidade, escalabilidade e desempenho das aplicações.

finalidade:

Distribuição de tráfego:

- Repartem requisições entre múltiplas instâncias EC2, containers ou outros recursos.

Evitam sobrecarga em um único servidor.

- Alta disponibilidade:

   - Redirecionam tráfego automaticamente para instâncias saudáveis.

   - Garantem que falhas em servidores não afetem o serviço.

- Escalabilidade automática:

   - Funcionam em conjunto com Auto Scaling, ajustando dinamicamente a capacidade.

   - Permitem lidar com picos de tráfego sem intervenção manual.

- Segurança:

   - Integram-se com AWS WAF e Shield para proteção contra ataques.

   - Suportam TLS/SSL para criptografia de tráfego.

- Flexibilidade de protocolos:

   - Suportam HTTP/HTTPS, TCP, UDP e gRPC.

   - Podem balancear tráfego de aplicações web, APIs, jogos online e streaming.

- Integração com múltiplas zonas de disponibilidade (AZs):

   - Garantem resiliência distribuindo tráfego entre diferentes datacenters.

📊 Tipos de balanceadores de carga na AWS

Tipo | Finalidade | Exemplo de uso
-- | -- | --
Application Load Balancer (ALB) | Balanceamento em nível de aplicação (camada 7) | APIs REST, microsserviços, aplicações web
Network Load Balancer (NLB) | Balanceamento em nível de rede (camada 4) | Tráfego TCP/UDP de baixa latência
Gateway Load Balancer (GWLB) | Integração com appliances de segurança | Firewalls de terceiros, inspeção de tráfego
Classic Load Balancer (CLB) | Balanceamento básico (camada 4/7) | Aplicações legadas

🚨 Pontos de atenção

- Escolher o tipo de load balancer depende do protocolo e da arquitetura da aplicação.

- ALB é ideal para aplicações modernas baseadas em microsserviços.

- NLB é indicado para tráfego de alta performance e baixa latência.

- GWLB é usado quando há necessidade de inspeção profunda de pacotes.


# 4. Database Services 


## 4.1 Serviços de banco de dados da AWS

### Bancos de dados hospedados no EC2

Na AWS, você pode escolher entre hospedar seu próprio banco de dados em instâncias EC2 ou usar serviços de banco de dados gerenciados pela AWS (como Amazon RDS, Aurora, DynamoDB). A decisão depende de fatores como controle, manutenção, escalabilidade e custo.

- Características:

   - Você instala e gerencia o banco de dados (MySQL, PostgreSQL, Oracle, MongoDB etc.) diretamente em uma instância EC2.

   - Total controle sobre configuração, versão, tuning e sistema operacional.

- Vantagens:

   - Flexibilidade máxima (qualquer engine, qualquer configuração).

   - Possibilidade de usar bancos não suportados pelo RDS/AWS.

- Desvantagens:

   - Responsabilidade total pela manutenção: backups, patches, alta disponibilidade, replicação.

   - Maior esforço operacional e risco de erros.

- Uso adequado:

   - Quando você precisa de customizações avançadas ou engines não suportadas pela AWS.

   - Cenários de laboratório, testes específicos ou aplicações legadas.

### Bancos de dados gerenciados pela AWS (RDS, Aurora, DynamoDB)

- Características:

   - Serviço gerenciado: AWS cuida de backups, patches, replicação e alta disponibilidade.

   - Suporte a engines populares (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB) e bancos nativos (Aurora, DynamoDB).

- Vantagens:

   - Menor esforço operacional.

   - Escalabilidade automática (Aurora e DynamoDB).

   - Alta disponibilidade integrada (Multi-AZ).

   - Segurança integrada (IAM, KMS, VPC).

- Desvantagens:

   - Menor flexibilidade para customizações profundas.

   - Custo pode ser maior em workloads muito específicos.

- Uso adequado:

   - Quando você precisa de alta disponibilidade, escalabilidade e menor esforço de manutenção.

   - Aplicações modernas, ambientes de produção e workloads críticos.

📊 Comparação prática

Opção | Vantagens | Desvantagens | Uso adequado
-- | -- | -- | --
Banco no EC2 | Flexibilidade total, qualquer engine | Manutenção manual, maior risco | Customizações avançadas, engines não suportadas
Banco gerenciado (RDS/Aurora/DynamoDB) | Menos manutenção, escalabilidade, alta disponibilidade | Menos flexibilidade | Produção, workloads críticos, apps modernas

🚨 Pontos de atenção

- Se o objetivo é reduzir esforço operacional e aumentar confiabilidade, prefira RDS/Aurora/DynamoDB.

- Se você precisa de controle total ou engines não suportadas, use EC2.

- Sempre considerar custos de operação vs custos de serviço gerenciado.

### Bancos de dados relacionais na AWS

Na AWS, os bancos de dados relacionais são oferecidos principalmente por meio de serviços gerenciados como Amazon RDS e Amazon Aurora, que permitem trabalhar com dados estruturados em tabelas, colunas e linhas, usando SQL como linguagem de consulta.

- Amazon RDS (Relational Database Service)

   - Serviço gerenciado que suporta várias engines de banco de dados relacionais:

      - MySQL

      - PostgreSQL

      - MariaDB

      - Oracle

      - Microsoft SQL Server

   - Automatiza tarefas administrativas como backups, patching, replicação e escalabilidade.

   - Uso adequado: aplicações que precisam de bancos relacionais tradicionais com menor esforço de manutenção.

- Amazon Aurora

   - Banco de dados relacional compatível com MySQL e PostgreSQL, mas desenvolvido pela AWS.

   - Oferece desempenho até 5x maior que MySQL e 3x maior que PostgreSQL em hardware equivalente.

   - Escalabilidade automática e alta disponibilidade integrada (Multi-AZ).

   - Uso adequado: aplicações modernas que precisam de alta performance e resiliência, sem perder compatibilidade com SQL.

📊 Comparação prática

Serviço | Compatibilidade | Diferencial | Uso adequado
-- | -- | -- | --
Amazon RDS | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server | Serviço gerenciado com suporte a múltiplas engines | Aplicações que já usam bancos relacionais tradicionais
Amazon Aurora | MySQL e PostgreSQL | Performance superior, escalabilidade automática | Aplicações modernas que exigem alta performance

🚨 Pontos de atenção

- Ambos são relacionais, ou seja, usam modelo de tabelas e SQL.

- Aurora é indicado para workloads críticos e de alta escala.

- RDS é mais flexível em termos de engines suportadas.

- Sempre aplicar princípio de menor privilégio no IAM e configurar criptografia (KMS) para proteger dados.

### Bancos de dados NoSQL na AWS

Na AWS, além dos bancos relacionais, existem opções NoSQL que oferecem alta escalabilidade e flexibilidade para trabalhar com dados não estruturados ou semi-estruturados. O principal serviço é o Amazon DynamoDB, mas há outros que podem ser usados dependendo do caso.

- Amazon DynamoDB

   - Banco de dados NoSQL totalmente gerenciado.

   - Oferece latência de milissegundos em qualquer escala.

   - Suporta modelos de chave-valor e documentos.

   - Ideal para aplicações que precisam de alta disponibilidade e escalabilidade automática.

   - Exemplo: sistemas de e-commerce, jogos online, IoT.

- Amazon DocumentDB (compatível com MongoDB)

   - Banco de dados de documentos, compatível com APIs do MongoDB.

   - Ideal para aplicações que usam JSON como formato de dados.

   - Exemplo: catálogos de produtos, perfis de usuários.

- Amazon Keyspaces (para Apache Cassandra)

   - Banco de dados NoSQL baseado em colunas.

   - Compatível com Cassandra Query Language (CQL).

   - Exemplo: aplicações que precisam de escalabilidade global e baixa latência.

📊 Comparação prática

Serviço | Modelo NoSQL | Uso adequado
-- | -- | --
DynamoDB | Chave-valor / documentos | Escalabilidade automática, baixa latência
DocumentDB | Documentos (JSON) | Aplicações compatíveis com MongoDB
Keyspaces | Colunas distribuídas | Workloads compatíveis com Cassandra

🚨 Pontos de atenção

- Bancos NoSQL são ideais para dados dinâmicos, não estruturados ou de alta escala.

- DynamoDB é o mais usado por ser nativo e totalmente gerenciado.

- Escolha depende do modelo de dados (documentos, chave-valor, colunas).

- Sempre considerar requisitos de latência, escalabilidade e compatibilidade.

### Bancos de dados baseados em memória na AWS

Na AWS, os bancos de dados baseados em memória são usados para oferecer altíssimo desempenho e baixa latência, já que os dados ficam armazenados diretamente na memória RAM em vez de disco. O principal serviço é o Amazon ElastiCache, mas há outras opções dependendo do caso de uso.

- Amazon ElastiCache

   - Serviço totalmente gerenciado para cache em memória.

   -  Compatível com Redis e Memcached.

   - Ideal para acelerar aplicações web, reduzir carga em bancos relacionais e melhorar desempenho de leitura.

   - Exemplo: armazenar sessões de usuários, rankings em tempo real, caching de resultados de consultas.

- Amazon MemoryDB for Redis

   - Banco de dados em memória compatível com Redis, mas com alta durabilidade e consistência.

   - Mantém dados em memória com replicação e persistência em disco.

   - Ideal para aplicações críticas que precisam de velocidade de Redis com confiabilidade extra.

   - Exemplo: sistemas financeiros, e-commerce com carrinhos persistentes.

📊 Comparação prática

Serviço | Modelo | Uso adequado
-- | -- | --
ElastiCache (Redis/Memcached) | Cache em memória | Acelerar aplicações, reduzir consultas repetidas
MemoryDB for Redis | Banco em memória com persistência | Workloads críticos que exigem alta durabilidade

🚨 Pontos de atenção

- Bancos em memória são ideais para dados temporários ou altamente acessados.

- ElastiCache é ótimo para caching e performance.

- MemoryDB é indicado quando você precisa de persistência e alta confiabilidade além da velocidade.

- Sempre considerar custos de memória RAM, que são mais altos que armazenamento em disco.

## 4.2 Migração de banco de dados 

### Ferramentas de migração de banco de dados na AWS

Na AWS, existem ferramentas específicas para migração de banco de dados, que ajudam tanto na transferência de dados quanto na conversão de esquemas entre diferentes engines. As duas principais são o AWS Database Migration Service (DMS) e o AWS Schema Conversion Tool (SCT).

- AWS Database Migration Service (AWS DMS)

   - Serviço gerenciado que facilita a migração de dados entre bancos de dados.

   - Suporta migração homogênea (ex.: Oracle → Oracle, MySQL → MySQL) e heterogênea (ex.: Oracle → PostgreSQL).

   - Permite migração com mínima indisponibilidade, mantendo o banco de origem ativo durante o processo.

   - Uso adequado: transferir dados de forma segura e contínua para a AWS ou entre diferentes bancos.

- AWS Schema Conversion Tool (AWS SCT)

   - Ferramenta que converte automaticamente esquemas de banco de dados de um engine para outro.

   - Exemplo: converter tabelas, índices e procedimentos armazenados de Oracle para PostgreSQL ou Aurora.

   - Gera relatórios sobre elementos que não podem ser convertidos automaticamente, ajudando na adaptação manual.

   - Uso adequado: quando há necessidade de migrar entre engines diferentes e ajustar compatibilidade.

📊 Comparação prática

Ferramenta | Função principal | Uso adequado
-- | -- | --
AWS DMS | Migração de dados | Transferir dados com mínima indisponibilidade
AWS SCT | Conversão de esquemas | Migrar entre engines diferentes (Oracle → Aurora)

🚨 Pontos de atenção

- Normalmente, usa-se SCT primeiro para converter o esquema, e depois DMS para migrar os dados.

- É importante validar compatibilidade e ajustar elementos que não podem ser convertidos automaticamente.

- Ambas ferramentas reduzem esforço manual e aceleram migrações complexas.


# 5. Network Services 


## 5.1 Serviços de rede da AWS

### Componentes fundamentais de uma VPC

Os principais componentes de uma Amazon VPC (Virtual Private Cloud) incluem sub-redes, gateways, tabelas de rotas, grupos de segurança e ACLs de rede, que juntos permitem criar uma rede isolada e segura dentro da AWS.

- Sub-redes:

   - Dividem a VPC em segmentos lógicos de rede.

   - Podem ser públicas (com acesso à internet via Internet Gateway) ou privadas (sem acesso direto à internet).

- Internet Gateway:

   - Permite que recursos em sub-redes públicas se conectem à internet.

   - É anexado à VPC e configurado nas tabelas de rotas.

- NAT Gateway:

   - Permite que instâncias em sub-redes privadas iniciem conexões com a internet (ex.: baixar atualizações), sem ficarem acessíveis externamente.

- Tabelas de rotas:

   - Definem como o tráfego é roteado dentro da VPC e para fora dela.

   - Associadas a sub-redes específicas.

- Security Groups:

   - Firewalls virtuais em nível de instância.

   - Controlam tráfego de entrada e saída de recursos como EC2.

- Network ACLs (Access Control Lists):

   - Firewalls em nível de sub-rede.

   - Oferecem controle adicional sobre tráfego permitido ou negado.

- Peering de VPC:

   - Conecta duas VPCs para que possam se comunicar como se estivessem na mesma rede.

- Endpoints de VPC:

   - Permitem acesso privado a serviços da AWS (como S3 ou DynamoDB) sem passar pela internet.

🚨 Pontos de atenção

- Sub-redes públicas devem ser usadas apenas para recursos que precisam ser acessíveis externamente.

- Sub-redes privadas + NAT Gateway são recomendadas para instâncias que precisam acessar a internet sem ficarem expostas.

- Security Groups são stateful (lembram conexões), enquanto NACLs são stateless (precisam de regras explícitas).

- Sempre aplicar o princípio de menor privilégio nas regras de segurança.

### Componentes de segurança em uma VPC

A segurança em uma VPC (Virtual Private Cloud) é garantida por mecanismos como grupos de segurança, ACLs de rede e serviços adicionais como o Amazon Inspector, que juntos controlam tráfego, protegem instâncias e identificam vulnerabilidades.

- Grupos de segurança:

   - Funcionam como firewalls virtuais em nível de instância.

   - Controlam tráfego de entrada e saída com base em portas, protocolos e origens.

   - São stateful: se uma conexão é permitida de entrada, a resposta de saída é automaticamente permitida.

- ACLs de rede (Network Access Control Lists):

   - Funcionam como firewalls em nível de sub-rede.

   - São stateless: cada regra de entrada e saída deve ser configurada separadamente.

   - Úteis para aplicar regras mais amplas de segurança em toda a sub-rede.

- Amazon Inspector:

   - Serviço de avaliação de vulnerabilidades.

   - Analisa instâncias EC2, containers e funções Lambda para identificar falhas de segurança.

   - Integra-se com Security Hub para consolidar achados e facilitar resposta a incidentes.

🚨 Pontos de atenção

- Grupos de segurança são recomendados para controle refinado de instâncias.

- ACLs de rede complementam a proteção em nível de sub-rede.

- Amazon Inspector ajuda a identificar vulnerabilidades que não seriam detectadas apenas com regras de firewall.

- Melhor prática: usar camadas de segurança combinadas (defesa em profundidade).

### Finalidades principais do Amazon Route 53

O Amazon Route 53 é o serviço de DNS gerenciado da AWS, cuja finalidade principal é rotear usuários de forma confiável e escalável para aplicações na internet, além de oferecer registro de domínios, balanceamento de carga e monitoramento de saúde

- Resolução de nomes DNS:  
Traduz nomes de domínio (ex.: meusite.com) em endereços IP para que usuários possam acessar aplicações.

- Registro de domínios:  
Permite registrar e gerenciar domínios diretamente pela AWS.

- Roteamento inteligente:  
Direciona tráfego com base em políticas como geolocalização, latência ou failover.

   - Exemplo: enviar usuários da América do Sul para servidores em São Paulo.

- Monitoramento de saúde:  
Verifica se endpoints estão ativos e redireciona tráfego automaticamente em caso de falha.

- Alta disponibilidade e escalabilidade:  
Servidores DNS distribuídos globalmente garantem resposta rápida e confiável, mesmo em picos de tráfego.

- Integração com outros serviços AWS:  
Funciona em conjunto com Elastic Load Balancing, CloudFront e S3, criando arquiteturas resilientes.

🚨 Pontos de atenção

- Route 53 é pago por consulta DNS e registro de domínios, então é importante avaliar custos em ambientes de alto tráfego.

- O serviço é crítico para disponibilidade: uma configuração incorreta pode tornar aplicações inacessíveis.

- Melhor prática: combinar Route 53 + ELB + Auto Scaling para máxima resiliência.

### Principais opções de conectividade de rede com a AWS

Na AWS, existem várias opções de conectividade de rede que permitem integrar sua infraestrutura local (on-premises) ou outras nuvens com a Virtual Private Cloud (VPC). As duas mais conhecidas são AWS VPN e AWS Direct Connect, mas há outras que complementam a estratégia.

- AWS Site-to-Site VPN

   - Conexão criptografada via internet entre sua rede local e a VPC.

   - Rápida de configurar e com custo acessível.

   - Uso adequado: quando precisa de conectividade segura, mas não exige latência muito baixa.

- AWS Client VPN

   - VPN gerenciada para usuários finais.

   - Permite que funcionários acessem recursos da VPC de forma segura a partir de qualquer lugar.

   - Uso adequado: acesso remoto de colaboradores.

- AWS Direct Connect

   - Conexão dedicada e privada entre seu datacenter e a AWS.

   - Oferece maior largura de banda e menor latência em comparação à VPN.

   - Uso adequado: workloads críticos, transferência de grandes volumes de dados, aplicações sensíveis à latência.

- Transit Gateway

   - Facilita a interconexão de múltiplas VPCs e redes locais.

   - Simplifica a gestão de topologias complexas.

   - Uso adequado: ambientes multi-VPC ou híbridos.

- VPC Peering

   - Conecta duas VPCs diretamente, permitindo comunicação privada entre elas.

   - Uso adequado: integração de aplicações em diferentes VPCs sem necessidade de internet.

🚨 Pontos de atenção

- VPN é mais rápida de configurar, mas depende da internet pública.

- Direct Connect é mais confiável e performático, mas exige contrato com provedores e maior custo.

- Transit Gateway é ideal para arquiteturas complexas.

- VPC Peering é simples, mas não escala bem em ambientes com muitas VPCs.


# 6. Storage Services 

## 6.1 Serviços de armazenamento da AWS 

### Usos principais do armazenamento de objetos

O armazenamento de objetos (na AWS, representado principalmente pelo Amazon S3) é um modelo voltado para guardar grandes volumes de dados não estruturados, acessados via API ou URL, sem a necessidade de sistemas de arquivos tradicionais.

- Armazenamento de mídia

   - Fotos, vídeos, áudios e documentos.

   - Exemplo: sites de streaming ou bibliotecas digitais.

- Backups e recuperação de desastres

   - Guardar cópias de segurança de sistemas e bancos de dados.

   - Exemplo: snapshots de aplicações críticas.

- Big Data e análise

   - Repositório central para dados brutos que serão processados por ferramentas como Athena, EMR ou Redshift Spectrum.

- Arquivamento de longo prazo

   - Dados raramente acessados, mas que precisam ser preservados.

   - Exemplo: logs históricos, registros médicos, dados financeiros.

- Distribuição de conteúdo

   - Integração com Amazon CloudFront para entregar arquivos globalmente com baixa latência.

   - Exemplo: sites que servem imagens e vídeos para usuários em diferentes regiões.

- Aplicações modernas (serverless e web)

   - Hospedagem de sites estáticos diretamente no S3.

   - Exemplo: páginas HTML, CSS e JavaScript sem necessidade de servidor.

🚨 Pontos de atenção

- Armazenamento de objetos não é ideal para bancos de dados transacionais (use RDS ou DynamoDB).

- É altamente escalável, mas acessado via API/HTTP, não como sistema de arquivos tradicional.

- Classes de armazenamento (Standard, Intelligent-Tiering, Glacier) ajudam a otimizar custos conforme o padrão de acesso.

### Principais storage classes do Amazon S3

O Amazon S3 oferece diferentes storage classes para equilibrar custo, desempenho e durabilidade de acordo com o padrão de acesso aos dados. Reconhecer essas diferenças é essencial para otimizar custos sem comprometer disponibilidade.

- S3 Standard

   - Alta durabilidade (99,999999999%) e disponibilidade.

   - Ideal para dados acessados com frequência.

   - Uso: sites, aplicações críticas, conteúdo dinâmico.

- S3 Intelligent-Tiering

   - Move automaticamente objetos entre camadas de acesso frequente e infrequente.

   - Sem impacto de desempenho ou custo de recuperação.

   - Uso: dados com padrões de acesso imprevisíveis.

- S3 Standard-IA (Infrequent Access)

   - Menor custo de armazenamento, mas taxa para recuperação.

   - Ideal para dados acessados ocasionalmente, mas que precisam estar disponíveis rapidamente.

   - Uso: backups, logs históricos.

- S3 One Zone-IA

   - Similar ao Standard-IA, mas armazenado em uma única zona de disponibilidade.

   - Mais barato, porém menos resiliente.

   - Uso: dados secundários ou facilmente reconstituíveis.

- S3 Glacier Instant Retrieval

   - Baixo custo com recuperação em milissegundos.

   - Uso: arquivamento que ainda exige acesso rápido (ex.: registros médicos).

- S3 Glacier Flexible Retrieval

   - Recuperação em minutos ou horas.

   - Muito barato para arquivamento de longo prazo.

   - Uso: dados raramente acessados, mas que podem esperar para serem recuperados.

- S3 Glacier Deep Archive

   - Opção mais barata de todas.

   - Recuperação em horas (até 12h).

   - Uso: arquivamento de longo prazo (ex.: dados fiscais, históricos).

🚨 Pontos de atenção

- Standard é ideal para dados ativos.

- Intelligent-Tiering é ótimo para cenários onde não se sabe o padrão de acesso.

- IA e One Zone-IA reduzem custos, mas exigem cuidado com disponibilidade.

- Glacier é voltado para arquivamento, com diferentes tempos de recuperação.

- Sempre considerar trade-off entre custo e tempo de acesso.

### Soluções de armazenamento em bloco na AWS

- Amazon Elastic Block Store (EBS)

   - Armazenamento em blocos persistente, anexado a instâncias EC2.

   - Funciona como um disco virtual que continua existindo mesmo após a instância ser desligada.

   - Suporta diferentes tipos de volumes:

      - General Purpose SSD (gp3/gp2) → balanceia custo e desempenho.

      - Provisioned IOPS SSD (io2/io1) → alta performance para bancos de dados críticos.

      - Throughput Optimized HDD (st1) → ideal para grandes volumes de dados sequenciais.

      - Cold HDD (sc1) → baixo custo para dados raramente acessados.

   - Uso adequado: sistemas operacionais, bancos de dados, aplicações que exigem persistência e alta confiabilidade.

- Instance Store (Armazenamento de instância)

   - Armazenamento em blocos efêmero, diretamente ligado ao hardware físico da instância EC2.

   - Os dados são perdidos quando a instância é interrompida, desligada ou encerrada.

   - Oferece altíssima performance, já que está fisicamente acoplado ao host.

   - Uso adequado: cache temporário, buffers, dados transitórios ou aplicações que podem reconstruir os dados facilmente.

🚨 Pontos de atenção

- EBS é a escolha padrão para armazenamento confiável e persistente.

- Instance Store deve ser usado apenas para dados temporários, pois não sobrevive a reinicializações.

- Sempre considerar custo vs performance: EBS oferece flexibilidade, enquanto Instance Store oferece velocidade bruta.

### Serviços de arquivos na AWS

Na AWS, os serviços de arquivos são voltados para cenários em que aplicações precisam acessar dados em formato de sistema de arquivos (arquivos e diretórios), em vez de objetos (S3) ou blocos (EBS). Os principais são o Amazon Elastic File System (EFS) e o Amazon FSx.

- Amazon Elastic File System (EFS)

   - Sistema de arquivos NFS (Network File System) totalmente gerenciado.

   - Escala automaticamente conforme o volume de dados cresce.

   - Permite acesso simultâneo de múltiplas instâncias EC2.

   - Uso adequado: aplicações que precisam de compartilhamento de arquivos em tempo real, como ambientes de desenvolvimento, CMS ou aplicações web.

- Amazon FSx

   - Serviço de arquivos otimizado para workloads específicos.

   - Oferece diferentes variantes:

      - FSx for Windows File Server → compatível com SMB, ideal para aplicações que exigem integração com Windows.

      - FSx for Lustre → sistema de arquivos de alta performance, usado em HPC (High Performance Computing), machine learning e big data.

      - FSx for NetApp ONTAP → compatível com ONTAP, ideal para ambientes híbridos e integração com datacenters.

      - FSx for OpenZFS → baseado em ZFS, indicado para workloads que exigem snapshots e replicação avançada.

   - Uso adequado: quando há necessidade de compatibilidade com sistemas de arquivos específicos ou workloads de alta performance.

🚨 Pontos de atenção

- EFS é simples e escalável, mas voltado para ambientes Linux.

- FSx oferece flexibilidade para workloads específicos (Windows, HPC, híbridos).

- Sempre considerar compatibilidade com protocolos (NFS, SMB, Lustre, ONTAP, ZFS) antes da escolha.

- Custos variam conforme tipo de FSx e volume de dados.

### Sistemas de arquivos em cache na AWS

Na AWS, os sistemas de arquivos em cache são usados para integrar ambientes on-premises (datacenters locais) com a nuvem, permitindo que dados armazenados na AWS sejam acessados de forma transparente como se estivessem em sistemas de arquivos locais. O principal serviço é o AWS Storage Gateway.

- AWS Storage Gateway (File Gateway)

   - Permite que aplicações locais acessem objetos armazenados no Amazon S3 como se fossem arquivos em um sistema de arquivos tradicional (NFS/SMB).

   - Os dados mais acessados ficam em cache local, garantindo baixa latência.

   - Ideal para backup, arquivamento e integração de aplicações legadas com a nuvem.

- AWS Storage Gateway (Volume Gateway)

   - Apresenta volumes de armazenamento em blocos para servidores locais.

   - Os dados são replicados para a AWS (EBS/S3) e mantidos em cache local.

   - Uso adequado: integração de aplicações que exigem discos virtuais persistentes.

- AWS Storage Gateway (Tape Gateway)

   - Emula bibliotecas de fitas físicas, mas armazena os dados em S3 Glacier.

   - Permite que sistemas de backup legados continuem funcionando sem mudanças, mas com armazenamento em nuvem.

   - Uso adequado: arquivamento de longo prazo com custo reduzido.

🚨 Pontos de atenção

- O cache local garante baixa latência para dados acessados com frequência.

- O backend na AWS garante durabilidade e escalabilidade.

- É uma solução ideal para ambientes híbridos, onde parte da infraestrutura ainda está on-premises.

- Escolha o tipo de gateway conforme o modelo de dados (arquivos, blocos ou fitas).

### Casos de uso das políticas de ciclo de vida

- Otimização de custos com dados raramente acessados

   - Mover objetos do S3 Standard para S3 Standard-IA ou S3 Glacier após determinado período.

   - Exemplo: logs de aplicação que só precisam ser mantidos por alguns meses.

- Arquivamento de longo prazo

   - Transferir dados para S3 Glacier Deep Archive após anos de retenção.

   - Exemplo: registros fiscais ou médicos que devem ser guardados por 5–10 anos.

- Exclusão automática de dados

   - Configurar regras para excluir objetos após certo tempo.

   - Exemplo: arquivos temporários ou backups que só precisam existir por 30 dias.

- Gerenciamento de versões

   - Em buckets com versionamento habilitado, mover versões antigas para classes mais baratas ou excluí-las.

   - Exemplo: manter apenas a versão mais recente de documentos e arquivar as anteriores.

- Ciclo de vida de dados em data lakes

   - Dados brutos podem ser mantidos em S3 Standard para análise inicial e depois migrados para Glacier.

   - Exemplo: pipelines de big data que processam dados históricos.

🚨 Pontos de atenção

- Políticas de ciclo de vida são aplicadas automaticamente, sem necessidade de intervenção manual.

- É importante definir regras alinhadas a compliance e requisitos legais.

- Usar ciclo de vida junto com Intelligent-Tiering pode maximizar economia sem perder acessibilidade.

### Casos de uso do AWS Backup

O AWS Backup é um serviço totalmente gerenciado que centraliza e automatiza o backup de dados em diversos serviços da AWS e ambientes híbridos. Ele garante proteção, conformidade e recuperação de dados de forma simples e escalável.

- Proteção de dados críticos

   - Automatiza backups de serviços como Amazon EBS, RDS, DynamoDB, EFS, FSx e S3.

   - Uso: garantir que dados essenciais estejam sempre disponíveis em caso de falhas.

- Conformidade regulatória

   - Permite definir políticas de retenção e criptografia para atender normas como GDPR, HIPAA ou LGPD.

   - Uso: empresas que precisam provar conformidade em auditorias.

- Recuperação de desastres (Disaster Recovery)

   - Facilita a restauração rápida de dados em diferentes regiões da AWS.

   - Uso: manter continuidade de negócios em caso de falhas de infraestrutura.

- Gestão centralizada de backups

   - Consolida políticas e monitoramento em um único painel.

   - Uso: ambientes com múltiplos serviços e contas AWS.

- Ambientes híbridos

   - Integra com AWS Storage Gateway para proteger dados locais junto com os da nuvem.

   - Uso: empresas que ainda mantêm parte da infraestrutura on-premises.

- Automação e escalabilidade

   - Criação de planos de backup com agendamento automático.

   - Uso: reduzir esforço manual e risco de erro humano.

🚨 Pontos de atenção

- Backups podem ser regionais ou cross-region, dependendo da estratégia de resiliência.

- É importante definir políticas de retenção alinhadas a requisitos legais e de negócio.

- Custos variam conforme volume de dados e frequência de backup.

# 7. AI, Machine Learning Services and Analytics Services 

## 7.1 Serviços de IA/de ML da AWS

Os serviços de IA/ML da AWS têm finalidades distintas: Amazon SageMaker é usado para criar, treinar e implantar modelos de machine learning; Amazon Lex permite construir chatbots e assistentes virtuais com processamento de linguagem natural; e Amazon Kendra oferece busca inteligente baseada em IA para documentos corporativos.

### Serviços e suas tarefas principais

- Amazon SageMaker

   - Serviço totalmente gerenciado para criação, treinamento e implantação de modelos de ML.

   - Inclui ferramentas para preparação de dados, tuning automático e deployment em escala.

   - Uso: construir modelos personalizados para previsão, classificação, recomendação e análise avançada.

- Amazon Lex

   - Serviço de processamento de linguagem natural (NLP).

   - Permite criar chatbots e assistentes virtuais com reconhecimento de fala e texto.

   - Uso: atendimento ao cliente, FAQs automatizadas, integração com Amazon Connect.

- Amazon Kendra

   - Serviço de busca inteligente corporativa.

   - Usa ML para indexar e recuperar informações de documentos internos.

   - Uso: melhorar produtividade em empresas, permitindo que funcionários encontrem respostas rápidas em bases de conhecimento.

📊 Comparação prática

Serviço | Tarefa principal | Exemplo de uso
-- | -- | --
SageMaker | Treinar e implantar modelos ML | Previsão de demanda, recomendação de produtos
Lex | Chatbots e NLP | Atendimento automatizado em call centers
Kendra | Busca inteligente | Pesquisa em documentos corporativos

🚨 Pontos de atenção

- SageMaker exige maior conhecimento técnico, mas oferece flexibilidade total.

- Lex e Kendra são serviços prontos, ideais para acelerar projetos sem necessidade de expertise profunda em ML.

- Melhor prática: combinar serviços — por exemplo, usar Lex + Kendra para criar chatbots que respondem com base em documentos internos, treinados e gerenciados via SageMaker.


## 7.2 Serviços de analytics da AWS

A AWS oferece um conjunto robusto de serviços de data analytics que permitem coletar, processar, analisar e visualizar dados em escala. Cada serviço atende a uma etapa diferente do ciclo de análise de dados.

### Principais serviços de Data Analytics da AWS

- Amazon Athena

   - Serviço de consulta interativa.

   - Permite executar SQL diretamente sobre dados armazenados no Amazon S3.

   - Uso adequado: análise rápida sem necessidade de ETL ou infraestrutura de banco de dados.

- Amazon Kinesis

   - Plataforma para processamento de dados em tempo real (streaming).

   - Permite coletar, processar e analisar fluxos de dados de IoT, logs, cliques em sites, etc.

   - Uso adequado: monitoramento em tempo real, dashboards de eventos, análise de logs contínuos.

- AWS Glue

   - Serviço de ETL (extração, transformação e carga) totalmente gerenciado.

   - Facilita a preparação e catalogação de dados para análise.

   - Uso adequado: criação de pipelines de dados e integração com data lakes.

- Amazon QuickSight

   - Serviço de Business Intelligence (BI).

   - Cria dashboards interativos e relatórios visuais.

   - Uso adequado: visualização de insights e compartilhamento com usuários de negócio.

📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
Athena | Consultas SQL em S3 | Análise rápida de dados sem ETL
Kinesis | Streaming em tempo real | Logs, IoT, eventos contínuos
Glue | ETL e preparação de dados | Construção de pipelines e data lakes
QuickSight | BI e visualização | Dashboards e relatórios interativos

🚨 Pontos de atenção

- Athena é ótimo para análises ad-hoc e rápidas.

- Kinesis é essencial para cenários de tempo real.

- Glue organiza e transforma dados para consumo.

- QuickSight traduz dados em insights visuais para usuários finais.

- Juntos, eles formam um pipeline completo: coleta (Kinesis) → preparação (Glue) → análise (Athena) → visualização (QuickSight).



# 8. Other AWS Services

## 8.1 Serviços de integração de aplicações

Na AWS, os serviços Amazon EventBridge, Amazon SNS e Amazon SQS são fundamentais para integração de aplicações e construção de arquiteturas desacopladas, escaláveis e orientadas a eventos. Cada um tem um papel específico no fluxo de mensagens e eventos.

- Amazon EventBridge

   - Serviço de event bus que conecta aplicações usando eventos.

   - Permite integrar serviços da AWS, aplicações SaaS e sistemas internos.

   - Uso adequado: arquiteturas orientadas a eventos, automação de workflows, disparo de funções Lambda com base em eventos.

- Amazon Simple Notification Service (SNS)

   - Serviço de pub/sub (publicar e assinar).

   - Permite enviar mensagens para múltiplos assinantes (e-mails, SMS, Lambda, SQS).

   - Uso adequado: notificações em tempo real, broadcast de mensagens para vários destinos.

- Amazon Simple Queue Service (SQS)

   - Serviço de fila de mensagens.

   - Garante entrega confiável e desacoplamento entre produtores e consumidores.

   - Suporta filas padrão (alta taxa de transferência) e filas FIFO (ordem garantida).

   - Uso adequado: processamento assíncrono, desacoplamento de microsserviços, balanceamento de carga.

📊 Comparação prática

Serviço | Modelo | Uso adequado
-- | -- | --
EventBridge | Event bus | Integração orientada a eventos entre serviços
SNS | Pub/Sub | Notificações em tempo real para múltiplos destinos
SQS | Fila de mensagens | Processamento assíncrono e desacoplamento de sistemas

🚨 Pontos de atenção

- EventBridge é ideal para arquiteturas modernas baseadas em eventos.

- SNS é ótimo para broadcast de mensagens.

- SQS garante confiabilidade e desacoplamento no processamento.

- Muitas vezes, eles são usados juntos: por exemplo, SNS publica mensagens → SQS recebe para processamento → EventBridge dispara eventos para automação.

## 8.2 Serviços de aplicações empresariais

Na AWS, os serviços de aplicações empresariais como Amazon Connect e Amazon Simple Email Service (SES) são voltados para comunicação corporativa, oferecendo soluções de atendimento ao cliente e envio de e-mails em escala.

- Amazon Connect

   - Serviço de contact center na nuvem totalmente gerenciado.

   - Permite criar e operar call centers com suporte a voz, chat e integração com outros serviços AWS.

   - Recursos: roteamento inteligente de chamadas, gravação, relatórios em tempo real, integração com CRM.

   - Uso adequado: atendimento ao cliente, suporte técnico, help desks, campanhas de vendas.

- Amazon Simple Email Service (SES)

   - Serviço de envio e recebimento de e-mails em escala.

   - Oferece alta capacidade de entrega (deliverability) e integração com aplicações.

   - Recursos: envio transacional (ex.: confirmações de pedidos), marketing (newsletters), relatórios de métricas (taxa de abertura, rejeição, spam).

   - Uso adequado: comunicação com clientes, notificações automáticas, campanhas de marketing digital. 

📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
Amazon Connect | Contact center na nuvem | Atendimento ao cliente via voz e chat
Amazon SES | E-mail em escala | Notificações, marketing, e-mails transacionais

🚨 Pontos de atenção

- Amazon Connect reduz custos e complexidade de manter infraestrutura de call center físico.

- Amazon SES é altamente escalável, mas exige boas práticas de reputação de envio para evitar bloqueios.

- Ambos podem ser integrados com outros serviços AWS (ex.: Lambda, DynamoDB, S3) para criar soluções completas de comunicação.


## 8.3 Serviços de capacitação de clientes da AWS

Na AWS, os serviços de capacitação de clientes são voltados para oferecer suporte técnico, orientação e boas práticas para que empresas e desenvolvedores consigam usar a nuvem de forma eficiente e segura. O principal exemplo é o AWS Support, mas existem outras iniciativas complementares. 

- AWS Support

   - Serviço de suporte técnico com diferentes planos (Basic, Developer, Business e Enterprise).

   - Oferece acesso a engenheiros de suporte, recomendações de melhores práticas e ajuda na resolução de problemas.

   - Uso adequado: desde dúvidas iniciais até suporte avançado em arquiteturas críticas.

- AWS Trusted Advisor

   - Ferramenta que fornece recomendações automáticas sobre custos, performance, segurança e limites de serviço.

   - Uso adequado: otimização contínua da infraestrutura.

- AWS Knowledge Center & Documentação

   - Base de conhecimento com artigos, tutoriais e guias oficiais.

   - Uso adequado: autoatendimento e aprendizado contínuo.

- AWS Well-Architected Tool

   - Ajuda a revisar workloads com base nas boas práticas do AWS Well-Architected Framework.

   - Uso adequado: garantir que aplicações estejam seguras, resilientes e eficientes.

- AWS Training & Certification

   - Cursos e certificações oficiais para capacitar equipes em nuvem.

   - Uso adequado: desenvolvimento de habilidades e validação de conhecimento.

📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
AWS Support | Suporte técnico | Resolução de problemas e orientação especializada
Trusted Advisor | Recomendações automáticas | Otimização de custos, segurança e performance
Knowledge Center | Base de conhecimento | Autoatendimento e tutoriais
Well-Architected Tool | Revisão de workloads | Avaliação de boas práticas
Training & Certification | Capacitação | Formação e validação de profissionais

🚨 Pontos de atenção

- O nível de suporte (Basic, Developer, Business, Enterprise) deve ser escolhido conforme a criticidade da aplicação.

- Ferramentas como Trusted Advisor e Well-Architected Tool ajudam a prevenir problemas antes que eles ocorram.

- Treinamento e certificação são essenciais para equipes que querem adotar nuvem em escala.

## 8.4 Principais serviços e recursos de ferramentas do desenvolvedor

Na AWS, os serviços e ferramentas para desenvolvedores ajudam a implementar práticas de DevOps, CI/CD (Continuous Integration/Continuous Delivery) e observabilidade. Os exemplos que você citou — AWS CodeBuild, AWS CodePipeline e AWS X-Ray — são peças centrais nesse ecossistema.

- AWS CodeBuild

   - Serviço de compilação e testes automatizados.

   - Permite criar, testar e empacotar código sem necessidade de gerenciar servidores.

   - Uso adequado: pipelines de CI/CD, execução de testes unitários e integração contínua.

- AWS CodePipeline

   - Serviço de orquestração de pipelines de entrega contínua.

   - Automatiza etapas como build, teste e deploy.

   - Integra com CodeBuild, CodeDeploy e outros serviços.

   - Uso adequado: entrega contínua de aplicações com qualidade e agilidade.

- AWS X-Ray

   - Serviço de observabilidade e rastreamento distribuído.

   - Permite analisar requisições em aplicações distribuídas (microserviços, APIs).

   - Ajuda a identificar gargalos de performance e erros.

   - Uso adequado: monitoramento de aplicações complexas e depuração de problemas. 

📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
CodeBuild | Build e testes automatizados | Compilação e integração contínua
CodePipeline | Orquestração de CI/CD | Automação de entrega de software
X-Ray | Observabilidade e rastreamento | Depuração e análise de performance

🚨 Pontos de atenção

- CodeBuild elimina a necessidade de servidores dedicados para builds.

- CodePipeline garante consistência e automação em todo o ciclo de entrega.

- X-Ray é essencial em arquiteturas de microserviços, onde rastrear requisições é complexo.

- Juntos, eles formam um fluxo completo: CodeBuild (compila/testa) → CodePipeline (orquestra entrega) → X-Ray (observa e depura).

## 8.5 Serviços de computação para usuários finais

Na AWS, os serviços de computação para usuários finais permitem que empresas ofereçam ambientes de trabalho virtuais, aplicações e navegadores seguros sem depender de infraestrutura local. Os principais são Amazon AppStream 2.0, Amazon WorkSpaces e Amazon WorkSpaces Secure Browser.

- Amazon AppStream 2.0

   - Serviço de streaming de aplicações.

   - Permite entregar softwares para usuários finais sem necessidade de instalação local.

   - Uso adequado: fornecer acesso a aplicações pesadas (CAD, IDEs, softwares corporativos) em qualquer dispositivo via navegador.

- Amazon WorkSpaces

   - Serviço de desktop virtual (VDI).

   - Cria ambientes de trabalho completos na nuvem, acessíveis de qualquer lugar.

   - Uso adequado: substituir ou complementar desktops físicos, oferecendo segurança e escalabilidade.

- Amazon WorkSpaces Secure Browser

   - Serviço de navegador isolado e seguro baseado em nuvem.

   - Permite acessar sites e aplicações web sem risco de exposição direta da rede corporativa.

   - Uso adequado: proteger contra ameaças da web, oferecer navegação segura para usuários remotos ou terceirizados.

📊 Comparação prática


Serviço | Função principal | Uso adequado
-- | -- | --
AppStream 2.0 | Streaming de aplicações | Entregar softwares pesados via navegador
WorkSpaces | Desktop virtual | Substituir desktops físicos com VDI
WorkSpaces Secure Browser | Navegador seguro | Navegação protegida em ambientes corporativos

🚨 Pontos de atenção

- AppStream 2.0 é ideal para aplicações específicas sem necessidade de desktop completo.

- WorkSpaces oferece uma experiência de desktop completo, útil para equipes remotas.

- Secure Browser adiciona uma camada de segurança contra ameaças da web.

- Juntos, eles permitem criar um ecossistema seguro e flexível de trabalho remoto.


## 8.6 Serviços de frontend da AWS

Na AWS, os serviços de frontend para web e dispositivos móveis ajudam desenvolvedores a criar aplicações modernas, escaláveis e integradas com backend em nuvem. Os dois principais são AWS Amplify e AWS AppSync.

- AWS Amplify

   - Framework e conjunto de ferramentas para desenvolvimento de aplicações web e mobile.

   - Facilita a criação de frontends integrados com serviços da AWS (Auth, Storage, APIs, Analytics).

   - Recursos:

      - Hospedagem de sites estáticos e apps.

      - Autenticação de usuários (com Amazon Cognito).

      - Integração com bancos de dados e APIs.

      - Suporte a frameworks modernos (React, Angular, Vue, Flutter).

   - Uso adequado: acelerar desenvolvimento de apps full-stack sem precisar configurar manualmente toda a infraestrutura.

- AWS AppSync

   - Serviço gerenciado de GraphQL API.

   - Permite que aplicações web e mobile consultem e atualizem dados de forma eficiente.

   - Recursos:

      - Integração com DynamoDB, Lambda, RDS e outros serviços.

      - Suporte a sincronização em tempo real (real-time data).

      - Offline-first: apps continuam funcionando mesmo sem conexão, sincronizando dados depois.

   - Uso adequado: aplicações que precisam de APIs flexíveis, colaboração em tempo real ou sincronização offline.

📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
Amplify | Framework para apps web/mobile | Desenvolvimento rápido com integração nativa à AWS
AppSync | GraphQL API gerenciada | Sincronização de dados em tempo real e offline

🚨 Pontos de atenção

- Amplify é voltado para desenvolvedores frontend que querem rapidez e simplicidade.

- AppSync é ideal para aplicações que exigem APIs modernas e colaboração em tempo real.

- Juntos, eles podem ser usados em um stack completo: Amplify para frontend + AppSync para backend GraphQL.

## 8.7 Serviços de IoT da AWS

O principal serviço de IoT da AWS é o AWS IoT Core, que conecta dispositivos à nuvem de forma segura e escalável. Ele permite coletar, processar e integrar dados de sensores e dispositivos com outros serviços da AWS, como Lambda, S3 e Kinesis.

- AWS IoT Core

   - Conecta dispositivos à nuvem com protocolos como MQTT, HTTPS e LoRaWAN.

   - Oferece autenticação mútua e criptografia ponta a ponta.

   - Permite filtrar, transformar e agir sobre dados em tempo real.

- AWS IoT Device Management

   - Gerencia frotas de dispositivos IoT em escala.

   - Facilita provisionamento, monitoramento e atualização remota.

- AWS IoT Greengrass

   - Extensão da nuvem para dispositivos locais.

   - Permite executar funções Lambda e processar dados offline.

- AWS IoT Analytics

   - Processa e analisa grandes volumes de dados IoT.

   - Integra com machine learning para insights avançados.

- AWS IoT Device Defender

   - Serviço de segurança para IoT.

   - Detecta comportamentos anômalos e aplica políticas de proteção.

- AWS IoT SiteWise

   - Coleta e organiza dados industriais de equipamentos.

   - Ideal para fábricas e ambientes de produção.


📊 Comparação prática

Serviço | Função principal | Uso adequado
-- | -- | --
IoT Core | Conexão segura de dispositivos | Sensores, dispositivos inteligentes
Device Management | Gerenciamento de frotas | Escalabilidade e controle remoto
Greengrass | Processamento local | Edge computing e offline
IoT Analytics | Análise de dados IoT | Insights e ML
Device Defender | Segurança IoT | Proteção contra ataques
SiteWise | Dados industriais | Monitoramento de fábricas

🚨 Pontos de atenção

- IoT Core é o ponto de entrada para conectar dispositivos.

- Greengrass é essencial para cenários de edge computing.

- Device Defender garante segurança, que é crítica em IoT.

- SiteWise atende indústrias que precisam monitorar equipamentos em tempo real.





 




