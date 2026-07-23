// Data: 12/03/2026

# Aula 04 — Modelo OSI

O modelo OSI organiza a comunicação de rede em sete camadas, facilitando a padronização e a interoperabilidade entre sistemas.

## Camada 1 — Física

- transmite bits brutos pelo meio físico;
- representa os bits por sinais elétricos, ópticos ou de rádio;
- inclui meios como fibra óptica e cabo de par trançado;
- exemplo de equipamento: **hub**.

## Camada 2 — Enlace

- organiza os bits em quadros;
- controla o acesso ao meio;
- identifica dispositivos por endereços físicos;
- exemplo de equipamento: **switch**.

## Camada 3 — Rede

- realiza o endereçamento lógico;
- encaminha pacotes entre redes;
- determina rotas;
- participa do controle de congestionamento;
- exemplo de equipamento: **roteador**.

## Camada 4 — Transporte

Gerencia a comunicação de ponta a ponta e divide as mensagens em segmentos.

### TCP

- orientado à conexão;
- confirma o recebimento;
- garante entrega e ordenação dos dados;
- utilizado em comunicações unicast.

### UDP

- não estabelece uma conexão antes do envio;
- possui menor sobrecarga e maior agilidade;
- pode ser utilizado em unicast, broadcast e multicast;
- não garante a entrega dos dados.

## Camada 5 — Sessão

Controla o estabelecimento, a manutenção e o encerramento das sessões entre aplicações.

## Camada 6 — Apresentação

- traduz e converte formatos de dados;
- pode realizar compressão;
- pode realizar criptografia.

## Camada 7 — Aplicação

É a camada mais próxima do usuário e fornece serviços de rede às aplicações. O protocolo HTTP é um exemplo associado a essa camada.
