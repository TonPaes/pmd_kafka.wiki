Bem vindo ao tutorial para Kafka dos alunos de PMD

Estrutura Básica:
- Introdução
  - Nesta parte do tutorial, vamos explicar quem somos, qual que é o objetivo desse tutorial e o que é Kafka

- Vantagens do Kafka
  - Falaremos das vantagens de se utilizar o Kafka:
    - Monitorar requisições e registrar eventos, e  métricas para serem usadas em análises a fim de produzir insights sobre o produto.
    - Oferece todas as vantagens ditas acima, sem impactar na performance ao mesmo tempo que a implementação é fácil e oferece alta customização.
  - Alguns casos de uso:
    - Uber, Twitter, Linkedin, PicPay, Nubank, PagSeguro.


- Conceitos básicos
  - Nesta parte do tutorial vamos explicar os conceitos básicos por trás do Kafka
    - Produtores e Consumidores
      - Como os processos de Read e Write funcionam no Kafka
    - Tópicos
      - Como o Kafka garante o seu grande processamento e fluxo de dados
    - Brokers e Clusters
      - Como o Kafka replica informações pelos brokers e gerencia o fluxo dos consumidores/produtores


- ZooKeeper
  - Falaremos um pouco sobre o ZooKeeper
    - Sistema de propósito geral de coordenação de processos distribuídos
  - Responsabilidades
    - Eleição de controlador
    - Configuração de Tópicos
    - Gerenciamento de brokers de clusters


- Workflow
  - Manutenção de Tópicos
  - Monitoramento no Kafka
  - Auditoria no Kafka


- Instalação
  - Nesta seção iremos ensinar como instalar o Kafka no Linux passo a passo

- Testes e Exemplos
  - Aqui iremos falar como aplicar os conceitos básicos ensinados através de exemplos que irão ser executados passo a passo
  - Como utilizar o Kafka com linguagens de programação(ex. Python, java, etc)
  - Exemplos mais complexos utilizando producers do Twitter


- Referências
  - Artigo do Medium explicando alguns conceitos básicos do Kafka:
    - https://medium.com/@gabrielqueiroz/o-que-é-esse-tal-de-apache-kafka-a8f447cac028
  - Documentação oficial do Kafka:
    - https://kafka.apache.org/documentation/#gettingStarted@
  - Curso do Linkedin:
    - https://www.linkedin.com/learning/kafka-essential-training/etl-is-dead-long-live-streams?autoplay=true&trk=learning-course_table-of-contents_video&upsellOrderOrigin=default_guest_learning
  - Livro online explicando conceitos do funcionamento do Kafka:
    - https://jaceklaskowski.gitbooks.io/apache-kafka/content/