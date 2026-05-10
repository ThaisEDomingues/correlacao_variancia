# correlacao_variancia
📊 Análise Estatística e Correlação com NumPy & PandasEste repositório contém scripts em Python voltados para o cálculo de métricas estatísticas fundamentais e a análise de relacionamento entre variáveis, utilizando ferramentas de Ciência de Dados.  

🚀 FuncionalidadesO projeto está estruturado em duas frentes de análise:

1. Estatística Descritiva (Alturas)Amplitude (Peak-to-Peak): Cálculo da diferença entre o maior e o menor valor de um conjunto de dados usando np.ptp().  Média Aritmética: Cálculo do ponto central das alturas com np.mean().  Desvio Padrão: Mensuração da dispersão dos dados em relação à média, utilizando o parâmetro ddof=1 para desvio padrão amostral.
   
2. Análise de Relacionamento (Equipamentos)Covariância: Determina a direção do relacionamento entre "Consumo" e "Temperatura". Uma covariância positiva indica que ambas as variáveis tendem a crescer juntas.  Correlação: Cálculo da força do relacionamento linear entre as variáveis através da função .corr().  Visualização de Dados: Geração de um gráfico de dispersão (scatterplot) com Seaborn e Matplotlib para validar visualmente a correlação.
   
 🧠 Conceitos AplicadosMatriz de Covariância: Utilizada para entender como as alterações em uma variável estão associadas a alterações em outra.  Correlação de Pearson: Escalonamento da relação entre -1 e 1, onde valores próximos a 1 indicam uma correlação positiva forte.  Vetorização: Uso do NumPy para processamento eficiente de listas numéricas (arrays).
 
🛠️ Tecnologias UtilizadasPython 3  NumPy: Operações matemáticas e estatísticas.  Pandas: Estruturação de dados em DataFrames e cálculos de matrizes.  Seaborn & Matplotlib: Visualização gráfica de dados. 
