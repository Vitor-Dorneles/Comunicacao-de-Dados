# Aula 03 — Transmissão de dados, topologias e extensão das redes

## Tipos de transmissão de dados

### Difusão

O canal de comunicação é compartilhado entre as máquinas da rede. Um pacote enviado por uma máquina pode ser recebido por outras máquinas conectadas ao mesmo meio.

- **Broadcast:** o emissor envia para todos os dispositivos;
- **Multicast:** o emissor envia para um grupo específico.

### Ponto a ponto (PtP)

Existe uma conexão entre pares de máquinas. Um pacote pode passar por um ou mais equipamentos intermediários, como roteadores, até alcançar um dispositivo específico.

## Topologia de rede

A topologia física descreve como os nós estão distribuídos e interligados.

### Barramento

Todos os computadores compartilham um mesmo cabo.

**Desvantagens:**

- vulnerabilidade a falhas no meio compartilhado;
- operação half-duplex e possibilidade de colisões;
- baixa eficiência conforme aumenta o número de dispositivos;
- limitações de distância e largura de banda;
- baixa escalabilidade.

### Anel

Os dispositivos são conectados em círculo e os dados passam pelos nós até chegar ao destino.

- todos participam da transmissão;
- reduz conflitos de transmissão;
- uma interrupção pode afetar a rede e exigir parada para manutenção.

### Estrela

Os computadores são ligados a um equipamento central.

- **Hub:** replica a mensagem para todos os dispositivos;
- **Switch:** encaminha a mensagem somente para o destino identificado.

Se um nó final falhar, os demais continuam funcionando; entretanto, o equipamento central é um ponto crítico da topologia.

### Árvore

Organização hierárquica que interliga vários segmentos, como em uma rede de campus.

### Malha (mesh)

Os dispositivos possuem múltiplas conexões entre si. A malha pode ser parcial ou total.

## Extensão das redes

### PAN — Personal Area Network

Rede pessoal de curto alcance, como uma conexão Bluetooth entre celular e periférico.

### LAN — Local Area Network

Rede local geralmente restrita a uma residência, laboratório, escritório ou prédio.

### MAN — Metropolitan Area Network

Abrange uma cidade ou região metropolitana e pode interligar várias LANs.

### WAN — Wide Area Network

Abrange uma grande área geográfica. A Internet é o principal exemplo.

## Material complementar

- [Revisão da aula](Revisao.md)
