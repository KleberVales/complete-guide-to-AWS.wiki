# Conceito de IAM

O Gerenciamento de Identidade e Acesso (IAM) na AWS é um dos pilares da segurança na nuvem. Ele permite controlar quem pode acessar quais recursos e o que pode ser feito dentro do ambiente AWS.

- Definição: Serviço que ajuda a gerenciar usuários, grupos, funções e permissões de forma segura.

- Objetivo: Garantir que apenas pessoas ou sistemas autorizados tenham acesso aos recursos certos, no nível adequado.

### Principais funcionalidades do AWS IAM

- Usuários e grupos:

   - Criar contas individuais para pessoas ou aplicações.

   - Agrupar usuários para aplicar permissões coletivas.

- Políticas de acesso:

   - Definir regras em formato JSON que especificam o que pode ou não ser feito.

   - Exemplo: permitir leitura em um bucket S3, mas negar exclusão.

- Funções (Roles):

   - Permitem que serviços da AWS ou aplicações assumam permissões temporárias.

   - Exemplo: uma instância EC2 acessando um bucket S3 sem precisar de credenciais fixas.

- Autenticação multifator (MFA):

   - Adiciona uma camada extra de segurança exigindo código temporário além da senha.

- Integração com diretórios corporativos:

   - Suporte a AWS Single Sign-On (SSO) e integração com Active Directory.

### O que é o AWS IAM Identity Center

O AWS IAM Identity Center (antigo AWS Single Sign-On) é o serviço recomendado para gerenciar identidades e acessos de forma centralizada, oferecendo login único (SSO) para múltiplas contas AWS e aplicações corporativas.

- É o sucessor do AWS Single Sign-On (SSO).

- Permite conectar uma fonte de identidade corporativa (ex.: Active Directory, Okta, Azure AD).

- Oferece um portal de acesso unificado para que usuários encontrem todas as contas e aplicações atribuídas.

- Garante uma experiência consistente e segura para toda a força de trabalho.

**Principais funcionalidades**

- Gerenciamento centralizado de acesso: Definir permissões e políticas em um só lugar.

- Single Sign-On (SSO): Usuários fazem login uma vez e acessam múltiplas contas e apps.

- Integração com provedores externos: Suporte a SAML 2.0 e SCIM para sincronização de usuários.

- Permission sets: Criar conjuntos de permissões reutilizáveis para diferentes perfis de usuários.

- Auditoria e conformidade: Integração com CloudTrail para rastrear acessos e atividades.


# Importância de proteger a conta de usuário-raiz da AWS 

A conta de usuário-raiz da AWS é a mais poderosa dentro de um ambiente AWS, e por isso precisa de proteção máxima. Ela é criada automaticamente quando você abre sua conta e possui permissões irrestritas sobre todos os recursos e serviços.

- Permissões totais:

   - A conta raiz pode excluir serviços, encerrar contas, alterar configurações críticas e acessar todos os dados.

   - Se comprometida, pode causar perda completa de controle sobre o ambiente.

- Impacto em segurança e conformidade:

   - Um invasor com acesso à conta raiz pode violar dados sensíveis, quebrar requisitos regulatórios e gerar multas.

- Risco financeiro:

   - Pode iniciar ou escalar recursos caros (ex.: instâncias EC2 de alto custo), gerando gastos inesperados.

- Irreversibilidade:

   - Algumas ações só podem ser feitas pela conta raiz (ex.: fechar a conta AWS).

   - Se comprometida, pode ser difícil ou impossível recuperar o ambiente.

### Boas práticas para proteger a conta raiz

- Ativar MFA (Multi-Factor Authentication):  
Adicionar uma camada extra de segurança além da senha.

- Não usar a conta raiz para tarefas diárias:  
Criar usuários IAM com permissões específicas para operações rotineiras.

- Gerenciar credenciais com cuidado:  
Nunca compartilhar senha ou chaves da conta raiz.\
Guardar em local seguro e usar gerenciadores de senhas.

- Monitorar acessos:  
Usar AWS CloudTrail para registrar qualquer atividade da conta raiz.

- Restringir uso:  

   Usar a conta raiz apenas para tarefas críticas, como:

   - Configuração inicial da conta.

   - Alteração de informações de pagamento.

   - Encerramento da conta.

# Princípio de menor privilégio

O Princípio de Menor Privilégio (Least Privilege Principle) é um dos fundamentos da segurança da informação e da governança em ambientes de TI, especialmente na nuvem AWS.

- Definição: Cada usuário, aplicação ou serviço deve ter apenas as permissões estritamente necessárias para executar suas funções, nada além disso.

- Objetivo: Reduzir a superfície de ataque e minimizar os riscos de acessos indevidos ou acidentais.

**Benefícios**

- Segurança reforçada: Limita o impacto de credenciais comprometidas.

- Conformidade regulatória: Atende normas como GDPR, LGPD e HIPAA, que exigem controle de acesso rigoroso.

- Redução de erros humanos: Evita que usuários executem ações críticas por engano.

Boa prática de governança: Facilita auditorias e demonstra controle sobre acessos.











