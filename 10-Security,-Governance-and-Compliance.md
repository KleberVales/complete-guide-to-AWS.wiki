# Conformidade 

Na AWS, conformidade significa atender a requisitos legais e regulatórios (como GDPR, HIPAA, PCI-DSS).

- Certificações e padrões globais: A AWS suporta mais de 140 padrões e certificações, incluindo PCI-DSS, HIPAA/HITECH, FedRAMP, GDPR e NIST.

- Validação por terceiros: A AWS passa por auditorias externas para garantir conformidade contínua em setores como finanças, saúde e governo.

- Ferramentas de conformidade: Serviços como AWS Artifact fornecem relatórios e documentação de conformidade para clientes.

- Função do cliente: A AWS garante a conformidade da infraestrutura, mas o cliente deve configurar seus workloads de forma a atender às normas aplicáveis.


# Governança 

Governança é o conjunto de políticas, controles e processos que garantem o uso seguro, eficiente e alinhado da nuvem com os objetivos da organização 

- Definição: Governança é a capacidade de implementar políticas executivas que definem como os recursos da nuvem devem ser usados.

- Componentes principais:

   - Políticas e controles: Definição de regras para uso de recursos.

   - Gestão de riscos: Identificação e mitigação de riscos de segurança e custo.

   - Alinhamento estratégico: Garantir que o uso da nuvem esteja em conformidade com objetivos de negócio.

- Ferramentas de governança:

   - AWS Organizations: Controle centralizado de múltiplas contas.

   - Service Control Policies (SCPs): Restrições e permissões em nível organizacional.

   - AWS Config e CloudTrail: Monitoramento e auditoria de recursos e atividades.

   - AWS Control Tower: Governança automatizada para ambientes multi-conta.

# Segurança da nuvem 

Os principais benefícios da segurança na nuvem — como o uso de criptografia — são a proteção de dados confidenciais, a redução de riscos de ataques cibernéticos, a conformidade regulatória e a tranquilidade operacional para empresas que precisam escalar com segurança.

**🌐 Benefícios da segurança na nuvem**

- Proteção de dados confidenciais:  
A criptografia transforma informações em texto cifrado ilegível sem chave de acesso, protegendo dados sensíveis contra acessos não autorizados.

- Privacidade e conformidade regulatória:  
Ajuda empresas a atender normas como GDPR, LGPD e HIPAA, garantindo que dados pessoais sejam tratados de forma segura.

- Redução de riscos de ataques:  
Segurança na nuvem mitiga ameaças como roubo de dados, ataques DDoS e invasões, com monitoramento contínuo e modelos de confiança zero.

- Escalabilidade segura:  
Permite que empresas cresçam sem comprometer a segurança, já que os mecanismos de proteção acompanham a expansão dos recursos.

- Centralização e eficiência:  
A segurança é gerenciada de forma centralizada, reduzindo custos operacionais e simplificando auditorias.

- Resiliência e continuidade:  
Recursos como backup criptografado e replicação garantem recuperação rápida em caso de falhas ou desastres.

**🚨 Pontos de atenção**

- A segurança da nuvem é compartilhada: o provedor garante a infraestrutura, mas o cliente deve configurar corretamente permissões, criptografia e políticas.

- Criptografia só é eficaz se houver gestão adequada de chaves (KMS).

- Falhas de configuração (como buckets S3 públicos) continuam sendo uma das maiores causas de incidentes.

**Onde capturar e localizar logs associados à segurança da nuvem**

Na AWS, os logs associados à segurança da nuvem são fundamentais para auditoria, monitoramento e resposta a incidentes. Eles podem ser capturados e localizados em diferentes serviços, dependendo do tipo de atividade que você deseja acompanhar.



- AWS CloudTrail

   - Captura todas as chamadas de API feitas na sua conta.

   - Permite rastrear quem fez o quê, quando e de onde.

   - Útil para auditoria e investigação de incidentes.

- Amazon CloudWatch Logs

   - Coleta e armazena logs de aplicações, sistemas e serviços.

   - Permite criar métricas e alarmes baseados em eventos de segurança.

- AWS Config

   - Registra mudanças na configuração dos recursos da AWS.

   - Ajuda a verificar conformidade e detectar alterações não autorizadas.

- Amazon S3 Access Logs

   - Captura acessos a buckets S3.

   - Útil para monitorar tentativas de acesso indevido a dados armazenados.

- Elastic Load Balancer (ELB) Access Logs

   - Registra todas as requisições que passam pelo balanceador de carga.

   - Ajuda a identificar padrões suspeitos de tráfego.

- VPC Flow Logs

   - Captura informações sobre tráfego de rede dentro da VPC.

   - Permite detectar conexões não autorizadas ou anômalas.

- AWS Security Hub e GuardDuty

   - Integram e analisam logs de múltiplos serviços.

   - Fornecem insights de segurança e alertas centralizados.

**👉 Em resumo:**

Os logs de segurança na nuvem AWS podem ser capturados em CloudTrail, CloudWatch, Config, S3, ELB, VPC Flow Logs e analisados de forma centralizada em Security Hub e GuardDuty.






