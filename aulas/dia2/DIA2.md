# Dia 2 — Consenso + Object Model

> **Duração**: ~1:30-1:50 de conteúdo técnico
> **Público**: Builders que entendem Move básico e ownership
> **Objetivo**: Conectar decisões de modelagem com arquitetura de consenso e entender por que Sui escala

---

## Frase de Abertura

> "Ontem vocês aprenderam a pensar em objetos e ownership. Hoje vamos entender **por que** essas decisões importam — e como elas conversam com validadores, consenso e RPC."

---

## 1. Motivação: Por que consenso importa para builders?

### O problema que ninguém fala

A maioria dos builders trata consenso como "coisa de infra". Deploy no testnet, funciona, pronto.

**O problema**: Suas decisões de modelagem impactam diretamente:
- **Latência** da transação
- **Custo** de gas
- **Escalabilidade** do protocolo
- **UX** do usuário final

### O shift mental do Dia 2

| Antes | Depois |
|-------|--------|
| "Consenso é problema de validador" | "Meu código determina qual path de consenso usar" |
| "Shared object é só um tipo de objeto" | "Shared object força consenso global" |
| "Sui é rápido" | "Sui é rápido **se** você modelar certo" |

---

## 2. Arquitetura de Consenso: Visão Geral

### A evolução do consenso em Sui

```
┌─────────────────────────────────────────────────────────────────┐
│                    EVOLUÇÃO DO CONSENSO SUI                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Narwhal + Bullshark (2022-2024)                               │
│   └─ DAG-based mempool + BFT consensus                          │
│   └─ Latência: ~2-3 segundos                                    │
│                                                                  │
│              ↓ Julho 2024                                       │
│                                                                  │
│   Mysticeti (atual)                                             │
│   └─ DAG-based BFT otimizado                                    │
│   └─ Latência: ~370-390ms                                       │
│   └─ 80% de redução de latência                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Componentes fundamentais

| Componente | Função | Impacto para Builder |
|------------|--------|---------------------|
| **Narwhal** | Mempool distribuído (DAG) | Organiza transações em paralelo |
| **Bullshark** | Ordenação de blocos | Define sequência para shared objects |
| **Mysticeti** | Consenso otimizado | Reduz rounds de mensagem (3 rounds) |

---

## 3. O Modelo de Objetos: Por que isso muda tudo

### Ethereum vs Sui: Arquitetura Fundamental

```
┌─────────────────────────────────────────────────────────────────┐
│                    ETHEREUM (Account Model)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Estado Global Compartilhado                                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  Conta A: 10 ETH  │  Conta B: 5 ETH  │  Conta C: 20 ETH │   │
│   └─────────────────────────────────────────────────────────┘   │
│                          ↑                                       │
│               Todas as transações competem                       │
│               pelo mesmo estado global                           │
│                                                                  │
│   → Processamento SEQUENCIAL                                    │
│   → 15-30 TPS                                                   │
│   → Congestionamento = Gas alto                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    SUI (Object Model)                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Objetos Independentes                                         │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│   │ Object A │  │ Object B │  │ Object C │  │ Object D │       │
│   │ owner: X │  │ owner: Y │  │ owner: Z │  │ shared   │       │
│   └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│        ↑              ↑              ↑              ↑           │
│        │              │              │              │           │
│   Processamento PARALELO (A, B, C)    Consenso (D)              │
│                                                                  │
│   → 10k-100k+ TPS teórico                                       │
│   → Latência sub-segundo                                        │
│   → Gas proporcional ao objeto                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Por que o modelo de objetos permite paralelismo

**Ethereum**: Precisa processar sequencialmente porque qualquer transação pode afetar qualquer conta. O sistema não sabe antecipadamente quais contas serão modificadas.

**Sui**: Cada transação **declara explicitamente** quais objetos vai tocar. Se duas transações tocam objetos diferentes, elas podem executar em paralelo.

```move
// Em Sui, você declara os inputs da transação
// O runtime sabe ANTES da execução quais objetos serão usados
public fun swap(
    pool: &mut Pool,        // Este objeto específico
    coin_in: Coin<A>,       // Este objeto específico
    ctx: &mut TxContext
): Coin<B> {
    // ...
}
```

