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
