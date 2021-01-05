## Produtores.
São os responsáveis por produzir mensagens(dados) e escreve-las para o _Kafka cluster_ em suas partições, produtores sabem em quais partições e escrever, mesmo quando a problemas com algum _broker_ no _cluster_.

Ao configurar um produtor pode se escolher pelo tipo confirmação que ele vai receber após uma escrita no _cluster_, ela pode ser ACK=0, onde o produtor não espera confirmação nenhuma, ACK=1 onde o produtor espera confirmação de pelo menos uma entrega ou ACK=all neste caso ele aguarda a confirmação de todos os brokers em que ele escreveu, cada um desses modos tem níveis de segurança diferente quanto a confirmação de escrita.
## Consumidores.
São os responsáveis por ler os dados em um tópico contido em um _Kafka cluster_ que são identificados por nome,essa leitura é realizada em ordem para a mesma partição, mas os consumidores podem ler de diferentes partições ao mesmo tempo, nesse caso não é garantido a ordem entre partições. Consumidores são os "clientes" que passam os dados aos sistemas que necessitam deles.

Consumidores são resilientes e sabem como se recuperar de uma falha de um _broker_.

## Tópicos.
Tópicos são fluxos de dados, são identificadores em comum das mensagens que dizem que elas pertencem ao mesmo assunto, isso determina vários aspectos de como um _Kafka cluster_ é organizado, como Offsets, Replicação e partições, já que tópicos são sem dúvida um dos principais pontos da arquitetura.
## Partições.
## Offsets.
## Replicação.
## Brokers.