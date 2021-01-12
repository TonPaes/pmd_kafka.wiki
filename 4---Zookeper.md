
<p align="center">
<img src="https://github.com/TonPaes/pmd_kafka/blob/main/Imagens/Desenho%20sem%20t%C3%ADtulo.png">
<b>Figura 2: Diagrama representando os conceitos do Zookeper e suas interações</p>

O _Zookeeper_ permite que processos distribuídos se coordenem entre-si através de um _name space_ de registros no _Zookeeper_ que são chamados de _znodes_, muito parecidos com um sistema de arquivos. Mas diferente de sistemas de arquivos o _Zookeeper_ tem proporciona um cliente com um vazão alta,  alta disponibilidade e acesso gerenciado. O aspecto de performance permite que o _Zookeeper_ seja usado em sistemas distribuídos de larga escala, a alta disponibilidade previne que ele seja um ponto de falha em um grande sistema, e o acesso gerenciado através dos _znodes_  permite sincronização.[[4]](https://github.com/TonPaes/pmd_kafka/wiki/8---Referências)

O _Zookeeper_ serve como ferramenta para o _Apache Kafka_ gerenciar os _brokers_ em um _cluster_ garantindo que propriedades de sistemas distribuídos necessárias para o funcionamento do _cluster_ sejam mantidas como eleição de líder e detecção de falhas.