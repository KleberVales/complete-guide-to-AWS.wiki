# 1. Pricing Models 

## 1.1 Opções de compra de computação na AWS
## 1.2 Opções e níveis de armazenamento

# 2. Cost Management 

## 2.1 Suporte e informações sobre cobrança

# 3. Support and Technical Resources

## 3.1 Recursos e documentação disponíveis nos sites oficiais da AWS 
## 3.2 Planos do AWS Support
## 3.3 Função da Rede de Parceiros da AWS, incluindo provedores independentes de software e integradores de sistemas

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Pricing Models 

## 1.1 Opções de compra de computação na AWS

### Quando usar cada opção

A AWS oferece várias opções de compra de computação (sob demanda, reservadas, spot, savings plans, hosts dedicados, instâncias dedicadas e reserva de capacidade). Cada uma é indicada para cenários diferentes, dependendo de custo, previsibilidade, flexibilidade e requisitos de compliance.

- Instâncias sob demanda (On-Demand)

   - Quando usar: workloads imprevisíveis, testes, desenvolvimento, aplicações de curto prazo.

   - Por quê: máxima flexibilidade, sem compromisso de longo prazo.

- Instâncias reservadas (Reserved Instances)

   - Quando usar: workloads estáveis e contínuos (ex.: bancos de dados, aplicações críticas).

   - Por quê: oferecem descontos significativos em troca de compromisso de 1 ou 3 anos.

- Instâncias spot (Spot Instances)

   - Quando usar: tarefas tolerantes a interrupções (big data, machine learning, simulações, processamento batch).

   - Por quê: muito mais baratas (até 90% de desconto), mas podem ser encerradas pela AWS.

- Savings Plans

   - Quando usar: workloads variados, mas com uso consistente ao longo do tempo.

   - Por quê: oferecem descontos flexíveis em EC2, Fargate e Lambda sem amarrar a tipos específicos de instância.

- Hosts dedicados (Dedicated Hosts)

   - Quando usar: quando há requisitos de licenciamento específico (ex.: Oracle, Windows Server) ou compliance regulatório.

   - Por quê: você controla o host físico, garantindo isolamento e compatibilidade com licenças.

- Instâncias dedicadas (Dedicated Instances)

   - Quando usar: quando é necessário isolamento de hardware, mas sem controle sobre o host físico.

   - Por quê: garante que sua instância não compartilhe hardware com outros clientes.

- Reserva de capacidade (Capacity Reservation)

   - Quando usar: workloads críticos que precisam de garantia de disponibilidade em uma zona específica.

   - Por quê: assegura que a capacidade estará disponível quando você precisar.

📊 Comparação prática

Opção | Cenário ideal | Benefício principal
-- | -- | --
Sob demanda | Testes, workloads imprevisíveis | Flexibilidade máxima
Reservadas | Workloads estáveis | Economia de longo prazo
Spot | Batch jobs, ML, simulações | Custo extremamente baixo
Savings Plans | Uso consistente e variado | Flexibilidade + economia
Hosts dedicados | Licenciamento/compliance | Controle sobre hardware físico
Instâncias dedicadas | Isolamento de hardware | Segurança e compliance
Reserva de capacidade | Workloads críticos | Garantia de disponibilidade

🚨 Pontos de atenção

- Combine opções para otimizar custos: por exemplo, sob demanda para testes, reservadas/savings plans para produção e spot para processamento paralelo.

- Avalie requisitos de compliance e licenciamento antes de escolher entre hosts ou instâncias dedicadas.

- Use reserva de capacidade apenas quando a disponibilidade imediata for crítica.


### Tipos de flexibilidade em instâncias reservadas

As instâncias reservadas (Reserved Instances – RIs) da AWS oferecem descontos significativos em troca de um compromisso de uso por 1 ou 3 anos. Sua flexibilidade depende do tipo de RI escolhido: algumas permitem mudar tamanho dentro da mesma família de instância ou converter para outros tipos, enquanto outras são fixas.

- Flexibilidade de tamanho (Size Flexibility)

   - Disponível para RIs regionais.

   - Permite que o desconto seja aplicado a diferentes tamanhos dentro da mesma família de instância (ex.: uma RI para m5.large pode ser usada em m5.xlarge).

   - Uso adequado: quando há variação na carga de trabalho, mas dentro da mesma família.

   - Fonte: AWS re:Post.