---

## 4. Fast Path vs Consensus Path

### O mecanismo que define performance

Sui não usa o mesmo caminho para todas as transações. Existem dois paths:

```
┌─────────────────────────────────────────────────────────────────┐
│              DUAL PATH PROCESSING                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Transação                                                     │
│       │                                                         │
│       ▼                                                         │
│   ┌────────────────────┐                                        │
│   │ Envolve APENAS     │                                        │
│   │ owned objects?     │                                        │
│   └────────────────────┘                                        │
│       │           │                                             │
│      SIM         NÃO (shared objects)                           │
│       │           │                                             │
│       ▼           ▼                                             │
│   ┌────────┐  ┌────────────┐                                    │
│   │ FAST   │  │ CONSENSUS  │                                    │
│   │ PATH   │  │ PATH       │                                    │
│   └────────┘  └────────────┘                                    │
│       │           │                                             │
│   ~250ms      ~390-500ms                                        │
│   Paralelo    Serializado                                       │
│   Mais barato Mais caro                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Fast Path (Owned Objects)

**Quando**: Transação envolve apenas objetos owned ou immutable.

**Por que é rápido**:
- Não precisa ordenação global
- Só o owner pode modificar → não há conflito possível
- Validadores podem processar em paralelo
- Finalidade em ~250ms

**Exemplo**:
```move
// Fast path: transferência simples de NFT owned
public fun transfer_nft(nft: NFT, recipient: address) {
    transfer::transfer(nft, recipient);
}
// Só o owner pode chamar, só um objeto envolvido
// → Fast path automático
```

### Consensus Path (Shared Objects)

**Quando**: Transação toca pelo menos um shared object.

**Por que é necessário**:
- Múltiplos usuários podem tentar modificar ao mesmo tempo
- Precisa ordenação para evitar conflitos
- Passa por Mysticeti para sequenciamento

**Exemplo**:
```move
// Consensus path: swap em AMM
public fun swap(pool: &mut Pool, coin_in: Coin<A>): Coin<B> {
    // pool é shared object
    // Múltiplos usuários podem chamar simultaneamente
    // → Precisa consenso para ordenar
}
```

### Trade-offs em números reais

| Aspecto | Fast Path | Consensus Path |
|---------|-----------|----------------|
| Latência | ~250ms | ~390-500ms |
| Throughput | Massivamente paralelo | Limitado pelo consenso |
| Gas | Base | +50-100% (estimativa) |
| Conflito | Impossível | Possível (retry) |

---

## 5. Como SDK e RPC Conectam com Validadores

### Fluxo completo de uma transação

```
┌─────────────────────────────────────────────────────────────────┐
│                FLUXO TRANSAÇÃO END-TO-END                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Frontend/SDK]                                                │
│        │                                                        │
│        │ 1. Monta transação (declara objetos)                   │
│        ▼                                                        │
│   [RPC Node]                                                    │
│        │                                                        │
│        │ 2. Valida sintaxe, simula (opcional)                   │
│        │ 3. Identifica: owned-only ou shared?                   │
│        ▼                                                        │
│   [Validadores]                                                 │
│        │                                                        │
│        ├─ Se owned-only → Fast Path                             │
│        │   └─ Quorum de assinaturas                             │
│        │   └─ Finalidade imediata                               │
│        │                                                        │
│        └─ Se shared → Consensus Path                            │
│            └─ Narwhal (mempool DAG)                             │
│            └─ Mysticeti (ordenação)                             │
│            └─ Commit após consenso                              │
│        │                                                        │
│        ▼                                                        │
│   [State Update]                                                │
│        │                                                        │
│        │ 4. Objetos atualizados com nova versão                 │
│        ▼                                                        │
│   [Indexador] → [Frontend atualiza]                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### O que o SDK faz por baixo dos panos

```typescript
// Quando você faz isso no frontend:
const tx = new Transaction();
tx.moveCall({
    target: `${PACKAGE_ID}::pool::swap`,
    arguments: [
        tx.object(POOL_ID),      // SDK detecta: shared object
        tx.object(COIN_ID),      // SDK detecta: owned object
    ],
});

// O SDK automaticamente:
// 1. Busca metadata dos objetos via RPC
// 2. Identifica ownership de cada objeto
// 3. Monta transação com gas adequado
// 4. Roteia para validadores corretos
```

