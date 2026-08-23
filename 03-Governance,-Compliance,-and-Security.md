# 1. Shared Responsibility Model 

## 1.1 Modelo de responsabilidade compartilhada da AWS
## 1.2 Componentes do Modelo de responsabilidade compartilhada da AWS 
## 1.3 Responsabilidade de acordo com o serviço usado

# 2. Governance, Compliance, and Security 

## 2.1 Conformidade 
## 2.2 Governança 
## 2.3 Segurança da nuvem 

# 3. Identity and Access Management (IAM) 

## 3.1 Conceito de IAM
## 3.2 Importância de proteger a conta de usuário-raiz da AWS 
## 3.3 Princípio de menor privilégio


# 4. Security Components and Features

## 4.1 Recursos de segurança que a AWS fornece 
## 4.2 Documentação relacionada à segurança que a AWS fornece 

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

# 3. Identity and Access Management (IAM) 

## 3.1 Conceito de IAM

O Gerenciamento de Identidade e Acesso (IAM) na AWS é um dos pilares da segurança na nuvem. Ele permite controlar quem pode acessar quais recursos e o que pode ser feito dentro do ambiente AWS.

- Definição: Serviço que ajuda a gerenciar usuários, grupos, funções e permissões de forma segura.

- Objetivo: Garantir que apenas pessoas ou sistemas autorizados tenham acesso aos recursos certos, no nível adequado.

### Principais funcionalidades do AWS IAM

- Usuários e grupos:

   - Criar contas individuais para pessoas ou aplicações.

   - Agrupar usuários para aplicar permissões coletivas.

- Políticas de acesso:

   - Definir regras em formato JSON que especificam o que pode ou não ser feito.

   - Exemplo: permitir leitura em um bucket S3, mas negar exclusão.

- Funções (Roles):

   - Permitem que serviços da AWS ou aplicações assumam permissões temporárias.

   - Exemplo: uma instância EC2 acessando um bucket S3 sem precisar de credenciais fixas.

- Autenticação multifator (MFA):

   - Adiciona uma camada extra de segurança exigindo código temporário além da senha.

- Integração com diretórios corporativos:

   - Suporte a AWS Single Sign-On (SSO) e integração com Active Directory.

### O que é o AWS IAM Identity Center

O AWS IAM Identity Center (antigo AWS Single Sign-On) é o serviço recomendado para gerenciar identidades e acessos de forma centralizada, oferecendo login único (SSO) para múltiplas contas AWS e aplicações corporativas.

- É o sucessor do AWS Single Sign-On (SSO).

- Permite conectar uma fonte de identidade corporativa (ex.: Active Directory, Okta, Azure AD).

- Oferece um portal de acesso unificado para que usuários encontrem todas as contas e aplicações atribuídas.

- Garante uma experiência consistente e segura para toda a força de trabalho.

**Principais funcionalidades**

- Gerenciamento centralizado de acesso: Definir permissões e políticas em um só lugar.

- Single Sign-On (SSO): Usuários fazem login uma vez e acessam múltiplas contas e apps.

- Integração com provedores externos: Suporte a SAML 2.0 e SCIM para sincronização de usuários.

- Permission sets: Criar conjuntos de permissões reutilizáveis para diferentes perfis de usuários.

- Auditoria e conformidade: Integração com CloudTrail para rastrear acessos e atividades.

### Chaves de acesso

Na AWS, o gerenciamento de credenciais é um ponto crítico de segurança. Ele envolve chaves de acesso, políticas de senha e o uso de serviços como AWS Secrets Manager e AWS Systems Manager Parameter Store para proteger informações sensíveis.

- O que são: Credenciais compostas por um Access Key ID e uma Secret Access Key.

- Uso: Permitem que aplicações ou usuários façam chamadas programáticas à AWS (via CLI, SDKs ou APIs).

- Boas práticas:

   - Não usar chaves de acesso para usuários humanos (preferir login via IAM + MFA).

   - Rotacionar chaves regularmente.

   - Nunca expor chaves em código ou repositórios públicos.

   - Usar IAM Roles em vez de chaves fixas sempre que possível.

