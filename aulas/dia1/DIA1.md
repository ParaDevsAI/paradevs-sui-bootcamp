# Dia 1 — Revisão Técnica + Mindset de Builder

> **Duração**: ~1:20 de conteúdo técnico
> **Público**: Builders que já conhecem Move básico
> **Objetivo**: Recontextualizar conceitos para pensar sistema, não linguagem

---

## Frase de Abertura

> "Tudo que vocês viram de Move até agora foi linguagem. Agora vamos usar Move para pensar sistema."

---

## 1. Motivação: Por que revisitar conceitos "básicos"?

### O problema real
A maioria dos builders sabe **o que** são abilities, ownership e objetos. Poucos sabem **por que** isso importa quando você precisa:
- Escalar um protocolo
- Garantir segurança sem auditoria manual infinita
- Transformar contrato em produto

### O shift mental
| Antes | Depois |
|-------|--------|
| "Preciso de `key` pra transferir" | "Quem pode mover esse objeto e por quê?" |
| "Uso `shared` porque é mais fácil" | "Shared é uma decisão de arquitetura com custo" |
| "Meu contrato funciona" | "Meu contrato escala? É seguro? Vira produto?" |

---

## 2. Review Contextualizado: Abilities

### Não é sobre sintaxe — é sobre intenção

| Ability | O que faz | **Por que existe** |
|---------|-----------|-------------------|
| `key` | Permite ser armazenado globalmente | Define se o objeto tem identidade persistente |
| `store` | Pode ser armazenado dentro de outro objeto | Controla composabilidade |
| `drop` | Pode ser descartado | Evita "resource leaks" forçando tratamento explícito |
| `copy` | Pode ser copiado | Previne duplicação acidental de assets |

### Trade-offs que builders ignoram

**Copy + Drop juntos**: Significa que o tipo é "descartável" — não representa valor escasso. Se seu token tem `copy`, você tem um bug de design.

**Sem `drop`**: Força o desenvolvedor a consumir ou transferir. Isso é **feature, não limitação** — garante que nenhum asset some silenciosamente.

### Pergunta de arquitetura
> "Se você criar uma struct de LP token, quais abilities ela deveria ter e por quê?"

---

## 3. Ownership: Quem controla o quê

### O modelo mental correto

Em Sui, **propriedade não é metáfora** — é enforcement em nível de protocolo.

```
┌─────────────────────────────────────────────────┐
│                    Objeto                        │
├─────────────────────────────────────────────────┤
│  owner: Address | ObjectID | Shared | Immutable │
└─────────────────────────────────────────────────┘
```

### Tipos de ownership e quando usar

| Tipo | Quem controla | Quando usar | Custo |
|------|---------------|-------------|-------|
| **Owned** | Endereço específico | Assets pessoais, NFTs, tokens | Mais barato, paralelo |
| **Shared** | Qualquer um (via transação) | Pools, registros globais, AMMs | Mais caro, serializado |
| **Immutable** | Ninguém (frozen) | Configurações, metadata fixa | Só leitura |

### O erro clássico
> "Vou usar shared porque preciso que várias pessoas acessem."

**Problema**: Shared objects passam por consenso adicional. Se todo objeto for shared, você criou um gargalo global.

**Regra de ouro**: Use shared apenas quando **múltiplas transações concorrentes precisam mutar o mesmo estado**.

---

## 4. Transfer vs Public Transfer

### A diferença que define segurança

| Função | Quem pode chamar | Risco |
|--------|------------------|-------|
| `transfer::transfer` | Apenas o módulo que define o tipo | Controle total |
| `transfer::public_transfer` | Qualquer módulo | Flexibilidade, mas menos controle |

### Quando usar cada um

**`transfer::transfer`** (padrão seguro):
- Você quer controlar todas as transferências
- Seu protocolo tem regras específicas (fees, locks, whitelist)
- Assets que não devem circular livremente

**`transfer::public_transfer`**:
- Assets que devem ser livremente transferíveis
- Tokens fungíveis padrão
- NFTs sem restrições

### Snippet: Controle de transferência

