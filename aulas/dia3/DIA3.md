# Dia 3 — Web2 → Web3 → Produto

> **Duração**: ~1:40-2:00 de conteúdo técnico
> **Público**: Builders de diferentes backgrounds (Web2, crypto-native, iniciantes)
> **Objetivo**: Pensar como builder que cria produtos consistentes, seguros e escaláveis

---

## Frase de Abertura

> "Escolher shared vs owned object não é decisão técnica — é decisão de produto. Hoje vamos aprender a pensar como quem constrói coisas que funcionam."

---

## 1. Motivação: Por que builders precisam pensar em produto?

### O problema real

A maioria dos projetos Web3 falha não por falta de tecnologia, mas por:
- **UX incompreensível** para usuários normais
- **Decisões técnicas** que ignoram impacto em produto
- **Copiar padrões Web2** sem entender as diferenças fundamentais

### O que separa builders de script kiddies

| Script Kiddie | Builder |
|---------------|---------|
| "Funciona no testnet" | "Funciona em produção com 10k users" |
| "Copiei do tutorial" | "Entendo por que esse design foi escolhido" |
| "Tx confirma" | "UX é boa, gas é razoável, retry é raro" |
| "Smart contract deployed" | "Produto resolve um problema real" |

---

## 2. Web2 vs Web3: Diferenças Fundamentais

### O modelo mental errado

Muitos builders tentam "portar" Web2 para Web3:

```
Web2 Mindset:
"Vou fazer um banco de dados on-chain"
"Vou usar smart contract como API"
"Vou armazenar tudo na blockchain"

→ Resultado: produto caro, lento, e com UX horrível
```

### As diferenças que importam

| Aspecto | Web2 | Web3 |
|---------|------|------|
| **Estado** | Mutável, rollback possível | Imutável, irreversível |
| **Identidade** | Email/senha, OAuth | Wallet, chaves criptográficas |
| **Permissões** | Backend controla | Código controla (trustless) |
| **Dados** | Centralizados, empresa controla | Descentralizados, user controla |
| **Custo** | Empresa paga infra | User paga gas |
| **Latência** | ~100ms | ~300ms-10s (depende da chain) |
| **Disponibilidade** | 99.9% (SLA) | ~100% (descentralizado) |
| **Upgrades** | Deploy contínuo | Imutável (ou governança) |

### O modelo mental correto

```
Web3 Mindset:
"O que PRECISA estar on-chain?" (mínimo necessário)
"O que pode ficar off-chain?" (performance + custo)
"Quem controla o quê?" (ownership explícito)
"O que acontece se der errado?" (irreversibilidade)

→ Resultado: produto eficiente, UX razoável, custos controlados
```

---

## 3. Move como Ferramenta de Design de Produto

### Estado explícito = Decisões explícitas

Em Move, você é **forçado** a pensar em estado:

```move
// Cada struct é uma decisão de produto
public struct UserPosition has key {
    id: UID,
    owner: address,           // Quem controla?
    value: u64,               // O que representa?
    created_at: u64,          // Metadados necessários?
}

// Abilities são decisões de produto
// has key → pode existir independente
// has store → pode ser composto
// SEM copy → não pode duplicar (escassez)
// SEM drop → não pode perder (segurança)
```

### Ownership = Modelo de negócio

```move
// Owned: usuário tem controle total
// Produto: "seu dinheiro, suas regras"
public struct Wallet has key {
    id: UID,
    balance: Balance<SUI>,
}

// Shared: protocolo tem controle
// Produto: "pool compartilhado, regras do protocolo"
public struct Pool has key {
    id: UID,
    reserves: Balance<SUI>,
    fee_bps: u64,  // Quem define a taxa?
}
```

### A pergunta que define produto

Para cada objeto no seu sistema:

> **"Quem deveria ter controle sobre isso e por quê?"**

---

## 4. Decisão: O que fica On-chain vs Off-chain

### O framework de decisão

```
┌─────────────────────────────────────────────────────────────────┐
│                 O QUE FICA ONDE?                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ON-CHAIN (caro, lento, trustless)                             │
│   ├── Propriedade de assets                                     │
│   ├── Regras de negócio críticas                                │
│   ├── Transferências de valor                                   │
│   └── Estado que precisa de consenso                            │
│                                                                  │
│   OFF-CHAIN (barato, rápido, centralizado)                      │
│   ├── Metadados grandes (imagens, descrições)                   │
│   ├── Histórico/analytics                                       │
│   ├── UI state                                                  │
│   └── Dados que não precisam de trustless                       │
│                                                                  │
│   HÍBRIDO (Walrus, IPFS, Arweave)                               │
│   ├── Dados que precisam de permanência                         │
│   ├── Archivos grandes mas verificáveis                         │
│   └── Metadados de NFT                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Exemplo: NFT Marketplace

| Dado | Onde armazenar | Por quê |
|------|----------------|---------|
| Ownership do NFT | On-chain | Crítico, precisa trustless |
| Imagem do NFT | Walrus/IPFS | Grande, não precisa consenso |
| Histórico de preços | Indexador | Analytics, não crítico |
| Listings ativos | On-chain | Precisa ser verificável |
| Chat entre users | Off-chain | Não precisa blockchain |

---

## 5. Walrus: Storage Descentralizado para Sui

### O que é Walrus

Walrus é o layer de storage descentralizado do ecossistema Sui:

```
┌─────────────────────────────────────────────────────────────────┐
│                    ARQUITETURA WALRUS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Usuário/App]                                                 │
│        │                                                        │
│        │ Upload arquivo (imagem, vídeo, JSON)                   │
│        ▼                                                        │
│   [Walrus Publisher]                                            │
│        │                                                        │
│        │ Erasure coding (Red Stuff protocol)                    │
│        │ Divide em fragmentos                                   │
│        ▼                                                        │
│   [Storage Nodes] ←── Distribuídos globalmente                  │
│        │                                                        │
│        │ Prova de disponibilidade                               │
│        ▼                                                        │
│   [Sui Blockchain]                                              │
│        │                                                        │
│        └── Metadata + blob ID (referência)                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Por que Walrus existe

