# Serviços computacionais da AWS 

### 🔐 Principais famílias de instâncias EC2 e seus usos

O uso adequado das instâncias Amazon EC2 depende do tipo de carga de trabalho. Existem famílias otimizadas para computação, memória, armazenamento e uso geral, cada uma projetada para cenários específicos.

- Instâncias de uso geral

   - Balanceiam CPU, memória e rede.

   - Ideais para aplicações web, ambientes de desenvolvimento e bancos de dados pequenos.

   - Exemplo: família t3 ou m6i.

- Instâncias otimizadas para computação

   - Oferecem alta performance de CPU.

   - Usadas em processamento intensivo, simulações científicas, análise de dados e jogos.

   - Exemplo: família c7g (Graviton3) ou c6i.

- Instâncias otimizadas para memória

   - Grande quantidade de RAM em relação ao CPU.

   - Ideais para bancos de dados em memória (Redis, SAP HANA) e análises em tempo real.

   - Exemplo: família r6g ou x2idn.

- Instâncias otimizadas para armazenamento

   - Alta capacidade de armazenamento local e throughput de I/O.

   - Usadas em sistemas de arquivos distribuídos, data lakes e big data.

   - Exemplo: família i4i ou d2.

- Instâncias otimizadas para aceleração de GPU

   - Projetadas para machine learning, renderização gráfica e HPC.

   - Exemplo: família p4d ou g5.

**📊 Comparação prática**

Família | Uso adequado | Exemplo de instância
-- | -- | --
Uso geral | Aplicações web, dev/teste | t3, m6i
Computação | Processamento intensivo | c7g, c6i
Memória | Bancos de dados em memória | r6g, x2idn
Armazenamento | Big data, sistemas distribuídos | i4i, d2
GPU | Machine learning, renderização | p4d, g5

**🚨 Pontos de atenção**

- Escolher instância errada pode gerar custos altos sem ganho de desempenho.

- Sempre avaliar requisitos de CPU, memória, armazenamento e rede antes da escolha.

- Usar o AWS Compute Optimizer para recomendações automáticas.

Considerar modelos de preço (sob demanda, reservada, spot) para otimizar custos.





