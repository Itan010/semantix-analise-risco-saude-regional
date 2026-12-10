# Projeto de Parceria Semantix: Análise Regional da Sustentabilidade na Saúde Suplementar

Este repositório contém o desenvolvimento do projeto prático de parceria entre o curso e a **Semantix**. O objetivo é solucionar uma problemática real do mercado utilizando análise de dados públicos, culminando na criação de dashboards e relatórios de insights.

## 1. Dissertação sobre o Problema

**Descrição do Problema:**

O mercado de saúde suplementar no Brasil é marcado por enormes disparidades regionais. Enquanto a região Sudeste concentra a maior parte dos beneficiários e das operadoras, outras regiões (como Norte e Nordeste) enfrentam dinâmicas de mercado muito diferentes, com operadoras de pequeno e médio porte operando em margens apertadas. O problema central é a **dificuldade de monitorar a saúde financeira e a sustentabilidade dessas operadoras de forma regionalizada**, o que impede a identificação precoce de crises locais que podem deixar milhares de beneficiários desassistidos.

**Importância e Relevância no Contexto Específico:**

A quebra de uma operadora de saúde gera um efeito cascata, sobrecarregando o SUS e gerando crises no atendimento. Para a **Semantix**, que atua na orquestração de dados e inteligência artificial para setores regulados, entender esse cenário é estratégico. Uma análise regionalizada permite que a empresa ofereça soluções baseadas em IA (como *Early Warning Systems* - Sistemas de Alerta Precoce) para reguladores, hospitais e seguradoras, mitigando riscos de crédito e garantindo a sustentabilidade do ecossistema de saúde.

**Como a Análise de Dados Ajuda a Mitigar o Problema:**

Através da Análise Exploratória de Dados (EDA) de bases financeiras públicas, podemos cruzar indicadores de liquidez e sinistralidade com a localização geográfica. A análise permitirá:

- Identificar quais regiões apresentam maior volatilidade e risco financeiro.
- Criar *baselines* (linhas de base) regionais para o setor.
- Detectar anomalias que antecedem crises financeiras, servindo de insumo para futuros modelos preditivos de IA.

## 2. Levantamento das Fontes de Dados

Para viabilizar esta análise, utilizaremos fontes de dados públicas, estruturadas e de livre acesso:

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

A análise foi realizada em Python (via Google Colab). Para garantir a acurácia dos dados e atender aos requisitos de sustentabilidade, foram realizados os seguintes tratamentos:

* **Leitura de múltiplos arquivos:** Extração e concatenação de todos os meses disponíveis no pacote da ANS (Set/25 a Jun/26), permitindo a análise da evolução temporal.
  
* **Filtro de Modalidade:** Exclusão de planos exclusivamente odontológicos, garantindo que o volume represente a saúde suplementar médico-hospitalar.
  
* **Mapeamento Regional:** Agrupamento dos dados pelas 5 macrorregiões brasileiras.

## 4. Relatório de Insights

Com base na análise dos dados filtrados e da evolução temporal, os principais achados foram:

"1. Evolução e Concentração: Observa-se que a região Sudeste concentra a maioria dos beneficiários (aprox. 54,4%) de forma estável ao longo dos meses analisados, seguida pelo Nordeste (19,3%). O volume de beneficiários cresce de forma lenta, evidenciando um mercado maduro."
   
2. **O Risco da Falta de Escala (Norte/Nordeste):** A análise cruzada revelou que as regiões Norte e Nordeste possuem um número drasticamente menor de beneficiários (juntas, somam menos de 21%). A baixa escala geográfica é um fator de risco real para a sustentabilidade financeira dessas operadoras locais, que têm menos margem para diluir custos assistenciais.
   
3. **Análise Temporal:** O gráfico de evolução (Meses 2509 a 2606) mostra que a distribuição de mercado entre as regiões se mantém praticamente inalterada, o que indica uma barreira de entrada alta para expansão em regiões já dominadas.

**Sugestões de Ações para a Semantix:**

* **Early Warning Systems Regionalizados:** Criar modelos de IA focados nas operadoras menores do Norte/Nordeste, usando a sinistralidade como gatilho para prever insolvência.
  
* **Inteligência para Expansão:** Usar os dados de evolução temporal para direcionar soluções de eficiência operacional para as grandes operadoras do Sudeste (onde há volume) e soluções de redução de risco para o Norte/Nordeste.

## 5. Visualização de Dados (Looker Studio)

O dashboard interativo foi construído no Looker Studio, contendo gráficos de barras, rosca, KPI, série temporal para análise de evolução, tabela de apoio e filtros interativos (Região).

 **[Acessar o Dashboard Interativo](https://datastudio.google.com/reporting/ff30f676-09b1-4fd1-83d0-691209a4017a)**
---
**Autor:** Italicio Natali

**Curso:** Análise de Dados / EBAC

**Parceiro:** Semantix
