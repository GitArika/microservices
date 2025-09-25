# Por que separar o seu app em microsservicos

1. A funcionalidade precisa escalar por necessidade específica ?
Exemplo:

Durante a pandêmia, um software escolar precisa implantar uma funcionalidade de sala de aula online em tempo real.
Visto que essa funcionalidade precisará de mais recurso do que as demais, podemos segregar essa funcionalidade em uma infraestrutura específica com mais hardware. 


Fatores a serem considerados:
- Necessidade de hardware (escalabilidade direcionada)
- Banco de dados envolvidos
- Tecnologias utilizadas

2. É necessário existir desenvolvimento paralelo entre multiplos times?
Exemplo:

Sua empresa tem aproximadamente 1000 desenvolvedores.

Arquitetura de microsservicos permitirá o desenvolvimento paralelo de funcionalidades entre times.


# Pontos fortes e fracos

## Complexidade distribuida
Exemplo: 

A aplicação tem a funcionalidade de pedidos de compras com emissão de notas fiscais.

Caso a infraestrutura seja segregada em microservicos, parte da complexidade será resolvida no microsservico de pedido de compra e 
outra parte será resolvida no microsservico de notas fiscais.


Desvantagens:
- A descentralização permite que erros transacionais ocorram assincrona, 
Exemplo: ocorre um erro ao gerar nota fiscal.

Vantagens: 
- Reducao da complexidade de código e domínio de negócio no microsservico
Exemplo: manutenção no código de ordem de compra pode ser feito por um time enquanto a integração com notas fiscais delegado a outro time.

## Infraestrutura distribuida

Vantagens: 
- Escalabilidade direcionada
- Atualizações independentes

Desvantagens:
- Multiplos fluxos CI/CD
- Infraestrutura complexa


