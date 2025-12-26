# Infraestrutura global da AWS

A infraestrutura global da AWS é composta por Regiões, Zonas de Disponibilidade, Zonas Locais, Wavelength Zones e Pontos de Presença (CloudFront). Essa arquitetura distribuída garante alta disponibilidade, baixa latência e resiliência para aplicações em escala mundial

# Principais pontos da infraestrutura

**🌍 Regiões AWS**

- O que são: Conjuntos de data centers localizados em uma área geográfica específica (ex.: São Paulo, Virgínia, Frankfurt).

- Características: Cada região é independente das outras, oferecendo redundância e soberania de dados.

- Uso: Você escolhe a região mais próxima dos seus usuários ou que atende requisitos legais/regulatórios.

**🏢 Zonas de Disponibilidade (AZs)**

- O que são: Conjuntos de um ou mais data centers dentro de uma mesma região, mas fisicamente separados (com energia, rede e conectividade independentes).

- Características: Projetadas para tolerância a falhas. Se uma AZ tiver problema, outra continua funcionando.

- Uso: Aplicações críticas devem ser distribuídas em múltiplas AZs para alta disponibilidade.

**🌐 Locais da Borda (Edge Locations)**

- O que são: Pontos de presença espalhados pelo mundo, usados principalmente pelo Amazon CloudFront (CDN) e serviços de cache.

- Características: Servidores próximos dos usuários finais para entregar conteúdo com latência mínima.

- Uso: Streaming de vídeo, distribuição de sites e aplicações globais que precisam ser rápidas em qualquer lugar.

**Benefícios dos locais de borda**

Os locais de borda (Edge Locations) da AWS são pontos de presença distribuídos globalmente que funcionam como “mini data centers” próximos dos usuários finais. Eles são usados principalmente pelo Amazon CloudFront (CDN) e outros serviços de cache e rede.

🌐 Benefícios principais dos locais de borda

Baixa latência:  
Conteúdo é entregue a partir do servidor mais próximo do usuário, reduzindo tempo de resposta.

Melhor desempenho:  
Sites, vídeos e aplicações ficam mais rápidos, já que dados estáticos (imagens, scripts, vídeos) são armazenados em cache nos locais de borda.

Escalabilidade global:  
Permite que aplicações alcancem usuários em qualquer parte do mundo sem precisar replicar toda a infraestrutura em cada região.

Resiliência:  
Se um local de borda estiver indisponível, outro assume automaticamente, garantindo continuidade.

Segurança:  
Serviços como AWS Shield e AWS WAF podem ser aplicados nos locais de borda, protegendo contra ataques DDoS e outras ameaças antes que cheguem ao backend.

Otimização de custos:  
Reduz tráfego direto aos servidores de origem, economizando largura de banda e processamento.

**📊 Comparação rápida**

Elemento | Localização | Função principal | Exemplo de uso
-- | -- | -- | --
Regiões | Áreas geográficas (ex.: São Paulo, Virgínia) | Hospedar workloads | Escolher onde rodar sua aplicação
Zonas de Disponibilidade | Data centers dentro da região | Alta disponibilidade | Replicar instâncias EC2
Locais da Borda | Pontos de presença globais | Baixa latência | Distribuição de conteúdo via CloudFront

# Alta disponibilidade

Alta disponibilidade (HA) é a capacidade de um sistema de TI, aplicação ou serviço permanecer acessível e confiável quase 100% do tempo, mesmo diante de falhas, manutenções ou desastres.

**🌐 Definição**

- Alta disponibilidade significa que um sistema é projetado para minimizar ou eliminar o downtime (tempo fora do ar).

- Isso envolve redundância (múltiplos servidores, redes e fontes de energia) e resiliência (capacidade de se recuperar rapidamente de falhas).

- O objetivo é garantir que os serviços estejam sempre acessíveis aos usuários, atendendo expectativas de desempenho e confiabilidade.

# Várias Regiões 

O uso de várias Regiões na AWS é uma estratégia de arquitetura que aproveita a infraestrutura global da nuvem para aumentar resiliência, disponibilidade e proximidade com usuários.

**🌍 O que significa usar várias Regiões**

- Distribuição geográfica: Hospedar aplicações em diferentes regiões (ex.: São Paulo, Virgínia, Frankfurt).

- Redundância: Se uma região tiver falha ou indisponibilidade, outra pode assumir.

- Latência reduzida: Usuários acessam a região mais próxima, melhorando desempenho.

- Compliance: Atender requisitos legais de soberania de dados (ex.: manter dados na União Europeia).



