# Serviços de armazenamento da AWS 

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









