# Automatizando Tarefas com AWS Lambda e Amazon S3

## Sobre o projeto

Este repositório foi criado para documentar minha prática no desafio da DIO sobre automação de tarefas com Amazon S3 e AWS Lambda.

Durante o laboratório, criei um bucket no S3, uma função Lambda e configurei um gatilho para que a função fosse executada automaticamente sempre que um novo arquivo fosse enviado para o bucket.

A ideia principal foi entender como um serviço da AWS pode iniciar outro serviço sem precisar executar nada manualmente.

## Serviços utilizados

- Amazon S3
- AWS Lambda
- Amazon CloudWatch
- IAM

## Criando o bucket no S3

O primeiro passo foi criar um bucket chamado:

```text
dio-lambda-s3-lab-erick
```

Usei esse bucket para fazer o upload de um arquivo e iniciar a automação.

![Bucket criado no S3](images/01-bucket-s3.jpg)

## Criando a função Lambda

Depois, criei uma função Lambda chamada:

```text
ProcessarArquivo
```

A função possui um código simples que registra uma mensagem quando é executada.

Nesse laboratório, o objetivo não era criar um processamento complexo. O mais importante foi entender como o Lambda pode ser chamado automaticamente por outro serviço da AWS.

Também configurei o bucket S3 como gatilho da função. Assim, sempre que um arquivo fosse enviado para o bucket, a Lambda seria executada.

![Função Lambda com gatilho do S3](images/02-lambda-gatilho.jpg)

## Testando a automação

Para testar o funcionamento, enviei uma captura de tela para o bucket.

Assim que o arquivo foi adicionado, o S3 gerou um evento e chamou a função Lambda automaticamente.

Essa parte foi interessante porque deu para perceber melhor a ideia de automação dentro da AWS: uma ação simples, como fazer upload de um arquivo, pode iniciar outro processo sem intervenção manual.

![Arquivo enviado para o bucket](images/03-upload-s3.jpg)

## Verificando no CloudWatch

Depois do upload, acessei o CloudWatch para conferir se a função realmente tinha sido executada.

Nos logs apareceu a mensagem:

```text
Arquivo recebido no S3
```

Isso confirmou que o gatilho funcionou e que a Lambda foi executada corretamente.

![Log da execução no CloudWatch](images/04-cloudwatch-logs.jpg)

## Fluxo da automação

```text
Upload do arquivo
        ↓
Amazon S3
        ↓
Gatilho
        ↓
AWS Lambda
        ↓
CloudWatch Logs
```

## O que aprendi

Antes desse laboratório, eu entendia o S3 principalmente como um serviço para armazenar arquivos.

Com a prática, consegui entender que um evento dentro do bucket também pode iniciar outras tarefas automaticamente.

Nesse exemplo, a Lambda apenas registrou uma mensagem. Em um projeto real, ela poderia ser utilizada para:

- Redimensionar imagens;
- Validar arquivos enviados;
- Registrar dados no DynamoDB;
- Enviar notificações;
- Mover arquivos para outro local.

Também entendi melhor a função do CloudWatch, que permite visualizar os logs e verificar se a Lambda foi executada corretamente ou se aconteceu algum erro.

Outro ponto importante foi perceber como o IAM está presente nesse processo, já que a função precisa ter permissões corretas para executar e registrar logs.

## Conclusão

Esse laboratório foi simples, mas me ajudou bastante a entender como diferentes serviços da AWS podem trabalhar juntos.

O principal aprendizado foi perceber que o envio de um arquivo para o S3 pode iniciar automaticamente uma função Lambda, sem a necessidade de executar o código manualmente ou manter um servidor ligado.

Essa prática também reforçou a importância de testar o fluxo completo e conferir os logs no CloudWatch para ter certeza de que a automação realmente funcionou.