- Flexibilidade regional (Regional Benefit)

   - RIs regionais não ficam presas a uma zona de disponibilidade específica.

   - O desconto pode ser aplicado a qualquer instância dentro da região escolhida.

   - Uso adequado: quando você precisa de escalabilidade em diferentes AZs sem perder o benefício.

   - Fonte: AWS re:Post. 

- Instâncias reservadas conversíveis (Convertible RIs)

   - Permitem trocar a RI por outra de configuração diferente (tipo de instância, família, sistema operacional).

   - Mantêm o compromisso de prazo, mas oferecem maior adaptabilidade.

   - Uso adequado: quando há incerteza sobre o tipo de instância ideal a longo prazo.

   - Fonte: AWS Docs.

- Instâncias reservadas padrão (Standard RIs)

   - Oferecem maior desconto, mas menos flexibilidade.

   - Fixas em tipo, família e região escolhida.

   - Uso adequado: workloads estáveis e previsíveis.

   - Fonte: AWS Docs.

🚨 Pontos de atenção

- Savings Plans são hoje recomendados pela AWS como alternativa mais flexível que RIs, pois aplicam descontos automaticamente em EC2, Fargate e Lambda.

- A escolha entre Standard e Convertible RIs depende do equilíbrio entre economia máxima e flexibilidade futura.

- Sempre avaliar workloads: se forem estáveis, Standard RIs são melhores; se houver incerteza, Convertible RIs ou Savings Plans são mais seguros.

### Comportamento das instâncias reservadas no AWS Organizations

No AWS Organizations, as instâncias reservadas (RIs) funcionam como um benefício de faturamento compartilhado: os descontos de RIs compradas em uma conta podem ser aplicados automaticamente a instâncias sob demanda em outras contas da organização, desde que os atributos (tipo, região, plataforma) sejam compatíveis

- Compartilhamento automático de descontos

   - Por padrão, os descontos de RIs são aplicados em toda a organização.

   - Isso significa que se uma conta compra uma RI, outras contas podem se beneficiar do preço reduzido em instâncias sob demanda correspondentes.

   - Esse comportamento pode ser ativado ou desativado pelo administrador da organização.

- Atributos que determinam a aplicação

   - O desconto só é aplicado se a instância sob demanda tiver os mesmos atributos da RI:

      - Tipo de instância (ex.: m5.large).

      - Região.

      - Plataforma (Linux/Windows).

      - Tenancy (compartilhado ou dedicado).

- Prioridade de aplicação

   - Primeiro, o desconto é aplicado às instâncias sob demanda na conta que comprou a RI.

   - Se houver capacidade excedente, o benefício é distribuído para outras contas da organização.

- Flexibilidade regional e de tamanho

   - RIs regionais oferecem size flexibility (aplicam desconto a diferentes tamanhos dentro da mesma família).

   - Isso aumenta a chance de que o benefício seja aproveitado por múltiplas contas.

- Controle administrativo

   - O administrador pode decidir se os descontos de RIs devem ser compartilhados entre todas as contas ou restritos à conta compradora.

   - Isso é útil em cenários de chargeback interno, onde cada equipe paga apenas pelo que consome.

🚨 Pontos de atenção

- Savings Plans são hoje recomendados pela AWS como alternativa mais flexível, pois aplicam descontos automaticamente em EC2, Fargate e Lambda sem depender de atributos fixos.

- É importante alinhar a estratégia de RIs com a política de governança de custos da organização.

- O compartilhamento pode gerar economia significativa, mas também exige gestão financeira interna para evitar conflitos entre equipes.


## 1.2 Opções e níveis de armazenamento

### Custos de transferência de dados na AWS

Na AWS, dados recebidos (data in) geralmente não têm custo, enquanto dados enviados (data out) são cobrados. O preço varia conforme o destino: dentro da mesma região, entre zonas de disponibilidade, entre regiões ou para a internet.

- Dados recebidos (Data In)

   - Normalmente gratuitos quando entram na AWS (ex.: upload para S3 ou tráfego de entrada em EC2).

   - Exceções podem existir em serviços específicos, mas em geral não há cobrança.

   - dados recebidos são ideais para migração ou ingestão de grandes volumes sem custo adicional.