| Problema | Solução Walrus |
|----------|----------------|
| Blockchain é cara para dados grandes | Storage off-chain verificável |
| IPFS pode perder dados (garbage collection) | Incentivos econômicos (staking) |
| S3 é centralizado | Rede distribuída |
| CDN tradicional é controlada por empresa | Descentralizado, resistente a censura |

### Como usar na prática

```move
// No smart contract: armazene só a referência
public struct NFT has key {
    id: UID,
    name: String,
    walrus_blob_id: String,  // Referência ao Walrus
    // NÃO armazene a imagem inteira aqui!
}
```

```typescript
// No frontend: fetch do Walrus
const imageUrl = `https://walrus.sui.io/v1/blobs/${nft.walrus_blob_id}`;
```

---

## 6. Bridges: Conectando On-chain e Off-chain

### Sui Bridge: Arquitetura

Lançado em setembro 2024, o Sui Bridge conecta Ethereum ↔ Sui:

```
┌─────────────────────────────────────────────────────────────────┐
│                    SUI BRIDGE FLOW                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Ethereum]                         [Sui]                      │
│        │                               ↑                        │
│   1. User deposita ETH               4. User recebe wETH        │
│        │                               │                        │
│        ▼                               │                        │
│   [Bridge Contract ETH]              [Bridge Package Sui]        │
│        │                               ↑                        │
│   2. Lock ETH                        3. Mint wETH                │
│        │                               │                        │
│        └───────────────────────────────┘                        │
│                      │                                          │
│            [Bridge Committee]                                   │
│            (Sui Validators)                                     │
│                      │                                          │
│              Verificam + Assinam                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Lock and Mint: O mecanismo padrão

| Direção | O que acontece |
|---------|----------------|
| ETH → Sui | Lock ETH no Ethereum, Mint wETH no Sui |
| Sui → ETH | Burn wETH no Sui, Unlock ETH no Ethereum |

### Por que bridges são importantes para produto

1. **Onboarding**: Usuários vêm de outras chains
2. **Liquidez**: Acesso a capital de outros ecossistemas
3. **Composabilidade**: Usar assets de múltiplas chains

### Trade-offs de bridges

| Aspecto | Centralizado | Descentralizado |
|---------|--------------|-----------------|
| Velocidade | Rápido | Mais lento |
| Confiança | Trust na empresa | Trust no código/validadores |
| Risco | Rug pull, hack | Bug no contrato |
| Custo | Variável | Gas + bridge fee |

---

## 7. Estudo de Caso: Protocolos Reais

### DeepBook: Order Book On-chain

**O que é**: CLOB (Central Limit Order Book) nativo do Sui

**Decisões de produto interessantes**:

| Decisão | Escolha | Por quê |
|---------|---------|---------|
| Order book | Shared object | Precisa ordenação global |
| Orders individuais | Podem ser owned | Performance para cancel |
| Matching engine | On-chain | Trustless, verificável |
| Historical data | Off-chain (indexador) | Performance |

**Trade-off deliberado**: Aceitar latência de consenso em troca de trustlessness total.

### Cetus: AMM com Concentrated Liquidity

**O que é**: DEX com modelo de liquidez concentrada (similar ao Uniswap v3)

**Decisões de produto interessantes**:

| Decisão | Escolha | Por quê |
|---------|---------|---------|
| Pool | Shared object | Necessário para swaps |
| LP Positions | NFTs owned | Cada LP tem sua posição |
| Price ranges | On-chain | Parte da lógica de liquidez |
| APR calculation | Off-chain | Cálculo pesado, não crítico |

**Como isso afeta UX**:
- Swap: ~400ms (consensus path)
- Ver posição: instantâneo (indexador)
- Adicionar liquidez: ~400ms
- Transferir LP NFT: ~250ms (fast path!)

### Turbos: Vaults Automatizados

**O que é**: Estratégias automatizadas de yield

**Decisões de produto interessantes**:

| Feature | Design | Impacto em UX |
|---------|--------|---------------|
| Vault shares | Owned tokens | Usuário controla saída |
| Rebalancing | Automático (keeper) | Sem ação do usuário |
| Strategy params | Governance | Transparente, verificável |
| Performance fees | On-chain | Trust minimized |