```move
module example::controlled_asset {
    use sui::transfer;
    
    public struct MyAsset has key {
        id: UID,
        value: u64,
    }
    
    // Só o módulo pode transferir
    public fun transfer_with_fee(asset: MyAsset, recipient: address, ctx: &mut TxContext) {
        // lógica de fee aqui
        transfer::transfer(asset, recipient);
    }
    
    // NÃO exponha transfer direto se quiser controle
}
```

---

## 5. Shared vs Owned: Decisão de Produto

### Este é o ponto que separa builders de script kiddies

A escolha entre shared e owned **não é técnica** — é de produto.

### Cenário: Pool de Liquidez

**Opção A: Shared Object**
```
Pool é um shared object
├── Qualquer um pode adicionar/remover liquidez
├── Qualquer um pode fazer swap
└── Todas as operações são serializadas
```

**Opção B: Owned LPs + Shared Pool State Mínimo**
```
Pool state mínimo (shared)
├── Apenas reserves e parâmetros
└── Operações de swap

LP Positions (owned)
├── Cada LP tem seu próprio objeto
├── Operações de LP são paralelas
└── Melhor escalabilidade
```

### Trade-off real

| Aspecto | Tudo Shared | Híbrido |
|---------|------------|---------|
| Simplicidade | ✅ Mais fácil | ❌ Mais complexo |
| Escalabilidade | ❌ Gargalo | ✅ Paralelo onde possível |
| Gas | ❌ Mais caro | ✅ Mais barato para LPs |
| UX | = | = |

---

## 6. Estudo de Caso: Analisando um Contrato

> Vamos pegar um contrato existente e fazer as perguntas certas.

### As 3 perguntas de builder

Para qualquer contrato, pergunte:

1. **Escala?**
   - Quantos shared objects existem?
   - Onde estão os gargalos potenciais?
   - O que acontece com 10k usuários simultâneos?

2. **É seguro?**
   - Quem pode fazer o quê?
   - Existem caminhos de ataque óbvios?
   - Os abilities estão corretos?

3. **Vira produto?**
   - A UX faz sentido?
   - As fees são razoáveis?
   - Como isso se integra com frontend?

### [EXERCÍCIO EM AULA]
> Analisar contrato de escrow com essas perguntas

---

## 7. Introdução ao Projeto: DEX Progressiva

### O que vamos construir ao longo do bootcamp

Uma DEX simples mas **arquiteturalmente sólida** que demonstra:

- Modelagem de estado correta
- Trade-offs de shared vs owned
- Integração com frontend
- Decisões de produto

### Componentes que vamos explorar

| Dia | Componente | Foco |
|-----|------------|------|
| 1 | Introdução | Mindset e decisões de ownership |
| 2 | Pool Model | Object model + consenso |
| 3 | LP Experience | UX e decisões de produto |
| 4 | AMM Logic | DeFi engineering |
| 5 | Sistema Completo | Integração end-to-end |

---

## 8. Erros Comuns de Builders

### O que evitar desde o dia 1

1. **Shared por default**: Não use shared objects sem justificativa clara
2. **Abilities erradas**: `copy` em tokens, `drop` em assets de valor
3. **Transfer público sem necessidade**: Perder controle sobre circulação
4. **Não pensar em concorrência**: Ignorar que Sui é paralelo por design
5. **Copiar padrões de EVM**: Sui tem modelo diferente, use-o

---

## Checkpoint do Dia 1

Ao final deste dia, o builder deve conseguir responder:

- [ ] Por que cada ability existe e quando usar
- [ ] Diferença prática entre owned e shared objects
- [ ] Quando usar transfer vs public_transfer
- [ ] Como avaliar um contrato com as 3 perguntas
- [ ] Por que decisões de ownership são decisões de produto

---

## Mini-desafio

> Pegue um contrato que você já escreveu (ou o escrow de exemplo) e responda:
> 1. Quais objetos são shared e por quê?
> 2. Existe algum objeto que poderia ser owned em vez de shared?
> 3. Os abilities estão corretos para o que o contrato representa?
> 4. Como isso afetaria a UX se o protocolo tivesse 10k usuários?

---

## Próximo: Dia 2

Vamos conectar esse modelo de objetos com o **consenso do Sui** — e entender por que as decisões de hoje impactam a performance do protocolo.
