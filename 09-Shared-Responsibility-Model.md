# Modelo de responsabilidade compartilhada da AWS

O modelo de responsabilidade compartilhada da AWS define como a segurança e a conformidade na nuvem são divididas entre a AWS e o cliente. A AWS é responsável pela segurança da nuvem (infraestrutura física e virtual), enquanto o cliente é responsável pela segurança na nuvem (configuração, dados e aplicações)

**🌐 Como funciona o modelo**

- Responsabilidade da AWS – “Segurança da nuvem”:

   - Proteção da infraestrutura física (data centers, energia, refrigeração).

   - Hardware, software, rede e camada de virtualização.

   - Operação e manutenção dos serviços básicos.

- Responsabilidade do cliente – “Segurança na nuvem”:

   - Configuração do sistema operacional convidado (patches, atualizações).

   - Gerenciamento de identidades e acessos (IAM).

   - Configuração de firewalls, grupos de segurança e criptografia de dados.

   - Proteção e conformidade dos dados e aplicações hospedadas

**🚨 Pontos de atenção**

- O nível de responsabilidade do cliente varia conforme o serviço:

   - Em EC2, o cliente gerencia o sistema operacional e aplicações.

   - Em RDS, a AWS gerencia o banco de dados subjacente, mas o cliente cuida dos dados e acessos.

- É essencial aplicar boas práticas de governança e segurança para evitar falhas de configuração.

# Componentes do Modelo de responsabilidade compartilhada da AWS 

O Modelo de Responsabilidade Compartilhada da AWS divide claramente quais aspectos da segurança e conformidade são responsabilidade da AWS e quais ficam a cargo do cliente. Ele é composto por dois grandes blocos: “Segurança da nuvem” (AWS) e “Segurança na nuvem” (cliente).

**🌐 Componentes principais**

- 🟦 Responsabilidade da AWS – Segurança da nuvem

   A AWS garante a proteção da infraestrutura global que executa todos os serviços de nuvem:

   - Infraestrutura física: data centers, energia, refrigeração, segurança física.

   - Hardware e software básicos: servidores, armazenamento, rede.

   - Camada de virtualização: hypervisores e sistemas que isolam ambientes.

   - Serviços gerenciados: operação e manutenção de serviços como RDS, DynamoDB, S3.

- 🟩 Responsabilidade do Cliente – Segurança na nuvem

   O cliente é responsável por tudo que coloca e configura dentro da nuvem:

   - Sistema operacional convidado: instalação, patches e atualizações.

   - Configuração de rede: grupos de segurança, firewalls, regras de acesso.

   - Gerenciamento de identidade e acesso (IAM): usuários, permissões, autenticação.

   - Dados e aplicações: criptografia, backup, conformidade regulatória.

   - Configuração de serviços: definir políticas de bucket S3, roles de Lambda, etc.







