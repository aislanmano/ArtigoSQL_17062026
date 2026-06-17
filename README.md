# ArtigoSQL_17062026

Boas Práticas para Consultas SQL

### Evite SELECT *
Utilize apenas as colunas necessárias.

❌ Errado
SELECT * FROM vendas;

✅ Correto
SELECT cliente, valor, data_venda
FROM vendas;

Benefícios:
. Menor consumo de rede
. Menor uso de memória
. Melhor utilização dos índices


### Crie Índices Estratégicos

Os índices funcionam como o índice de um livro.

Exemplo:

CREATE INDEX IX_VENDAS_DATA
ON vendas(data_venda);

Com isso, consultas filtrando por data poderão localizar registros muito mais rapidamente.

### Evite Funções em Colunas Filtradas

❌
WHERE YEAR(data_venda) = 2024

✅
WHERE data_venda >= '2024-01-01'
AND data_venda < '2025-01-01'

A segunda opção permite que o banco utilize índices de forma eficiente.

### Cuidado com JOINs
Sempre garanta que as colunas de relacionamento estejam indexadas.

Exemplo:

SELECT c.nome,
       SUM(v.valor)
FROM clientes c
INNER JOIN vendas v
    ON c.id_cliente = v.id_cliente
GROUP BY c.nome;

Em ambientes com milhões de registros, um JOIN mal projetado pode gerar consumo excessivo de CPU, memória e disco.
