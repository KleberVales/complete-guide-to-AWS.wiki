# 1. Shared Responsibility Model 

## 1.1 Modelo de responsabilidade compartilhada da AWS
## 1.2 Componentes do Modelo de responsabilidade compartilhada da AWS 
## 1.3 Responsabilidade de acordo com o serviço usado

# 2. Governance, Compliance, and Security 

## 2.1 Conformidade 
## 2.2 Governança 
## 2.3 Segurança da nuvem 

# 3. Identity and Access Management (IAM) 

# 4. Security Components and Features

---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Shared Responsibility Model 

## 1.1 Modelo de responsabilidade compartilhada da AWS

O modelo de responsabilidade compartilhada da AWS define como a segurança e a conformidade na nuvem são divididas entre a AWS e o cliente. A AWS é responsável pela segurança da nuvem (infraestrutura física e virtual), enquanto o cliente é responsável pela segurança na nuvem (configuração, dados e aplicações)

**🌐 Como funciona o modelo**

- Responsabilidade da AWS – “Segurança da nuvem”:

   - Proteção da infraestrutura física (data centers, energia, refrigeração).

   - Hardware, software, rede e camada de virtualização.

   - Operação e manutenção dos serviços básicos.

- Responsabilidade do cliente – “Segurança na nuvem”:

   - Configuração do sistema operacional convidado (patches, atualizações).

   - Gerenciamento de identidades e acessos (IAM).

   - Configuração de firewalls, grupos de segurança e criptografia de dados.

   - Proteção e conformidade dos dados e aplicações hospedadas

**🚨 Pontos de atenção**

- O nível de responsabilidade do cliente varia conforme o serviço:

   - Em EC2, o cliente gerencia o sistema operacional e aplicações.

   - Em RDS, a AWS gerencia o banco de dados subjacente, mas o cliente cuida dos dados e acessos.

- É essencial aplicar boas práticas de governança e segurança para evitar falhas de configuração.

## 1.2 Componentes do Modelo de responsabilidade compartilhada da AWS 

O Modelo de Responsabilidade Compartilhada da AWS divide claramente quais aspectos da segurança e conformidade são responsabilidade da AWS e quais ficam a cargo do cliente. Ele é composto por dois grandes blocos: “Segurança da nuvem” (AWS) e “Segurança na nuvem” (cliente).

**🌐 Componentes principais**

- 🟦 Responsabilidade da AWS – Segurança da nuvem

   A AWS garante a proteção da infraestrutura global que executa todos os serviços de nuvem:

   - Infraestrutura física: data centers, energia, refrigeração, segurança física.

   - Hardware e software básicos: servidores, armazenamento, rede.

   - Camada de virtualização: hypervisores e sistemas que isolam ambientes.

   - Serviços gerenciados: operação e manutenção de serviços como RDS, DynamoDB, S3.

- 🟩 Responsabilidade do Cliente – Segurança na nuvem

   O cliente é responsável por tudo que coloca e configura dentro da nuvem:

   - Sistema operacional convidado: instalação, patches e atualizações.

   - Configuração de rede: grupos de segurança, firewalls, regras de acesso.

   - Gerenciamento de identidade e acesso (IAM): usuários, permissões, autenticação.

   - Dados e aplicações: criptografia, backup, conformidade regulatória.

   - Configuração de serviços: definir políticas de bucket S3, roles de Lambda, etc.

## 1.3 Responsabilidade de acordo com o serviço usado

No Modelo de Responsabilidade Compartilhada da AWS, as responsabilidades da AWS e do cliente variam conforme o tipo de serviço utilizado. Isso acontece porque alguns serviços são mais gerenciados pela AWS (como RDS e Lambda), enquanto outros dão mais controle ao cliente (como EC2).

**📊 Comparação por serviço**

