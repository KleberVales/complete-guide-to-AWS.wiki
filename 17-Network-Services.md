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





