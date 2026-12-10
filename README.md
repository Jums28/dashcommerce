# 🛒 DashCommerce: Dashboard de Vendas de E-commerce

Projeto completo de **preparação de dados com SQL** e **dashboard interativo no Looker Studio (Data Studio)** para analisar as vendas de um e-commerce e o perfil dos clientes.

🔗 **[Ver o dashboard interativo no Looker Studio](https://datastudio.google.com/reporting/b983c53b-932d-4ad1-8721-5e8ce8562b7a)**

![DashCommerce](dashcommerce.png)

## 🎯 Objetivo

Cruzar as transações com o cadastro de clientes para responder:

- Quanto o e-commerce vendeu, em quantas transações e com qual ticket médio?
- Quais categorias e estados geram mais receita?
- Qual é o perfil (gênero) dos clientes que compram?

## 🗄️ Etapa 1: preparação dos dados com SQL

Notebook: [`DashCommerce_JOIN.ipynb`](DashCommerce_JOIN.ipynb)

- As tabelas `TB_CLIENTES` e `TB_TRANSACOES` foram carregadas em um banco SQLite e unidas com **SQL**.
- **Diagnóstico das chaves antes do JOIN:** 71 das 367 transações (~19%) tinham um `id_client` inexistente no cadastro, e 5 clientes não tinham nenhuma compra.
- **Escolha do INNER JOIN:** as análises de perfil (estado, gênero, cargo) exigem que a venda tenha um cliente correspondente. Um LEFT JOIN criaria uma categoria "vazia" nos gráficos, e RIGHT/FULL JOIN trariam clientes sem compra que só distorceriam contagens e médias.
- O preço foi convertido de texto com vírgula para número, e o resultado foi exportado em CSV para o Looker Studio.

## 📊 Etapa 2: dashboard no Looker Studio

| Elemento | Detalhe |
|---|---|
| Filtros interativos | Categoria, estado e gênero |
| KPIs | Total de vendas, transações, ticket médio e clientes distintos |
| Gráficos | Valor por categoria (top 8), vendas por estado (top 8) e clientes distintos por gênero |

## 💡 Principais resultados

- **R$ 22.025** em vendas, em **296 transações** de **170 clientes**, com **ticket médio de R$ 74,41**.
- **Beauty** é a categoria com maior faturamento (R$ 1.774), seguida de Industrial e Music.
- **Califórnia (CA)** e **Texas (TX)** lideram as vendas por estado.
- A base de clientes é equilibrada entre os gêneros feminino (77) e masculino (74), com presença de outras identidades de gênero.

## 🛠️ Ferramentas

- Python (Pandas) e SQL (SQLite)
- Looker Studio (Data Studio)

---

👩‍💻 Desenvolvido por **Juliana Marques**, Cientista de Dados formada pela EBAC · [LinkedIn](https://www.linkedin.com/in/juliana-marques-564890322) · [GitHub](https://github.com/Jums28)
