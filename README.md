# laboratorios-redes
Laboratórios e configurações de redes: VLANs, roteamento inter-VLAN, DHCP e mais (Cisco Packet Tracer)

# 01 - VLANs, Roteamento Inter-VLAN e DHCP

Configuração de um switch Layer 3 Cisco (SU1) no Packet Tracer.

## O que foi configurado
- 4 VLANs (10, 20, 30, 40) com interfaces SVI `192.168.X.254/24`
- Roteamento IP habilitado (`ip routing`)
- Servidor DHCP interno com um pool por VLAN
- Porta Gi0/1 roteada (`no switchport`) em `192.168.50.254/24`
- Rota estática para `192.168.60.0/24` via `192.168.50.253`
- Trunks nas portas Fa0/1 a Fa0/4 com native VLAN 10, 20, 30 e 40

## Tabela de endereçamento
| VLAN | Rede            | Gateway        |
|------|-----------------|----------------|
| 10   | 192.168.10.0/24 | 192.168.10.254 |
| 20   | 192.168.20.0/24 | 192.168.20.254 |
| 30   | 192.168.30.0/24 | 192.168.30.254 |
| 40   | 192.168.40.0/24 | 192.168.40.254 |

## Arquivos
- `SU1.txt`: configuração do switch

## Ferramentas
Cisco Packet Tracer

# 02 - VTP, EtherChannel, OSPF e NAT

Laboratório no Cisco Packet Tracer com roteadores, vários switches, VLANs distribuídas por VTP, roteamento OSPF e NAT.

## O que foi configurado
- VTP (domínio `Netlan`): um switch servidor e um cliente em cada par
- VLANs 10 a 80, com portas de acesso (Fa0/1-10 em uma VLAN, Fa0/11-20 em outra)
- Roteamento inter-VLAN com subinterfaces (router-on-a-stick) e DHCP no roteador
- EtherChannel (LACP) entre switches
- OSPF (processo 64, área 0) entre os roteadores
- NAT com overload e rota padrão

## Pares de switches
| Servidor | Cliente | VLANs |
|----------|---------|-------|
| su1 | su2 | 10 e 20 |
| su3 | su4 | 30 e 40 |
| su7 | su8 | 50 e 60 |
| su9 | su10 | 70 e 80 |

## Arquivos
- `roteador-sul.txt`: subinterfaces, DHCP e serial
- `switches/`: um arquivo por switch
- `etherchannel.txt`: agregação de links
- `ospf.txt`: roteamento dinâmico
- `nat.txt`: NAT e rota padrão

## Ferramentas
Cisco Packet Tracer
