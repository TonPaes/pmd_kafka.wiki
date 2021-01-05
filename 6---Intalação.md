# Instalando Kafka no sou computador
Nesta sessão vamos mostrar como instalar Kafka localmente em uma máquina Linux passo a passo. Ao final desta sessão você vai conseguir criar um servidor do Kafka, um tópico, um consumidor e um produtor, podendo assim mandar mensagens no produtor via terminal e observar as mensagens aparecendo no terminal do consumidor.

## Baixando arquivos
Para instalar Kafka corretamente, a máquina em que o programa será instalado deve possuir a versão mais recente do JDK (java development kit). Você consegue baixar o JDK no seguinte [link](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Caso a sua máquina já possua uma versão atualizada do JDK, não é necessário baixar o JDK.

Com isso já é possível baixar a última versão do [Kafka](https://kafka.apache.org/downloads) e começar a instalação. Para realizar este tutorial, vamos instalar os arquivos binários do Kafka, não se esqueça de verificar se o arquivo que você está baixando é o tipo de arquivo correto.

## Instalando Kafka
Após baixar o Kafka, coloque o arquivo compactado onde você desejar que o diretório do Kafke se encontre. Após escolher um local, abra um terminal com o caminho até a pasta escolhida e digite o seguinte comando:

`tar -xzf kafka_2.12-2.7.0.tgz`

Após a execução deste comando, a instalação do Kafka será realizada naquele diretório. Vale lembrar que o arquivo com o nome `kafka_2.12-2.7.0.tgz` é a versão que estamos usando de exemplo para este tutorial, Caso a sua versão do Kafka seja diferente, o nome do arquivo também será diferente.

