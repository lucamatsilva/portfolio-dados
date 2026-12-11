# Top clientes da locadora — SQL (Sakila)

## Problema
Quem são os clientes mais valiosos? Quem gasta muito por compra mas volta pouco, e quem volta sempre mas gasta pouco?

## O que apliquei
- JOIN customer + payment (ON customer_id)
- SUM(amount) total, AVG(amount) ticket médio, COUNT(*) frequência
- MAX(payment_date) última compra, active/inativo
- GROUP BY cliente, ORDER BY total e por ticket médio, LIMIT 10

## O que encontrei
- Total: Karl Seal 221,55 (45 compras, ticket 4,92); Eleanor Hunt 216,54 (46 compras)
- Ticket médio: Brittany Riley 5,70 (só 28 compras); Ana Bradley 5,14
- Top 10 por total: todos ativos, compraram perto do fim do período

## Solução que desenvolvi
Dois grupos, duas ações:
1. Alto ticket, baixa recorrência → cupons direcionados pra voltar mais
2. Alta recorrência, ticket menor → combos e filmes em alta mais caros

## Impacto esperado
Manter ticket alto com mais recorrência e elevar ticket de quem já volta sempre, aumentando receita. Medir resultado em 30/45 dias.
