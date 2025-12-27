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

# Migração de banco de dados 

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







