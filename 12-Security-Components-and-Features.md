# Recursos de segurança que a AWS fornece 

### Principais serviços de segurança da AWS

A AWS oferece diversos recursos e serviços de segurança que ajudam a proteger aplicações, dados e infraestrutura contra ameaças, além de facilitar a governança e conformidade. Vamos detalhar os principais que você citou:

- AWS WAF (Web Application Firewall)

   - Protege aplicações web contra ataques comuns, como SQL injection e Cross-Site Scripting (XSS).

   - Permite criar regras personalizadas para bloquear tráfego malicioso.

   - Integra-se com CloudFront, Application Load Balancer (ALB) e API Gateway.

- AWS Firewall Manager

   - Serviço centralizado para gerenciar políticas de segurança em múltiplas contas e recursos.

   - Facilita a aplicação consistente de regras do AWS WAF e do AWS Shield.

   - Útil em ambientes com várias contas AWS (multi-account).

- AWS Shield

   - Protege contra ataques DDoS (Distributed Denial of Service).

   - Shield Standard: proteção automática e gratuita para todos os clientes.

   - Shield Advanced: proteção avançada com relatórios detalhados, mitigação personalizada e suporte 24/7.

- Amazon GuardDuty

   - Serviço de detecção de ameaças baseado em machine learning.

   - Analisa logs do CloudTrail, VPC Flow Logs e DNS para identificar comportamentos suspeitos.

   - Exemplo: detectar credenciais comprometidas ou tráfego malicioso.

**🚨 Pontos de atenção**

- Esses serviços funcionam melhor em conjunto, formando uma camada de defesa completa.

- WAF + Shield → proteção contra ataques web e volumétricos.

- GuardDuty + Firewall Manager → detecção de ameaças e aplicação centralizada de políticas.

- Todos se integram com outros serviços de segurança da AWS, como CloudTrail, Config e Security Hub.

### O que é o AWS Marketplace

Além dos serviços nativos de segurança da AWS, é importante compreender que existem produtos de segurança de terceiros disponíveis no AWS Marketplace. O Marketplace é uma loja digital onde você pode adquirir soluções de parceiros que complementam ou expandem os recursos de segurança da nuvem.

- É um catálogo online com milhares de softwares e serviços prontos para uso na AWS.

- Inclui soluções de segurança, monitoramento, conformidade, redes e proteção de dados.

- Permite contratação sob demanda (pay-as-you-go) ou licenciamento anual.

**Exemplos de produtos de segurança de terceiros**

- Firewalls de próxima geração (NGFW): Fortinet, Palo Alto Networks, Check Point.

- Proteção contra malware e antivírus: Trend Micro, Sophos.

- Gerenciamento de identidade e acesso (IAM externo): Okta, Ping Identity.

- SIEM e monitoramento de logs: Splunk, Sumo Logic.

- Conformidade e auditoria: Qualys, Tenable.

- Proteção de dados e backup: Veeam, Druva.

**🚨 Pontos de atenção**

- Avaliar se a solução de terceiros realmente complementa os serviços nativos da AWS.

- Verificar custos adicionais e modelo de licenciamento.

- Garantir que o produto esteja em conformidade com requisitos regulatórios da sua organização.

# Documentação relacionada à segurança que a AWS fornece 

### Onde encontrar informações de segurança da AWS

A AWS disponibiliza informações de segurança em diversos canais oficiais, que ajudam clientes a entender boas práticas, serviços e atualizações.





