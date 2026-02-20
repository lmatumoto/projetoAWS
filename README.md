# projetoAWS
BootCamp - CI&T - Backend com Java & AWS
Redução dos Custos em Farmácias com AWS


# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 20/02/2026
Empresa: Abstergo Industries 
Responsável: Leandro Matumoto

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- AWS RDS (Relational Database Service)
- Gerenciamento centralizado de banco de dados para inventário, fornecedores e rastreabilidade de lotes de medicamentos
- Implementação de um sistema de controle de estoque farmacêutico com replicação automática, backup seguro e conform idade regulatória (ANVISA). Permitir consultas em tempo real sobre disponibilidade de medicamentos,
- validade de lotes e histórico de distribuição para farmácias e hospitais cliente. Beneficios esperados: redução de 40% no tempo de consulta de estoque, eliminação de 95% de erros manuais, conformidade 100% com ANVISA,
-  escalabilidade automática para crescimento de clientes.

Etapa 2: 
- AWS S3 (Simple Storage Service)
- Armazenamento seguro, escalável e com conformidade regulatória para documentação farmacêutica
- Centralizar armazenamento de documentos de conform idade (certificados ANVISA, receitas, lotes), registros de auditoria e backups de dados críticos. Implementar versionamento de documentos com recuperação de desastres
- e integração com sistemas de gerenciamento de qualidade. Criptografia de dados em rep ouso e em trânsito, conformidade LGPD. Beneficios esperados: acesso instantâneo a documentos regulatórios, redução de 80% de tempo
-  em buscas de arquivos, compliance automática com auditorias, eliminação de custos com armazenamento físico.


Etapa 3: 
- AWS Lambda + SNS (Serverless Computing e Simple Notification Service)
- Automação de processos críticos e notificações inteligentes de eventos farmacêuticos
- Criar automações serverless para monitorar lotes próximos do vencimento, alertar sobre níveis baixos de estoque crítico e enviar notificações em tempo real para farmácias clientes. Reduzir custos operacionais eliminando
- servidores sempre ligados. Integração com RDS para processos acionados por eventos. Beneficios esperados: eliminação de 100% de processos manuais de monitoramento, redução de 60% em desperdídios de medicamentos por vencimento
-  não detectado, redução de 70% em custos de infraestrutura, resposta automática em segundos.


## Beneficios Integrados
- Rastreabilidade completa: RDS centraliza dados, S3 armazena históricos, Lambda dispara alertas
- Redução de custos: eliminação de infraestrutura on-premises, pagamento por uso
- Redução de risco: conformidade regulatória automática, detecção de fraudes, prevenção de vencimentos
- Escalabilidade: cresce com a demanda sem investimento em hardware
- Segurança: encriptação, backups automáticos, recuperação de desastres

## Conclusão
A implementação das ferramentas AWS na empresa Abstergo Industries tem como esperado melhorias
significativas em eficiência operacional, conformidade regulatória e redução de custos.
O AWS RDS proporciona um banco de dados robusto e seguro para rastreabilidade de medicamentos, 
o AWS S3 garante armazenamento conformado para documentação regulatória (ANVISA), 
e o Lambda + SNS automatizam processos críticos como monitoramento de vencimentos e
alertas de estoque, eliminando a necessidade de infraestrutura on-premises. 
Essas soluções integradas aumentarão a produtividade da empresa, garantirão conformidade com 
regulamentações farmacêuticas, melhorarão a satisfação de clientes com notificações em tempo real 
e resultarão em economia de custos operacionais. Recomenda-se a continuidade da utilização das ferramentas
implementadas e a exploração de novas tecnologias AWS, como Amazon Lookout for Metrics para análise preditiva de demanda 
e AWS IoT para rastreamento de temperatura em lotes de medicamentos sensíveis.


Assinatura do Responsável pelo Projeto:

Leandro Matumoto
