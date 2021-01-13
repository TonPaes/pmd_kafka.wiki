Nesta sessão vamos mostrar como instalar _Kafka_ versão 2.7.0 localmente em uma máquina Linux passo a passo. [[3]](https://github.com/TonPaes/pmd_kafka/wiki/8---Refer%C3%AAncias)

## 5.1 - Requisitos mínimos
* 4GB RAM.
* Linux.
* JDK 11.
* Acesso a internet.

## 5.2 - Baixando arquivos
Para instalar _Kafka_ corretamente, a máquina em que o programa será instalado deve possuir a versão mais recente do JDK (_java development kit_). Você consegue baixar o JDK no seguinte [link](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Caso a sua máquina já possua uma versão atualizada do JDK, não é necessário baixar o JDK.

Com isso já é possível baixar a última versão do [_Kafka_](https://kafka.apache.org/downloads) e começar a instalação. Para realizar este tutorial, vamos instalar os arquivos binários do _Kafka_, então não se esqueça de verificar se o arquivo que você está baixando é o tipo de arquivo correto.

## 5.3 - Instalando o _Kafka_
Após baixar o _Kafka_, coloque o arquivo compactado onde você desejar que o diretório do _Kafka_ se encontre. Após escolher um local, abra um terminal com o caminho até a pasta escolhida e digite o seguinte comando:

`tar -xzf kafka_2.12-2.7.0.tgz`

Após a execução deste comando, a instalação do _Kafka_ será realizada naquele diretório. Vale lembrar que o arquivo com o nome `kafka_2.12-2.7.0.tgz` é a versão que estamos usando de exemplo para este tutorial, caso a sua versão do _Kafka_ seja diferente, o nome do arquivo também será diferente.
