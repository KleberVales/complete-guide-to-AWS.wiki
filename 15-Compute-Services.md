# Serviços computacionais da AWS 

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








