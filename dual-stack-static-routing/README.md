# Roteamento estático dual-stack IPv4/IPv6

[Voltar ao índice](../README.md) · [Arquivo Packet Tracer](dual-stack-static-routing.pkt)

![Topologia simulada](images/topology.png)

## Objetivo
Implementar rotas estáticas em IPv4 e IPv6 e verificar o encaminhamento através de roteadores intermediários.

## Topologia e endereçamento
Três roteadores em linha (R1–R2–R3), com enlaces dual-stack. A LAN de R1 é IPv4 e a de R3 é IPv6; não foi implementada tradução entre protocolos.

| Segmento | IPv4 | IPv6 |
|---|---|---|
| LAN R1 | 10.1.1.0/24 | — |
| R1–R2 | 172.16.12.0/30 | 2001:DB8:12::/64 |
| R2–R3 | 172.16.23.0/30 | 2001:DB8:23::/64 |
| LAN R3 | — | 2001:DB8:3333::/64 |

## Configuração
- Endereçamento das interfaces e hosts; habilitação do encaminhamento IPv6.
- Configuração manual de rotas IPv4 (`ip route`) e IPv6 (`ipv6 route`), indicando prefixo de destino e próximo salto, incluindo rotas de retorno.
- Consulta das tabelas dos três roteadores com `show ip route` e `show ipv6 route`.

## Validação e resultado
- Ping IPv4 do PC da LAN de R1 até uma interface no enlace de R3.
- Ping IPv6 da LAN de R3 em direção a R1.
- `tracert` para observar os saltos intermediários; o relatório registra passagem por R2 e chegada ao destino.

Os testes validam o roteamento estático de cada protocolo, não a comunicação direta entre um host exclusivamente IPv4 e outro exclusivamente IPv6.

## Evidências do relatório original

![teste ping ipv4](images/teste-ping-ipv4.png)
![teste ping ipv6](images/teste-ping-ipv6.png)

## Reprodução
Abra `dual-stack-static-routing.pkt` no Cisco Packet Tracer, inspecione as configurações e repita os testes acima. Para ensaios de falha, utilize uma cópia do arquivo.
