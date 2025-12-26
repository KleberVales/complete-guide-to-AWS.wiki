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

**📊 Comparação rápida**

Elemento | Localização | Função principal | Exemplo de uso
-- | -- | -- | --
Regiões | Áreas geográficas (ex.: São Paulo, Virgínia) | Hospedar workloads | Escolher onde rodar sua aplicação
Zonas de Disponibilidade | Data centers dentro da região | Alta disponibilidade | Replicar instâncias EC2
Locais da Borda | Pontos de presença globais | Baixa latência | Distribuição de conteúdo via CloudFront


