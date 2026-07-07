<div align="center">
  
  <h1>🛒 Market Basket Analysis <br> <sub>Motor de Recomendação com Big Data & PySpark</sub></h1>
  
  <p>
    <img src="https://img.shields.io/badge/Apache_Spark-FFFFFF?style=for-the-badge&logo=apachespark&logoColor=#E35A16" alt="Apache Spark" />
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Machine_Learning-FF9900?style=for-the-badge&logo=amazonsagemaker&logoColor=white" alt="Machine Learning" />
  </p>

  <p><i>Descobrindo padrões de consumo ocultos em milhões de transações de e-commerce.</i></p>

</div>

<br>
## 🎯 Objetivo do Projeto
Este projeto tem como objetivo desenvolver um sistema de recomendação baseado em regras de associação (*Market Basket Analysis*) utilizando dados reais de transações de e-commerce. A finalidade é descobrir o comportamento oculto dos consumidores, identificando produtos frequentemente comprados em conjunto para otimizar estratégias de *cross-selling*, vitrines virtuais e logística de estoque.

## 📊 O Conjunto de Dados
Os dados utilizados são provenientes da base pública do **Instacart** (via Kaggle). O escopo do processamento utilizou as tabelas:
* `orders.csv`: Metadados das compras.
* `products.csv`: Catálogo com quase 50 mil produtos únicos.
* `order_products__train.csv`: Histórico detalhado contendo mais de 1,3 milhões de itens adicionados aos cestos.

## ⚙️ Arquitetura e Tecnologias
O fluxo de dados foi construído seguindo a lógica da **Arquitetura Medalhão** (*Medallion Architecture*), processando volumes massivos através de computação distribuída.

* **Linguagem:** Python
* **Processamento Distribuído:** Apache Spark / PySpark
* **Machine Learning:** Algoritmo FP-Growth (`pyspark.ml.fpm`)
* **Infraestrutura:** Google Colab (Linux JVM)

### O Pipeline de Dados
1. **Camada Bronze (Ingestão):** Leitura otimizada de ficheiros estruturados (`.csv`) para a memória do Spark sem inferência forçada de tipos complexos.
2. **Camada Prata (Transformação):** Cruzamento de dados relacionais (`JOIN`) e transformação de estruturas tabulares em vetores analíticos (agrupamento de itens por `order_id` utilizando a função `collect_list`).
3. **Camada Ouro (Machine Learning):** Treino do algoritmo não-supervisionado **FP-Growth** para mapear árvores de frequência e extrair regras com base em métricas matemáticas rígidas.

## 🚀 Desafios Técnicos Superados
Durante o desenvolvimento, processar mais de 30 milhões de linhas (*dataset prior*) causou colapsos de hardware (`OutOfMemoryError` e falhas `ConnectionRefusedError` na JVM). Para contornar e viabilizar a entrega computacional num ambiente de recursos limitados, foram aplicadas as seguintes estratégias de engenharia:
* **Substituição Inteligente de Fonte:** Pivotagem para o ficheiro de treino (*train dataset*, 1.3M linhas), garantindo integridade sem sobrecarga.
* **Ajuste de Parâmetros de Motor:** Configuração estrita de limites de memória (`spark.driver.memory`, `9g`) e partições de *shuffle* do Spark (`spark.sql.shuffle.partitions`, `2`).
* **Calibragem de Hiperparâmetros:** Refinamento dos limiares de *Support* (`0.01`) e *Confidence* (`0.10`) para extrair apenas regras de alto valor comercial, descartando o processamento de ruídos estatísticos.

## 📈 Resultados de Negócio (Insights)
O motor validou **120.091 cestos de compras** e encontrou regras de associação altamente acionáveis. As principais descobertas foram medidas pela métrica de **Lift** (a força da associação):

| Produto no Carrinho (Antecedente) | Produto Recomendado (Consequente) | Confiança (%) | Lift |
| :--- | :--- | :--- | :--- |
| **Limão Siciliano** *(Large Lemon)* | **Limão Tahiti** *(Limes)* | 19.6% | **4.26** |
| **Framboesas Orgânicas** | **Morangos Orgânicos** | 30.1% | **3.62** |
| **Saco de Bananas Orgânicas** | **Abacate Orgânico Hass** | 15.6% | **2.81** |

*Nota Analítica: Um Lift de 4.26 indica que um cliente tem mais de 4 vezes mais probabilidade de comprar Limão Tahiti se já tiver um Limão Siciliano no carrinho, em comparação com um cliente que escolhe produtos aleatoriamente no site.*

## 🛠️ Como Executar
1. Faça o download dos ficheiros `products.csv` e `order_products__train.csv` da competição Instacart no Kaggle.
2. Carregue os ficheiros para a raiz do seu ambiente (ex: Google Colab).
3. Execute o script principal de PySpark contido neste repositório. O processo inicializará a sessão, transformará as camadas e imprimirá o dataframe de regras geradas (Camada Ouro).

## 🔮 Próximos Passos
* Conectar a base `.csv` final ("regras de recomendação") a uma ferramenta de Business Intelligence (Power BI) para modelar um *dashboard* interativo com métricas em DAX, permitindo à equipa de marketing simular as recomendações de forma visual.
