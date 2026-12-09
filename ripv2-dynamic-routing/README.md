# Roteamento dinâmico com RIPv2

[Voltar ao índice](../README.md) · [Arquivo Packet Tracer](ripv2-dynamic-routing.pkt)

![Topologia simulada](images/topology.png)

## Objetivo
Implementar roteamento dinâmico de vetor de distância e observar a convergência após uma falha de enlace.

## Topologia e endereçamento
Três roteadores em triângulo, cada qual com uma LAN representando uma filial. Os enlaces entre roteadores usam prefixos /30.

| Segmento | Rede | Endereço(s) registrado(s) |
|---|---|---|
| LAN R1 | 192.168.1.0/24 | 192.168.1.1 |
| LAN R2 | 192.168.2.0/24 | 192.168.2.1 |
| LAN R3 | 192.168.3.0/24 | 192.168.3.1 |
| R1–R2 | 10.0.12.0/30 | 10.0.12.1 / 10.0.12.2 |
| R1–R3 | 10.0.13.0/30 | 10.0.13.1 / 10.0.13.2 |
| R2–R3 | 10.0.23.0/30 | 10.0.23.1 / 10.0.23.2 |

## Configuração
RIPv2 nos três roteadores, com sumarização automática desativada. Exemplo para R1:

```text
router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 10.0.0.0
```

Nos demais roteadores, o anúncio da LAN é ajustado à respectiva rede local.

## Validação e resultado
- `show ip protocols` para verificar a versão e redes anunciadas.
- `show ip route` para identificar rotas aprendidas pelo RIP (R).
- Ping do PC1 para PC2 e PC3; traceroute antes e depois da desconexão de um enlace.
- O relatório registra recuperação da conectividade por um caminho alternativo após a convergência. Não há medição quantitativa do tempo de convergência.

## Evidências do relatório original

![tabela de rotas](images/tabela-de-rotas.png)
![traceroute apos falha](images/traceroute-apos-falha.png)

## Reprodução
Abra `ripv2-dynamic-routing.pkt` no Cisco Packet Tracer, inspecione as configurações e repita os testes acima. Para ensaios de falha, utilize uma cópia do arquivo.
