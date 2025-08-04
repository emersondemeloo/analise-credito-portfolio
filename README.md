# analise-credito-portfolio
# 📈 Análise de Fatores que Influenciam o Limite de Crédito

### Visão Geral do Projeto

Este projeto consiste em uma análise exploratória de dados (EDA) focada em identificar os principais fatores que influenciam a concessão de limites de crédito para clientes. O objetivo é utilizar visualizações de dados para extrair e comunicar insights de forma clara e objetiva, demonstrando habilidades em ciência de dados, análise e storytelling.

---

### Dados Utilizados

A análise foi realizada com um conjunto de dados simulado, criado especificamente para este projeto, contendo as seguintes informações sobre 10 clientes:

- `Nome`: Identificador do cliente.
- `Idade`: Idade do cliente.
- `Profissão`: Ocupação atual do cliente.
- `Salário`: Renda mensal registrada do cliente.
- `Limite_Credito`: Limite de crédito disponível para o cliente.
- `Historico_Inadimplencia`: Indicador de histórico de inadimplência (0 = sem inadimplência, 1 = com inadimplência).
- `Estado_Civil`: Estado civil do cliente.
- `Imovel_Proprio`: Indicador de posse de imóvel próprio (0 = não possui, 1 = possui).

---

### Metodologia

A análise foi desenvolvida utilizando a linguagem Python, com o auxílio das seguintes bibliotecas:

- **Pandas**: Essencial para a manipulação, organização e limpeza dos dados em formato de DataFrame.
- **Matplotlib** e **Seaborn**: Utilizadas para a criação de visualizações de dados profissionais, que permitem identificar padrões e relações de forma intuitiva.

O processo envolveu a criação de três gráficos principais, cada um projetado para explorar uma relação específica entre o `Limite_Credito` e as demais variáveis, com o foco em identificar os impulsionadores mais relevantes para um limite de crédito alto.

---

### Principais Conclusões

Através da análise visual e interpretativa dos gráficos, foram identificados os três fatores-chave que mais impactam a concessão de um limite de crédito elevado:

1.  **Salário:** Demonstrou uma **forte correlação positiva** com o limite de crédito. Clientes com salários mais altos tendem a ter limites de crédito significativamente maiores, o que indica uma maior capacidade de pagamento.
    
2.  **Profissão:** Atua como um **indicador indireto da capacidade financeira**. Profissões historicamente associadas a rendas mais elevadas (como "Médico" e "Advogado") apresentaram limites de crédito médios superiores, complementando a análise baseada apenas no salário.
    
3.  **Histórico de Inadimplência:** Revelou-se um **fator de risco decisivo**. Clientes sem qualquer histórico de inadimplência recebem limites de crédito substancialmente mais altos. Por outro lado, a presença de um histórico negativo reduz drasticamente o limite disponível, independentemente de outros fatores.

Essas conclusões fornecem uma visão clara sobre os critérios que as instituições financeiras provavelmente utilizam na avaliação de crédito, ponderando a capacidade de pagamento e o risco associado ao cliente.

---

### Como Visualizar o Projeto

Para explorar a análise completa, incluindo o código-fonte detalhado, a metodologia aplicada e todas as visualizações interativas, você pode acessar o notebook Jupyter (.ipynb) diretamente no meu repositório:

🔗 **[Acesse o Notebook Jupyter Completo Aqui](https://github.com/emersondemeloo/analise-credito-portfolio/new/main?readme=1)**

---

### Autor

- **[Seu Nome Completo]**
  - [Seu Perfil do LinkedIn](https://www.linkedin.com/in/emerson-de-melo-876a8b271/)

---