---

## 8. UX Patterns: Web3 que não parece Web3

### O ideal: Abstração de complexidade

```
┌─────────────────────────────────────────────────────────────────┐
│              CAMADAS DE ABSTRAÇÃO                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Usuário]                                                     │
│   "Quero trocar ETH por USDC"                                   │
│        │                                                        │
│        ▼                                                        │
│   [Frontend]                                                    │
│   - Mostra preço                                                │
│   - Estima gas                                                  │
│   - Simula TX                                                   │
│        │                                                        │
│        ▼                                                        │
│   [SDK]                                                         │
│   - Monta TX                                                    │
│   - Encontra melhor rota                                        │
│   - Gerencia nonces                                             │
│        │                                                        │
│        ▼                                                        │
│   [Smart Contract]                                              │
│   - Executa swap                                                │
│   - Verifica slippage                                           │
│   - Transfere tokens                                            │
│                                                                  │
│   Usuário não precisa saber nada disso ↑                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Patterns que funcionam

| Pattern | Descrição | Exemplo |
|---------|-----------|---------|
| **Sponsored transactions** | Protocolo paga gas | Primeiros swaps grátis |
| **Meta-transactions** | Assina off-chain, executa depois | Gasless approvals |
| **Session keys** | Aprova ações limitadas | Games, DeFi automatizado |
| **Progressive decentralization** | Começa centralizado, decentraliza com o tempo | Governança gradual |
| **Social login + MPC** | Login com Google, wallet abstracted | Onboarding Web2 |

### Sui-specific: O que já é melhor

| Pain Point Web3 | Como Sui resolve |
|-----------------|------------------|
| Approve + Transfer (2 TXs) | Objeto ownership (1 TX) |
| Gas estimation falha | Simulação precisa via dry run |
| NFT approval risks | Transfer controlado pelo módulo |
| High gas spikes | Paralelismo reduz contenção |

---

## 9. Framework de Decisão para Builders

### Antes de escrever código, responda:

#### 1. Propriedade
- Quem é dono de cada asset?
- Quem pode transferir/modificar?
- O que acontece em disputes?

#### 2. Estado
- O que precisa ser on-chain?
- O que pode ser indexado/cached?
- Qual a fonte de verdade?

#### 3. Performance
- Qual latência é aceitável para cada ação?
- Onde usar fast path vs consensus path?
- Como minimizar contenção?

#### 4. Custo
- Quem paga gas?
- Como otimizar storage?
- Existe sponsor model?

#### 5. Segurança
- O que acontece se der bug?
- Upgrade é possível?
- Quem tem poder de admin?

#### 6. UX
- Como é o onboarding?
- Quantas ações para completar uma tarefa?
- O usuário entende o que está acontecendo?

---

## 10. Erros Comuns de Builders

### 1. "Blockchain para tudo"

```
❌ "Vou armazenar imagens on-chain"
   → Gas $$$, lento, desnecessário

✅ "Imagens no Walrus, referência on-chain"
   → Verificável, barato, rápido
```

### 2. "Web2 mindset com gas"

```
❌ "Cada clique é uma transação"
   → UX horrível, caro

✅ "Batch ações, minimize TXs"
   → Programmable Transaction Blocks
```

### 3. "Shared object para tudo"

```
❌ "Todas as posições em um registro compartilhado"
   → Gargalo massivo

✅ "Cada usuário tem seu objeto owned"
   → Paralelo, escalável
```

### 4. "Ignorar indexação"

```
❌ "Query on-chain para histórico"
   → Lento, caro, limitado

✅ "Indexador para queries, chain para TX"
   → Rápido, flexível
```

### 5. "Copiar Ethereum patterns"

```
❌ "approve() antes de cada ação"
   → Em Sui não precisa, objeto é passado direto

✅ "User passa o objeto na TX"
   → Uma TX só, mais seguro
```

---

## 11. Checkpoint do Dia 3

Ao final deste dia, o builder deve conseguir responder:

- [ ] Quais as diferenças fundamentais entre Web2 e Web3?
- [ ] Como decidir o que fica on-chain vs off-chain?
- [ ] O que é Walrus e quando usar?
- [ ] Como Sui Bridge funciona (lock and mint)?
- [ ] Por que as decisões de ownership são decisões de produto?
- [ ] Quais patterns de UX abstraem complexidade?
- [ ] Como Cetus e DeepBook fizeram trade-offs de design?

---

## Mini-desafio

> Para a DEX que estamos construindo no bootcamp:
>
> 1. Liste todos os "objetos" do sistema (Pool, LP Token, etc.)
> 2. Para cada um, decida: shared ou owned? Por quê?
> 3. Liste o que fica on-chain vs off-chain
> 4. Desenhe o fluxo de um swap do ponto de vista do usuário
> 5. Identifique: onde a UX pode frustrar? Como mitigar?

---

## Próximo: Dia 4

Vamos mergulhar fundo em **DeFi como engenharia**: AMMs, pools, LP tokens, e por que Move reduz o espaço de erro.