### RPC: A ponte entre você e o consenso

| Método RPC | O que faz | Quando usar |
|------------|-----------|-------------|
| `sui_getObject` | Busca estado atual do objeto | Antes de montar TX |
| `sui_dryRunTransactionBlock` | Simula execução | Validar antes de assinar |
| `sui_executeTransactionBlock` | Submete para validadores | Executar TX |
| `sui_getTransactionBlock` | Busca resultado | Confirmar finalização |

---

## 6. Estudo de Caso: Pool Bem Desenhada vs Mal Desenhada

### Pool Mal Desenhada: Tudo Shared

```move
// ❌ ANTI-PATTERN: Tudo compartilhado
module bad_pool::pool {
    
    // Pool é shared (OK, necessário)
    public struct Pool has key {
        id: UID,
        reserve_a: Balance<A>,
        reserve_b: Balance<B>,
    }
    
    // LP Positions também são shared (PROBLEMA!)
    public struct LPRegistry has key {
        id: UID,
        positions: Table<address, LPPosition>,  // Gargalo global
    }
    
    public struct LPPosition has store {
        amount: u64,
        last_claim: u64,
    }
    
    // Adicionar liquidez toca LPRegistry shared
    public fun add_liquidity(
        pool: &mut Pool,
        registry: &mut LPRegistry,  // Shared! Serializa TUDO
        coin_a: Coin<A>,
        coin_b: Coin<B>,
        ctx: &mut TxContext
    ) {
        // Qualquer add_liquidity de qualquer usuário
        // passa pelo mismo registro
        // → Gargalo massivo
    }
}
```

**Problemas**:
- Todo `add_liquidity` passa por consenso
- Mesmo usuários diferentes competem pelo mesmo objeto
- Escalabilidade zero sob carga

### Pool Bem Desenhada: Híbrido Inteligente

```move
// ✅ PATTERN CORRETO: Shared mínimo
module good_pool::pool {
    
    // Apenas o pool é shared (necessário para swaps)
    public struct Pool has key {
        id: UID,
        reserve_a: Balance<A>,
        reserve_b: Balance<B>,
        total_lp_supply: u64,
    }
    
    // LP Tokens são OWNED por cada usuário
    public struct LPToken has key, store {
        id: UID,
        pool_id: ID,        // Referência ao pool
        amount: u64,
        deposited_at: u64,
    }
    
    // Add liquidity: toca pool (shared) mas cria LP owned
    public fun add_liquidity(
        pool: &mut Pool,
        coin_a: Coin<A>,
        coin_b: Coin<B>,
        ctx: &mut TxContext
    ): LPToken {  // Retorna objeto OWNED
        // Minta LP token para o user
        // Cada user tem seu próprio LPToken
        // Operações no LPToken são fast path!
        LPToken {
            id: object::new(ctx),
            pool_id: object::id(pool),
            amount: calculate_lp_amount(...),
            deposited_at: tx_context::epoch(ctx),
        }
    }
    
    // Consultar posição: usa LPToken owned
    // → Fast path! Não toca shared object
    public fun get_position_value(
        lp: &LPToken,
        pool: &Pool  // Só leitura!
    ): u64 {
        // Calcula valor sem mutar pool
        // &Pool (imutável) não força consenso
    }
}
```

**Vantagens**:
- Swaps: consenso (necessário)
- Add/remove liquidity: consenso (toca pool)
- Consultar posição: **fast path** (só owned + leitura)
- Transferir LP: **fast path** (só owned)

### Comparativo de Escalabilidade

| Operação | Pool Ruim | Pool Boa |
|----------|-----------|----------|
| Swap | Consenso | Consenso |
| Add Liquidity | Consenso + Gargalo | Consenso |
| Check Position | Consenso (!) | Fast Path ✅ |
| Transfer LP | Consenso (!) | Fast Path ✅ |
| 1000 users simultâneos | Gargalo total | Escala bem |

---

## 7. Por que Shared Objects Mal Usados Viram Gargalo

