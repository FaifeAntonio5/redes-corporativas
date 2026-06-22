# Infraestrutura de Rede Corporativa com Três Unidades

Projeto pessoal de Redes de Computadores, simulando uma rede corporativa completa com matriz e duas filiais em Moçambique.

> 📄 Relatório completo: [`docs/relatorio.md`](docs/relatorio.md)

## 📋 Visão geral

A empresa hipotética tem sede em **Maputo** (Matriz) e filiais em **Beira** (Filial 1) e **Nampula** (Filial 2). O projeto cobre o ciclo completo de design e configuração de uma rede empresarial:

- Endereçamento IP e VLSM
- Segmentação por VLANs (802.1Q, router-on-a-stick)
- DHCP centralizado com relay (`ip helper-address`)
- DNS interno
- NAT/PAT para acesso à Internet
- Roteamento dinâmico com OSPF (Área 0)
- ACLs com política de menor privilégio
- Testes de conectividade e cenários de uso

**Simulador:** [GNS3](https://www.gns3.com/) com imagem IOS **Cisco c3725**

## 🏗️ Topologia

Arquitetura **Hub-and-Spoke**, com Maputo como hub central ligado via enlaces WAN ponto-a-ponto a Beira e Nampula.

![Topologia da rede no GNS3](docs/imagens/topologia-gns3.png)

| Unidade | VLANs | Departamentos |
| --- | --- | --- |
| Maputo (Matriz) | 10, 20, 30, 50 | RH, Financeiro, TI, Servidores |
| Beira (Filial 1) | 10, 30 | RH, TI |
| Nampula (Filial 2) | 10, 30 | RH, TI |

## 📁 Estrutura do repositório

```
.
├── README.md                  ← este ficheiro
├── docs/
│   ├── relatorio.md            ← relatório completo do projeto
│   └── imagens/
│       └── topologia-gns3.png  ← print da topologia no GNS3
└── configs/
    ├── r-maputo.txt            ← configuração do roteador da Matriz
    ├── r-beira.txt             ← configuração do roteador da Filial 1
    └── r-nampula.txt           ← configuração do roteador da Filial 2
```

## 🚀 Como reproduzir no GNS3

1. Importar a imagem IOS Cisco c3725 no GNS3.
2. Criar 3 roteadores (`R-Maputo`, `R-Beira`, `R-Nampula`) e 3 switches (`SW-Maputo`, `SW-Beira`, `SW-Nampula`).
3. Ligar os roteadores entre si conforme a topologia (enlaces WAN ponto-a-ponto).
4. Ligar cada roteador ao seu switch em modo trunk (router-on-a-stick).
5. Aplicar as configurações dos ficheiros em [`configs/`](configs) a cada roteador correspondente (via `enable` → `configure terminal`, colando o conteúdo do ficheiro).
6. Configurar o servidor (DHCP/DNS) na Matriz com IP `192.168.50.10`.
7. Validar a rede com os testes descritos na secção 8 do [relatório](docs/relatorio.md).

## 🛠️ Tecnologias e conceitos

`GNS3` · `Cisco IOS` · `VLANs (802.1Q)` · `DHCP Relay` · `DNS` · `NAT/PAT` · `OSPF` · `ACLs`

## 👤 Autor

Faife
