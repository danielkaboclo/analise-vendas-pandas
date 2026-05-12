# 📊 Projeto de Análise de Vendas com Python e Pandas

## 📌 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de praticar análise exploratória de dados utilizando Python e Pandas.

A análise foi feita em uma base de vendas fictícia contendo informações sobre produtos, vendedores, regiões, preços e quantidades vendidas.

---

# 🚀 Tecnologias Utilizadas

- Python
- Pandas
- Jupyter Notebook


---

# 📁 Estrutura do Projeto

```bash
projeto-analise-vendas/
│
├── dados/
│   └── vendas_estudo_pandas.xlsx
│
├── notebooks/
│   └── analise.ipynb
│
├── imagens/
│
├── README.md
│
└── requirements.txt
```

---

# 📈 Objetivos da Análise

Durante o projeto foram realizadas análises como:

- Produto mais vendido
- Melhor vendedor
- Região com maior faturamento
- Quantidade total de vendas
- Limpeza e tratamento de dados


---

# 🧹 Tratamento de Dados

Foram aplicadas técnicas de limpeza e tratamento utilizando Pandas:

- Remoção de valores nulos
- Conversão de datas
- Criação de colunas calculadas
- Exploração estatística dos dados

---

# 📊 Exemplos de Análises

## Produto mais vendido

```python
df.groupby("Produto")["Quantidade"].sum()
```

## Melhor vendedor

```python
df.groupby("Vendedor")["Faturamento"].sum()
```


---

# ▶️ Como Executar o Projeto

## 1. Clone o repositório

```bash
git clone URL_DO_REPOSITORIO
```

---

## 2. Instale as dependências

```bash
pip install -r requirements.txt
```

---

## 3. Execute o notebook

Abra o arquivo:

```bash
analise.ipynb
```

no VS Code ou Jupyter Notebook.

---

# 📌 Principais Aprendizados

Durante o desenvolvimento deste projeto foram praticados conceitos importantes da área de dados:

- Manipulação de dados com Pandas
- Agrupamentos com GroupBy
- Limpeza de dados
- Visualização de dados
- Pensamento analítico
- Estruturação de projetos de dados

---

# 👨‍💻 Autor

Desenvolvido por Daniel Caboclo.