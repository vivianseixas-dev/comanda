# Escopo — v1

Documento de trabalho. Decisões tomadas antes de escrever código, para não descobrir no meio.

## Contexto

**Keroyaki** — yakisoba por encomenda, entrega no Condomínio Arboretto. Entre 1 e 6 pedidos por noite.

Cardápio: 6 sabores × 2 tamanhos.

| Sabor | Pequeno 500ml | Médio 850ml |
|---|---|---|
| Vegetais | 25,00 | 30,00 |
| Frango | 27,00 | 32,00 |
| Carne e Frango | 29,00 | 34,00 |
| Carne | 32,00 | 37,00 |
| Camarão, Carne e Frango | 33,00 | 38,00 |
| Camarão | 35,00 | 40,00 |

### As duas dores

1. **Demora para responder.** Quem cozinha não para para responder mensagem.
2. **Vender o que já acabou.** O que limita não é porção pronta — é **ingrediente e embalagem**.

O segundo tem um efeito cascata que passa despercebido no dia a dia:

- Acabou o camarão → somem 3 itens (Camarão P, Camarão M, e os combos com camarão)
- Acabou a caixa de 850ml → somem **todos os 6 médios**, mesmo com ingrediente sobrando

## Escopo da v1

**Dentro:**
- Catálogo com disponibilidade calculada a partir do estoque de insumos
- Pedido pelo WhatsApp: sabor → tamanho → apartamento → confirmação
- Reserva de insumos com expiração
- Painel: lançar estoque, ver fila de pedidos, mudar status, pausar
- Transferência para atendimento humano

**Fora (v2+):** pagamento por Pix, histórico e recompra, cupom, relatório, entrega fora do condomínio, interpretação de texto livre com LLM.

## Modelo de dados

```
insumos          id, nome, tipo, unidade, estoque_atual, estoque_reservado
                 tipo: INGREDIENTE | EMBALAGEM

produtos         id, sabor, tamanho, preco, ativo

produto_insumo   produto_id, insumo_id, quantidade        ← a receita

pedidos          id, telefone, nome, bloco, apartamento,
                 status, total, chave_idempotencia, criado_em
                 status: RASCUNHO | CONFIRMADO | PREPARANDO | PRONTO | ENTREGUE | CANCELADO

pedido_itens     pedido_id, produto_id, quantidade, preco_unitario

reservas         pedido_id, insumo_id, quantidade, expira_em

conversas        telefone, estado, contexto, modo, pausado_ate
                 modo: BOT | HUMANO
```

> **A confirmar com ela:** a unidade de `insumos`. A premissa é **porção** (ela diz "tenho frango para umas 8"), com o médio consumindo mais que o pequeno na receita. Se ela contar em gramas, muda a unidade e os números — não a estrutura.

## Disponibilidade

Não é campo armazenado, é cálculo. Para cada produto, é o **mínimo** entre o que cada insumo da receita permite:

```sql
SELECT p.id,
       FLOOR(MIN((i.estoque_atual - i.estoque_reservado) / pi.quantidade)) AS disponivel
  FROM produtos p
  JOIN produto_insumo pi ON pi.produto_id = p.id
  JOIN insumos i         ON i.id = pi.insumo_id
 WHERE p.ativo
 GROUP BY p.id;
```

Produto com `disponivel = 0` não aparece no cardápio do bot.

## Reserva e concorrência

Ao confirmar o pedido, reserva os insumos **numa transação**:

1. `SELECT ... FOR UPDATE` nas linhas de `insumos` envolvidas
2. Confere se há saldo para todos
3. Incrementa `estoque_reservado` e grava as `reservas`
4. Se faltar qualquer um, aborta tudo

**O detalhe que importa:** travar sempre na **mesma ordem** — `ORDER BY insumo_id` — senão duas transações concorrentes podem travar os mesmos insumos em ordens opostas e entrar em deadlock.

```sql
SELECT * FROM insumos
 WHERE id = ANY($1)
 ORDER BY id          -- ordem determinística evita deadlock
   FOR UPDATE;
```

