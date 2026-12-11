# Top clientes por gasto (Sakila)
JOIN customer-payment, SUM(amount) GROUP BY cliente ORDER BY soma DESC LIMIT 10.
1 KARL SEAL 221.55; 2 ELEANOR HUNT 216.54; 3 CLARA SHAW 195.58...
Aplicação: identificar clientes valiosos / risco churn.
COUNT frequência, AVG ticket por cliente, MAX(payment_date) última compra, active. Top10 todos ativos. Karl 45 compras avg4.92; Ana avg5.14 maior ticket.
Conclusão Luca: maior ticket médio, baixa recorrência; cupons direcionados top10 ticket, medir receita em 30/45 dias.