- Dados enviados (Data Out)

   - Para a internet: cobrados por GB, variando conforme a região e o volume.

   - Entre zonas de disponibilidade (AZs) na mesma região: há custo, pois é considerado tráfego de rede interno.

   - Dentro da mesma AZ: geralmente gratuito.

   - Entre regiões (inter-region): cobrado por GB, com valores diferentes dependendo das regiões envolvidas.

   - dados enviados são o principal fator de custo em workloads distribuídos.

📊 Comparação prática

Cenário | Custos típicos | Observação
-- | -- | --
Entrada de dados (Data In) | Geralmente gratuito | Upload para S3, tráfego de entrada em EC2
Saída para internet | Cobrado por GB | Varia por região e volume
Entre AZs na mesma região | Cobrado | Considerado tráfego interno
Dentro da mesma AZ | Gratuito | Comunicação local
Entre regiões (inter-region) | Cobrado por GB | Preço depende das regiões envolvidas

🚨 Pontos de atenção

- Custos de saída podem representar uma parte significativa da fatura AWS.

- Arquiteturas multi-região aumentam custos de rede; avaliar se a redundância justifica.

- Entre AZs: mesmo dentro da mesma região, há cobrança — importante para arquiteturas de alta disponibilidade.

- Ferramentas como AWS Cost Explorer e Trusted Advisor ajudam a monitorar e otimizar esses custos.

- Estratégias de mitigação incluem CloudFront (CDN) para reduzir saída direta, peering de VPC e planejamento de localização de workloads




### Principais opções de preços e níveis de armazenamento

Na AWS, os modelos de preços de armazenamento variam conforme o serviço (ex.: Amazon S3, EBS, Glacier) e o nível de armazenamento escolhido. A ideia é equilibrar custo, desempenho e durabilidade de acordo com o perfil dos dados (frequência de acesso, criticidade, tempo de retenção).

**Amazon S3 (Simple Storage Service)**

- S3 Standard

   - Alta durabilidade e baixa latência.

   - Uso: dados acessados com frequência.

   - Preço: mais caro por GB.

- S3 Standard-IA (Infrequent Access)

   - Para dados acessados ocasionalmente.

   - Preço menor por GB, mas cobra taxa por recuperação.

- S3 One Zone-IA

   - Armazena em uma única zona de disponibilidade.

   - Mais barato, mas menos resiliente.

- S3 Glacier / Glacier Deep Archive

   - Armazenamento de longo prazo e baixo custo.

   - Uso: arquivamento, backup, retenção regulatória.

   - Recuperação pode levar minutos ou horas.

**Amazon EBS (Elastic Block Store)**

- General Purpose SSD (gp3/gp2)

   - Balanceia preço e desempenho.

   - Uso: workloads gerais, sistemas operacionais.

- Provisioned IOPS SSD (io2/io1)

   - Alta performance e baixa latência.

   - Uso: bancos de dados críticos.

- Throughput Optimized HDD (st1)

   - Otimizado para grandes volumes sequenciais.

   - Uso: big data, data warehouses.

- Cold HDD (sc1)

   - Mais barato, para dados raramente acessados.

**Amazon Glacier e Glacier Deep Archive**

- Custos extremamente baixos.

- Uso: retenção de longo prazo (anos).

- Recuperação lenta e com custo adicional.

🚨 Pontos de atenção

- Custos de armazenamento não incluem apenas o preço por GB, mas também taxas de recuperação e transferência de dados.

- S3 Glacier e IA são baratos para armazenar, mas caros para recuperar.

- EBS cobra por provisionamento, não apenas por uso.

- Escolher o nível errado pode gerar custos ocultos (ex.: recuperar dados frequentemente de Glacier é caro).


# 2. Cost Management 

## 2.1 Suporte e informações sobre cobrança

### Ferramentas de controle de custos da AWS

- AWS Cost Explorer: permite visualizar e analisar custos e uso ao longo do tempo.

- AWS Budgets: cria orçamentos personalizados e envia alertas quando os gastos ou uso ultrapassam limites definidos.

- AWS Pricing Calculator: ajuda a estimar custos antes de implantar workloads.

- Trusted Advisor: fornece recomendações para otimização de custos, segurança e performance.

### Relatórios, alertas e dashboards

