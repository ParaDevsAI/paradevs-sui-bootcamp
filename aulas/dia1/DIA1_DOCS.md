# Dia 1 — Documentação Técnica Complementar

> **Objetivo**: Material de apoio para alunos tirarem dúvidas e se aprofundarem
> **Base**: Conteúdo do [sui-first-steps](https://github.com/gustavo-f0ntz/sui-first-steps)

---

## 📚 Índice de Recursos

| Tópico da Aula | Material de Referência | Link Direto |
|----------------|------------------------|-------------|
| Revisão geral | Material Básico | [MATERIAL_BASICO.md](https://github.com/gustavo-f0ntz/sui-first-steps/blob/main/MATERIAL_BASICO.md) |
| Abilities | Tutorial 08 | [08_habilidades](https://github.com/gustavo-f0ntz/sui-first-steps/tree/main/backend/08_habilidades) |
| Structs | Tutorial 07 | [07_structs](https://github.com/gustavo-f0ntz/sui-first-steps/tree/main/backend/07_structs) |
| Referências | Tutorial 02 | [02_referencias](https://github.com/gustavo-f0ntz/sui-first-steps/tree/main/backend/02_referencias) |
| Erros comuns | Material Extra | [ERROS_COMUNS.md](https://github.com/gustavo-f0ntz/sui-first-steps/blob/main/materiais_extras/ERROS_COMUNS.md) |
| Exercícios | Material Extra | [EXERCICIOS.md](https://github.com/gustavo-f0ntz/sui-first-steps/blob/main/materiais_extras/EXERCICIOS.md) |

---

## 🧠 Dúvidas Frequentes — Abilities

### "Qual a diferença prática entre `key` e `store`?"

| Ability | O que permite | Objeto independente? |
|---------|---------------|----------------------|
| `key` | Ser gerenciado como objeto na blockchain com ID próprio | ✅ Sim |
| `store` | Ser armazenado **dentro** de outro objeto | ❌ Não, depende de outro |

**Exemplo concreto:**
```move
// Com `key`: objeto independente (tem UID)
public struct Pool has key {
    id: UID,
    reserve_a: Balance<A>,
    reserve_b: Balance<B>,
}

// Com `store`: pode ser campo de outro objeto
public struct LPToken has store {
    amount: u64,
}

// LPToken precisa estar dentro de algo com `key`
public struct UserPosition has key {
    id: UID,
    lp: LPToken,  // LPToken armazenado aqui
}
```

📖 **Leitura recomendada**: [08_habilidades](https://github.com/gustavo-f0ntz/sui-first-steps/tree/main/backend/08_habilidades)

---

### "Por que meu token não pode ter `copy`?"

**Resposta curta**: Porque `copy` permite duplicação, e tokens representam valor escasso.

Se seu token tem `copy`, qualquer um pode fazer:
```move
let token = get_token();
let duplicado = copy token;  // Agora existem 2 tokens!
```

**Regra de ouro**:
- Representa valor escasso? → **SEM `copy`**
- É apenas metadata ou configuração? → Pode ter `copy`

---

### "Quando usar `drop`?"

| Cenário | `drop`? | Por quê |
|---------|---------|---------|
| Token de valor | ❌ | Forçar consumo/transferência explícita |
| Capability (admin) | ❌ | Prevenir descarte acidental de permissões |
| Evento/log temporário | ✅ | Não precisa persistir |
| Resultado intermediário | ✅ | Vida útil curta |

**Sem `drop`**, o compilador **força** você a fazer algo com o objeto:
```move
// ❌ ERRO: Token não tem drop, não pode ignorar
public fun mint_and_forget(ctx: &mut TxContext) {
    let token = Token { id: object::new(ctx), value: 100 };
    // Erro: não fez nada com `token`
}

// ✅ CORRETO: Transferir ou destruir explicitamente
public fun mint_and_send(recipient: address, ctx: &mut TxContext) {
    let token = Token { id: object::new(ctx), value: 100 };
    transfer::transfer(token, recipient);  // Destino explícito
}
```

---

## 🧠 Dúvidas Frequentes — Ownership

### "Shared object é sempre ruim?"

**Não.** Shared objects são necessários quando:
- Múltiplas transações concorrentes precisam **mutar** o mesmo estado
- Exemplos: Pools de AMM, registros globais, orderbooks

**O problema é o abuso:**
```
// ❌ Anti-pattern: tudo shared
SharedUserProfile   ← desnecessário
SharedNFTCollection ← desnecessário
SharedPool          ← OK, precisa ser shared

// ✅ Melhor: shared apenas onde necessário
OwnedUserProfile    ← cada user tem o seu
OwnedNFT            ← cada NFT tem dono
SharedPool          ← estado global da AMM
```

**Trade-off real:**

| Aspecto | Owned Object | Shared Object |
|---------|--------------|---------------|
| Consenso | Não precisa | Passa por consenso extra |
| Paralelismo | ✅ Paralelo | ❌ Serializado |
| Gas | Mais barato | Mais caro |
| Uso | Assets pessoais | Estado global |

---

### "Qual a diferença entre `transfer` e `public_transfer`?"

| Função | Quem pode chamar | Quando usar |
|--------|------------------|-------------|
| `transfer::transfer` | Apenas o módulo que define o tipo | Controle total sobre transferências |
| `transfer::public_transfer` | Qualquer módulo | Assets livremente transferíveis |

**Exemplo: Marketplace com taxa**

```move
module marketplace::controlled_nft {
    use sui::transfer;
    
    public struct NFT has key {
        id: UID,
        name: String,
    }
    
    // ✅ Transferência controlada com taxa
    public fun transfer_with_fee(
        nft: NFT, 
        recipient: address,
        payment: Coin<SUI>,
    ) {
        // Cobra 1% de taxa
        let fee = coin::split(&mut payment, coin::value(&payment) / 100);
        // ... processa fee ...
        
        transfer::transfer(nft, recipient);
    }
    
    // ❌ NÃO exponha isso se quiser controle
    // public fun free_transfer(nft: NFT, recipient: address) {
    //     transfer::public_transfer(nft, recipient);
    // }
}
```

---

## 🧠 Dúvidas Frequentes — Referências

### "Quando uso `&` vs `&mut`?"

| Referência | Permite | Quando usar |
|------------|---------|-------------|
| `&` (imutável) | Apenas leitura | Funções que só consultam estado |
| `&mut` (mutável) | Leitura e escrita | Funções que modificam estado |

```move
// Só leitura: use &
public fun get_balance(pool: &Pool): u64 {
    pool.balance
}

// Modifica: use &mut
public fun add_liquidity(pool: &mut Pool, amount: u64) {
    pool.balance = pool.balance + amount;
}
```

📖 **Leitura recomendada**: [02_referencias](https://github.com/gustavo-f0ntz/sui-first-steps/tree/main/backend/02_referencias)

---

## ⚠️ Erros Comuns — Quick Reference

### Erro: Múltiplas referências mutáveis

```move
// ❌ ERRO
let ref1 = &mut objeto;
let ref2 = &mut objeto;  // Não pode!

// ✅ CORRETO: Use sequencialmente
{
    let ref1 = &mut objeto;
    *ref1.value = 10;
} // ref1 termina aqui
let ref2 = &mut objeto;  // Agora pode
```

### Erro: Tentando modificar com referência imutável

```move
// ❌ ERRO
fun tentar_modificar(pool: &Pool) {
    pool.balance = 100;  // Erro: & é só leitura
}

// ✅ CORRETO
fun modificar(pool: &mut Pool) {
    pool.balance = 100;
}
```

### Erro: Abilities incompatíveis

```move
// ❌ ERRO: Inner não tem store, Wrapper não pode ter key
public struct Inner has copy, drop {
    value: u64
}

public struct Wrapper has key {
    id: UID,
    inner: Inner,  // Erro: Inner precisa de `store`
}

// ✅ CORRETO
public struct Inner has copy, drop, store {
    value: u64
}
```

📖 **Lista completa**: [ERROS_COMUNS.md](https://github.com/gustavo-f0ntz/sui-first-steps/blob/main/materiais_extras/ERROS_COMUNS.md)

---

## 🎯 Checklist de Revisão — Dia 1

Antes de avançar para o Dia 2, confirme que você consegue responder:

### Abilities
- [ ] Por que `key` exige que todos os campos tenham `store`?
- [ ] Qual o risco de dar `copy` a um token de valor?
- [ ] Por que forçar ausência de `drop` em assets críticos?

### Ownership
- [ ] Quando um objeto DEVE ser shared?
- [ ] Qual o custo de usar shared objects demais?
- [ ] Como ownership afeta paralelismo em Sui?

### Transfer
- [ ] Por que `public_transfer` pode ser perigoso?
- [ ] Como implementar transferência com taxa?

### Referências
- [ ] Quando usar `&` vs `&mut`?
- [ ] Por que não posso ter duas `&mut` simultâneas?

---

## 📎 Links Úteis

| Recurso | Link |
|---------|------|
| Repositório completo | [sui-first-steps](https://github.com/gustavo-f0ntz/sui-first-steps) |
| Documentação Move | [move-language.github.io](https://move-language.github.io/move/) |
| Sui Framework | [docs.sui.io](https://docs.sui.io/) |
| Abilities (oficial) | [Move Abilities](https://move-language.github.io/move/abilities.html) |

---

##  Próximos Passos

**Para praticar:**
1. Clone o repositório: `git clone https://github.com/gustavo-f0ntz/sui-first-steps`
2. Navegue até `backend/08_habilidades`
3. Execute `sui move test`
4. Leia os comentários em `sources/habilidades.move`

**Para o Dia 2:**
Vamos conectar tudo isso com o **consenso do Sui** e entender por que as decisões de ownership impactam diretamente a performance do protocolo.
