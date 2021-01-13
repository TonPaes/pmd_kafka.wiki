

## 3.1 - Produtores
São os responsáveis por produzir mensagens(dados) e escreve-las para o _Kafka cluster_ em suas partições, produtores sabem em quais partições escrever, mesmo quando a problemas com algum _broker_ no _cluster_.

Ao configurar um produtor pode se escolher pelo tipo confirmação que ele vai receber após uma escrita no _cluster_, ela pode ser ACK=0, onde o produtor não espera confirmação nenhuma, ACK=1 onde o produtor espera confirmação de pelo menos uma entrega ou ACK=all neste caso ele aguarda a confirmação de todos os brokers em que ele escreveu, cada um desses modos tem níveis de segurança diferente quanto a confirmação de escrita.

## 3.2 - Consumidores
São os responsáveis por ler os dados em um tópico contido em um _Kafka cluster_ que são identificados por nome,essa leitura é realizada em ordem para a mesma partição, mas os consumidores podem ler de diferentes partições ao mesmo tempo, nesse caso não é garantido a ordem entre partições. Consumidores são os "clientes" que passam os dados aos sistemas que necessitam deles.

Consumidores são resilientes e sabem como se recuperar de uma falha de um _broker_.

## 3.3 - Tópicos
Tópicos são fluxos de dados identificados pelos seus nomes, são identificadores em comum das mensagens que dizem que elas pertencem ao mesmo assunto, isso determina vários aspectos de como um _Kafka cluster_ é organizado, como Offsets, Replicação e partições, já que tópicos são sem dúvida um dos principais pontos da arquitetura.

## 3.4 - Partições
Partições são agrupamentos de mensagens dentro dos _brokers_, são como os tópicos são dividido entre os brokers, importantes para garantir que as mensagens estejam distribuídas e organizadas assim como garantir a replicação de tópicos. Eles são organizado por _offsets_, e sempre que são lidos por consumidores são lidos em ordem, e também servem para marcar até onde um consumidor deve ler.

## 3.5 - Replicação de tópicos
Para garantir a resiliência de um _Kafka cluster_,  as partições de um tópico são replicadas  assim garantido que se um _broker_ falhar dados não serão perdidos  e serão servidos aos consumidores, normalmente você ira querer ter 3 réplicas de uma partição, uma delas sendo a líder funcionando normalmente recebendo mensagens de um produtor e sendo lido por um consumidor, já as outras duas são responsáveis por se manterem sincronizadas com o líder, e assumir o papel dele caso ele falhe.

## 3.6 - Brokers
São os responsáveis por conter (servidor) as partições e suas réplicas

## 3.7 - Diagrama
<p align="center">
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Imagens%20-%20Conceitos%20básicos.png">
<b>Figura 1: Diagrama representando os conceitos do Kafka e suas interações</p>
