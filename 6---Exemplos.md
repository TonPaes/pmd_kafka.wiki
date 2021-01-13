## 6.1 Exemplo 1 - Criando um ambiente para um produtor e um consumidor
Neste exemplo vamos mostrar como criar um ambiente com um _broker_ e um consumidor e um produtor para observar alguns conceitos do _Kafka_. Um terminal irá executar o _Zookeper_, outro ira executar o _broker_ e outros dois terminais irão executar o consumidor e o produtor.

### 6.1.1 Iniciando um servidor _Kafka_ e o _Zookeper_
Primeiro vamos iniciar o _Zookeper_ em um terminal. Abra um terminal e vá para o diretório onde o _Kafka_ está instalado, no caso do exemplo da figura 3, temos que o _Kafka_ está instalado no caminho `~/Downloads/kafka_2.12-2.7.0`. Após abrir o diretório, digite o comando `bin/zookeeper-server-start.sh config/zookeeper.properties` (como visto na figura 3), este comando irá executar o _Zookeper_ para gerenciar todos os _brokers_ que criarmos. A figura 4 ilustra como o terminal irá estar após a execução do comando.

<p align="center">
<b>Figura 3
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20terminal%20Zookeper%20comando.png">
</p>

<p align="center">
<b>Figura 4
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20executando%20Zookeper.png">
</p>

Após inciar o _Zooekper_, abra outro terminal (Não feche o terminal em que iniciamos o _Zookeper_! Ele vai continuar aberto para conseguir gerenciar os consumidores que vamos criar) e vá novamente para o diretório do _Kafka_, no diretório digite o comando `bin/kafka-server-start.sh config/server.properties`, como mostrado na figura 5, e aperte enter. Este comando irá iniciar um _broker_ neste terminal com as configurações de servidor especificadas no arquivo server.properties. Este arquivo contém as informações básicas de como esse _broker_ vai operar, como seu ID de processo, porta em que o serviço será alocado, etc. A figura 6 mostra como o terminal ficará após a execução do comando

<p align="center">
<b>Figura 5
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20instru%C3%A7%C3%A3o%20inicio%20broker.png">
</p>

<p align="center">
<b>Figura 6
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20execu%C3%A7%C3%A3o%20broker.png">
</p>


`bin/kafka-server-start.sh config/server.properties`

Para iniciar um _broker_. Com isso temos um _broker_ e o _Zookeper_ para gerenciar os tópicos e os consumidores que vamos criar.

### 6.1.2 Criando tópicos
Para criar um novo tópico, você deve abrir um outro terminal, e neste terminal vá para o seu diretório onde o _Kafka_ foi instalado e digite o comando:

`bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic teste`

Este comando irá iniciar um _script_ que criará um novo tópico chamado "teste" com uma partição, fator de replicação 1 na porta 2181. Agora para verificar que o tópico foi criado, é possível executar o comando:

`bin/kafka-topics.sh --list --zookeeper localhost:2181`

Para listar todos os tópicos. Com isso é possível ver que possuímos somente um tópico neste _broker_, chamado "teste".

### 6.1.3 Criando e recebendo mensagens
Nesta parte da instalação vamos mostrar como criar produtores e consumidores de mensagens. Utilizando o mesmo terminal do passo anterior, digite o comando:

`bin/kafka-console-producer.sh --broker-list localhost:9092 --topic teste`

Isso irá criar um novo produtor que irá utilizar o tópico teste e está na porta 9092. Depois de criar este novo produtor, todas as mensagens que você digitar nesta janela de terminal serão enviadas para o servidor e armazenadas no tópico teste. Mas mesmo digitando mensagens e as enviando para o tópico, não temos como visualizar (ou consumir) essas mensagens. Para resolvermos isso, basta criar um consumidor. 

Abra outro terminal e vá para o diretório onde o _Kafka_ foi instalado, agora digite o seguinte comando:

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic teste --from-beginning`

Este comando irá criar um consumidor na porta 9092 que consome mensagens do tópico "teste". O último argumento do comando fala por onde o consumidor irá começar a consumir as mensagens, neste caso ele começará do início.

Com isso, agora é possível mandar mensagens do produtor e ver elas chegando em tempo real para o consumidor.

## 6.2 Exemplo 2 - Criando mais brokers
Neste exemplo vamos mostrar como criar mais de um broker para simular uma situação real onde o _Kafka_ seria utilizado. Para seguir este exemplo continue com os terminais do _Zookeper_ e do _broker_ abertos, os outros dois terminais (produtor e consumidor) terminais não serão necessários.

### 6.2.1 Configurando e iniciando os novos _brokers_
No repositório do GitHub existem dois arquivos `_server-1.properties_` e `_server-2.properties_`, baixe esses arquivos e coloque eles na pasta '_config_' no diretório do seu _Kafka_. Esses arquivos possuem as configurações dos dois novos brokers que vamos criar, as configurações são mínimas como a mudança do ID de cada broker e a mudança no nome do log de cada broker.

Após copiar os arquivos, abra dois novos terminais, vá para o seu diretório do _Kafka_ e inicie os novos _brokers_ com os comandos:

`bin/kafka-server-start.sh config/server-1.properties`

`bin/kafka-server-start.sh config/server-2.properties`

Para iniciar o _broker_ 1 e 2 respectivamente.

### 6.2.2 Criando o novo tópico e o replicando para todos os _brokers_
Agora que temos os três _brokers_ vamos criar um novo tópico, este que será replicado entre os três _brokers_. Para fazer isso abra mais um terminal e digite o comando:

`bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic meu-topico-replicado`

Que irá criar o novo tópico nos _brokers_. Perceba que esse comando de criação de tópico, diferente do anterior possui o fator de replicação igual a 3, o que indica que ele será distribuído entre três _brokers_. Agora que conseguimos criar o tópico, podemos checar os status do seu novo tópico para ver se ele realmente está sendo replicado. Com o comando:

`bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic meu-topico-replicado`

<p align="center">
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagem%20-%20Exemplo%202.png">
<b>Figura 1.1: ola que bonito meu
</p>

É possível ver os _status_ deste tópico. De acordo com o atributo '_replicas_' é possível verificar que os _brokers_ 0, 1 e 2 estão sendo usados para replicar este tópico. Também é possível verificar que o _broker_ primário deste tópico é o broker 2. 

Também é possível acessar este tópico com produtores e consumidores. Para fazer isso basta usar o comando:

`bin/kafka-console-producer.sh --broker-list localhost:9092 --topic meu-topico-replicado`

Para criar um produtor ou:

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic meu-topico-replicado --from-beginning`

Para criar um consumidor.