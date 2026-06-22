# Projeto de Redes de Computadores

**Infraestrutura de Rede Corporativa com Três Unidades**

Simulado em GNS3 | Cisco c3725

---

## Índice

1. [Introdução](#1-introdução)
2. [Estrutura da Empresa](#2-estrutura-da-empresa)
3. [Topologia de Rede](#3-topologia-de-rede)
4. [Endereçamento IP e Sub-redes](#4-endereçamento-ip-e-sub-redes)
5. [VLANs](#5-vlans)
6. [Protocolos e Serviços](#6-protocolos-e-serviços)
7. [Configurações dos Equipamentos](#7-configurações-dos-equipamentos)
8. [Testes de Conectividade](#8-testes-de-conectividade)
9. [Cenários de Funcionamento](#9-cenários-de-funcionamento)
10. [Objetivos de Aprendizagem](#10-objetivos-de-aprendizagem)
11. [Conclusão](#11-conclusão)

---

## 1. Introdução

Este documento descreve o projeto de infraestrutura de rede de uma empresa hipotética com sede em Maputo e duas filiais localizadas em Beira e Nampula, em Moçambique. O objetivo principal é projetar, configurar e simular uma rede corporativa completa e funcional utilizando o simulador GNS3 com roteadores Cisco c3725.

A empresa necessita de conectividade total entre todas as suas unidades, partilha de serviços centralizados na sede e acesso seguro à Internet. O projeto abrange os principais conceitos de redes de computadores, desde o endereçamento IP e segmentação por VLANs até à implementação de serviços como DHCP, DNS, NAT e protocolos de roteamento dinâmico.

A solução proposta equilibra complexidade técnica e viabilidade de simulação, tornando-o um trabalho representativo de ambientes empresariais reais e ao mesmo tempo exequível em ambiente de simulação.

### 1.1 Âmbito do Projeto

- **Simulador:** GNS3 com imagem IOS Cisco c3725
- **Unidades cobertas:** Matriz (Maputo), Filial 1 (Beira), Filial 2 (Nampula)
- **Tecnologias envolvidas:** VLANs, DHCP, DNS, NAT, OSPF, ACLs
- **Conectividade:** WAN simulada entre as três unidades via enlaces ponto-a-ponto

### 1.2 Justificação

A implementação de uma rede corporativa segmentada e segura é um requisito fundamental em qualquer organização moderna. Este projeto demonstra como as tecnologias de rede são aplicadas na prática, cobrindo desde a camada de acesso (switches e VLANs) até à camada de distribuição e núcleo (roteamento OSPF e controlo de acesso com ACLs).

## 2. Estrutura da Empresa

A empresa está organizada em três unidades geográficas, cada uma com os seus próprios departamentos:

| Unidade | Departamentos | Localização |
| --- | --- | --- |
| **Matriz** | RH, Financeiro, TI, **Sala de Servidores** | Maputo |
| Filial 1 | RH, TI | Beira |
| Filial 2 | RH, TI | Nampula |

A Sala de Servidores na Matriz é o núcleo central de todos os serviços partilhados. Nela residem o servidor DHCP, o servidor DNS e o servidor de ficheiros acessível por todas as filiais. O departamento de TI, presente na Matriz e na Filial 2, tem privilégios administrativos alargados sobre os servidores e equipamentos de rede.

## 3. Topologia de Rede

A topologia adotada é do tipo **Hub-and-Spoke**, com a Matriz (Maputo) como hub central. Todas as comunicações inter-sedes passam pelos enlaces WAN ponto-a-ponto que ligam cada filial à Matriz.

![Topologia da rede no GNS3](imagens/topologia-gns3.png)

### 3.1 Diagrama Lógico (Descrição)

| Equipamento | Função | Localização |
| --- | --- | --- |
| R-Maputo | Roteador principal da Matriz, NAT, OSPF, ACLs | Maputo |
| R-Beira | Roteador da Filial 1, OSPF | Beira |
| R-Nampula | Roteador da Filial 2, OSPF | Nampula |
| SW-Maputo | Switch de acesso da Matriz (VLANs) | Maputo |
| SW-Beira | Switch de acesso da Filial 1 (VLANs) | Beira |
| SW-Nampula | Switch de acesso da Filial 2 (VLANs) | Nampula |
| Servidor-01 | DHCP, DNS, Ficheiros (Matriz) — ligado diretamente ao SW-Maputo | Maputo |
| NAT1 (Cloud) | Representa ligação à Internet, ligada ao R-Maputo | Maputo |
| PC-RH-Maputo, PC-FIN-Maputo, PC-TI-Maputo | Estações de utilizador (VPCS) | Maputo |
| PC-RH-Beira, PC-TI-Beira | Estações de utilizador (VPCS) | Beira |
| PCRH-Nampula, PC-TI-Nampula | Estações de utilizador (VPCS) | Nampula |

### 3.2 Interfaces e Ligações WAN

| Enlace | Interface Origem | Interface Destino | Sub-rede WAN |
| --- | --- | --- | --- |
| Maputo ↔ Beira | R-Maputo fa0/0 | R-Beira fa0/0 | 10.0.1.0/30 |
| Maputo ↔ Nampula | R-Maputo fa0/1 | R-Nampula fa0/0 | 10.0.2.0/30 |
| Maputo → Internet | R-Maputo fa1/0 | Cloud (NAT) | DHCP/ISP |
| Maputo ↔ SW-Maputo | R-Maputo fa0/0.x | SW-Maputo (trunk) | Sub-ints VLAN |

### 3.3 Considerações de Simulação no GNS3

- Usar a imagem IOS c3725 com módulo WIC-2T para as interfaces seriais (ou Fast Ethernet adicionais).
- Os enlaces WAN entre cidades são simulados por cabos Ethernet diretos no GNS3 (sem necessidade de equipamento físico WAN).
- A Cloud no GNS3 representa a ligação ao NAT/Internet do anfitrião.
- Os switches Cisco do GNS3 (SW) ou o switch integrado do c3725 são usados para as VLANs.

## 4. Endereçamento IP e Sub-redes

Espaço de endereçamento privado: **192.168.0.0/16** para as redes LAN e **10.0.0.0/8** para os enlaces WAN ponto-a-ponto.

### 4.1 Resumo do Endereçamento

| Unidade | Departamento / Uso | Sub-rede | Gateway | VLAN |
| --- | --- | --- | --- | --- |
| Maputo | RH | 192.168.10.0/24 | 192.168.10.1 | 10 |
| Maputo | Financeiro | 192.168.20.0/24 | 192.168.20.1 | 20 |
| Maputo | TI | 192.168.30.0/24 | 192.168.30.1 | 30 |
| Maputo | Servidores | 192.168.50.0/24 | 192.168.50.1 | 50 |
| Beira | RH | 192.168.110.0/24 | 192.168.110.1 | 10 |
| Beira | TI | 192.168.130.0/24 | 192.168.130.1 | 30 |
| Nampula | RH | 192.168.210.0/24 | 192.168.210.1 | 10 |
| Nampula | TI | 192.168.230.0/24 | 192.168.230.1 | 30 |

### 4.2 Endereços WAN (Ponto-a-Ponto)

| Enlace | IP Maputo | IP Filial | Sub-rede |
| --- | --- | --- | --- |
| Maputo ↔ Beira | 10.0.1.1/30 | 10.0.1.2/30 | 10.0.1.0/30 |
| Maputo ↔ Nampula | 10.0.2.1/30 | 10.0.2.2/30 | 10.0.2.0/30 |

### 4.3 Endereços dos Servidores e Equipamentos

| Equipamento | Endereço IP | Sub-rede | Observação |
| --- | --- | --- | --- |
| Servidor-01 (Matriz) | 192.168.50.10 | 192.168.50.0/24 | DHCP / DNS / Ficheiros |
| R-Maputo (Loopback) | 1.1.1.1/32 | — | ID OSPF |
| R-Beira (Loopback) | 2.2.2.2/32 | — | ID OSPF |
| R-Nampula (Loopback) | 3.3.3.3/32 | — | ID OSPF |

### 4.4 Convenção de Endereçamento

- Redes 192.168.1x.0/24 → Departamento x da Matriz (x = 0 para dezenas)
- Redes 192.168.11x.0/24 → Departamento x da Beira (apenas RH e TI presentes)
- Redes 192.168.21x.0/24 → Departamento x de Nampula (apenas RH e TI presentes)
- Primeiros IPs de cada sub-rede reservados ao gateway (sub-interface do roteador)
- Intervalo .2 a .50 reservado a dispositivos estáticos; .51 a .254 alocados pelo DHCP

## 5. VLANs

As VLANs segmentam o tráfego de cada departamento dentro de cada unidade, melhorando a segurança e a organização da rede. O mesmo ID de VLAN é reutilizado em todas as unidades para facilitar a gestão.

### 5.1 Tabela de VLANs

| VLAN ID | Nome | Presente em | Finalidade |
| --- | --- | --- | --- |
| 10 | VLAN_RH | Matriz, Beira, Nampula | Recursos Humanos |
| 20 | VLAN_FIN | Apenas Matriz | Departamento Financeiro |
| 30 | VLAN_TI | Matriz, Beira, Nampula | Tecnologias de Informação |
| 50 | VLAN_SRV | Apenas Matriz | Sala de Servidores |
| 99 | VLAN_MGT | Todos os switches | Gestão de equipamentos |

### 5.2 Modo Trunk e Access

- **Modo Access:** Portas ligadas a computadores de utilizadores — atribuídas a uma VLAN específica.
- **Modo Trunk:** Porta ligada ao roteador — transporta o tráfego de todas as VLANs com marcação 802.1Q.

O roteador utiliza sub-interfaces (router-on-a-stick) para encaminhar tráfego entre VLANs localmente e entre unidades via OSPF.

### 5.3 Configuração de Exemplo — Switch Maputo

```
SW-Maputo# configure terminal
SW-Maputo(config)# vlan 10
SW-Maputo(config-vlan)# name VLAN_RH
SW-Maputo(config-vlan)# exit
! (repetir para VLANs 20, 30, 40, 50, 99)
SW-Maputo(config)# interface fa0/1
SW-Maputo(config-if)# switchport mode trunk
SW-Maputo(config-if)# switchport trunk allowed vlan 10,20,30,50,99
! Portas de utilizadores (exemplo VLAN RH):
SW-Maputo(config)# interface fa0/10
SW-Maputo(config-if)# switchport mode access
SW-Maputo(config-if)# switchport access vlan 10
```

## 6. Protocolos e Serviços

### 6.1 DHCP

O servidor DHCP está localizado no Servidor-01 (192.168.50.10) na Sala de Servidores da Matriz. Distribui endereços IP dinamicamente a todos os dispositivos de todas as unidades. Os roteadores de cada filial funcionam como **DHCP Relay Agent** (`ip helper-address`), encaminhando os pedidos DHCP dos clientes locais para o servidor central.

#### Pools DHCP Configurados no Servidor-01

| Pool | Rede | Range Dinâmico | Gateway | DNS |
| --- | --- | --- | --- | --- |
| POOL_MAP_RH | 192.168.10.0/24 | .51–.254 | 192.168.10.1 | 192.168.50.10 |
| POOL_MAP_FIN | 192.168.20.0/24 | .51–.254 | 192.168.20.1 | 192.168.50.10 |
| POOL_MAP_TI | 192.168.30.0/24 | .51–.254 | 192.168.30.1 | 192.168.50.10 |
| POOL_BEI_RH | 192.168.110.0/24 | .51–.254 | 192.168.110.1 | 192.168.50.10 |
| POOL_BEI_TI | 192.168.130.0/24 | .51–.254 | 192.168.130.1 | 192.168.50.10 |
| POOL_NAM_RH | 192.168.210.0/24 | .51–.254 | 192.168.210.1 | 192.168.50.10 |
| POOL_NAM_TI | 192.168.230.0/24 | .51–.254 | 192.168.230.1 | 192.168.50.10 |

#### Configuração DHCP Relay no R-Beira

```
R-Beira(config)# interface fa0/0.10
R-Beira(config-subif)# ip helper-address 192.168.50.10
! Repetir para cada sub-interface de VLAN na Beira e Nampula
```

### 6.2 DNS

O servidor DNS está configurado no Servidor-01 e resolve os nomes internos da empresa, permitindo aceder aos recursos pelo nome em vez de pelo endereço IP.

#### Registos DNS Internos

| Nome (FQDN) | Tipo | Endereço IP |
| --- | --- | --- |
| servidor.empresa.mz | A | 192.168.50.10 |
| ficheiros.empresa.mz | A | 192.168.50.10 |
| dhcp.empresa.mz | A | 192.168.50.10 |
| matriz.empresa.mz | A | 192.168.10.1 |
| beira.empresa.mz | A | 10.0.1.2 |
| nampula.empresa.mz | A | 10.0.2.2 |

### 6.3 NAT (Network Address Translation)

O NAT é configurado no R-Maputo para permitir que todos os utilizadores de todas as unidades acedam à Internet, usando **NAT com Overload (PAT)** para mapear múltiplos endereços privados para o único endereço público do roteador.

```
! Definir lista de acesso para redes internas
R-Maputo(config)# access-list 1 permit 192.168.0.0 0.0.255.255
R-Maputo(config)# access-list 1 permit 10.0.0.0 0.255.255.255
! Configurar NAT overload (PAT)
R-Maputo(config)# ip nat inside source list 1 interface fa1/0 overload
! Marcar interfaces
R-Maputo(config)# interface fa1/0
R-Maputo(config-if)# ip nat outside
R-Maputo(config)# interface fa0/0
R-Maputo(config-if)# ip nat inside
```

### 6.4 OSPF (Open Shortest Path First)

O OSPFv2 propaga automaticamente as rotas entre todas as unidades. Toda a rede opera na **Área 0** (backbone).

```
R-Maputo(config)# router ospf 1
R-Maputo(config-router)# router-id 1.1.1.1
R-Maputo(config-router)# network 192.168.10.0 0.0.0.255 area 0
R-Maputo(config-router)# network 192.168.20.0 0.0.0.255 area 0
R-Maputo(config-router)# network 192.168.30.0 0.0.0.255 area 0
R-Maputo(config-router)# network 192.168.40.0 0.0.0.255 area 0
R-Maputo(config-router)# network 192.168.50.0 0.0.0.255 area 0
R-Maputo(config-router)# network 10.0.1.0 0.0.0.3 area 0
R-Maputo(config-router)# network 10.0.2.0 0.0.0.3 area 0
R-Maputo(config-router)# default-information originate
! 'default-information originate' propaga a rota padrão (Internet) para as filiais
```

### 6.5 ACLs (Listas de Controlo de Acesso)

As ACLs são aplicadas no R-Maputo para controlar o tráfego entre departamentos, seguindo o princípio do menor privilégio.

#### Políticas de Segurança Definidas

| Origem | Destino | Serviço | Ação |
| --- | --- | --- | --- |
| TI (qualquer) | Servidores (VLAN 50) | Qualquer | PERMITIR |
| RH (qualquer) | Servidores (VLAN 50) | HTTP, DNS, FTP | PERMITIR |
| RH (qualquer) | Servidores (VLAN 50) | SSH, Telnet | BLOQUEAR |
| Financeiro | Servidores (VLAN 50) | HTTP, DNS, FTP | PERMITIR |
| Qualquer | Internet | HTTP, HTTPS, DNS | PERMITIR via NAT |
| RH | Financeiro | Qualquer | BLOQUEAR |
| Financeiro | RH | Qualquer | BLOQUEAR |

#### Configuração ACL Exemplo — Restrição RH

```
! ACL — Controla o RH da Matriz (192.168.10.0/24)
R-Maputo(config)# ip access-list extended ACL_RH
R-Maputo(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 192.168.50.0 0.0.0.255 eq 80
R-Maputo(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 192.168.50.0 0.0.0.255 eq 21
R-Maputo(config-ext-nacl)# permit udp 192.168.10.0 0.0.0.255 192.168.50.0 0.0.0.255 eq 53
R-Maputo(config-ext-nacl)# deny tcp 192.168.10.0 0.0.0.255 192.168.50.0 0.0.0.255 eq 22
R-Maputo(config-ext-nacl)# deny tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
R-Maputo(config-ext-nacl)# permit ip any any
! Aplicar na sub-interface de entrada do RH:
R-Maputo(config)# interface fa0/0.10
R-Maputo(config-subif)# ip access-group ACL_RH in
```

## 7. Configurações dos Equipamentos

As configurações completas de cada roteador encontram-se em ficheiros separados na pasta [`configs/`](../configs):

- [`r-maputo.txt`](../configs/r-maputo.txt) — Roteador da Matriz (NAT, OSPF, ACLs, sub-interfaces VLAN)
- [`r-beira.txt`](../configs/r-beira.txt) — Roteador da Filial 1 (OSPF, DHCP relay)
- [`r-nampula.txt`](../configs/r-nampula.txt) — Roteador da Filial 2 (OSPF, DHCP relay)

## 8. Testes de Conectividade

### 8.1 Tabela de Testes

| # | Origem | Destino | Teste | Resultado Esperado |
| --- | --- | --- | --- | --- |
| T1 | PC-RH-Maputo | 192.168.50.10 (Servidor) | ping | Sucesso |
| T2 | PC-RH-Beira | 192.168.50.10 (Servidor) | ping | Sucesso |
| T3 | PC-TI-Maputo | 192.168.50.10 | ping + ssh | Sucesso (TI tem acesso SSH) |
| T4 | PC-RH-Maputo | 192.168.50.10 | telnet/ssh | Bloqueado por ACL |
| T5 | PC-Beira | 8.8.8.8 (Internet) | ping | Sucesso via NAT |
| T6 | PC-Nampula | 8.8.8.8 (Internet) | ping | Sucesso via NAT |
| T7 | PC-RH-Maputo | 192.168.20.0/24 (Financeiro) | ping | Bloqueado por ACL |
| T8 | PC-Beira (qualquer) | servidor.empresa.mz | nslookup | Resolve 192.168.50.10 |
| T9 | R-Maputo | R-Beira (2.2.2.2) | ping loopback | Sucesso (OSPF OK) |
| T10 | R-Maputo | R-Nampula (3.3.3.3) | ping loopback | Sucesso (OSPF OK) |

### 8.2 Comandos de Verificação nos Roteadores

```
! Verificar tabela de roteamento OSPF
R-Maputo# show ip route ospf

! Verificar vizinhos OSPF
R-Maputo# show ip ospf neighbor

! Verificar traduções NAT ativas
R-Maputo# show ip nat translations

! Verificar VLANs no switch
SW-Maputo# show vlan brief

! Verificar ACLs aplicadas
R-Maputo# show ip access-lists

! Traceroute — caminho até ao servidor a partir da Beira
PC-Beira> tracert 192.168.50.10
```

## 9. Cenários de Funcionamento

### Cenário 1 — Funcionário da Beira acessa o Servidor da Matriz

Um funcionário de RH na Filial de Beira precisa de aceder ao servidor de ficheiros da Matriz.

1. O PC do funcionário (192.168.110.x) envia um pedido para `servidor.empresa.mz`.
2. O DNS resolve o nome para 192.168.50.10.
3. O pacote sai pelo gateway 192.168.110.1 (sub-interface R-Beira fa0/1.10).
4. O R-Beira encaminha via OSPF para R-Maputo (10.0.1.1).
5. O R-Maputo recebe o pacote e encaminha para a VLAN 50 (sub-interface fa2/0.50).
6. A ACL verifica se o RH tem permissão — sim, para HTTP e FTP.
7. O servidor responde e o tráfego de retorno segue o mesmo caminho inverso.

### Cenário 2 — TI da Matriz administra os Servidores

Um técnico do departamento de TI (192.168.30.x) precisa de aceder via SSH ao servidor.

1. O PC de TI envia um pacote SSH (porta 22) para 192.168.50.10.
2. A ACL do RH bloqueia SSH, mas a ACL do TI permite qualquer tráfego para a VLAN 50.
3. A sessão SSH é estabelecida com sucesso.

### Cenário 3 — Acesso à Internet a partir de Nampula

Um utilizador de TI em Nampula (192.168.230.x) acede a um site web.

1. O pedido HTTP sai pelo R-Nampula para o R-Maputo via OSPF.
2. O R-Maputo recebe o pacote interno e aplica o NAT (PAT) para o seu IP público (fa1/0).
3. O pacote sai para a Internet com o endereço IP público do roteador.
4. A resposta do servidor web chega ao R-Maputo, que reverte o NAT.
5. O pacote é encaminhado de volta para o utilizador em Nampula via OSPF.

### Cenário 4 — Bloqueio entre RH e Financeiro

Um funcionário de RH tenta aceder à rede do Financeiro (192.168.20.x).

1. O PC do RH envia um ping para 192.168.20.50.
2. A ACL_RH aplicada na entrada da sub-interface fa2/0.10 bloqueia tráfego do RH para a sub-rede 192.168.20.0/24.
3. O pacote é descartado e o RH recebe uma mensagem de destino inacessível.

## 10. Objetivos de Aprendizagem

| # | Competência | O que foi praticado |
| --- | --- | --- |
| 1 | Planeamento de rede corporativa | Definição da estrutura, topologia Hub-and-Spoke, segmentação por departamentos |
| 2 | Endereçamento IP e sub-redes | Criação de esquema coerente com /24 para LANs e /30 para WANs |
| 3 | Configuração de VLANs | Criação de VLANs, portas access/trunk, encapsulamento 802.1Q |
| 4 | DHCP centralizado com relay | Servidor DHCP central com `ip helper-address` nas filiais |
| 5 | DNS interno | Resolução de nomes para servidores e unidades da empresa |
| 6 | NAT/PAT | Tradução de endereços para acesso à Internet a partir de IPs privados |
| 7 | Roteamento OSPF | Propagação automática de rotas entre as três unidades na Área 0 |
| 8 | ACLs de segurança | Controlo granular de acesso entre departamentos e serviços |
| 9 | Testes e troubleshooting | Uso de ping, traceroute e show commands para validar e depurar a rede |

## 11. Conclusão

Este projeto demonstra a implementação de uma infraestrutura de rede corporativa completa, cobrindo desde a segmentação de tráfego por VLANs até à gestão centralizada de serviços como DHCP e DNS, passando pelo roteamento dinâmico com OSPF e pela segurança com ACLs.

A arquitetura Hub-and-Spoke com a Matriz em Maputo como ponto central é uma escolha comum em ambientes empresariais moçambicanos, onde a infraestrutura de conectividade é concentrada nas capitais provinciais. A simulação em GNS3 com Cisco c3725 reproduz de forma fiel o comportamento de equipamentos encontrados no mercado.

**Principais pontos fortes da solução:**

- **Escalabilidade:** a adição de novas filiais requer apenas a configuração de um novo roteador e a declaração das suas redes no OSPF.
- **Segurança:** as ACLs garantem que cada departamento acede apenas aos recursos autorizados, seguindo o princípio do menor privilégio.
- **Centralização:** um único servidor DHCP e DNS na Matriz facilita a gestão e a manutenção.
- **Conectividade Internet:** o NAT com PAT permite que todos os utilizadores partilhem um único IP público.

**Trabalho futuro:**

- Implementação de VPN site-to-site (IPSec) para encriptação do tráfego WAN entre unidades.
- Redundância de ligações WAN com rotas de backup OSPF.
- Implementação de QoS para priorizar tráfego de voz e vídeo.
- Adição de um servidor de autenticação RADIUS para acesso aos equipamentos de rede.

---

*Projeto pessoal de Redes de Computadores*
