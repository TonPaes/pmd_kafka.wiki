## Exemplo 1 - Criando um ambiente para um produtor e um consumidor
Neste exemplo vamos mostrar como criar um ambiente com um broker e um consumidor e um produtor para observar alguns conceitos do Kafka

### Iniciando um servidor Kafka e o Zookeper
Com Kafka instalado, vá para o diretório (No nosso caso basta usar o comando `cd kafka_2.12-2.7.0` logo apś instalar o Kafka) e execute o comando:

`bin/zookeeper-server-start.sh config/zookeeper.properties`

Para iniciar o Zookeper. Após inciar o Zooekper, abra outro terminal (Não feche este terminal! Ele vai continuar aberto para conseguir gerenciar os consumidores que vamos criar) e vá novamente para o diretório do Kafka, agora digite este comando:

`bin/kafka-server-start.sh config/server.properties`

Para iniciar um servidor Kafka. Com isso temos um servidor e o Zookeper para gerenciar os tópicos e os consumidores que vamos criar.

### Criando tópicos
Para criar um novo tópico, você deve abrir um outro terminal, e neste terminal vá para o seu diretório onde o Kafka foi instalado e digite o comando:

`bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic teste`

Este comando irá iniciar um script que criará um novo tópico chamado "teste" com uma partição, fator de replicação 1 na porta 2181. Agora para verificar que o tópico foi criado, é possível executar o comando:

`bin/kafka-topics.sh --list --zookeeper localhost:2181`

Para listar todos os tópicos nesta porta. Com isso é possível ver que possuímos somente um tópico neste servidor, chamado "teste".

### Criando e recebendo mensagens
Nesta parte da instalação vamos mostrar como criar produtores e consumidores de mensagens. Utilizando o mesmo terminal do passo anterior, digite o comando:

`bin/kafka-console-producer.sh --broker-list localhost:9092 --topic teste`

Isso irá criar um novo produtor que ira utilizar o tópico teste e está na porta 9092. Depois de criar este novo produtor, todas as mensagens que você digitar nesta janela de terminal serão enviadas para o servidor e armazenadas no tópico teste. Mas mesmo digitando mensagens e as enviando para o tópico, não temos como visualizar (ou consumir) essas mensagens. Para resolvermos isso, basta criar um consumidor. 

Abra outro terminal e vá para o diretório onde o Kafka foi instalado, agora digite o seguinte comando:

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic teste --from-beginning`

Este comando irá criar um consumidor na porta 9092 que consome mensagens do tópico teste. O último argumento do comando fala por onde o consumidor irá começar a consumir as mensagens, neste caso ele começará do início.

Com isso, agora é possível mandar mensagens do produtor e ver elas chegando em tempo real para o consumidor.

## Exemplo 2 - Criando mais brokers
Neste exemplo vamos mostrar como criar mais de um broker para simular uma situação real onde o Kafka seria utilizado. Para seguir este exemplo continue com os terminais do zookeper e do broker abertos, os outros dois terminais (produtor e consumidor) terminais não serão necessários.

### Configurando e iniciando os novos brokers
No repositório do GitHub existem dois arquivos `server-1.properties` e `server-2.properties`, baixe esses arquivos e coloque eles na pasta config no diretório do seu Kafka. Esses arquivos possuem as configurações dos dois novos brokers que vamos criar, as configurações são mínimas como a mudança do ID de cada broker e a mudança no nome do log de cada broker.

Após copiar os arquivos, abra dois novos terminais, vá para o seu diretório do Kafka e inicie os novos brokers com os comandos:

`bin/kafka-server-start.sh config/server-1.properties`

`bin/kafka-server-start.sh config/server-2.properties`

Para iniciar o broker 1 e 2 respectivamente.

### Criando o novo tópico e o replicando para todos os brokers
Agora que temos os três brokers vamos criar um novo tópico, este que será replicado entre os três brokers. Para fazer isso abra mais um terminal e digite o comando:

`bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic meu-topico-replicado`

Que irá criar o novo tópico nos brokers. Perceba que esse comando de criação de tópico, diferente do anterior possui o fator de replicação igual a 3, o que indica que ele será distribuído entre três brokers. Agora que conseguimos criar o tópico, podemos checar os status do seu novo tópico para ver se ele realmente está sendo replicado. Com o comando:

`bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic meu-topico-replicado`

![](https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagem%20-%20Exemplo%202.png)

É possível ver os status deste tópico. De acordo com o atributo 'replicas' é possível verificar que os brokers 0, 1 e 2 estão sendo usados para replicar este tópico. Também é possível verificar que o broker primário deste tópico é o broker 2. 

Também é possível acessar este tópico com produtores e consumidores. Para fazer isso basta usar o comando:

`bin/kafka-console-producer.sh --broker-list localhost:9092 --topic meu-topico-replicado`

Para criar um produtor ou:

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic meu-topico-replicado --from-beginning`

Para criar um consumidor.