Serviço | Responsabilidade da AWS | Responsabilidade do Cliente
-- | -- | --
Amazon EC2 (Infraestrutura como serviço) | - Infraestrutura física (data centers, energia, rede, hardware).- Hypervisor e isolamento entre instâncias. | - Sistema operacional convidado (patches, atualizações).- Configuração de firewall e grupos de segurança.- Aplicações e dados.- Gerenciamento de usuários e permissões (IAM).
Amazon RDS (Banco de dados gerenciado) | - Infraestrutura física e virtual.- Instalação e manutenção do mecanismo de banco de dados (patches, backups automáticos, replicação). | - Configuração de parâmetros do banco.- Definição de usuários e permissões.- Proteção e criptografia dos dados.- Otimização de consultas e índices.
AWS Lambda (Funções serverless) | - Infraestrutura física e virtual.- Sistema operacional e runtime da função.- Escalabilidade automática e alta disponibilidade. | - Código da função.- Configuração de permissões (IAM roles).- Gestão de dados processados.- Monitoramento e logging da aplicação.

**🚀 Como as responsabilidades mudam**

- EC2: O cliente tem maior responsabilidade, pois gerencia o sistema operacional e aplicações.

- RDS: A AWS assume parte da responsabilidade (mecanismo do banco), mas o cliente ainda cuida dos dados e acessos.

- Lambda: A AWS assume quase toda a infraestrutura, deixando para o cliente apenas o código e permissões.


# 2. Governance, Compliance, and Security 

## 2.1 Conformidade 

Na AWS, conformidade significa atender a requisitos legais e regulatórios (como GDPR, HIPAA, PCI-DSS).

- Certificações e padrões globais: A AWS suporta mais de 140 padrões e certificações, incluindo PCI-DSS, HIPAA/HITECH, FedRAMP, GDPR e NIST.

- Validação por terceiros: A AWS passa por auditorias externas para garantir conformidade contínua em setores como finanças, saúde e governo.

- Ferramentas de conformidade: Serviços como AWS Artifact fornecem relatórios e documentação de conformidade para clientes.

- Função do cliente: A AWS garante a conformidade da infraestrutura, mas o cliente deve configurar seus workloads de forma a atender às normas aplicáveis.

### Onde encontrar informações de conformidade na AWS

Na AWS, informações sobre conformidade estão centralizadas em serviços e portais que ajudam clientes a entender e atender requisitos regulatórios. O principal deles é o AWS Artifact, mas existem outros recursos complementares.

- AWS Artifact

   - Portal de autoatendimento que fornece relatórios de conformidade e certificações da AWS.

   - Disponibiliza documentos como ISO, SOC, PCI DSS, HIPAA e outros.

   - Permite que clientes baixem relatórios para auditorias internas e externas.

- AWS Compliance Center

   - Página pública que explica os programas de conformidade globais da AWS.

   - Oferece guias de melhores práticas e informações sobre regulamentações específicas (ex.: GDPR, LGPD).

- AWS Security & Compliance Documentation

   - Documentação oficial com detalhes sobre controles de segurança, conformidade e auditoria.

   - Inclui guias de configuração para atender requisitos regulatórios.

- AWS Config + Security Hub

   - Serviços que ajudam a monitorar conformidade em tempo real dentro da conta do cliente.

   - Permitem verificar se recursos estão em conformidade com políticas internas e externas.

### Conformidade por localização geográfica

As necessidades de conformidade na nuvem — como na AWS — variam bastante de acordo com a localização geográfica e o setor de atuação. Isso acontece porque cada país possui suas próprias leis e regulamentos, e cada indústria tem requisitos específicos de segurança e privacidade.

- União Europeia (GDPR):

   - Regras rígidas sobre proteção de dados pessoais.

   - Exige consentimento explícito e direito ao esquecimento.

   - AWS oferece regiões na UE para manter dados dentro do bloco.

- Brasil (LGPD):

   - Similar ao GDPR, regula coleta, uso e armazenamento de dados pessoais.

   - Empresas precisam garantir transparência e segurança no tratamento de dados.