**Políticas de senha**

- Definição: Regras que determinam como senhas de usuários IAM devem ser criadas e mantidas.

- Configurações comuns:

   - Comprimento mínimo.

   - Complexidade (maiúsculas, minúsculas, números e caracteres especiais).

   - Expiração periódica.

   - Bloqueio após tentativas de login inválidas.

- Objetivo: Garantir que credenciais de usuários sejam fortes e reduzam risco de ataques de força bruta.

**Armazenamento de credenciais**

- AWS Secrets Manager

   - Serviço para armazenar e gerenciar segredos (senhas, chaves de API, tokens).

   - Permite rotação automática de credenciais (ex.: senhas de banco de dados).

   - Integração com serviços como RDS, Redshift e DocumentDB.

- AWS Systems Manager Parameter Store

   - Armazena valores de configuração e segredos em parâmetros.

   - Suporta criptografia com AWS KMS.

   - Útil para aplicações que precisam recuperar configurações seguras em tempo de execução.

### Métodos de autenticação na AWS

Na AWS, existem diversos métodos de autenticação que ajudam a proteger identidades e acessos, garantindo que apenas usuários ou serviços autorizados possam interagir com os recursos.

- Autenticação Multifator (MFA)

   - Adiciona uma camada extra de segurança além da senha ou chave.

   - Pode ser feita via aplicativo autenticador (TOTP), chave de segurança física (FIDO2/U2F) ou SMS.

   - Recomendado especialmente para a conta raiz e usuários com privilégios administrativos.

- IAM Identity Center (antigo AWS SSO)

   - Permite login único (Single Sign-On) para múltiplas contas AWS e aplicações corporativas.

   - Integra com provedores de identidade externos (ex.: Active Directory, Okta, Azure AD).

   - Usuários acessam um portal centralizado e recebem permissões definidas por permission sets.

- Perfis do IAM entre contas (Cross-Account Roles)

   - Permitem que usuários ou serviços de uma conta assumam permissões temporárias em outra conta.

   - Evitam compartilhamento de credenciais fixas.

   - Exemplo: uma equipe de segurança em uma conta central acessando recursos em contas de produção.

- Chaves de acesso programáticas (Access Keys)

   - Usadas para autenticação via CLI, SDKs ou APIs.

   - Devem ser rotacionadas e nunca expostas em código.

   - Melhor prática: substituir por IAM Roles sempre que possível.

- Federated Access (Acesso Federado)

   - Usuários corporativos autenticam via provedores externos (SAML 2.0, OIDC).

   - Evita criação de múltiplos usuários IAM.

   - Exemplo: login na AWS usando credenciais do Active Directory da empresa.


## 3.2 Importância de proteger a conta de usuário-raiz da AWS 

A conta de usuário-raiz da AWS é a mais poderosa dentro de um ambiente AWS, e por isso precisa de proteção máxima. Ela é criada automaticamente quando você abre sua conta e possui permissões irrestritas sobre todos os recursos e serviços.

- Permissões totais:

   - A conta raiz pode excluir serviços, encerrar contas, alterar configurações críticas e acessar todos os dados.

   - Se comprometida, pode causar perda completa de controle sobre o ambiente.

- Impacto em segurança e conformidade:

   - Um invasor com acesso à conta raiz pode violar dados sensíveis, quebrar requisitos regulatórios e gerar multas.

- Risco financeiro:

   - Pode iniciar ou escalar recursos caros (ex.: instâncias EC2 de alto custo), gerando gastos inesperados.

- Irreversibilidade:

   - Algumas ações só podem ser feitas pela conta raiz (ex.: fechar a conta AWS).

   - Se comprometida, pode ser difícil ou impossível recuperar o ambiente.

### Boas práticas para proteger a conta raiz

- Ativar MFA (Multi-Factor Authentication):  
Adicionar uma camada extra de segurança além da senha.

- Não usar a conta raiz para tarefas diárias:  
Criar usuários IAM com permissões específicas para operações rotineiras.

