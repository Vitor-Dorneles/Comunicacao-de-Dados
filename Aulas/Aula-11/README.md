// Data: 07/05/2026

# Aula 11 — Camada de rede e roteamento

Nesta atividade, foi utilizado um roteador para permitir a comunicação entre redes com endereçamentos lógicos diferentes. A prática envolveu o conceito de **gateway padrão**, configuração de interfaces via CLI e comparação entre roteamento estático e dinâmico com OSPF.

## Objetivos

- conectar fisicamente redes distintas por meio de roteadores;
- configurar interfaces de rede pela linha de comando;
- compreender e configurar o gateway padrão dos computadores;
- analisar a passagem de pacotes entre diferentes segmentos de rede;
- comparar o comportamento do roteamento estático e do OSPF diante de falhas.

## Arquivos da atividade

- [Roteiro e instruções](Materiais/README.md)
- [Relatório final em PDF](Relatorio/Relatorio-Cisco-Packet-Tracer.pdf)
- [Arquivos de simulação do Packet Tracer](Simulacoes/README.md)

## Teste inicial de conectividade

Foi executado um `ping` entre dois computadores da mesma rede:

```text
ping 192.168.1.20
```

O teste foi concluído com sucesso.

![Ping entre computadores da mesma rede](Imagens/01-ping-mesma-rede.png)

Em seguida, foi testada a comunicação com um computador de outra rede:

```text
ping 192.168.2.20
```

Sem um roteador configurado, o destino não pôde ser alcançado.

![Falha de comunicação entre redes sem roteamento](Imagens/02-ping-entre-redes-sem-roteamento.png)

## Comunicação entre redes

Após a configuração das interfaces do roteador e dos gateways padrão, o teste entre as redes passou a funcionar.

![Ping entre redes após a configuração do roteador](Imagens/03-ping-entre-redes-apos-configuracao.png)

## Roteamento estático

A rota para a rede `192.168.3.0/24` foi configurada no Router1:

```text
ip route 192.168.3.0 255.255.255.0 10.0.0.10
```

![Tabela de rotas do Router1](Imagens/04-tabela-de-rotas-router-1.png)

A rota de retorno para a rede `192.168.2.0/24` foi configurada no Router2:

```text
ip route 192.168.2.0 255.255.255.0 10.0.0.9
```

![Tabela de rotas do Router2](Imagens/05-tabela-de-rotas-router-2.png)

A topologia possuía múltiplos roteadores e permitiu acompanhar o caminho dos pacotes no modo de simulação.

![Topologia de roteadores](Imagens/06-topologia-de-roteadores.png)

![Detalhes de um pacote na simulação](Imagens/07-detalhes-do-pacote-na-simulacao.png)

O teste de conectividade com o PC6, no endereço `192.168.3.10`, foi concluído com sucesso.

![Ping para o PC6](Imagens/08-ping-para-pc6.png)

![Topologia completa no modo de simulação](Imagens/09-topologia-completa-em-simulacao.png)

## Falha no roteamento estático

Após remover um dos enlaces entre os roteadores, o mesmo teste deixou de funcionar.

![Falha do ping após remoção do enlace](Imagens/10-ping-apos-falha-do-enlace.png)

No modo de simulação, foi possível observar que o pacote chegava ao Router6 e retornava, pois a rota estática não se adaptava automaticamente à falha.

![Pacote interrompido no Router6](Imagens/11-pacote-interrompido-no-router-6.png)

![Detalhe do pacote interrompido](Imagens/12-detalhe-do-pacote-interrompido.png)

## Roteamento dinâmico com OSPF

Antes de configurar o OSPF, as rotas estáticas foram identificadas e removidas. Para consultar as rotas, foram utilizados:

```text
enable
show ip route
```

As rotas estáticas eram identificadas pela letra `S`.

![Rotas estáticas configuradas](Imagens/13-rotas-estaticas-configuradas.png)

![Tabela após remoção das rotas estáticas](Imagens/14-tabela-apos-remocao-das-rotas-estaticas.png)

### Problemas encontrados

Essa foi a etapa mais trabalhosa. Alguns cabos estavam conectados em portas diferentes das previstas no roteiro, o que misturou as sub-redes e impediu inicialmente o funcionamento do OSPF.

Após a correção das conexões, foi possível consultar os vizinhos OSPF pelo roteador central.

![Vizinhos reconhecidos pelo OSPF](Imagens/15-vizinhos-ospf.png)

## Teste final

O enlace entre os roteadores 6 e 7 foi removido e um novo ping foi realizado entre computadores distantes na topologia. O OSPF recalculou o caminho e encaminhou o pacote por uma rota alternativa, passando pelo Router5.

![Rota alternativa escolhida pelo OSPF](Imagens/16-rota-alternativa-com-ospf.png)

O teste demonstrou a diferença principal entre as duas abordagens: a rota estática depende de intervenção manual, enquanto o protocolo dinâmico consegue reagir a mudanças na topologia.
