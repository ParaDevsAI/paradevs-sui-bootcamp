# Dia 3 — Documentação Técnica Complementar

> **Objetivo**: Material de apoio sobre transição Web2→Web3, Walrus, bridges, e decisões de produto
> **Foco**: Perguntas de arquitetura, segurança, escalabilidade e alternativas

---

## 📚 Índice de Recursos

| Tópico | Documentação Oficial |
|--------|---------------------|
| Walrus | [walrus.xyz](https://walrus.xyz) |
| Sui Bridge | [bridge.sui.io](https://bridge.sui.io) |
| DeepBook | [deepbook.tech](https://deepbook.tech) |
| Cetus | [cetus.zone](https://www.cetus.zone) |
| Turbos | [turbos.finance](https://turbos.finance) |

---

## 🧠 Dúvidas Frequentes — Web2 vs Web3

### "Posso usar banco de dados junto com blockchain?"

**Sim, e você deve.**

A abordagem híbrida é padrão em produção:

```
┌─────────────────────────────────────────────────────────────────┐
│            ARQUITETURA HÍBRIDA TÍPICA                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Sui Blockchain]                                              │
│   └── Propriedade, transfers, regras críticas                   │
│                                                                  │
│   [Indexador/Postgres]                                          │
│   └── Queries rápidas, histórico, analytics                     │
│                                                                  │
│   [Walrus]                                                      │
│   └── Arquivos grandes, metadados                               │
│                                                                  │
│   [Redis/Cache]                                                 │
│   └── Preços em tempo real, sessões                             │
│                                                                  │
│   [CDN tradicional]                                             │
│   └── Frontend, assets estáticos                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Regra**: Blockchain é fonte de verdade para ownership. O resto é otimização.

---

### "Por que não armazenar tudo on-chain se Sui é rápido?"

**Custo e eficiência.**

| Operação | Custo aproximado |
|----------|------------------|
| Armazenar 1KB on-chain | ~0.01-0.1 SUI |
| Armazenar 1MB on-chain | ~10-100 SUI (!) |
| Armazenar 1MB no Walrus | Fração de centavo |

**Além do custo**: Cada byte on-chain precisa ser replicado por todos os validadores. É desperdício para dados que não precisam de consenso.

---

### "Como garantir que dados off-chain são confiáveis?"

**Commitment on-chain + verificação.**

```move
// On-chain: armazena hash do dado off-chain
public struct Document has key {
    id: UID,
    content_hash: vector<u8>,  // SHA256 do conteúdo
    walrus_blob_id: String,    // Onde está armazenado
}

// Verificação: qualquer um pode checar
// hash(conteúdo_do_walrus) == content_hash
```

Padrão comum:
1. Armazena dado no Walrus
2. Calcula hash
3. Publica hash on-chain
4. Qualquer um pode verificar integridade

---

## 🧠 Dúvidas Frequentes — Walrus

### "Qual a diferença entre Walrus e IPFS?"

| Aspecto | IPFS | Walrus |
|---------|------|--------|
| Persistência | Não garantida (garbage collection) | Garantida (incentivos econômicos) |
| Incentivos | Nenhum nativo | WAL token + staking |
| Integração Sui | Nenhuma | Nativa |
| Verificação | Content-addressing | On-chain proof of availability |
| Redundância | Pinning manual | Erasure coding automático |

**Resumo**: Walrus é IPFS com incentivos econômicos e integração nativa com Sui.

---

### "O que é erasure coding (Red Stuff)?"

**Técnica para armazenar dados de forma distribuída e resiliente.**

```
Arquivo original: "Hello World" (100KB)

┌─────────────────────────────────────────────────────────────────┐
│                 ERASURE CODING                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Original: [█████████████████████████] 100KB                   │
│                                                                  │
│   Dividido + Codificado:                                        │
│   [Fragment 1] [Fragment 2] [Fragment 3] ... [Fragment N]       │
│                                                                  │
│   Distribuído para storage nodes:                               │
│   Node A: [F1, F5, F9]                                          │
│   Node B: [F2, F6, F10]                                         │
│   Node C: [F3, F7, F11]                                         │
│   ...                                                           │
│                                                                  │
│   Recuperação: precisa de ~2/3 dos fragmentos                   │
│   Se Node B cai → ainda recupera do resto                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Vantagem**: Replicação ~4.5x (vs 3x do IPFS), com mesma resiliência.

---

### "Quanto custa usar Walrus?"

**Modelo de custo**:
- Pagamento em WAL ou SUI
- Preço por GB/mês
- Storage é "programmable asset" — pode transferir, revender, etc.

**Para builders**: Muito mais barato que on-chain, comparável a cloud storage tradicional.

---

## 🧠 Dúvidas Frequentes — Bridges

### "Por que bridges são os maiores alvos de hacks?"

**Porque concentram valor e têm superfície de ataque grande.**

| Vetor de ataque | Exemplos reais | Mitigação |
|-----------------|----------------|-----------|
| Bug no contrato | Wormhole, Ronin | Auditorias, formal verification |
| Key compromise | Ronin (5 de 9 keys) | Threshold mais alto, MPC |
| Oracle malicioso | Multichain | Validadores descentralizados |
| Replay attack | Nomad | Nonces, domain separation |

**Sui Bridge mitiga** com:
- Validadores são os mesmos do Sui (skin in the game)
- Threshold de 2/3 para aprovar
- Native integration (não é third-party)

---

### "Lock and mint vs burn and mint?"

| Mecanismo | Como funciona | Quando usar |
|-----------|---------------|-------------|
| **Lock and Mint** | Trava original, emite wrapped | Assets de outra chain |
| **Burn and Mint** | Queima na origem, emite na destino | Assets nativos do protocolo |

**Sui Bridge usa Lock and Mint** para ETH/WETH porque ETH é nativo do Ethereum.

Se fosse um token criado pelo protocolo (ex: governance token), poderia usar burn and mint.

---

### "O que acontece se a bridge tiver bug?"

**Cenários**:

| Cenário | O que acontece | Mitigação |
|---------|---------------|-----------|
| Bug no Sui side | Fundos no Ethereum seguros (locked) | Upgrade do package |
| Bug no Ethereum side | Fundos podem ser drenados | Auditorias, circuit breakers |
| Validators maliciosos | Precisaria de 2/3 comprometidos | Diversidade de validadores |

**Importante**: Bridges são sistemas de confiança minimizada, não trustless. Sempre há algum trust assumption.

---

## 🔍 Dúvidas Avançadas — Segurança

### "Se eu usar Walrus, meus dados podem ser censurados?"

**Depende do nível de descentralização do momento.**

- Fase atual: rede em crescimento, menos nós
- Fase futura: centenas de nós, resistente a censura

**Mitigação para dados críticos**:
1. Armazenar em múltiplos lugares (Walrus + IPFS + Arweave)
2. Encriptar dados sensíveis antes de upload
3. Usar múltiplos blob IDs para redundância

---

### "E se o gas ficar muito caro no Sui?"

**Diferente de Ethereum por design.**

| Fator | Ethereum | Sui |
|-------|----------|-----|
| Modelo de congestionamento | Global (tudo compete) | Por objeto (paralelo) |
| Supply de blockspace | Fixo | Escalável horizontalmente |
| Gas spikes | Comuns | Raros |

**Sui escala**: Mais validadores = mais throughput = menos pressão de preço.

Mas em casos extremos de hot shared objects, pode haver gas premium.

---

### "Como evitar que meu protocolo seja exploited?"

**Checklist de segurança mínima**:

1. **Abilities corretas**: Tokens sem `copy`, assets críticos sem `drop`
2. **Access control**: Quem pode chamar cada função?
3. **Invariantes**: A soma dos balances é sempre consistente?
4. **Reentrancy**: Move previne por design, mas cuidado com callbacks
5. **Integer overflow**: Move previne por default
6. **Admin keys**: Multisig? Timelock? Emergency pause?
7. **Upgradability**: Quem pode fazer upgrade? Em que condições?

---

## 🔍 Dúvidas Avançadas — Escalabilidade

### "DeepBook é order book on-chain — isso escala?"

**Trade-off deliberado.**

```
Centralizado (Binance):         On-chain (DeepBook):
├── Matching: microsegundos     ├── Matching: ~400ms
├── Throughput: 1M+ TPS         ├── Throughput: ~1000s TPS
├── Trust: alta (na exchange)   ├── Trust: mínima (código)
├── Censura: possível           ├── Censura: difícil
└── MEV: interno                └── MEV: transparente
```

**Para quem faz sentido**: Traders que priorizam trustlessness sobre velocidade.

**Para quem não faz sentido**: HFT, arbitragem de microsegundos.

---

### "Como Cetus lida com liquidez concentrada on-chain?"

**Simplificação vs Uniswap v3:**

| Aspecto | Uniswap v3 (ETH) | Cetus (Sui) |
|---------|------------------|-------------|
| Gas por swap | Alto (ticks, múltiplos storage slots) | Menor (objeto único) |
| LP position | NFT | NFT owned |
| Rebalancing | Caro | Mais barato |
| Precisão de ticks | Alta | Alta |

**Vantagem Sui**: Objeto único para pool → menos overhead de storage.

---

### "Posso fazer uma DEX que nunca precisa de consenso?"

**Não para swaps reais.**

Se você quer trocar A por B, e o pool tem ambos, você precisa mutar o pool. Mutação de shared object = consenso.

**Alternativas que reduzem consenso**:

1. **Intent-based**: User declara intenção off-chain, solver executa batch
2. **Peer-to-peer**: Matching off-chain, settlement on-chain
3. **Optimistic**: Executa, depois verifica

Todas têm trade-offs de latência vs decentralização.

---

## 🔍 Dúvidas Avançadas — Custos

### "Quanto custa rodar um produto DeFi em Sui?"

**Componentes de custo**:

| Componente | Custo | Frequência |
|------------|-------|------------|
| Deploy initial | ~1-10 SUI | Uma vez |
| Storage de objetos | ~0.001-0.01 SUI/objeto | Por criação |
| Transações | ~0.001-0.01 SUI/TX | Por uso |
| Indexador | $100-1000/mês | Cloud costs |
| Frontend | $10-100/mês | Hosting |
| Walrus storage | ~$0.01-0.10/GB/mês | Por uso |

**Comparado com Ethereum**: 10-100x mais barato para mesma funcionalidade.

---

### "Quem paga se eu quiser subsidiar gas?"

**Modelos de sponsorship**:

1. **Protocolo paga**: Treasury cobre gas dos usuários
2. **Sponsored transactions**: SDK permite pagar por terceiros
3. **Gas stations**: Serviços que pagam gas em troca de fee diferente

```typescript
// Exemplo: sponsored transaction
const sponsoredTx = await sponsor.sponsorTransaction({
    sender: userAddress,
    transactionBlock: tx,
});
// Protocolo paga, user só assina
```

---

## 📊 Comparativo: Protocolos do Ecossistema Sui

| Protocolo | Tipo | TVL (Q3 2024) | Modelo |
|-----------|------|---------------|--------|
| **DeepBook** | Order Book | $29M | CLOB on-chain |
| **Cetus** | AMM | $170M | CLMM (concentrated liquidity) |
| **Turbos** | AMM + Vaults | $20M | CLMM + estratégias automatizadas |
| **Navi** | Lending | - | Collateral/borrow |
| **Scallop** | Lending | - | Collateral/borrow |

---

## 🎯 Checklist de Revisão — Dia 3

### Web2 vs Web3
- [ ] Quais as diferenças fundamentais de estado?
- [ ] Por que "banco de dados on-chain" é anti-pattern?
- [ ] Quando usar arquitetura híbrida?

### Walrus
- [ ] O que é erasure coding e por que importa?
- [ ] Diferença entre Walrus e IPFS?
- [ ] Como verificar integridade de dados off-chain?

### Bridges
- [ ] Como funciona lock and mint?
- [ ] Por que bridges são alvos de hacks?
- [ ] Quais trust assumptions do Sui Bridge?

### Produto
- [ ] Como decidir o que fica on-chain?
- [ ] Quais patterns de UX reduzem fricção?
- [ ] Como Cetus e DeepBook fizeram trade-offs?

---

## 📎 Links Técnicos

| Recurso | Link |
|---------|------|
| Walrus Docs | [docs.walrus.site](https://docs.walrus.site) |
| Sui Bridge Docs | [docs.sui.io/bridge](https://docs.sui.io/concepts/sui-bridge) |
| DeepBook V3 | [deepbook.tech/docs](https://deepbook.tech) |
| PTB (Programmable TX) | [docs.sui.io/ptb](https://docs.sui.io/concepts/transactions/prog-txn-blocks) |

---

## Próximos Passos

**Para aprofundar**:
1. Deploy um arquivo no Walrus testnet e recupere via blob ID
2. Use o Sui Bridge testnet para fazer bridge de tokens
3. Analise uma transação do Cetus no explorer

**Para o Dia 4**:
Vamos mergulhar em DeFi: matemática de AMMs, estrutura de pools, e como Move evita classes inteiras de bugs.
