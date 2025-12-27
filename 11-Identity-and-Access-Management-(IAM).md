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

### Chaves de acesso

Na AWS, o gerenciamento de credenciais é um ponto crítico de segurança. Ele envolve chaves de acesso, políticas de senha e o uso de serviços como AWS Secrets Manager e AWS Systems Manager Parameter Store para proteger informações sensíveis.

- O que são: Credenciais compostas por um Access Key ID e uma Secret Access Key.

- Uso: Permitem que aplicações ou usuários façam chamadas programáticas à AWS (via CLI, SDKs ou APIs).

- Boas práticas:

   - Não usar chaves de acesso para usuários humanos (preferir login via IAM + MFA).

   - Rotacionar chaves regularmente.

   - Nunca expor chaves em código ou repositórios públicos.

   - Usar IAM Roles em vez de chaves fixas sempre que possível.

**Políticas de senha**

- Definição: Regras que determinam como senhas de usuários IAM devem ser criadas e mantidas.

- Configurações comuns:

   - Comprimento mínimo.

   - Complexidade (maiúsculas, minúsculas, números e caracteres especiais).

   - Expiração periódica.

   - Bloqueio após tentativas de login inválidas.

- Objetivo: Garantir que credenciais de usuários sejam fortes e reduzam risco de ataques de força bruta.

**Armazenamento de credenciais**

- AWS Secrets Manager

   - Serviço para armazenar e gerenciar segredos (senhas, chaves de API, tokens).

   - Permite rotação automática de credenciais (ex.: senhas de banco de dados).

   - Integração com serviços como RDS, Redshift e DocumentDB.

- AWS Systems Manager Parameter Store

   - Armazena valores de configuração e segredos em parâmetros.

   - Suporta criptografia com AWS KMS.

   - Útil para aplicações que precisam recuperar configurações seguras em tempo de execução.

### Métodos de autenticação na AWS

Na AWS, existem diversos métodos de autenticação que ajudam a proteger identidades e acessos, garantindo que apenas usuários ou serviços autorizados possam interagir com os recursos.

- Autenticação Multifator (MFA)

   - Adiciona uma camada extra de segurança além da senha ou chave.

   - Pode ser feita via aplicativo autenticador (TOTP), chave de segurança física (FIDO2/U2F) ou SMS.

   - Recomendado especialmente para a conta raiz e usuários com privilégios administrativos.

- IAM Identity Center (antigo AWS SSO)

   - Permite login único (Single Sign-On) para múltiplas contas AWS e aplicações corporativas.

   - Integra com provedores de identidade externos (ex.: Active Directory, Okta, Azure AD).

   - Usuários acessam um portal centralizado e recebem permissões definidas por permission sets.

- Perfis do IAM entre contas (Cross-Account Roles)

   - Permitem que usuários ou serviços de uma conta assumam permissões temporárias em outra conta.

   - Evitam compartilhamento de credenciais fixas.

   - Exemplo: uma equipe de segurança em uma conta central acessando recursos em contas de produção.

- Chaves de acesso programáticas (Access Keys)

   - Usadas para autenticação via CLI, SDKs ou APIs.

   - Devem ser rotacionadas e nunca expostas em código.

   - Melhor prática: substituir por IAM Roles sempre que possível.

- Federated Access (Acesso Federado)

   - Usuários corporativos autenticam via provedores externos (SAML 2.0, OIDC).

   - Evita criação de múltiplos usuários IAM.

   - Exemplo: login na AWS usando credenciais do Active Directory da empresa.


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

### Tarefas exclusivas do usuário-raiz

Na AWS, existem tarefas críticas que somente o usuário-raiz da conta pode realizar. Essas ações envolvem gerenciamento da própria conta, faturamento e configurações sensíveis que não podem ser delegadas a usuários IAM.

- Gerenciamento da conta:  
Alterar informações da conta (nome, e-mail, senha do usuário-raiz e chaves de acesso).

- Fechamento da conta AWS:  
Apenas o usuário-raiz pode encerrar definitivamente a conta.

- Configurações de cobrança:

   - Ativar acesso do IAM ao Console de Faturamento e Custos.

   - Visualizar faturas fiscais específicas (ex.: AWS Europa).

- Recuperação de permissões:  
Restaurar permissões revogadas acidentalmente para usuários IAM.