- Estados Unidos (HIPAA, FedRAMP, CCPA):

   - HIPAA: voltado para saúde, exige proteção de dados médicos.

   - FedRAMP: padrão de segurança para órgãos governamentais.

   - CCPA (Califórnia): regula privacidade de consumidores.

- Ásia-Pacífico (APAC):

   - Países como Japão e Austrália têm normas próprias de privacidade.

   - Muitas vezes exigem que dados sejam armazenados localmente.

### Conformidade por setor

- Saúde (HIPAA, LGPD/GDPR):

   - Proteção de dados médicos e confidenciais.

   - Criptografia e controle de acesso são obrigatórios.

- Financeiro (PCI DSS, BACEN, SOX):

   - Regras para transações com cartões de crédito (PCI DSS).

   - No Brasil, o Banco Central exige controles rígidos de segurança.

   - Auditorias frequentes para garantir integridade financeira.

- Governo (FedRAMP, ISO 27001):

   - Exige certificações específicas para uso de nuvem em órgãos públicos.

   - Controle de acesso e monitoramento contínuo são mandatórios.

- Educação:

   - Normas de privacidade para dados de estudantes.

   - Exemplo: FERPA nos EUA.


## 2.2 Governança 

Governança é o conjunto de políticas, controles e processos que garantem o uso seguro, eficiente e alinhado da nuvem com os objetivos da organização 

- Definição: Governança é a capacidade de implementar políticas executivas que definem como os recursos da nuvem devem ser usados.

- Componentes principais:

   - Políticas e controles: Definição de regras para uso de recursos.

   - Gestão de riscos: Identificação e mitigação de riscos de segurança e custo.

   - Alinhamento estratégico: Garantir que o uso da nuvem esteja em conformidade com objetivos de negócio.

- Ferramentas de governança:

   - AWS Organizations: Controle centralizado de múltiplas contas.

   - Service Control Policies (SCPs): Restrições e permissões em nível organizacional.

   - AWS Config e CloudTrail: Monitoramento e auditoria de recursos e atividades.

   - AWS Control Tower: Governança automatizada para ambientes multi-conta.

## 2.3 Segurança da nuvem 

Os principais benefícios da segurança na nuvem — como o uso de criptografia — são a proteção de dados confidenciais, a redução de riscos de ataques cibernéticos, a conformidade regulatória e a tranquilidade operacional para empresas que precisam escalar com segurança.

### Benefícios da segurança na nuvem

- Proteção de dados confidenciais:  
A criptografia transforma informações em texto cifrado ilegível sem chave de acesso, protegendo dados sensíveis contra acessos não autorizados.

- Privacidade e conformidade regulatória:  
Ajuda empresas a atender normas como GDPR, LGPD e HIPAA, garantindo que dados pessoais sejam tratados de forma segura.

- Redução de riscos de ataques:  
Segurança na nuvem mitiga ameaças como roubo de dados, ataques DDoS e invasões, com monitoramento contínuo e modelos de confiança zero.

- Escalabilidade segura:  
Permite que empresas cresçam sem comprometer a segurança, já que os mecanismos de proteção acompanham a expansão dos recursos.

- Centralização e eficiência:  
A segurança é gerenciada de forma centralizada, reduzindo custos operacionais e simplificando auditorias.

- Resiliência e continuidade:  
Recursos como backup criptografado e replicação garantem recuperação rápida em caso de falhas ou desastres.

**🚨 Pontos de atenção**

- A segurança da nuvem é compartilhada: o provedor garante a infraestrutura, mas o cliente deve configurar corretamente permissões, criptografia e políticas.

- Criptografia só é eficaz se houver gestão adequada de chaves (KMS).

- Falhas de configuração (como buckets S3 públicos) continuam sendo uma das maiores causas de incidentes.

### Onde capturar e localizar logs associados à segurança da nuvem

Na AWS, os logs associados à segurança da nuvem são fundamentais para auditoria, monitoramento e resposta a incidentes. Eles podem ser capturados e localizados em diferentes serviços, dependendo do tipo de atividade que você deseja acompanhar.