Reserva expira em **15 minutos** (carrinho abandonado). Job no BullMQ devolve ao estoque.

Com 1 a 6 pedidos por noite a corrida é rara na prática — mas correção não é função de volume, e o comportamento é demonstrável com teste de carga.

## Fluxo do bot

```
[INICIO]        saúda, lista sabores disponíveis (lista, até 10 itens — usamos 6)
     ↓
[TAMANHO]       botões: Pequeno 500ml | Médio 850ml
     ↓
[CARRINHO]      botões: adicionar mais | finalizar | cancelar
     ↓
[ENTREGA]       cliente novo: pede bloco e apartamento
                cliente recorrente: "mesmo lugar? Bloco B, 302" → sim | não
     ↓
[CONFIRMACAO]   resumo + total → confirmar | corrigir
     ↓
[CONFIRMADO]    reserva insumos, avisa tempo estimado
```

**Saídas para humano**, a qualquer momento:

| Gatilho | Comportamento |
|---|---|
| Cliente escreve "atendente", "falar com alguém" | Handoff imediato |
| Texto fora do fluxo, 2ª vez seguida | Oferece atendimento humano |
| Botão "outro assunto" | Handoff direto |

Em modo `HUMANO` o bot **não responde nada**. Volta ao automático quando ela devolver no painel, ou após 30 minutos sem atividade.

> Um número não pode estar na Cloud API e no app WhatsApp Business ao mesmo tempo. Por isso o atendimento humano acontece pela **caixa de entrada do painel**, não pelo celular dela.

## Endpoints

```
POST   /webhook/whatsapp      recebe mensagem (valida assinatura, enfileira, responde 200 rápido)
GET    /webhook/whatsapp      verificação do webhook (handshake da Meta)

GET    /api/produtos          catálogo com disponibilidade
POST   /api/pedidos           cria pedido (exige chave de idempotência)
PATCH  /api/pedidos/:id       muda status
GET    /api/pedidos           fila do dia

GET    /api/insumos           estoque atual
PATCH  /api/insumos/:id       lança estoque

POST   /api/conversas/:tel/assumir    entra em modo humano
POST   /api/conversas/:tel/devolver   volta ao bot
POST   /api/conversas/:tel/mensagem   envia mensagem pela caixa de entrada
```

## Painel

Server-side, sem SPA. A cozinha precisa de tela que atualiza, não de framework.

- **Estoque** — lançar o que tem hoje, ver o que cada insumo libera
- **Fila** — pedidos do dia, mudar status, atualização ao vivo
- **Caixa de entrada** — conversas em modo humano
- **Pausar** — fecha o bot quando lotar

## Roteiro de implementação

Cada etapa termina com algo funcionando.

1. **Base** — NestJS, Prisma, Docker Compose com Postgres e Redis
2. **Modelo** — migrations, seed com o cardápio real e as receitas
3. **Disponibilidade** — endpoint do catálogo, com teste
4. **Reserva** — a transação com lock, **com teste de concorrência disparando requisições simultâneas**
5. **Painel** — estoque e fila (ela já consegue usar para alguma coisa)
6. **WhatsApp** — webhook, assinatura, fila, máquina de estados
7. **Handoff** — caixa de entrada
8. **Produção** — deploy, e ela rodando em paralelo ao WhatsApp atual

A etapa 4 é o coração técnico. Fazer cedo, enquanto o escopo ainda está pequeno.

## Riscos

| Risco | Mitigação |
|---|---|
| Bot cair no horário de pico e ela perder venda | Rodar em paralelo ao WhatsApp atual no começo; ela confere os pedidos antes de preparar |
| Estoque desatualizado porque ela esqueceu de lançar | Lembrete no início da noite; bot avisa "cardápio sendo atualizado" se nada foi lançado hoje |
| Aprovação de template da Meta demorar | Templates só são necessários fora da janela de 24h — raro no fluxo de pedido |
