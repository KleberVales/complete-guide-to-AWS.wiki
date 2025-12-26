# O que é provisionamento e operação? 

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

# Maneiras de acessar os serviços da AWS


