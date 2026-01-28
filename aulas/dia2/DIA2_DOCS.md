# Dia 2 — Documentação Técnica Complementar

> **Objetivo**: Material de apoio sobre consenso, object model e dúvidas técnicas profundas
> **Foco**: Perguntas de arquitetura, segurança, escalabilidade e alternativas

---

## 📚 Índice de Recursos

| Tópico | Documentação Oficial |
|--------|---------------------|
| Object Model | [Sui Object Model](https://docs.sui.io/concepts/object-model) |
| Consenso Mysticeti | [Mysticeti Announcement](https://blog.sui.io/mysticeti-consensus-latency/) |
| Shared Objects | [Shared vs Owned](https://docs.sui.io/concepts/object-model/shared-objects) |
| Transaction Lifecycle | [Transaction Lifecycle](https://docs.sui.io/concepts/transactions) |

---

## 🧠 Dúvidas Frequentes — Consenso

### "O que exatamente é um DAG e por que Sui usa?"

**DAG = Directed Acyclic Graph** (Grafo Acíclico Direcionado)

Em vez de uma blockchain linear (bloco → bloco → bloco), o DAG permite:

```
     ┌─────┐
     │ B1  │
     └──┬──┘
        │
   ┌────┴────┐
   ↓         ↓
┌─────┐   ┌─────┐
│ B2  │   │ B3  │    ← Blocos paralelos!
└──┬──┘   └──┬──┘
   │         │
   └────┬────┘
        ↓
     ┌─────┐
     │ B4  │
     └─────┘
```

**Vantagem**: Validadores podem propor blocos concorrentemente, não precisam esperar um pelo outro.

**Narwhal** usa DAG para organizar transações antes de ordená-las com **Mysticeti**.

---

### "Qual a diferença entre Bullshark e Mysticeti?"

| Aspecto | Bullshark (antigo) | Mysticeti (atual) |
|---------|-------------------|-------------------|
| Rounds de consenso | 4+ rounds (wave-based) | 3 rounds |
| Latência | ~2-3 segundos | ~370-390ms |
| Votação | Explícita por round | Via referências de bloco |
| CPU dos validadores | Mais pesado | Otimizado |

**Mysticeti** eliminou a necessidade de "waves" de votação, reduzindo latência em 80%.

---

### "Se Mysticeti é tão rápido, por que ainda tem diferença entre fast path e consensus path?"

Porque são mecanismos **diferentes**:

| Path | O que faz | Latência |
|------|-----------|----------|
| Fast Path | Bypass total de consenso | ~250ms |
| Consensus Path (Mysticeti) | Consenso BFT otimizado | ~400ms |

**Fast path** não usa Mysticeti — é uma otimização separada para owned objects que não precisam de ordenação global.

---

### "Como Sui garante que fast path é seguro sem consenso?"

**Insight chave**: Owned objects são **single-writer**.

```
Owned Object: NFT-123
Owner: 0xABC...

Só 0xABC pode modificar NFT-123
→ Não existe conflito possível
→ Não precisa ordenação
→ Só precisa verificar assinatura do owner
```

Os validadores verificam:
1. Assinatura do owner é válida?
2. Versão do objeto está correta?
3. Transação é well-formed?

Se sim → executa imediatamente, sem esperar outros validadores concordarem em ordem.

---

## 🧠 Dúvidas Frequentes — Object Model

### "Por que Ethereum não consegue a mesma performance?"

**Porque o modelo de conta não permite declaração explícita de acesso.**

Em Ethereum:
```solidity
function transfer(address to, uint256 amount) external {
    // Modifica balances[msg.sender] e balances[to]
    // MAS o sistema não sabe quais addresses serão afetados
    // até EXECUTAR o código
}
```

Em Sui:
```move
public fun transfer_coin(coin: Coin<SUI>, recipient: address) {
    // coin é declarado ANTES da execução
    // Sistema sabe exatamente qual objeto será modificado
}
```

**Sui**: Declaração estática → paralelismo possível
**Ethereum**: Descoberta dinâmica → serialização necessária

---

### "Imutável (&Pool) vs Mutável (&mut Pool) — qual a diferença no consenso?"

| Referência | Consenso? | Pode paralelo? |
|------------|-----------|----------------|
| `&Pool` (imutável) | Dependendo do contexto | Sim, múltiplas leituras paralelas |
| `&mut Pool` (mutável) | Sim, se shared | Não, serializado |

**Detalhe importante**: Mesmo `&Pool` (leitura) de um shared object passa por consenso porque precisa garantir que você está lendo a versão correta **após** todas as mutações anteriores.

```move
// Leitura de shared object ainda passa por consenso
// Porque precisa saber: qual versão do pool ler?
public fun get_reserves(pool: &Pool): (u64, u64) {
    (balance::value(&pool.reserve_a), balance::value(&pool.reserve_b))
}
```

---

### "Posso converter um owned object para shared depois?"

**Sim**, mas é **irreversível**.

```move
// Transformar owned em shared
public fun share_object<T: key>(obj: T) {
    transfer::share_object(obj);
}

// AVISO: Uma vez shared, sempre shared
// Não existe unshare_object()
```

**Trade-off**: Flexibilidade vs performance permanente.

---

## 🔍 Dúvidas Avançadas — Segurança

### "E se um validador malicioso tentar reordenar transações?"

**Mysticeti é Byzantine Fault Tolerant (BFT).**

- Tolera até 1/3 de validadores maliciosos
- Requer 2/3 + 1 para confirmar consenso
- Validador malicioso não consegue:
  - Criar transações falsas (precisa assinatura do user)
  - Reverter transações confirmadas
  - Modificar ordem após commit

**O que um validador malicioso PODE fazer**:
- Censurar temporariamente (não incluir TX)
- Votar lento (delay)

**Mitigação**: Múltiplos validadores → se um censura, outros incluem.

---

### "O que impede double-spend em fast path sem consenso?"

**Object versioning + quorum certificates.**

```
NFT-123 versão 5
│
├─ TX1: Transfer para Alice (assinado por owner)
├─ TX2: Transfer para Bob (assinado por owner)   ← Tentativa de double-spend
│
└─ Validadores checam versão:
   - TX1 usa versão 5 → OK, executa, NFT vira versão 6
   - TX2 usa versão 5 → ERRO: versão já não existe
```

Cada objeto tem uma versão. Transação só executa se a versão declarada bate com a atual.

---

### "Se shared objects são gargalo, por que não fazer tudo off-chain?"

**Trade-off clássico: descentralização vs performance.**

| Abordagem | Prós | Contras |
|-----------|------|---------|
| Tudo on-chain (shared) | Trustless, verificável | Gargalo |
| Matching off-chain + settlement on-chain | Rápido | Precisa confiar no matcher |
| Tudo off-chain | Super rápido | Não é DeFi, é TradFi |

**Solução prática**: Híbrido.
- Operações críticas (swap, liquidação): on-chain
- Leitura, simulação, UI: off-chain via indexador

---

## 🔍 Dúvidas Avançadas — Escalabilidade

### "Qual o limite teórico de TPS em Sui?"

**Resposta honesta**: Depende do mix de transações.

| Cenário | TPS estimado |
|---------|--------------|
| 100% owned (fast path) | 100k-300k+ |
| 100% shared (1 hot object) | ~1k-5k |
| Mix realista (DeFi) | 10k-50k |

**Gargalo real**: Não é o consenso, é o **hot shared object**.

Se todo mundo faz swap no mesmo pool, você está serializando tudo naquele pool.

---

### "Como escalar um AMM que é naturalmente um hot object?"

**Estratégias usadas em produção:**

1. **Sharding de pools**
   - Em vez de 1 pool ETH/USDC, ter N pools
   - Usuário roteia para pool menos congestionado

2. **Batch auctions**
   - Coletar múltiplos swaps off-chain
   - Executar em batch on-chain
   - Menos TXs, mesma funcionalidade

3. **Intent-based**
   - Usuário declara "quero comprar X por Y"
   - Solver encontra melhor execução
   - Settlement on-chain

4. **Optimistic execution**
   - Executar provisoriamente
   - Confirmar depois
   - Resolver conflitos por arbitragem

---

### "Se eu minimizar shared objects, perco atomicidade?"

**Sim, parcialmente.**

```move
// Atômico: tudo em uma TX
public fun swap_and_stake(pool: &mut Pool, staking: &mut StakingPool, ...) {
    let coins = swap(pool, ...);
    stake(staking, coins);
    // Se stake falha, swap também reverte
}

// Não atômico: TXs separadas
// TX1: swap() → pode suceder
// TX2: stake() → pode falhar
// Resultado: swap executou mas stake não
```

**Trade-off**: Atomicidade vs paralelismo.

**Mitigação**: Programmable Transaction Blocks (PTB) permitem atomicidade dentro de uma TX mesmo tocando múltiplos shared objects.

---

## 🔍 Dúvidas Avançadas — Custos

### "Quanto mais caro é usar shared object?"

**Números aproximados** (variam por rede e congestionamento):

| Tipo de TX | Gas relativo |
|------------|--------------|
| Fast path (owned only) | 1x (base) |
| Consensus path (1 shared) | 1.5-2x |
| Consensus path (hot object) | 2-3x + possível retry |
| Retry por versão mismatch | 2x o custo original |

**Implicação para produto**: Se seu protocolo tem muitos retries, UX degrada E custo sobe.

---

### "Quem paga o custo de consenso?"

**O usuário que submete a TX.**

- Gas cover computação + storage + consenso overhead
- Se TX falha por versão mismatch, usuário paga gas parcial
- Retry = nova TX = novo gas

**Implicação de design**: Minimize contenção para reduzir retries.

---

## 📊 Comparativo Aprofundado: Ethereum vs Sui

| Aspecto | Ethereum | Sui |
|---------|----------|-----|
| **Modelo** | Account-centric | Object-centric |
| **Estado** | Global compartilhado | Objetos independentes |
| **Paralelismo** | Limitado (access lists) | Nativo |
| **Consenso** | PoS + finality gadget | DAG + BFT |
| **Latência** | ~12s (slot) + finality | ~250-400ms |
| **TPS** | 15-30 | 10k-100k+ |
| **Smart contracts** | Solidity | Move |
| **Reentrancy** | Possível | Impossível by design |
| **Approval flow** | approve() + transferFrom() | Objeto ownership direto |

### Por que a diferença de arquitetura importa

**Ethereum foi construído em 2015** para um mundo onde:
- Contratos eram simples
- Usuários eram poucos
- 15 TPS era suficiente

**Sui foi construído em 2022** aprendendo com:
- DeFi complexo precisa de throughput
- Games precisam de latência
- Scale > descentralização absoluta (para alguns use cases)

---

## 🎯 Checklist de Revisão — Dia 2

### Consenso
- [ ] O que é DAG e por que Sui usa?
- [ ] Qual a função de Narwhal vs Mysticeti?
- [ ] Por que Mysticeti é mais rápido que Bullshark?

### Object Model
- [ ] Por que Ethereum não consegue paralelo nativo?
- [ ] Qual a diferença de `&Pool` vs `&mut Pool` no consenso?
- [ ] Owned pode virar shared? E o contrário?

### Performance
- [ ] Fast path vs consensus path — quando cada um?
- [ ] O que causa contenção em shared objects?
- [ ] Como escalar um AMM que é naturalmente shared?

### Segurança
- [ ] Como fast path evita double-spend?
- [ ] BFT tolera quantos validadores maliciosos?
- [ ] Object versioning resolve qual problema?

---

## 📎 Links Técnicos

| Recurso | Link |
|---------|------|
| Mysticeti Paper | [Paper Acadêmico](https://arxiv.org/abs/2310.14821) |
| Narwhal & Tusk | [Paper Original](https://arxiv.org/abs/2105.11827) |
| Sui Object Model | [Documentação](https://docs.sui.io/concepts/object-model) |
| Transaction Lifecycle | [Docs](https://docs.sui.io/concepts/transactions/transaction-lifecycle) |

---

## Próximos Passos

**Para aprofundar**:
1. Leia o blog post de lançamento do Mysticeti
2. Experimente no explorer: veja a diferença de tempo entre TXs owned-only vs shared
3. Use `sui client object <ID>` para ver versão de objetos

**Para o Dia 3**:
Vamos subir para nível de produto: como essas decisões técnicas impactam UX e como criar produtos Web3 que não parecem Web3.
