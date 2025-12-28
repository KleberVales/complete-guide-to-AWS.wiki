# Opções de compra de computação na AWS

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


# Opções e níveis de armazenamento

### Compreensão dos custos de transferência de dados recebidos e dos custos de transferência de dados enviados (por exemplo, de uma Região para outra ou
dentro da mesma Região)

### Compreensão das opções de preços das várias opções e dos vários níveis de armazenamento