- Relatórios detalhados de faturamento (Detailed Billing Reports): mostram consumo por serviço, região e conta.

- Dashboards no AWS Billing & Cost Management Console: visão consolidada dos gastos e tendências.

- Alertas de orçamento (Budgets Alerts): notificações por e-mail ou SNS quando o consumo ultrapassa limites definidos.

- Cost Anomaly Detection: usa machine learning para identificar variações inesperadas nos custos.

### Onde encontrar informações de cobrança

- AWS Management Console → Billing & Cost Management: painel principal para visualizar faturas, relatórios e configurar alertas.

- AWS Documentation (Billing and Cost Management Guide): guia oficial com instruções detalhadas.

- AWS Support Center: suporte técnico e administrativo, incluindo dúvidas sobre cobrança.

🚨 Pontos de atenção

- Dados recebidos (data in) geralmente não têm custo, mas dados enviados (data out) podem impactar a fatura.

- É recomendável configurar Budgets e Cost Explorer logo no início para evitar surpresas.

- O administrador pode centralizar a cobrança usando AWS Organizations, consolidando custos de várias contas.

O AWS Budgets é usado para definir limites de custo e uso com alertas proativos, enquanto o AWS Cost Explorer é usado para analisar e visualizar gastos históricos e projetados. Juntos, eles permitem planejamento financeiro e monitoramento contínuo na nuvem

### Usos do AWS Budgets

- Definir orçamentos personalizados: custos, uso ou Savings Plans com períodos diários, mensais ou anuais.

- Alertas proativos: notificação por e-mail ou SNS quando o gasto ultrapassa o limite definido.

- Relatórios programados: acompanhar evolução dos custos reais e previstos.

- Ações automáticas: restringir recursos ou ajustar políticas quando o orçamento é excedido.

- Casos de uso: controle de gastos por projeto, equipe ou conta em AWS Organizations.

### Usos do AWS Cost Explorer

- Visualizar custos e uso: gráficos interativos para até 13 meses de histórico.

- Previsão de gastos: estimativas para os próximos 12 meses com base em tendências.

- Relatórios detalhados: por serviço, região, conta ou tags de recursos.

- Recomendações de economia: sugestões de compra de Reserved Instances e Savings Plans.

- Identificação de anomalias: detectar áreas de custo inesperado para investigação.

📊 Comparação prática

Ferramenta | Função principal | Uso adequado
-- | -- | --
AWS Budgets | Definir limites e alertas | Controle proativo de custos e uso
AWS Cost Explorer | Analisar e visualizar gastos | Entender tendências e otimizar despesas

🚨 Pontos de atenção

- O Budgets é preventivo: ajuda a evitar surpresas na fatura.

- O Cost Explorer é analítico: mostra onde e como os custos estão ocorrendo.

- Ambos podem ser usados em conjunto: Budgets para alertar, Cost Explorer para investigar.

- É recomendável configurar Budgets logo no início e usar Cost Explorer regularmente para otimização.


# 3. Support and Technical Resources


## 3.1 Recursos e documentação disponíveis nos sites oficiais da AWS 

### Onde encontrar cada recurso

A AWS mantém um ecossistema rico de conteúdo oficial para aprendizado e consulta, incluindo whitepapers, blogs e documentação técnica. Tudo está centralizado em sites oficiais da própria AWS.

- Whitepapers da AWS

   - Local: AWS Whitepapers & Guides

   - Conteúdo: documentos técnicos aprofundados sobre boas práticas, arquitetura, segurança, otimização de custos e casos de uso.

   - Uso adequado: referência para arquitetos de soluções e equipes de TI que precisam de diretrizes oficiais. 

- Blogs da AWS

   - Local: AWS Blogs

   - Conteúdo: artigos sobre novidades, tutoriais, casos de clientes e melhores práticas.

   - Uso adequado: acompanhar lançamentos de serviços, tendências e exemplos práticos.

- Documentação oficial da AWS

   - Local: AWS Documentation

   - Conteúdo: guias de usuário, APIs, SDKs, tutoriais e exemplos de configuração.

   - Uso adequado: consulta técnica detalhada para implementação e operação de serviços.

- AWS Architecture Center

   - Local: AWS Architecture Center

   - Conteúdo: diagramas de referência, padrões arquiteturais e melhores práticas.

   - Uso adequado: projetar soluções escaláveis e seguras na nuvem.

