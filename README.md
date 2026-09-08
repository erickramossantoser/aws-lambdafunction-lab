<div align="center">

# Automação com AWS Lambda e Amazon S3

Laboratório serverless orientado a eventos, desenvolvido durante o bootcamp **GFT — Fundamentos de Cloud com AWS**, da DIO.

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)

</div>

## Objetivo

Criar um fluxo em que o envio de um arquivo para um bucket Amazon S3 aciona automaticamente uma função AWS Lambda. A execução é registrada no Amazon CloudWatch, permitindo validar o funcionamento da automação.

## Arquitetura

~~~mermaid
flowchart LR
    A[Upload de arquivo] --> B[Amazon S3]
    B -->|Evento| C[AWS Lambda]
    C --> D[CloudWatch Logs]
~~~

## Serviços utilizados

| Serviço | Responsabilidade |
|---|---|
| Amazon S3 | Armazenar o arquivo e gerar o evento de upload |
| AWS Lambda | Executar o processamento sem servidor |
| Amazon CloudWatch | Registrar e consultar os logs da execução |
| AWS IAM | Controlar as permissões necessárias |

## Fluxo da automação

1. Um arquivo é enviado ao bucket S3.
2. O evento de criação do objeto aciona o gatilho configurado.
3. A função Lambda é executada automaticamente.
4. A mensagem da execução é registrada no CloudWatch Logs.
5. Os logs confirmam que a integração funcionou corretamente.

## Evidências

### Bucket criado no Amazon S3

![Bucket S3](images/01-bucket-s3.jpg)

### Função Lambda e gatilho do S3

![Lambda e gatilho](images/02-lambda-gatilho.jpg)

### Upload utilizado no teste

![Upload no S3](images/03-upload-s3.jpg)

### Execução registrada no CloudWatch

![CloudWatch Logs](images/04-cloudwatch-logs.jpg)

## Aprendizados

- Integração orientada a eventos entre serviços AWS
- Execução serverless sem gerenciamento de servidores
- Uso do CloudWatch para observabilidade e validação
- Importância das permissões do IAM
- Possibilidades de automação para validação, processamento e organização de arquivos

## Possíveis evoluções

- Redimensionar imagens automaticamente
- Validar o formato dos arquivos recebidos
- Registrar metadados em um banco de dados
- Enviar notificações após o processamento
- Criar a infraestrutura por meio de código