### O mecanismo de contenção

Quando múltiplas transações tentam modificar o mesmo shared object:

```
┌─────────────────────────────────────────────────────────────────┐
│              CONTENÇÃO EM SHARED OBJECTS                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   T1 ──┐                                                        │
│   T2 ──┼──→ Shared Object X ──→ Consenso ordena: T1, T3, T2    │
│   T3 ──┘                                                        │
│                                                                  │
│   Problema: Se T1, T2, T3 são executadas sequencialmente,       │
│   você perde o benefício de paralelismo do Sui                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Cenários de degradação

| Cenário | O que acontece | Latência |
|---------|----------------|----------|
| 1 shared object, 1 TX | Normal | ~400ms |
| 1 shared object, 100 TXs | Serialização massiva | 100x pior |
| 10 shared objects independentes | Paralelismo parcial | ~400ms cada grupo |

### A regra de ouro

> **Se você pode evitar shared, evite. Se precisa de shared, minimize a superfície.**

---

## 8. Impacto em Produto e UX

### Latência percebida pelo usuário

| Ação do usuário | Design ruim | Design bom |
|-----------------|-------------|------------|
| Ver saldo LP | 400ms+ (shared) | <100ms (indexed) |
| Transferir LP | 400ms+ (shared) | 250ms (fast path) |
| Fazer swap | 400ms | 400ms |
| Aprovar token | Desnecessário em Sui | Desnecessário em Sui |

### Custo real de gas

- **Fast path**: Gas base
- **Consensus path**: Gas base + overhead de consenso
- **Contenção alta**: Possível retry = mais gas

### UX de retry

Se muitos usuários tentam modificar o mesmo shared object, alguns podem receber:
- Erro de versão (object changed)
- Necessidade de rebuild da transação
- Retry com novo estado

**Mitigação**: Design que minimize contenção.

---

## 9. Erros Comuns de Builders

### 1. Shared por conveniência

```move
// ❌ "Vou usar shared porque é mais fácil de acessar"
public struct UserSettings has key {
    id: UID,
    settings: Table<address, Setting>,  // Por que shared??
}

// ✅ Cada user tem seu próprio objeto
public struct UserSettings has key {
    id: UID,
    theme: String,
    notifications: bool,
}
```

### 2. Ignorar leitura vs escrita

```move
// ❌ Sempre pega &mut mesmo quando só lê
public fun get_price(pool: &mut Pool): u64 {  // Por que mut?
    pool.reserve_a / pool.reserve_b
}

// ✅ Leitura não precisa de &mut
public fun get_price(pool: &Pool): u64 {  // Imutável!
    pool.reserve_a / pool.reserve_b
}
// &Pool pode ser chamado em paralelo com outras leituras
```

### 3. Não pensar em versioning

```move
// Shared objects têm versão
// Se você monta TX com versão V1 e objeto mudou para V2:
// → TX falha com "object version mismatch"

// Mitigação: design que minimize janela de conflito
```

---

## 10. Checkpoint do Dia 2

Ao final deste dia, o builder deve conseguir responder:

- [ ] Como Mysticeti reduziu latência de ~2s para ~400ms?
- [ ] Por que modelo de objetos permite paralelismo que Ethereum não tem?
- [ ] Qual a diferença entre fast path e consensus path?
- [ ] Como identificar se uma transação vai usar fast path ou consensus?
- [ ] Por que LPRegistry compartilhado é anti-pattern?
- [ ] Como SDK identifica qual path usar?
- [ ] O que acontece quando há contenção em shared objects?

---

## Mini-desafio

> Analise o pool que você vai construir para a DEX do bootcamp:
>
> 1. Quais objetos **precisam** ser shared?
> 2. Quais objetos podem ser owned por usuário?
> 3. Desenhe o fluxo de uma transação de swap mostrando:
>    - Quais componentes passam por consenso
>    - Quais podem ser paralelos
> 4. Estime: se 1000 usuários fizerem swap simultâneo, onde está o gargalo?

---

## Próximo: Dia 3

Vamos subir mais um nível: **decisões de produto**. Como essas escolhas técnicas impactam UX, e como pensar em Web2 → Web3 sem perder o usuário.
