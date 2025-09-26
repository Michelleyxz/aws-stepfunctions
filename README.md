# aws-stepfunctions
Este projeto tem como objetivo demonstrar a criação de um workflow automatizado com AWS Step Functions integrado a funções AWS Lambda, mostrando como orquestrar etapas de validação, processamento e finalização de forma escalável e confiável.

 Projeto AWS Step Functions + Lambda

 Descrição
Este projeto demonstra como criar um **workflow automatizado com AWS Step Functions** integrado a funções **AWS Lambda**, permitindo orquestrar processos de validação, processamento e finalização de forma escalável, confiável e monitorada.

Benefícios

Escalabilidade automática: Lambda ajusta a capacidade conforme a demanda.
Custo eficiente: paga-se apenas pelo tempo de execução e quantidade de invocações.
Automação completa: Step Functions organiza várias funções Lambda sem necessidade de intervenção manual.
Tratamento de erros e reexecuções automáticas: aumenta a confiabilidade do sistema.
Monitoramento e logs integrados: CloudWatch registra todas as execuções e erros.
Integração com serviços AWS: S3, DynamoDB, SNS, SQS e outros.


 Estrutura do Workflow

1. Validação – Lambda recebe e valida os dados de entrada.
2. Processamento – Lambda realiza o processamento principal.
3. Finalização – Lambda salva os resultados ou envia notificações.

  "Comment": "Workflow de exemplo com Lambda",
  "StartAt": "Validacao",
