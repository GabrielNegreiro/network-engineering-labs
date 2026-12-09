# Subnetting IPv4 com VLSM

[Voltar ao índice](../README.md) · [Arquivo Packet Tracer](ipv4-vlsm.pkt)

![Topologia simulada](images/topology.png)

## Objetivo
Planejar o endereçamento de três departamentos com demandas distintas, reduzindo o desperdício de endereços IPv4 por meio de VLSM (*Variable Length Subnet Mask*).

## Topologia e endereçamento
Um roteador central, três switches e seis computadores (dois por departamento). O bloco inicial é `192.168.10.0/24`.

| Departamento | Demanda de hosts | Rede | Máscara | Gateway | Intervalo utilizável | Broadcast |
|---|---:|---|---|---|---|---|
| A | 60 | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 | .1–.62 | 192.168.10.63 |
| B | 30 | 192.168.10.64/27 | 255.255.255.224 | 192.168.10.65 | .65–.94 | 192.168.10.95 |
| C | 12 | 192.168.10.96/28 | 255.255.255.240 | 192.168.10.97 | .97–.110 | 192.168.10.111 |

Os intervalos abreviados usam o prefixo `192.168.10`. A capacidade de 30 endereços utilizáveis do /27 inclui o gateway; se a demanda exigir 30 terminais além do roteador, será necessário ampliar a sub-rede.

## Configuração
As interfaces do roteador G0/0, G0/1 e G0/2 receberam os respectivos gateways. Os hosts foram configurados com IP estático, máscara e gateway. As redes são diretamente conectadas ao roteador.

Exemplo da configuração registrada:

```text
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.192
 no shutdown
interface GigabitEthernet0/1
 ip address 192.168.10.65 255.255.255.224
 no shutdown
interface GigabitEthernet0/2
 ip address 192.168.10.97 255.255.255.240
 no shutdown
```

## Validação e resultado
- `show ip interface brief`: verificação dos endereços e estado das interfaces (up/up).
- `ping`: testes de conectividade a partir de computadores dos três departamentos.
- O relatório registra comunicação bem-sucedida e separação lógica das sub-redes, com roteamento pelo gateway.

## Evidências do relatório original

![interfaces ipv4](images/interfaces-ipv4.png)
![teste ping](images/teste-ping.png)

## Reprodução
Abra `ipv4-vlsm.pkt` no Cisco Packet Tracer, inspecione as configurações e repita os testes acima. Para ensaios de falha, utilize uma cópia do arquivo.
