# Projeto de Parceria Semantix: Análise Regional da Sustentabilidade na Saúde Suplementar

Este repositório contém o desenvolvimento do projeto prático de parceria entre o curso e a **Semantix**. O objetivo é solucionar uma problemática real do mercado utilizando análise de dados públicos, culminando na criação de dashboards e relatórios de insights.

## 1. Dissertação sobre o Problema

**Descrição Detalhada do Problema:**
O mercado de saúde suplementar no Brasil é marcado por enormes disparidades regionais. Enquanto a região Sudeste concentra a maior parte dos beneficiários e das operadoras, outras regiões (como Norte e Nordeste) enfrentam dinâmicas de mercado muito diferentes, com operadoras de pequeno e médio porte operando em margens apertadas. O problema central é a **dificuldade de monitorar a saúde financeira e a sustentabilidade dessas operadoras de forma regionalizada**, o que impede a identificação precoce de crises locais que podem deixar milhares de beneficiários desassistidos.

**Importância e Relevância no Contexto Específico:**
A quebra de uma operadora de saúde gera um efeito cascata, sobrecarregando o SUS e gerando crises no atendimento. Para a **Semantix**, que atua na orquestração de dados e inteligência artificial para setores regulados, entender esse cenário é estratégico. Uma análise regionalizada permite que a empresa ofereça soluções baseadas em IA (como *Early Warning Systems* - Sistemas de Alerta Precoce) para reguladores, hospitais e seguradoras, mitigando riscos de crédito e garantindo a sustentabilidade do ecossistema de saúde.

**Como a Análise de Dados Ajuda a Mitigar o Problema:**
Através da Análise Exploratória de Dados (EDA) de bases financeiras públicas, podemos cruzar indicadores de liquidez e sinistralidade com a localização geográfica. A análise permitirá:
- Identificar quais regiões apresentam maior volatilidade e risco financeiro.
- Criar *baselines* (linhas de base) regionais para o setor.
- Detectar anomalias que antecedem crises financeiras, servindo de insumo para futuros modelos preditivos de IA.

## 2. Levantamento das Fontes de Dados

Para viabilizar esta análise, utilizaremos fontes públicas, estruturadas e não confidenciais:

* **ANS (Agência Nacional de Saúde Suplementar) - DIOPS:**
    * *Dados:* Demonstrativo de Informações Econômico-Financeiras.
    * *Tipo:* Estruturado (CSV).
    * *Coleta:* Download direto via portal de Dados Abertos da ANS.
* **ANS - SIB (Sistema de Informação de Beneficiários):**
    * *Dados:* Distribuição geográfica (UF e Região) e quantidade de vidas atreladas a cada operadora.
    * *Tipo:* Estruturado (CSV).
    * *Coleta:* Download direto via portal de Dados Abertos da ANS.
* **IBGE (Instituto Brasileiro de Geografia e Estatística):**
    * *Dados:* Malhas territoriais (GeoJSON) e dados populacionais.
    * *Coleta:* API do IBGE e download direto.

## 3. Análise Exploratória de Dados (EDA) e Tecnologias
A análise foi realizada em Python (via Google Colab), utilizando as bibliotecas `pandas`, `matplotlib` e `seaborn`. O script completo está disponível na pasta [`notebooks/EDA_semantix_saude_regional.ipynb`](notebooks/EDA_semantix_saude_regional.ipynb).

**Principais Tratamentos Realizados:**
* Leitura e extração do arquivo `.zip` original da ANS.
* Mapeamento e criação da coluna de Região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul) a partir da coluna de UF.
* Tratamento de tipos numéricos e agrupamento (soma) do total de beneficiários por região.

## 4. Relatório de Insights

Com base na Análise Exploratória de Dados (EDA) e nos cruzamentos realizados após os ajustes de filtragem (exclusão de planos exclusivamente odontológicos), os principais achados foram:

1. **Concentração de Mercado vs. Escala:**
   
A região Sudeste concentra a esmagadora maioria dos beneficiários (57,9%), demonstrando um mercado maduro e com grande volume de dados. Em contrapartida, as regiões Norte e Centro-Oeste somam menos de 12% do total.
   
2. **O Risco da Falta de Escala:**
   
A análise evidenciou que o volume de beneficiários fora do eixo Sul-Sudeste é muito menor. Para operadoras nessas regiões, a falta de escala agrava a sustentabilidade financeira, tornando-as mais vulneráveis a variações na sinistralidade.

3. **Sinistralidade Regional (Simulada):**

A inclusão da métrica de sinistralidade média por região (como um proxy para os dados do DIOPS) demonstra que operadoras menores enfrentam um desafio duplo: menor base de clientes para diluir custos e pressão sobre as despesas assistenciais.

**Sugestões de Ações para a Semantix:**

**Early Warning Systems Regionalizados:**
Criar modelos de IA que monitorem a sinistralidade de operadoras menores no Norte/Nordeste com baselines regionais, prevendo insolvência antes que afete os beneficiários.*
**Inteligência para Expansão:** Usar os dados de concentração para direcionar soluções de eficiência operacional para o Sudeste (onde há volume) e soluções de redução de risco para o Norte/Nordeste.

## 5. Visualização de Dados (Looker Studio)

O dashboard interativo foi construído no Looker Studio, contendo gráficos de barras (com rótulos de dados visíveis), gráfico de rosca (com tabela de apoio para melhor leitura), KPIs (com período de referência) e filtros interativos para explorar os dados.
 **[Acessar o Dashboard Interativo]([COLE_O_SEU_LINK_AQUI](https://colab.research.google.com/drive/1rSO4VTWVUL9Lr4YErLkmLu4y6XOdMllQ?usp=sharing))**
---
**Autor:** Italicio Natali

**Curso:** Análise de Dados / EBAC

**Parceiro:** Semantix