- Gerenciar credenciais com cuidado:  
Nunca compartilhar senha ou chaves da conta raiz.\
Guardar em local seguro e usar gerenciadores de senhas.

- Monitorar acessos:  
Usar AWS CloudTrail para registrar qualquer atividade da conta raiz.

- Restringir uso:  

   Usar a conta raiz apenas para tarefas críticas, como:

   - Configuração inicial da conta.

   - Alteração de informações de pagamento.

   - Encerramento da conta.

### Tarefas exclusivas do usuário-raiz

Na AWS, existem tarefas críticas que somente o usuário-raiz da conta pode realizar. Essas ações envolvem gerenciamento da própria conta, faturamento e configurações sensíveis que não podem ser delegadas a usuários IAM.

- Gerenciamento da conta:  
Alterar informações da conta (nome, e-mail, senha do usuário-raiz e chaves de acesso).

- Fechamento da conta AWS:  
Apenas o usuário-raiz pode encerrar definitivamente a conta.

- Configurações de cobrança:

   - Ativar acesso do IAM ao Console de Faturamento e Custos.

   - Visualizar faturas fiscais específicas (ex.: AWS Europa).

- Recuperação de permissões:  
Restaurar permissões revogadas acidentalmente para usuários IAM.

- Inscrição em serviços especiais:  
Registrar a conta na AWS GovCloud (US).

- Gestão de suporte e contratos:  
Alterar plano de suporte da AWS.\
Aceitar contratos específicos de serviços.

### Métodos para proteger o usuário-raiz

O usuário-raiz da conta AWS é a identidade mais poderosa e, portanto, precisa de proteção máxima. Existem métodos específicos que ajudam a reduzir riscos e garantir que essa conta não seja comprometida.

- Autenticação Multifator (MFA):

   - Adicionar MFA é a medida mais importante.

   - Pode ser feita via aplicativo autenticador (TOTP), chave física (FIDO2/U2F) ou SMS.

   - Garante que mesmo se a senha for comprometida, o acesso não será possível sem o segundo fator.

- Senha forte e única:

   - Usar senha longa, complexa e exclusiva.

   - Nunca reutilizar senhas de outros serviços.

   - Armazenar em gerenciador de senhas seguro.

- Uso restrito da conta raiz:

   - Utilizar apenas para tarefas críticas (ex.: fechar conta, alterar informações de pagamento).

   - Criar usuários IAM com permissões específicas para tarefas diárias.

- Monitoramento de acessos:

   - Habilitar AWS CloudTrail para registrar qualquer atividade da conta raiz.

   - Configurar alertas no Amazon CloudWatch para detectar uso inesperado.

- Armazenamento seguro de credenciais:

   - Nunca expor ou compartilhar as credenciais da conta raiz.

   - Evitar uso de chaves de acesso para o usuário-raiz (recomendação da AWS).

- Revisão periódica:

   - Conferir se a conta raiz está protegida com MFA.

   - Validar se não há chaves de acesso ativas associadas ao usuário-raiz.

## 3.3 Princípio de menor privilégio

O Princípio de Menor Privilégio (Least Privilege Principle) é um dos fundamentos da segurança da informação e da governança em ambientes de TI, especialmente na nuvem AWS.

- Definição: Cada usuário, aplicação ou serviço deve ter apenas as permissões estritamente necessárias para executar suas funções, nada além disso.

- Objetivo: Reduzir a superfície de ataque e minimizar os riscos de acessos indevidos ou acidentais.

**Benefícios**

- Segurança reforçada: Limita o impacto de credenciais comprometidas.

- Conformidade regulatória: Atende normas como GDPR, LGPD e HIPAA, que exigem controle de acesso rigoroso.

- Redução de erros humanos: Evita que usuários executem ações críticas por engano.

Boa prática de governança: Facilita auditorias e demonstra controle sobre acessos.

### Definição de grupos, usuários, políticas personalizadas e políticas gerenciadas em conformidade com o princípio de menor privilégio

Na AWS IAM, a definição de grupos, usuários, políticas personalizadas e políticas gerenciadas deve sempre seguir o princípio de menor privilégio, ou seja, conceder apenas as permissões estritamente necessárias para cada identidade ou recurso.

