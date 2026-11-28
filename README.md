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

*Em desenvolvimento...*
*(Este tópico será atualizado com os scripts Python/Pandas contendo a limpeza, tratamento de nulos, mapeamento das UFs para as 5 regiões brasileiras e análise descritiva).*

## 4. Relatório de Insights

*Em desenvolvimento...*
*(Este tópico conterá o resumo dos principais achados, a relevância dos dados para o problema e as sugestões de ações baseadas nas anomalias encontradas).*

## 5. Visualização de Dados (Looker Studio)

*Em desenvolvimento...*
*(Aqui será inserido o link para o dashboard interativo no Looker Studio, contendo visões macro (mapas), temporais e tabelas de alerta regional).*

---
**Autor:** Italicio Natali
**Curso:** Análise de Dados / EBAC
**Parceiro:** Semantix