- AWS CloudTrail

   - Captura todas as chamadas de API feitas na sua conta.

   - Permite rastrear quem fez o quê, quando e de onde.

   - Útil para auditoria e investigação de incidentes.

- Amazon CloudWatch Logs

   - Coleta e armazena logs de aplicações, sistemas e serviços.

   - Permite criar métricas e alarmes baseados em eventos de segurança.

- AWS Config

   - Registra mudanças na configuração dos recursos da AWS.

   - Ajuda a verificar conformidade e detectar alterações não autorizadas.

- Amazon S3 Access Logs

   - Captura acessos a buckets S3.

   - Útil para monitorar tentativas de acesso indevido a dados armazenados.

- Elastic Load Balancer (ELB) Access Logs

   - Registra todas as requisições que passam pelo balanceador de carga.

   - Ajuda a identificar padrões suspeitos de tráfego.

- VPC Flow Logs

   - Captura informações sobre tráfego de rede dentro da VPC.

   - Permite detectar conexões não autorizadas ou anômalas.

- AWS Security Hub e GuardDuty

   - Integram e analisam logs de múltiplos serviços.

   - Fornecem insights de segurança e alertas centralizados.

**Em resumo:**

Os logs de segurança na nuvem AWS podem ser capturados em CloudTrail, CloudWatch, Config, S3, ELB, VPC Flow Logs e analisados de forma centralizada em Security Hub e GuardDuty.

### Principais serviços de segurança da AWS

Na AWS, os clientes têm à disposição um conjunto de serviços de segurança que ajudam a proteger recursos, detectar vulnerabilidades e responder a ameaças. Cada serviço tem uma função específica dentro da estratégia de defesa em profundidade.

- Amazon Inspector

   - Serviço de avaliação automática de vulnerabilidades.

   - Analisa instâncias EC2, imagens de contêiner no Amazon ECR e funções Lambda.

   - Identifica falhas de segurança e recomendações de correção.

- AWS Security Hub

   - Centraliza informações de segurança de múltiplos serviços.

   - Fornece uma visão unificada de conformidade e postura de segurança.

   - Integra com GuardDuty, Inspector e outros para gerar relatórios consolidados.

- Amazon GuardDuty

   - Serviço de detecção de ameaças baseado em machine learning.

   - Analisa logs de VPC Flow, CloudTrail e DNS para identificar atividades suspeitas.

   - Detecta comportamentos anômalos como acessos maliciosos ou movimentação lateral.

- AWS Shield

   - Protege contra ataques DDoS.

   - Versão Standard já incluída em todos os serviços da AWS.

   - Versão Advanced oferece proteção adicional, relatórios detalhados e suporte especializado.

### Opções de criptografia na AWS

Na AWS (e em segurança da nuvem em geral), existem diferentes opções de criptografia que ajudam a proteger dados em diferentes estágios: em trânsito, em repouso e até em uso.

- Criptografia em trânsito (Encryption in Transit)

   - Protege dados enquanto estão sendo transferidos entre clientes, aplicações e serviços.

   - Usa protocolos como TLS/SSL para conexões seguras.

   - Exemplo: comunicação segura entre um navegador e um bucket S3 via HTTPS.

- Criptografia em repouso (Encryption at Rest)

   - Protege dados armazenados em discos, bancos de dados ou buckets.

   - Usa chaves gerenciadas pelo AWS Key Management Service (KMS) ou chaves próprias do cliente.

   - Exemplo: dados armazenados em EBS, S3, RDS ou DynamoDB criptografados automaticamente.

- Criptografia em uso (Encryption in Use)

   - Protege dados enquanto estão sendo processados na memória.

   - Utiliza técnicas como confidential computing e enclaves seguros (ex.: AWS Nitro Enclaves).

   - Exemplo: processamento de dados sensíveis em ambientes isolados para evitar exposição.














