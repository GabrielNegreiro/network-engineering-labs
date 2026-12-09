# Roteamento dinâmico OSPFv2 em área única

[Voltar ao índice](../README.md) · [Arquivo Packet Tracer](ospf-single-area.pkt)

![Topologia simulada](images/topology.png)

## Objetivo
Implementar OSPFv2 em área única e analisar adjacências, aprendizado de rotas e recuperação diante de falha de enlace.

## Topologia e endereçamento
Quatro roteadores em malha parcial (R1–R2–R4 e R1–R3–R4), com caminhos alternativos até R4.

| Segmento | Rede |
|---|---|
| LAN R1 | 192.168.10.0/24 |
| LAN R2 | 192.168.20.0/24 |
| LAN R3 | 192.168.30.0/24 |
| LAN R4 | 192.168.40.0/24 |
| R1–R2 | 10.1.12.0/30 |
| R1–R3 | 10.1.13.0/30 |
| R2–R4 | 10.1.24.0/30 |
| R3–R4 | 10.1.34.0/30 |

## Configuração
Processo OSPF 1, identificadores de roteador e anúncio de todas as redes na área backbone (área 0). Exemplo equivalente de anúncio das redes de R1:

```text
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.1.12.0 0.0.0.3 area 0
 network 10.1.13.0 0.0.0.3 area 0
```

## Validação e resultado
- `show ip ospf neighbor` para verificar adjacências.
- `show ip route` para identificar rotas OSPF (O).
- Ping do PC0 para os outros três PCs.
- Simulação de falha pelo desligamento de uma interface (`shutdown`), inspeção das rotas e novo ping; posterior reativação do enlace (`no shutdown`).
- O relatório registra recálculo do caminho e manutenção da comunicação pela rota alternativa após convergência. A comparação com RIPv2 foi qualitativa, sem cronometragem controlada.

## Evidências do relatório original

![vizinhancas ospf](images/vizinhancas-ospf.png)
![rotas apos falha](images/rotas-apos-falha.png)
![ping apos falha](images/ping-apos-falha.png)

## Reprodução
Abra `ospf-single-area.pkt` no Cisco Packet Tracer, inspecione as configurações e repita os testes acima. Para ensaios de falha, utilize uma cópia do arquivo.
