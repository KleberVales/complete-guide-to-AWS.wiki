# Serviços de rede da AWS

### Componentes fundamentais de uma VPC

Os principais componentes de uma Amazon VPC (Virtual Private Cloud) incluem sub-redes, gateways, tabelas de rotas, grupos de segurança e ACLs de rede, que juntos permitem criar uma rede isolada e segura dentro da AWS.

- Sub-redes:

   - Dividem a VPC em segmentos lógicos de rede.

   - Podem ser públicas (com acesso à internet via Internet Gateway) ou privadas (sem acesso direto à internet).

- Internet Gateway:

   - Permite que recursos em sub-redes públicas se conectem à internet.

   - É anexado à VPC e configurado nas tabelas de rotas.

- NAT Gateway:

   - Permite que instâncias em sub-redes privadas iniciem conexões com a internet (ex.: baixar atualizações), sem ficarem acessíveis externamente.

- Tabelas de rotas:

   - Definem como o tráfego é roteado dentro da VPC e para fora dela.

   - Associadas a sub-redes específicas.

- Security Groups:

   - Firewalls virtuais em nível de instância.

   - Controlam tráfego de entrada e saída de recursos como EC2.

- Network ACLs (Access Control Lists):

   - Firewalls em nível de sub-rede.

   - Oferecem controle adicional sobre tráfego permitido ou negado.

- Peering de VPC:

   - Conecta duas VPCs para que possam se comunicar como se estivessem na mesma rede.

- Endpoints de VPC:

   - Permitem acesso privado a serviços da AWS (como S3 ou DynamoDB) sem passar pela internet.

🚨 Pontos de atenção

- Sub-redes públicas devem ser usadas apenas para recursos que precisam ser acessíveis externamente.

- Sub-redes privadas + NAT Gateway são recomendadas para instâncias que precisam acessar a internet sem ficarem expostas.

- Security Groups são stateful (lembram conexões), enquanto NACLs são stateless (precisam de regras explícitas).

- Sempre aplicar o princípio de menor privilégio nas regras de segurança.

### Componentes de segurança em uma VPC

A segurança em uma VPC (Virtual Private Cloud) é garantida por mecanismos como grupos de segurança, ACLs de rede e serviços adicionais como o Amazon Inspector, que juntos controlam tráfego, protegem instâncias e identificam vulnerabilidades.

- Grupos de segurança:

   - Funcionam como firewalls virtuais em nível de instância.

   - Controlam tráfego de entrada e saída com base em portas, protocolos e origens.

   - São stateful: se uma conexão é permitida de entrada, a resposta de saída é automaticamente permitida.

- ACLs de rede (Network Access Control Lists):

   - Funcionam como firewalls em nível de sub-rede.

   - São stateless: cada regra de entrada e saída deve ser configurada separadamente.

   - Úteis para aplicar regras mais amplas de segurança em toda a sub-rede.

- Amazon Inspector:

   - Serviço de avaliação de vulnerabilidades.

   - Analisa instâncias EC2, containers e funções Lambda para identificar falhas de segurança.

   - Integra-se com Security Hub para consolidar achados e facilitar resposta a incidentes.

🚨 Pontos de atenção

- Grupos de segurança são recomendados para controle refinado de instâncias.

- ACLs de rede complementam a proteção em nível de sub-rede.

- Amazon Inspector ajuda a identificar vulnerabilidades que não seriam detectadas apenas com regras de firewall.

- Melhor prática: usar camadas de segurança combinadas (defesa em profundidade).

### Finalidades principais do Amazon Route 53

O Amazon Route 53 é o serviço de DNS gerenciado da AWS, cuja finalidade principal é rotear usuários de forma confiável e escalável para aplicações na internet, além de oferecer registro de domínios, balanceamento de carga e monitoramento de saúde

- Resolução de nomes DNS:  
Traduz nomes de domínio (ex.: meusite.com) em endereços IP para que usuários possam acessar aplicações.

- Registro de domínios:  
Permite registrar e gerenciar domínios diretamente pela AWS.

- Roteamento inteligente:  
Direciona tráfego com base em políticas como geolocalização, latência ou failover.

   - Exemplo: enviar usuários da América do Sul para servidores em São Paulo.

- Monitoramento de saúde:  
Verifica se endpoints estão ativos e redireciona tráfego automaticamente em caso de falha.

- Alta disponibilidade e escalabilidade:  
Servidores DNS distribuídos globalmente garantem resposta rápida e confiável, mesmo em picos de tráfego.

- Integração com outros serviços AWS:  
Funciona em conjunto com Elastic Load Balancing, CloudFront e S3, criando arquiteturas resilientes.

🚨 Pontos de atenção

- Route 53 é pago por consulta DNS e registro de domínios, então é importante avaliar custos em ambientes de alto tráfego.

- O serviço é crítico para disponibilidade: uma configuração incorreta pode tornar aplicações inacessíveis.

- Melhor prática: combinar Route 53 + ELB + Auto Scaling para máxima resiliência.

### Principais opções de conectividade de rede com a AWS

Na AWS, existem várias opções de conectividade de rede que permitem integrar sua infraestrutura local (on-premises) ou outras nuvens com a Virtual Private Cloud (VPC). As duas mais conhecidas são AWS VPN e AWS Direct Connect, mas há outras que complementam a estratégia.

- AWS Site-to-Site VPN

   - Conexão criptografada via internet entre sua rede local e a VPC.

   - Rápida de configurar e com custo acessível.

   - Uso adequado: quando precisa de conectividade segura, mas não exige latência muito baixa.

- AWS Client VPN

   - VPN gerenciada para usuários finais.

   - Permite que funcionários acessem recursos da VPC de forma segura a partir de qualquer lugar.

   - Uso adequado: acesso remoto de colaboradores.

- AWS Direct Connect

   - Conexão dedicada e privada entre seu datacenter e a AWS.

   - Oferece maior largura de banda e menor latência em comparação à VPN.

   - Uso adequado: workloads críticos, transferência de grandes volumes de dados, aplicações sensíveis à latência.

- Transit Gateway

   - Facilita a interconexão de múltiplas VPCs e redes locais.

   - Simplifica a gestão de topologias complexas.

   - Uso adequado: ambientes multi-VPC ou híbridos.

- VPC Peering

   - Conecta duas VPCs diretamente, permitindo comunicação privada entre elas.

   - Uso adequado: integração de aplicações em diferentes VPCs sem necessidade de internet.

🚨 Pontos de atenção

- VPN é mais rápida de configurar, mas depende da internet pública.

- Direct Connect é mais confiável e performático, mas exige contrato com provedores e maior custo.

- Transit Gateway é ideal para arquiteturas complexas.

- VPC Peering é simples, mas não escala bem em ambientes com muitas VPCs.







