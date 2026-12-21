# Comanda

### Pedidos por WhatsApp, com estoque que não deixa vender o que acabou

API de pedidos para pequenos negócios de comida que vendem por WhatsApp. O cliente faz o pedido conversando; o dono controla estoque e acompanha a fila de preparo por um painel.

> **Status:** em desenvolvimento. Este README descreve o que está sendo construído — as seções são atualizadas conforme cada parte fica pronta.

---

## O problema

Negócio pequeno de comida que vende pelo WhatsApp esbarra em duas dores concretas:

1. **Demora para responder.** Quem cozinha não consegue parar para responder mensagem. O cliente espera, desiste, compra em outro lugar.
2. **Vender o que já acabou.** A produção do dia é limitada. Sem controle, o pedido é aceito e depois alguém precisa ligar desmarcando.

A segunda é o problema técnico interessante: quando dois clientes pedem a última porção no mesmo instante, exatamente um precisa ganhar.

## Decisões técnicas

| Decisão | Por quê |
|---|---|
| Reserva de estoque em transação com `SELECT ... FOR UPDATE` | Impede venda duplicada sob concorrência real |
| Reserva com prazo de expiração | Carrinho abandonado devolve a porção ao estoque |
| Idempotência por chave na criação de pedido | Mensagem reenviada não vira pedido duplicado |
| Webhook processado em fila, não na requisição | A Meta reenvia se a resposta demorar |
| Fluxo do bot em máquina de estados, sem LLM no caminho principal | Mais rápido, mais barato e não erra quantidade |
| WhatsApp Cloud API oficial | Bibliotecas não oficiais violam os termos e derrubam o número |

## Stack

- **Node.js** + **TypeScript**
- **NestJS**
- **PostgreSQL** + **Prisma**
- **BullMQ** + **Redis** para filas e jobs agendados
- **WhatsApp Business Cloud API**
- **Docker** para ambiente e deploy

## Rodando localmente

```bash
cp .env.example .env   # preencha as variáveis
docker compose up -d   # banco e redis
npm install
npm run start:dev
```

## Roadmap

**v1 — resolve a dor**
- [ ] Modelagem e migrations
- [ ] Catálogo e estoque do dia
- [ ] Reserva de estoque com lock e expiração
- [ ] Fluxo de pedido no WhatsApp
- [ ] Painel do dono: estoque, fila de pedidos, pausar
- [ ] Transferência para atendimento humano

**v2 — depois de rodando**
- [ ] Pagamento por Pix com webhook
- [ ] Histórico e recompra
- [ ] Interpretação de pedido em texto livre com LLM

---

Projeto pessoal, construído para um negócio real.
