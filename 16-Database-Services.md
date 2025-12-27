# Serviços de banco de dados da AWS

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