📊 Comparação prática

Recurso | Local oficial | Uso adequado
-- | -- | --
Whitepapers | aws.amazon.com/whitepapers | Diretrizes técnicas e estratégicas
Blogs | aws.amazon.com/blogs | Novidades, tutoriais e tendências
Documentação | docs.aws.amazon.com | Referência técnica detalhada
Architecture Center | aws.amazon.com/architecture | Padrões e diagramas arquiteturais

🚨 Pontos de atenção

- Todos esses recursos são gratuitos e oficiais da AWS.

- Whitepapers e Architecture Center são ideais para planejamento estratégico.

- Blogs e Documentação são mais práticos para execução e operação.

- É recomendável acompanhar os blogs regionais (ex.: AWS Brasil Blog) para conteúdos localizados.



### Principais recursos técnicos da AWS

A AWS disponibiliza diversos recursos técnicos oficiais para apoiar desenvolvedores, arquitetos e equipes de TI. Eles estão organizados em portais específicos que oferecem recomendações, tutoriais, guias e fóruns de suporte.

- Recomendações da AWS (AWS Trusted Advisor & Well-Architected)

   - Trusted Advisor: fornece recomendações automáticas sobre custos, segurança, performance e limites de serviço.

   - Well-Architected Framework: conjunto de boas práticas para projetar workloads seguros, resilientes e eficientes.

   - Localização: AWS Trusted Advisor e AWS Well-Architected.

- AWS Knowledge Center

   - Base de conhecimento oficial com artigos de suporte e tutoriais.

   - Ajuda a resolver dúvidas comuns sobre serviços, configuração e boas práticas.

   - Localização: AWS Knowledge Center.

- AWS re:Post

   - Comunidade técnica oficial da AWS (substitui os antigos fóruns).

   - Usuários e especialistas compartilham respostas e soluções para problemas técnicos.

   - Localização: AWS re:Post.

- Documentação oficial da AWS

   - Guias de usuário, APIs, SDKs e tutoriais detalhados.

   - Localização: AWS Documentation.

📊 Comparação prática

Recurso | Função principal | Local oficial
-- | -- | --
Trusted Advisor | Recomendações automáticas | aws.amazon.com/premiumsupport/trustedadvisor
Well-Architected | Boas práticas de arquitetura | aws.amazon.com/architecture/well-architected
Knowledge Center | Base de conhecimento | aws.amazon.com/premiumsupport/knowledge-center
re:Post | Comunidade técnica | repost.aws
Documentação | Referência técnica detalhada | docs.aws.amazon.com

🚨 Pontos de atenção

- Trusted Advisor e Well-Architected são ideais para planejamento e otimização.

- Knowledge Center e Documentação são voltados para execução e suporte técnico.

- re:Post é excelente para interação com a comunidade e resolução de dúvidas práticas.



## 3.2 Planos do AWS Support

### Opções de suporte da AWS

A AWS oferece diferentes planos de suporte que vão desde opções gratuitas (atendimento ao cliente e comunidades) até planos pagos com suporte técnico avançado (Developer, Business, Enterprise On-Ramp e Enterprise). Cada plano equilibra custo, velocidade de resposta e nível de especialização.

- Atendimento ao cliente e comunidades

   - Incluso para todos os clientes (Basic Support).

   - Acesso 24/7 ao AWS Support Center, documentação, artigos técnicos e comunidade AWS re:Post.

   - Suporte para questões de conta e cobrança, mas não inclui suporte técnico detalhado.

- AWS Developer Support

   - Suporte técnico básico para desenvolvedores.

   - Inclui orientação sobre melhores práticas e acesso ao Trusted Advisor (checks limitados).

   - Tempo de resposta: até 12 horas para casos de baixa severidade.

   - Ideal para ambientes de teste e desenvolvimento.

- AWS Business Support

   - Suporte técnico 24/7 por telefone, chat e e-mail.

   - Acesso completo ao Trusted Advisor e ao AWS Personal Health Dashboard.

   - Tempo de resposta: até 1 hora para casos críticos.

   - Indicado para workloads de produção.

