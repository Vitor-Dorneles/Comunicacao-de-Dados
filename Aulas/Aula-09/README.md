// Data: 23/04/2026

# Aula 09 — Endereçamento MAC e tabela de comutação

Atividade prática realizada no **Cisco Packet Tracer**.

## 1. Identificação do endereço MAC

No prompt do PC-0, foi executado:

```text
ipconfig /all
```

- **Endereço IP:** `192.168.1.10`
- **Endereço MAC:** `0002.168D.2229`

Ao alterar o endereço IP do computador, o endereço MAC permaneceu o mesmo. O MAC somente mudou ao utilizar outro dispositivo.

## 2. Análise do quadro Ethernet II

No modo de simulação, foi executado um `ping` e analisada a seção **Inbound PDU Details**.

- **MAC de origem:** `0002.168D.2229`
- **MAC de destino:** `000A.F3C2.89DA`

O campo de verificação de erros no final do quadro é o **FCS — Frame Check Sequence**, calculado com CRC no padrão Ethernet.

## 3. Tabela de endereços MAC do switch

No terminal do switch, foram utilizados os comandos:

```text
enable
show mac-address-table
```

O objetivo era verificar se o switch havia aprendido o endereço do PC-0 e identificar a porta associada.
