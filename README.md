<p align="center">
  <img src="./recursos/imagens/banner.jpg" alt="Bootcamp SUI v2" width="100%"/>
</p>

<h1 align="center"> Bootcamp SUI v2 — ParaDevs Edition</h1>

<p align="center">
  <strong>De linguagem para sistema. De tutorial para arquitetura.</strong>
</p>

<p align="center">
  <a href="#-sobre">Sobre</a> •
  <a href="#-estrutura">Estrutura</a> •
  <a href="#-dias">Dias</a> •
  <a href="#-pré-requisitos">Pré-requisitos</a> •
  <a href="#-recursos">Recursos</a>
</p>

---

## 📋 Sobre

Este é o material do **Bootcamp SUI v2**, um programa intensivo de 5 dias focado em formar **builders que pensam sistema**, não apenas programadores que escrevem código.

### O que diferencia este bootcamp

| Bootcamp Tradicional | Este Bootcamp |
|---------------------|---------------|
| Ensina sintaxe | Ensina arquitetura |
| Tutorial passo-a-passo | Decisões de design |
| "Funciona no testnet" | "Escala em produção" |
| Copia exemplos | Entende trade-offs |

---

## 🏗️ Estrutura

```
📁 bootcamp-sui-v2/
├── 📁 aulas/
│   ├── 📁 dia1/
│   │   ├── DIA1.md          # Conteúdo principal
│   │   └── DIA1_DOCS.md     # Material complementar
│   ├── 📁 dia2/
│   │   ├── DIA2.md
│   │   └── DIA2_DOCS.md
│   ├── 📁 dia3/
│   │   ├── DIA3.md
│   │   └── DIA3_DOCS.md
│   ├── 📁 dia4/             # Em construção
│   └── 📁 dia5/             # Em construção
├── 📄 banner.png
└── 📄 README.md
```

---

## 📚 Dias

### Dia 1 — Revisão Técnica + Mindset de Builder
> **Duração**: ~1:20 | **Foco**: Recontextualizar o básico

- Review de Ownership, Abilities (`key`, `store`, `drop`, `copy`)
- `transfer` vs `public_transfer`
- Shared vs Owned objects como decisão de design
- **Mensagem**: *"Tudo que vocês viram de Move foi linguagem. Agora vamos usar Move para pensar sistema."*

📄 [Acessar Dia 1](./aulas/dia1/DIA1.md) | 📖 [Material Complementar](./aulas/dia1/DIA1_DOCS.md)

---

### Dia 2 — Consenso + Object Model
> **Duração**: ~1:40 | **Foco**: Por que Sui escala

- Arquitetura de consenso: Narwhal → Bullshark → Mysticeti
- Ethereum vs Sui: Account Model vs Object Model
- Fast Path vs Consensus Path
- SDK/RPC e como conectam com validadores
- **Mensagem**: *"Suas decisões de modelagem determinam qual path de consenso usar."*

📄 [Acessar Dia 2](./aulas/dia2/DIA2.md) | 📖 [Material Complementar](./aulas/dia2/DIA2_DOCS.md)

---

### Dia 3 — Web2 → Web3 → Produto
> **Duração**: ~1:50 | **Foco**: Pensar como builder de produto

- Web2 vs Web3: diferenças fundamentais
- O que fica on-chain vs off-chain
- Walrus: storage descentralizado
- Sui Bridge: conectando ecossistemas
- Estudos de caso: DeepBook, Cetus, Turbos
- **Mensagem**: *"Escolher shared vs owned é decisão de produto."*

📄 [Acessar Dia 3](./aulas/dia3/DIA3.md) | 📖 [Material Complementar](./aulas/dia3/DIA3_DOCS.md)

---

### Dia 4 — DeFi como Engenharia
> **Duração**: ~1:50 | **Foco**: Construir DeFi que funciona

- AMMs em Move: por que o modelo de objetos muda tudo
- Estrutura de pools e LP tokens
- Análise de whitepapers
- Por que Move reduz o espaço de erro
- **Mensagem**: *"DeFi mal desenhado em Move ainda quebra. Mas Move reduz o espaço de erro."*

📄 Em construção

---

### Dia 5 — Síntese + Arquitetura Real
> **Duração**: ~2:00 | **Foco**: Sistema completo

- Contratos → Indexador → SDK → Frontend → UX
- O que fica on-chain vs off-chain (decisão final)
- Desafio: desenhar uma DEX em Sui
- **Mensagem**: *"Onde Move ajuda? Onde Move não resolve?"*

📄 Em construção

---

## 🎯 Projeto Progressivo

Ao longo do bootcamp, construímos uma **DEX/AMM** para explorar:

| Dia | Componente | Foco |
|-----|------------|------|
| 1 | Introdução | Mindset e ownership |
| 2 | Pool Model | Object model + consenso |
| 3 | LP Experience | UX e decisões de produto |
| 4 | AMM Logic | DeFi engineering |
| 5 | Sistema Completo | Integração end-to-end |

---

## ✅ Pré-requisitos

Para aproveitar ao máximo:

- [ ] Conhecimento básico de Move (structs, modules, functions)
- [ ] Familiaridade com conceitos de blockchain
- [ ] Sui CLI instalado ([guia de instalação](https://docs.sui.io/guides/developer/getting-started/sui-install))
- [ ] Editor com extensão Move ([VS Code extension](https://marketplace.visualstudio.com/items?itemName=mysten.move))

**Material de nivelamento**: [sui-first-steps](https://github.com/gustavo-f0ntz/sui-first-steps)

---

## 📎 Recursos

| Recurso | Link |
|---------|------|
| Documentação Sui | [docs.sui.io](https://docs.sui.io) |
| Move Book | [move-book.com](https://move-book.com) |
| Walrus | [walrus.xyz](https://walrus.xyz) |
| DeepBook | [deepbook.tech](https://deepbook.tech) |
| Sui Explorer | [suiscan.xyz](https://suiscan.xyz) |

---

## 🧑‍🏫 Sobre o Instrutor

Este bootcamp é desenvolvido por builders para builders, focando em formar profissionais que entendem **arquitetura, trade-offs e decisões de design** — não apenas sintaxe.

---

## 📜 Licença

Este material é disponibilizado para fins educacionais.

---

<p align="center">
  <strong>Move não é o assunto. Move é o meio.</strong>
</p>

<p align="center">
  Feito com 💙 para a comunidade Sui
</p>
