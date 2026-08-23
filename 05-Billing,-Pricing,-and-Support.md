# 1. Pricing Models 

## 1.1 Opções de compra de computação na AWS
## 1.2 Opções e níveis de armazenamento

# 2. Cost Management 

# 3. Support and Technical Resources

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