- Suporte AWS Empresarial Rápido (Enterprise On-Ramp)

   - Nível intermediário entre Business e Enterprise.

   - Inclui orientação de especialistas e suporte proativo.

   - Tempo de resposta: até 30 minutos para casos críticos.

   - Ideal para empresas em crescimento acelerado que precisam de suporte avançado sem custo total do Enterprise.

- AWS Enterprise Support

   - Suporte premium com Technical Account Manager (TAM) dedicado.

   - Revisões arquiteturais, planejamento de custos e suporte proativo.

   - Tempo de resposta: até 15 minutos para casos críticos.

   - Indicado para empresas com workloads críticos e complexos.

🚨 Pontos de atenção

- Todos os clientes têm acesso ao suporte básico (conta, cobrança, documentação, comunidade).

- Developer Support é suficiente para quem está começando ou testando workloads.

- Business Support é recomendado para ambientes de produção.

- Enterprise On-Ramp é uma opção intermediária para empresas em expansão.

- Enterprise Support é o mais completo, com suporte proativo e TAM dedicado.

## 3.3 Função da Rede de Parceiros da AWS, incluindo provedores independentes de software e integradores de sistemas

### Funções principais

Essas três ferramentas — AWS Trusted Advisor, AWS Health Dashboard e AWS Health API — são fundamentais para monitorar, gerenciar e otimizar ambientes na nuvem, especialmente em relação a custos, segurança e disponibilidade.

- AWS Trusted Advisor

   - Fornece recomendações automáticas para otimização de custos, segurança, performance e limites de serviço.

   - Exemplos de uso:

      - Identificar instâncias EC2 subutilizadas.

      - Sugerir uso de Reserved Instances ou Savings Plans.

      - Detectar buckets S3 sem criptografia.

   - Ajuda diretamente na redução de custos e na melhoria da eficiência.

- AWS Health Dashboard

   - Mostra o status em tempo real dos serviços da AWS que impactam seu ambiente.

   - Inclui eventos planejados (manutenções) e não planejados (falhas).

   - Permite que equipes de TI se preparem para interrupções ou mudanças que possam afetar workloads.

   - Ajuda na continuidade operacional e evita custos de downtime.

- AWS Health API

   - Interface programática para acessar os mesmos dados do Health Dashboard.

   - Permite integração com sistemas de monitoramento e automação (ex.: enviar alertas para Slack, ServiceNow ou PagerDuty).

   - Uso adequado: empresas que precisam de respostas rápidas e automáticas a eventos que podem gerar impacto financeiro ou operacional.

🚨 Pontos de atenção

- Trusted Advisor é proativo: ajuda a encontrar oportunidades de economia.

- Health Dashboard é reativo: mostra status e eventos que podem afetar custos indiretos.

- Health API é integrador: permite automação para reduzir riscos e custos de forma ágil.

- Juntos, eles oferecem uma visão completa de otimização e resiliência.

### Função da equipe de confiança e segurança da AWS

A AWS Trust & Safety Team é responsável por receber denúncias de uso abusivo ou ilegal dos recursos da AWS, investigar os casos e tomar medidas apropriadas para proteger clientes e a integridade da plataforma.

- Receber denúncias de abuso

- Usuários podem denunciar suspeitas de uso abusivo (spam, phishing, ataques, atividades ilegais) por meio do formulário de abuso da AWS ou enviando e-mail para trustandsafety@support.aws.com.

- Investigar incidentes

   - A equipe utiliza as informações fornecidas para analisar e validar o incidente.

   - Pode solicitar dados adicionais ao denunciante para aprofundar a investigação.

- Resolver e mediar

   - Trabalha para resolver o incidente denunciado.

   - Se necessário, atua como mediadora entre o denunciante e o cliente responsável pelo recurso.

   - Compartilha informações apenas com permissão prévia da parte envolvida

- Proteger a plataforma

   - Garante que recursos da AWS não sejam usados para fins maliciosos, ofensivos ou ilegais.

   - Atua em conformidade com políticas de segurança e regulamentos aplicáveis

🚨 Pontos de atenção

- Denúncias podem incluir spam, phishing, ataques DDoS, distribuição de malware ou atividades ilegais.

- O processo é confidencial e conduzido pela equipe especializada da AWS.

- É importante fornecer informações detalhadas (logs, endereços IP, URLs) para agilizar a investigação.










