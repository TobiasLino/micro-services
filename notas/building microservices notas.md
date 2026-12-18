# Notas

## Principais conceitos de micro-serviços
- **Deploy independente**: fazer uma mudança, subir um deploy e disponibilizar para os usuários um único serviço, sem afetar os outros.
  - Para garantir isso, é preciso que os serviços sejam fracamente acoplados, uma mudança em um serviço não deve exigir uma mudança em outro
- **Modelado com base em um business domain**: usando técnicas como Domain Driven Design é possível definir os limites dos nossos serviços
- **Possui o próprio estado**: com um banco de dados para cada serviço, é possível decidir o que é compartilhado e o que está oculto.
  - Permite decidir o que será modificado com frequência (a implementação interna) e o que raramente será modificado (os contratos que os clientes consumem)
- **Tamanho**: no geral, um microserviço tem o menor tamanho possível, mas isso é subjetivo
- **Flexibilidade**: há uma flexibilidade gigantesca nessa arquitetura, nos mais diversos eixos - técnico, organizacional, robustez, escala.
- **Alinhamento entre arquitetura e organização**: a arquitetura de microserviços permite organizar os times voltados para o negócio, sem amarrá-los a uma tecnologia
De forma que seja possível diminuir o escopo de mudanças ao escopo do negócio.

## Monolitos
- **Single-process**: monolito cujo deploy é feito em um único processo
- **Modular**: é divido em módulos, mas o deploy continua sendo executado todo junto
- **Distributed**: consiste em múltiplos serviços, mas que precisam todos serem deployados ao mesmo tempo
  - Tem todas as desvantagens de um monolito, bem como as desvantagens de um sistema distribuído

> A escolha entre monolítos e microserviços deve ser feita de acordo com a necessidade, microserviços não são preferíveis o tempo todo,
> para certas arquiteturas e times, um monolíto atende bem a demanda.