**👥 Usuários**

- Definição: Representam pessoas ou aplicações que precisam acessar a AWS.

- Prática recomendada:

   - Criar um usuário IAM para cada pessoa (nunca compartilhar credenciais).

   - Associar apenas permissões mínimas necessárias.

   - Usar MFA para contas críticas.

**👥 Grupos**

- Definição: Conjunto de usuários com permissões comuns.

- Prática recomendada:

   - Criar grupos por função (ex.: Developers, Admins, Auditors).

   - Atribuir políticas ao grupo em vez de diretamente ao usuário.

   - Facilita governança e auditoria.

**📜 Políticas personalizadas**

- Definição: Criadas pelo cliente em formato JSON para atender necessidades específicas.

- Prática recomendada:

   - Especificar permissões detalhadas (ex.: permitir apenas s3:GetObject em um bucket específico).

   - Aplicar condições (ex.: acesso permitido apenas de um IP corporativo).

   - Revisar periodicamente para evitar permissões excessivas.

**📜 Políticas gerenciadas**

- Definição: Criadas e mantidas pela AWS ou pelo cliente para uso geral.

- Prática recomendada:

   - Usar políticas gerenciadas pela AWS para casos comuns (ex.: AmazonS3ReadOnlyAccess).

   - Combinar com políticas personalizadas para cenários específicos.

   - Evitar aplicar políticas amplas como AdministratorAccess sem necessidade.



# 4. Security Components and Features


## 4.1 Recursos de segurança que a AWS fornece 

### Principais serviços de segurança da AWS

A AWS oferece diversos recursos e serviços de segurança que ajudam a proteger aplicações, dados e infraestrutura contra ameaças, além de facilitar a governança e conformidade. Vamos detalhar os principais:

- AWS WAF (Web Application Firewall)

   - Protege aplicações web contra ataques comuns, como SQL injection e Cross-Site Scripting (XSS).

   - Permite criar regras personalizadas para bloquear tráfego malicioso.

   - Integra-se com CloudFront, Application Load Balancer (ALB) e API Gateway.

- AWS Firewall Manager

   - Serviço centralizado para gerenciar políticas de segurança em múltiplas contas e recursos.

   - Facilita a aplicação consistente de regras do AWS WAF e do AWS Shield.

   - Útil em ambientes com várias contas AWS (multi-account).

- AWS Shield

   - Protege contra ataques DDoS (Distributed Denial of Service).

   - Shield Standard: proteção automática e gratuita para todos os clientes.

   - Shield Advanced: proteção avançada com relatórios detalhados, mitigação personalizada e suporte 24/7.

- Amazon GuardDuty

   - Serviço de detecção de ameaças baseado em machine learning.

   - Analisa logs do CloudTrail, VPC Flow Logs e DNS para identificar comportamentos suspeitos.

   - Exemplo: detectar credenciais comprometidas ou tráfego malicioso.

**🚨 Pontos de atenção**

- Esses serviços funcionam melhor em conjunto, formando uma camada de defesa completa.

- WAF + Shield → proteção contra ataques web e volumétricos.

- GuardDuty + Firewall Manager → detecção de ameaças e aplicação centralizada de políticas.

- Todos se integram com outros serviços de segurança da AWS, como CloudTrail, Config e Security Hub.

### O que é o AWS Marketplace

Além dos serviços nativos de segurança da AWS, é importante compreender que existem produtos de segurança de terceiros disponíveis no AWS Marketplace. O Marketplace é uma loja digital onde você pode adquirir soluções de parceiros que complementam ou expandem os recursos de segurança da nuvem.

- É um catálogo online com milhares de softwares e serviços prontos para uso na AWS.

- Inclui soluções de segurança, monitoramento, conformidade, redes e proteção de dados.

- Permite contratação sob demanda (pay-as-you-go) ou licenciamento anual.

**Exemplos de produtos de segurança de terceiros**

- Firewalls de próxima geração (NGFW): Fortinet, Palo Alto Networks, Check Point.

- Proteção contra malware e antivírus: Trend Micro, Sophos.

