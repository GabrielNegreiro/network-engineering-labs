# Endereçamento e roteamento IPv6

[Voltar ao índice](../README.md) · [Arquivo Packet Tracer](ipv6-addressing.pkt)

![Topologia simulada](images/topology.png)

## Objetivo
Configurar duas LANs IPv6 e validar comunicação local e entre redes, distinguindo endereços global unicast de link-local.

## Topologia e endereçamento
Dois laboratórios, cada um com um switch e três computadores, interligados por um roteador central.

| Segmento | Prefixo | Interface/gateway | Exemplo de host |
|---|---|---|---|
| Laboratório 1 | 2001:DB8:AAAA:A::/64 | G0/0 — 2001:DB8:AAAA:A::1 | 2001:DB8:AAAA:A::10 |
| Laboratório 2 | 2001:DB8:AAAA:B::/64 | G0/1 — 2001:DB8:AAAA:B::1 | 2001:DB8:AAAA:B::10 |

O bloco `2001:DB8::/32` é reservado para documentação e foi usado no ambiente simulado.

## Configuração
Foram atribuídos endereços estáticos aos hosts e interfaces do roteador, com gateways correspondentes. O encaminhamento IPv6 foi habilitado:

```text
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address 2001:DB8:AAAA:A::1/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address 2001:DB8:AAAA:B::1/64
 no shutdown
```

## Validação e resultado
- Consulta das interfaces e da tabela com `show ipv6 route`.
- Testes de ping dentro do laboratório e entre os dois laboratórios, nos dois sentidos.
- O relatório registra comunicação entre redes diretamente conectadas. Endereços link-local (`FE80::`) têm escopo local ao enlace.

## Evidências do relatório original

![teste ipv6 local](images/teste-ipv6-local.png)
![teste ipv6 remoto](images/teste-ipv6-remoto.png)

## Reprodução
Abra `ipv6-addressing.pkt` no Cisco Packet Tracer, inspecione as configurações e repita os testes acima. Para ensaios de falha, utilize uma cópia do arquivo.
