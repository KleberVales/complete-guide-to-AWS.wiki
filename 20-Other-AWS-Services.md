# Serviços de integração de aplicações

Na AWS, os serviços Amazon EventBridge, Amazon SNS e Amazon SQS são fundamentais para integração de aplicações e construção de arquiteturas desacopladas, escaláveis e orientadas a eventos. Cada um tem um papel específico no fluxo de mensagens e eventos.

- Amazon EventBridge

   - Serviço de event bus que conecta aplicações usando eventos.

   - Permite integrar serviços da AWS, aplicações SaaS e sistemas internos.

   - Uso adequado: arquiteturas orientadas a eventos, automação de workflows, disparo de funções Lambda com base em eventos.

- Amazon Simple Notification Service (SNS)

   - Serviço de pub/sub (publicar e assinar).

   - Permite enviar mensagens para múltiplos assinantes (e-mails, SMS, Lambda, SQS).

   - Uso adequado: notificações em tempo real, broadcast de mensagens para vários destinos.

- Amazon Simple Queue Service (SQS)

   - Serviço de fila de mensagens.

   - Garante entrega confiável e desacoplamento entre produtores e consumidores.

   - Suporta filas padrão (alta taxa de transferência) e filas FIFO (ordem garantida).

   - Uso adequado: processamento assíncrono, desacoplamento de microsserviços, balanceamento de carga.

📊 Comparação prática

Serviço | Modelo | Uso adequado
-- | -- | --
EventBridge | Event bus | Integração orientada a eventos entre serviços
SNS | Pub/Sub | Notificações em tempo real para múltiplos destinos
SQS | Fila de mensagens | Processamento assíncrono e desacoplamento de sistemas

🚨 Pontos de atenção

- EventBridge é ideal para arquiteturas modernas baseadas em eventos.

- SNS é ótimo para broadcast de mensagens.

- SQS garante confiabilidade e desacoplamento no processamento.

- Muitas vezes, eles são usados juntos: por exemplo, SNS publica mensagens → SQS recebe para processamento → EventBridge dispara eventos para automação.







# Serviços de aplicações empresariais do Amazon Connect e do Amazon Simple Email Service (Amazon SES) 

# Serviços de capacitação de clientes (por exemplo, AWS Support) 

# Serviços e recursos de ferramentas do desenvolvedor (por exemplo, AWS CodeBuild, AWS CodePipeline e AWS X-Ray) 

# Serviços de computação para usuários finais do Amazon AppStream 2.0, do Amazon WorkSpaces e do Amazon WorkSpaces Secure Browser

# Serviços de frontend para web e dispositivos móveis do AWS Amplify e AWS AppSync

# Serviços de IoT (por exemplo, AWS IoT Core) 


