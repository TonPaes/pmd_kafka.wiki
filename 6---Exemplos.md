Nesta seção vamos mostrar dois exemplos que irão aplicar os conceitos básicos do _Kafka_, mais detalhe de cada exemplo pode ser visto em suas respectivas seções. [[3]](https://github.com/TonPaes/pmd_kafka/wiki/8---Refer%C3%AAncias)

## 6.1 - Exemplo 1 - Criando um ambiente para um produtor e um consumidor
Neste exemplo vamos mostrar como criar um ambiente com um _broker_ e um consumidor e um produtor para observar alguns conceitos do _Kafka_. Um terminal irá executar o _Zookeper_, outro ira executar o _broker_ e outros dois terminais irão executar o consumidor e o produtor. Os terminais abertos para o _broker_ e para o _Zookeper_ não serão fechados após o termino do exemplo 1, pois eles serão usados no próximo exemplo.

### 6.1.1 - Iniciando um servidor _Kafka_ e o _Zookeper_
Neste passo do exemplo vamos iniciar o _Zookeper_ e um _broker_ em terminais diferentes.

Primeiro vamos iniciar o _Zookeper_ em um terminal. Abra um terminal e vá para o diretório onde o _Kafka_ está instalado, no caso do exemplo da figura 3, temos que o _Kafka_ está instalado no caminho `~/Downloads/kafka_2.12-2.7.0`. Após abrir o diretório, digite o comando `bin/zookeeper-server-start.sh config/zookeeper.properties`, que pode ser visto na figura 3. Este comando irá executar um script, este que vai iniciar o _Zookeper_ para gerenciar todos os _brokers_ que criarmos. A figura 4 ilustra como o terminal irá estar após a execução do comando.

<p align="center">
<b>Figura 3: Comando para iniciar o Zookeper.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20terminal%20Zookeper%20comando.png">
</p>

<p align="center">
<b>Figura 4: Terminal após a execução do script para iniciar o Zookeper.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20executando%20Zookeper.png">
</p>

Após inciar o _Zooekper_, abra outro terminal (Não feche o terminal em que iniciamos o _Zookeper_! Ele vai continuar aberto para conseguir gerenciar os consumidores que vamos criar) e vá novamente para o diretório do _Kafka_, no diretório digite o comando `bin/kafka-server-start.sh config/server.properties`, como mostrado na figura 5, e aperte enter. Este comando irá executar um script que vai iniciar um _broker_ neste terminal com as configurações de servidor especificadas no arquivo server.properties. Este arquivo contém as informações básicas de como esse _broker_ vai operar, como seu ID de processo, porta em que o serviço será alocado, etc. A figura 6 mostra como o terminal ficará após a execução do comando.

<p align="center">
<b>Figura 5: Comando para iniciar o broker.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20instru%C3%A7%C3%A3o%20inicio%20broker.png">
</p>

<p align="center">
<b>Figura 6: Terminal após a execução do script para iniciar um broker.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20execu%C3%A7%C3%A3o%20broker.png">
</p>

Com isso, temos um _broker_ e o _Zookeper_ para gerenciar os tópicos e os consumidores que vamos criar. Não feche os dois terminais criados nesse passo do exemplo 1, eles serão usados para o próximo passo e no exemplo 2.

### 6.1.2 - Criando tópicos
Neste passo do exemplo 1, vamos criar um tópico para o _broker_ que iniciamos no passo anterior.

Crie outro terminal, não se esqueça de manter os outros dois terminais abertos. Neste terminal vamos criar o tópico em que vamos receber mensagens do produtor e enviar mensagens para o consumidor. Para criar o tópico basta executar o comando: `bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic teste`. Este comando irá criar um novo tópico com o nome de "teste" com uma partição, fator de replicação 1 na porta 2181. A execução do comando pode ser vista a partir da figura 7.

<p align="center">
<b>Figura 7: Criação de um novo tópico.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exeplo%20-%20cria%C3%A7%C3%A3o%20do%20t%C3%B3pico%20teste.png">
</p>

Agora para verificar se realmente esse tópico foi criado, é possível executar o comando: `bin/kafka-topics.sh --list --zookeeper localhost:2181`. O comando lista todos os tópicos criados e observando a figura 8, podemos verificar que existe o tópico "teste" que foi criado com a instrução anterior.

<p align="center">
<b>Figura 8: Verificação dos tópicos criados.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20comando%20verificar%20t%C3%B3picos.png">
</p>

### 6.1.3 - Criando e recebendo mensagens
Neste passo do exemplo vamos mostrar como criar produtores e consumidores de mensagens. Para esse passo da instrução vamos continuar utilizado os terminais que criamos nos passos anteriores.

Agora vamos criar um produtor para o tópico "teste". Utilizando o mesmo terminal que usamos no passo anterior, digite o comando `bin/kafka-console-producer.sh --broker-list localhost:9092 --topic teste`. Este comando irá criar um produtor que enviará mensages para o tópico "teste" e está no IP "localhost" e na porta 9092. É possível já mandar algumas mensagens de teste que irão aparecer no consumidor. A figura 9 mostra a execução do comando assim como o envio de algumas mensagens de teste.

<p align="center">
<b>Figura 9: Criação do produtor e envio de mensagens.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20cria%C3%A7%C3%A3o%20do%20produtor.png">
</p>

Vamos criar um consumidor para verificar as mensagens enviadas, assim como enviar mais mensagens em tempo real no produtor e ver elas pelo consumidor. Abra outro terminal e figite o comando: `bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic teste --from-beginning`. Este comando irá criar um novo consumidor no IP localhost e na porta 9092 que irá consumir as mensagens do tópico "teste" desde o começo do seu tópico. Pela figura 10, podemos verificar a execução do comando assim como o consumidor exibindo todas as mensagens enviadas pelo produtor. É possível escrever mais mensagens do produtor e verificar que elas são exibidas (ou consumidas) pelo consumidor em tempo real.

<p align="center">
<b>Figura 10: Criação de um consumidor e o consumo de mensagens.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20cria%C3%A7%C3%A3o%20de%20um%20consumidor.png">
</p>

Com isso, é possível fechar os terminais do consumidor e do produtor, mas não feche os terminais do _broker_ e do _Zookeper_, pois vamos utilizar eles a seguir no exemplo 2.

## 6.2 - Exemplo 2 - Criando mais brokers
Neste exemplo vamos mostrar como criar mais de um broker para simular uma situação real onde o _Kafka_ seria utilizado. Para seguir este exemplo continue com os terminais do _Zookeper_ e do _broker_ abertos, os outros dois terminais (produtor e consumidor) não serão necessários.

### 6.2.1 - Configurando e iniciando os novos _brokers_
No repositório do GitHub existem dois arquivos `_server-1.properties_` e `_server-2.properties_`, baixe esses arquivos e coloque eles na pasta '_config_' no diretório do seu _Kafka_. Esses arquivos possuem as configurações dos dois novos brokers que vamos criar, as configurações são mínimas como a mudança do ID de cada broker e a mudança no nome do log de cada broker.

Após copiar os arquivos, abra dois novos terminais, vá para o seu diretório do _Kafka_ e inicie os novos _brokers_ com os comandos: `bin/kafka-server-start.sh config/server-1.properties` para o _broker_ 1 e: `bin/kafka-server-start.sh config/server-2.properties` para o _broker_ 2. A figura 11 e 12 mostram o terminal após a criação com sucesso dos dois novos _brokers_ respectivamente.

<p align="center">
<b>Figura 11: Terminal após a execução do script para iniciar do broker 1.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20instru%C3%A7%C3%A3o%20inicio%20brooker%201.png">
</p>

<p align="center">
<b>Figura 12: Terminal após a execução do script para iniciar do broker 2.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20instru%C3%A7%C3%A3o%20inicio%20brooker%202.png">
</p>

### 6.2.2 - Criando o novo tópico e o replicando para todos os _brokers_
Agora que temos os três _brokers_ vamos criar um novo tópico, este que será replicado entre os três _brokers_. Para fazer isso abra mais um terminal e digite o comando: `bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic meu-topico-replicado`. Este comando irá criar o novo tópico nos _brokers_. É possível ver, a partir da figura 13, que esse comando de criação de tópico, diferente do anterior, possui o fator de replicação igual a 3, o que indica que ele será distribuído entre três _brokers_. 

<p align="center">
<b>Figura 13: Execução do comando de criação de tópico.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplo%20-%20cria%C3%A7%C3%A3o%20t%C3%B3pico%203%20brokers.png">
</p>

Agora que conseguimos criar o tópico, podemos checar os status deste novo tópico, para confirmar se ele realmente está sendo replicado entre os três _brokers_. No mesmo terminal, digite o comando: `bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic meu-topico-replicado`. Este comando irá mostrar quais são as configurações deste tópico. A partir da imagem 14, podemos ver que de acordo com o atributo '_replicas_' os _brokers_ 0, 1 e 2 estão sendo usados para replicar este tópico. Também é possível verificar que o _broker_ primário deste tópico é o broker 2.

<p align="center">
<b>Figura 14: Execução do comando de inspeção do tópico.
<br><br>
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Exemplos%20-%20inspe%C3%A7%C3%A3o%20de%20um%20t%C3%B3pico.png">
</p>

Também é possível acessar este tópico com produtores e consumidores. Para fazer isso basta usar o comando: `bin/kafka-console-producer.sh --broker-list localhost:9092 --topic meu-topico-replicado` para criar um produtor, ou o comando: `bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic meu-topico-replicado --from-beginning` para criar um consumidor deste tópico. Essas instruções são idênticas as instruções utilizadas no exemplo 1, somento com o campo `--topic` substituído pelo nome do tópico criado.