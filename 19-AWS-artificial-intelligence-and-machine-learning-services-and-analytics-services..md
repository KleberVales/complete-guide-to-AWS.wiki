# Serviços de IA/de ML da AWS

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


# Serviços de analytics da AWS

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