- Gerenciamento de identidade e acesso (IAM externo): Okta, Ping Identity.

- SIEM e monitoramento de logs: Splunk, Sumo Logic.

- Conformidade e auditoria: Qualys, Tenable.

- Proteção de dados e backup: Veeam, Druva.

**🚨 Pontos de atenção**

- Avaliar se a solução de terceiros realmente complementa os serviços nativos da AWS.

- Verificar custos adicionais e modelo de licenciamento.

- Garantir que o produto esteja em conformidade com requisitos regulatórios da sua organização.

### Serviços da AWS para identificar problemas de segurança

A AWS fornece diversos serviços de segurança que ajudam a identificar problemas de configuração, vulnerabilidades e riscos em tempo real. O AWS Trusted Advisor é um dos mais conhecidos, mas existem outros que trabalham em conjunto para dar visibilidade e reforçar a proteção.

- AWS Trusted Advisor

   - Faz verificações automáticas em sua conta.

   - Identifica configurações inseguras (ex.: buckets S3 públicos, portas abertas em Security Groups).

   - Aponta boas práticas de segurança, otimização de custos e desempenho.

   - Exemplo: alerta se a conta raiz não tem MFA habilitado.

- Amazon GuardDuty

   - Serviço de detecção de ameaças baseado em machine learning.

   - Analisa logs (CloudTrail, VPC Flow Logs, DNS) para identificar comportamentos suspeitos.

   - Exemplo: detectar credenciais comprometidas ou tráfego malicioso.

- AWS Security Hub

   - Centraliza achados de segurança de vários serviços (Trusted Advisor, GuardDuty, Inspector, Config).

   - Fornece um painel único para monitorar conformidade e riscos.

   - Exemplo: relatório consolidado de falhas de segurança em múltiplas contas.

- Amazon Inspector

   - Avalia vulnerabilidades em instâncias EC2, containers e funções Lambda.

   - Identifica pacotes desatualizados e falhas de configuração.

   - Exemplo: alerta sobre CVEs críticos em servidores EC2.

- AWS Config

   - Monitora e avalia configurações de recursos.

   - Permite criar regras de conformidade (ex.: todos os buckets devem estar criptografados).

   - Exemplo: alerta se um bucket S3 foi criado sem criptografia.

**🚨 Pontos de atenção**

- Esses serviços funcionam melhor em conjunto, formando uma estratégia de defesa em profundidade.

- O Trusted Advisor é ótimo para verificações rápidas de configuração, mas não substitui detecção contínua de ameaças (GuardDuty) ou auditoria de conformidade (Config).

- O Security Hub é o ponto central para consolidar tudo e facilitar a resposta a incidentes.

## 4.2 Documentação relacionada à segurança que a AWS fornece 

### Onde encontrar informações de segurança da AWS

A AWS disponibiliza informações de segurança em diversos canais oficiais, que ajudam clientes a entender boas práticas, serviços e atualizações.

- AWS Knowledge Center

   - Base de conhecimento com artigos de suporte e respostas para dúvidas frequentes.

   - Inclui guias práticos sobre segurança, identidade e conformidade.

   - Exemplo: como configurar MFA para proteger a conta raiz.

- AWS Security Center

   - Portal centralizado com recursos de segurança, conformidade e privacidade.

   - Reúne whitepapers, relatórios de auditoria e melhores práticas.

   - Útil para quem precisa atender normas como GDPR, HIPAA ou PCI DSS.

- Blog de Segurança da AWS (AWS Security Blog)

   - Publica artigos técnicos, novidades de serviços e casos de uso.

   - Excelente para acompanhar atualizações e tendências de segurança na nuvem.

   - Exemplo: posts sobre novas funcionalidades do GuardDuty ou Security Hub.

- AWS Artifact

   - Repositório de relatórios de conformidade e certificações.

   - Permite baixar documentos oficiais (ex.: SOC 2, ISO 27001).

- Documentação oficial da AWS

   - Cada serviço possui seção dedicada à segurança.

   - Exemplo: documentação do S3 explicando criptografia em repouso e em trânsito.









