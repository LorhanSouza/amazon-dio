# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 20/01/2026
Empresa: Abstergo Industries 
Responsável: Lorhan de Souza

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Lorhan de Souza. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Elastic Compute Cloud (EC2)
- Recursos computacionais em nuvem.
- A indústria farmacêutica possui processos internos que precisam ser executados em uma instância computacional. O EC2 abarcaria os backends e frontends das aplicações internas e externas da empresa.

Etapa 2: 
- Amazon Aurora
- Abarcar banco de dados relacionais com o preço 1/10 de outros vendors, replicação multi-regional, até 15 réplicas de leitura disponíveis e backup contínuo S3.
- Armazenamento das informações de processos internos da empresa, organização interna de colaboradores, dos medicamentos e/ou produtos da indústria, situações de logística, notas fiscais e entre outros.

Etapa 3: 
- Elastic Container Service (ECS)
- Serviço de Execução de containers na AWS provendo uma infraestrutura de cluster.
- Subir as aplicações internas e externas da empresa no EC2 de forma conteinerizada com um cluster utilizando o Docker Swarm para gerar um balanceamento de carga.



## Conclusão
A implementação de ferramentas na empresa *Abstergo Industries tem como esperado maior rapidez e simplicidade ao consultar dados na nuvem da AWS por um custo abaixo das demais opções e garantir o funcionamento e disponibilidade dos sistemas e aplicações internas e externas, de forma padronizada, através de instâncias de EC2*, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

Amazon EC2 - https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/concepts.html

Amazon Aurora - https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html

Amazon Elastic Container Service - https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html

Assinatura do Responsável pelo Projeto:

Lorhan de Souza