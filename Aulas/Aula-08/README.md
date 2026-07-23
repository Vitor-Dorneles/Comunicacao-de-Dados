// Data: 09/04/2026

# Aula 08 — Camada de enlace

A principal função da camada de enlace é prestar serviços à camada de rede e transportar os dados, organizados em quadros, por um enlace físico.

## Enquadramento

A camada física transmite sinais correspondentes a bits. O enquadramento agrupa esses bits em **quadros**, permitindo que o receptor identifique o início e o fim de cada unidade de dados.

Uma representação simplificada de quadro é:

```text
cabeçalho | dados | final
```

Falhas durante a transmissão podem alterar ou eliminar partes do quadro, por isso são necessários mecanismos de delimitação e controle de erros.

## Flags

As flags demarcam o início e o fim de um quadro.

```text
flag | cabeçalho | dados | final | flag
```

Em protocolos orientados a bits, um padrão como `01111110` pode ser utilizado como flag. Quando esse mesmo padrão aparece dentro dos dados, o transmissor insere um bit adicional. O receptor remove esse bit para recuperar a mensagem original, processo conhecido como **bit stuffing**.

## Controle de erros

Mecanismos de detecção e correção de erros podem existir em diversas camadas, não somente na camada de enlace.

## Controle de fluxo e tipos de serviço

### Não orientado à conexão e sem confirmação

Os dados são enviados sem estabelecimento prévio e sem confirmação individual de recebimento.

### Não orientado à conexão e com confirmação

Não há estabelecimento prévio, mas o receptor confirma o recebimento dos quadros.

### Orientado à conexão e com confirmação

A conexão é estabelecida antes da transmissão e os recebimentos são confirmados. Na ausência de confirmação, o transmissor pode reenviar o quadro.

## Encapsulamento

O encapsulamento adiciona informações de controle de cada camada aos dados. No destino, essas informações são removidas pelo processo de desencapsulamento.
