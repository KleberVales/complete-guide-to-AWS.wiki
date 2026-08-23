# 1. AWS Deployment and Operation 

## 1.1 O que é provisionamento e operação? 
## 1.2 Maneiras de acessar os serviços da AWS
## 1.3 Tipos de modelos de implantação na nuvem
## 1.4 Operações únicas ou processos repetíveis

# 2. AWS Global Infrastructure 

# 3. Compute Services 

# 4. Database Services 

# 5. Network Services 

# 6. Storage Services 

# 7. AI, Machine Learning Services and Analytics Services 

# 8. Other AWS Services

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






