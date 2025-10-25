# Executando Tarefas Automatizadas com Lambda Function e S3

## Descrição
O objetivo deste laboratório é consolidar os conhecimentos em **tarefas automatizadas utilizando AWS Lambda Function e Amazon S3**. Durante o exercício, criei e gerenciei recursos na nuvem por meio de templates em YAML, aplicando os conceitos de automação de infraestrutura com CloudFormation. O projeto permite explorar stacks simples, como instâncias EC2 e buckets S3, até cenários mais completos envolvendo rede, segurança e versionamento. Este desafio incentiva a prática de construção de ambientes em nuvem de forma rápida, escalável e automatizada, consolidando o aprendizado em Infraestrutura como Código (IaC).


---

## Exemplo de Template CloudFormation (`template.yaml`)

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Stack para automação com Lambda Function e S3"

Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "meu-bucket-lambda-${AWS::AccountId}"
      VersioningConfiguration:
        Status: Enabled

  MyLambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: "ProcessS3Objects"
      Handler: "index.handler"
      Runtime: python3.9
      Role: !GetAtt LambdaExecutionRole.Arn
      Code:
        ZipFile: |
          import json
          def handler(event, context):
              print("Evento recebido:", json.dumps(event))
              return {"statusCode": 200, "body": "Processamento concluído"}

  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: "LambdaExecutionRole"
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: "LambdaS3Access"
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                Resource: !Sub "${MyS3Bucket.Arn}/*"
```

## Conceitos Aplicados

Neste desafio foram explorados os conceitos de Infraestrutura como Código (IaC), integração de Lambda Functions com S3, automação de processos de armazenamento e processamento de objetos, versionamento de buckets e gerenciamento de permissões de forma automatizada. Também foram aplicadas boas práticas de documentação e estruturação de templates CloudFormation.

## Como Executei

1 - Fiz login no console da AWS;

2 - Acessei CloudFormation → Create Stack;

3 - Fiz upload do arquivo template.yaml;

4 - Cliquei em Next, preenchi as opções e finalizei com Create Stack;

5 - Após a execução, verifiquei os recursos criados, incluindo o bucket S3 e a função Lambda;

6 - Testei a função Lambda enviando objetos para o bucket e observando os logs de execução;

7 - Para remover todos os recursos, deletei a stack no CloudFormation.

## Insights e Aprendizados
Durante este desafio, foi possível compreender a integração entre Lambda e S3, a importância de configurar roles e permissões corretamente, a automatização de tarefas repetitivas e o valor da Infraestrutura como Código (IaC) para padronizar, replicar e gerenciar ambientes em nuvem.

## Autora 

**Karoline Alves**

Entusiasta em tecnologia, robótica e computação em nuvem.
