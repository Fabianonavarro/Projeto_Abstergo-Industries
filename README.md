🚀 Projeto AWS  Abstergo Industries

## 📝 Sobre o Projeto

Este  documenta a implementação de serviços AWS na **Abstergo Industries**, conduzida por **Fabiano de Navarro**.  
O foco principal do projeto inclui:

- Redução de custos imediata  
- Automação de processos internos  
- Monitoramento proativo de recursos críticos  
- Documentação visual clara desenvolvida em **Figma**

A solução integra exemplos práticos envolvendo **AWS S3**, **Lambda**, **CloudWatch**, além de scripts, planilhas de custos e templates visuais.


## 🛠 Tecnologias Utilizadas

- **Amazon S3**  Armazenamento seguro e escalável  
- **AWS Lambda**  Funções serverless para automação  
- **Amazon CloudWatch**  Logs, métricas e alertas em tempo real  
- **Python**  Scripts e automações  
- **AWS CLI**  Gerenciamento e automação de recursos  
- **Figma**  Documentação visual e dashboards  
- **GitHub Actions**  Automação e integração contínua  


## 📌 Etapas do Projeto


### ** Etapa 1: Amazon S3**

**Foco:** Armazenamento escalável de objetos e dados  
**Caso de uso:** Migrar backups e arquivos estáticos para o S3  

**Benefícios:**  
- Redução de custos com servidores físicos  
- Acesso remoto seguro  
- Alta durabilidade e escalabilidade automática  

**Exemplo de criação de bucket e upload:**

aws s3 mb s3://abstergo-backups
aws s3 cp ./backup/ s3://abstergo-backups/ --recursive


### ** Etapa 2: AWS Lambda**
Foco: Execução de funções serverless sem necessidade de servidores
Caso de uso: Automação de relatórios diários e limpeza de logs

Benefícios:

Redução de custos com servidores ociosos

Agilidade e automação

Manutenção simplificada

Função Lambda em Python (exemplo):

python
Copiar código
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    bucket = 'abstergo-backups'
    response = s3.list_objects_v2(Bucket=bucket)

    print("Arquivos no bucket:", [obj['Key'] for obj in response.get('Contents', [])])
    return {"status": "Executado com sucesso"}
📡 Etapa 3: Amazon CloudWatch
Foco: Monitoramento em tempo real
Caso de uso: Monitorar EC2 e Lambda para identificar falhas ou picos
Benefícios:

Maior visibilidade dos recursos

Prevenção de downtime

Redução de gastos via otimização de uso

Exemplo de alarme via AWS CLI:

aws cloudwatch put-metric-alarm \
    --alarm-name "High-CPU-EC2" \
    --metric-name CPUUtilization \
    --namespace AWS/EC2 \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --evaluation-periods 2 \
    --alarm-actions arn:aws:sns:REGION:ACCOUNT_ID:NotifyMe

📂 Estrutura do Repositório
/Projeto-AWS-Abstergo
│
├── README.md
├── scripts/
│   ├── lambda_example.py
│   └── s3_backup.sh
├── planilhas/
│   └── custos_aws.xlsx
├── figma/
│   ├── template_documentacao.fig
│   ├── preview_template.png
│   └── preview_dashboard.gif
└── LICENSE

🎨 Documentação Visual (Figma)

Este projeto conta com modelos visuais completos de:

Fluxogramas

Dashboards

Layouts de documentação

🔗 Link da Documentação Visual: (adicionar aqui)

🚀 Próximos Passos

Explorar AWS DynamoDB para armazenamento NoSQL

Implementar AWS CloudFormation (IaC)

Automatizar fluxos com AWS Step Functions

Atualizar documentação visual no Figma para novos processos

📈 Conclusão

A implementação dos serviços AWS resultou em:

Redução imediata de custos

Automação eficiente

Monitoramento proativo dos recursos

Documentação clara e objetiva

A solução reforça a eficiência operacional, economia e controle sobre a infraestrutura.

📂 Anexos
Manual de uso do Amazon S3

Exemplos de funções AWS Lambda

Dashboards e relatórios CloudWatch

🧠 Citação Inspiradora
“A inovação distingue um líder de um seguidor.”
— Steve Jobs

Sobre o Autor

Fabiano de Navarro
Entusiasta de tecnologia, Python, automação e boas práticas de desenvolvimento.

🔗 DIO: https://dio.me/users/nav_info_suporte
🔗 LinkedIn: https://linkedin.com/in/fabiano-de-navarro