- Inscrição em serviços especiais:  
Registrar a conta na AWS GovCloud (US).

- Gestão de suporte e contratos:  
Alterar plano de suporte da AWS.\
Aceitar contratos específicos de serviços.

### Métodos para proteger o usuário-raiz

O usuário-raiz da conta AWS é a identidade mais poderosa e, portanto, precisa de proteção máxima. Existem métodos específicos que ajudam a reduzir riscos e garantir que essa conta não seja comprometida.

- Autenticação Multifator (MFA):

   - Adicionar MFA é a medida mais importante.

   - Pode ser feita via aplicativo autenticador (TOTP), chave física (FIDO2/U2F) ou SMS.

   - Garante que mesmo se a senha for comprometida, o acesso não será possível sem o segundo fator.

- Senha forte e única:

   - Usar senha longa, complexa e exclusiva.

   - Nunca reutilizar senhas de outros serviços.

   - Armazenar em gerenciador de senhas seguro.

- Uso restrito da conta raiz:

   - Utilizar apenas para tarefas críticas (ex.: fechar conta, alterar informações de pagamento).

   - Criar usuários IAM com permissões específicas para tarefas diárias.

- Monitoramento de acessos:

   - Habilitar AWS CloudTrail para registrar qualquer atividade da conta raiz.

   - Configurar alertas no Amazon CloudWatch para detectar uso inesperado.

- Armazenamento seguro de credenciais:

   - Nunca expor ou compartilhar as credenciais da conta raiz.

   - Evitar uso de chaves de acesso para o usuário-raiz (recomendação da AWS).

- Revisão periódica:

   - Conferir se a conta raiz está protegida com MFA.

   - Validar se não há chaves de acesso ativas associadas ao usuário-raiz.

# Princípio de menor privilégio

O Princípio de Menor Privilégio (Least Privilege Principle) é um dos fundamentos da segurança da informação e da governança em ambientes de TI, especialmente na nuvem AWS.

- Definição: Cada usuário, aplicação ou serviço deve ter apenas as permissões estritamente necessárias para executar suas funções, nada além disso.

- Objetivo: Reduzir a superfície de ataque e minimizar os riscos de acessos indevidos ou acidentais.

**Benefícios**

- Segurança reforçada: Limita o impacto de credenciais comprometidas.

- Conformidade regulatória: Atende normas como GDPR, LGPD e HIPAA, que exigem controle de acesso rigoroso.

- Redução de erros humanos: Evita que usuários executem ações críticas por engano.

Boa prática de governança: Facilita auditorias e demonstra controle sobre acessos.

### Definição de grupos, usuários, políticas personalizadas e políticas gerenciadas em conformidade com o princípio de menor privilégio

Na AWS IAM, a definição de grupos, usuários, políticas personalizadas e políticas gerenciadas deve sempre seguir o princípio de menor privilégio, ou seja, conceder apenas as permissões estritamente necessárias para cada identidade ou recurso.

**👥 Usuários**

- Definição: Representam pessoas ou aplicações que precisam acessar a AWS.

- Prática recomendada:

   - Criar um usuário IAM para cada pessoa (nunca compartilhar credenciais).

   - Associar apenas permissões mínimas necessárias.

   - Usar MFA para contas críticas.

**👥 Grupos**

- Definição: Conjunto de usuários com permissões comuns.

- Prática recomendada:

   - Criar grupos por função (ex.: Developers, Admins, Auditors).

   - Atribuir políticas ao grupo em vez de diretamente ao usuário.

   - Facilita governança e auditoria.

**📜 Políticas personalizadas**

- Definição: Criadas pelo cliente em formato JSON para atender necessidades específicas.

- Prática recomendada:

   - Especificar permissões detalhadas (ex.: permitir apenas s3:GetObject em um bucket específico).

   - Aplicar condições (ex.: acesso permitido apenas de um IP corporativo).

   - Revisar periodicamente para evitar permissões excessivas.

**📜 Políticas gerenciadas**

- Definição: Criadas e mantidas pela AWS ou pelo cliente para uso geral.

- Prática recomendada:

   - Usar políticas gerenciadas pela AWS para casos comuns (ex.: AmazonS3ReadOnlyAccess).

   - Combinar com políticas personalizadas para cenários específicos.

   - Evitar aplicar políticas amplas como AdministratorAccess sem necessidade.









