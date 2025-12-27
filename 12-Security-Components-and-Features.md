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


