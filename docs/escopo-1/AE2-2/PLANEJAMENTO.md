# Atividade de Estudo 2 — AE2-2
## Desenho técnico do Observatório Climático Local — revisão orientada pela devolutiva

**Autora:** Thalita Ferreira Lima de Paula  
**Docente identificado na apresentação do módulo:** Luís Henrique  
**Repositório e issues:** https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora  
**Disciplina:** Projeto Integrador Extensionista 2

**Problema e público.** O projeto pretende facilitar o acesso e a compreensão de informações históricas de chuva e temperatura por moradores de Juiz de Fora, especialmente interessados em áreas suscetíveis a alagamentos. Os registros não serão usados para afirmar que houve inundações.

**Contexto local:** a cobertura regional da estação chuvosa é particularmente relevante depois dos desastres de fevereiro de 2026. O Cemaden avaliou risco hidrológico MODERADO para a região intermediária de Juiz de Fora no começo de outubro. Notícias locais que citam o INMET apontam **305,5 mm no mês completo de outubro**, em comparação à normal mensal de **117,6 mm**, aproximadamente **2,60 vezes a normal**. Esses números são **externos** ao banco da Open-Meteo; não comprovam inundação em bairro específico e não serão usados como se fossem a mesma série meteorológica.

**Recorte definido na AE1:** Juiz de Fora/MG (latitude -21.764, longitude -43.350), de 01 a 30/10/2026, **30 dias consecutivos** e fuso `America/Sao_Paulo`. Fonte: API histórica Open-Meteo. Três variáveis: temperatura mínima diária (°C), temperatura máxima diária (°C) e precipitação diária (mm). O recorte e as perguntas planejadas foram mantidos.

## 1. Dicionário de dados — versão 1

A tabela principal prevista é `clima_diario`, com uma linha por localidade e data.

| Campo | Tipo DuckDB | Descrição / unidade | Origem | Regra de preenchimento e validação |
| --- | --- | --- | --- | --- |
| `cidade` | VARCHAR | Nome do município | Configuração: Juiz de Fora | Obrigatório; padronizado; parte da PK |
| `uf` | VARCHAR | Estado (sigla) | Configuração: MG | Obrigatório; duas letras; parte da PK |
| `latitude` | DOUBLE | Latitude, graus decimais | Configuração: -21.764 | Obrigatório; de -90 a 90 |
| `longitude` | DOUBLE | Longitude, graus decimais | Configuração: -43.350 | Obrigatório; de -180 a 180 |
| `data` | DATE | Data do registro diário | `daily.time` | Obrigatória; no recorte; parte da PK |
| `temperatura_min` | DOUBLE | Mínima diária (°C) | `daily.temperature_2m_min` | Aceita NULL; numérica; ≤ máxima quando ambas presentes |
| `temperatura_max` | DOUBLE | Máxima diária (°C) | `daily.temperature_2m_max` | Aceita NULL; numérica; ≥ mínima quando ambas presentes |
| `precipitacao_mm` | DOUBLE | Chuva diária acumulada (mm) | `daily.precipitation_sum` | Aceita NULL; numérica; ≥ 0 |

**Metadados de proveniência, conservados fora da tabela principal em JSON:** URL e parâmetros, hora UTC da coleta, coordenadas retornadas pela grade (**-21.75747, -43.384613**), elevação retornada (**704 m**), fuso retornado `America/Sao_Paulo`, deslocamento UTC e unidades declaradas (`°C`, `mm`, `iso8601`). Os arquivos `dados/original_open_meteo.json` e `dados/metadados_coleta.json` permitem auditar a origem sem inflar a tabela diária com metadados repetidos.

As coordenadas armazenadas serão as solicitadas à API. A localização da célula meteorológica de referência pode diferir das coordenadas informadas.

## 2. Modelo lógico e fluxo

**Modelo:** `clima_diario(cidade, uf, latitude, longitude, data, temperatura_min, temperatura_max, precipitacao_mm)`. **PK composta:** `(cidade, uf, data)`, que impede registros repetidos para o mesmo município e dia. Serão obrigatórios cidade, uf, latitude, longitude e data; as medidas meteorológicas admitem valores ausentes. Há **uma tabela, sem FK ou relacionamentos** nesta versão. A carga será precedida de verificação de duplicidade e usará atualização por chave (UPSERT) em reexecuções. A verificação de metadados exigirá fuso `America/Sao_Paulo`, unidades `°C` e `mm`, integridade de `daily.time` e coordenadas devolvidas válidas. A tabela é única; as informações da chamada serão preservadas em JSON, e não como outra tabela DuckDB.

**DDL do esquema planejado e implementado:**

```sql
CREATE TABLE clima_diario (
  cidade VARCHAR NOT NULL,
  uf VARCHAR NOT NULL,
  latitude DOUBLE NOT NULL,
  longitude DOUBLE NOT NULL,
  data DATE NOT NULL,
  temperatura_min DOUBLE,
  temperatura_max DOUBLE,
  precipitacao_mm DOUBLE,
  PRIMARY KEY (cidade, uf, data),
  CHECK (latitude BETWEEN -90 AND 90),
  CHECK (longitude BETWEEN -180 AND 180),
  CHECK (temperatura_min IS NULL OR temperatura_max IS NULL OR temperatura_min <= temperatura_max),
  CHECK (precipitacao_mm IS NULL OR precipitacao_mm >= 0)
);
```

**Fluxo previsto:** Open-Meteo → Python/Requests e JSON original preservado → pandas e validação → DuckDB → consultas SQL → painel Streamlit → comunicação com a comunidade. O GitHub reunirá os arquivos e acompanhará as tarefas.

![Fluxo técnico da solução](fluxo.svg)

## 3. Plano de qualidade — checagens antes da carga

| Checagem | Campo(s) | Regra ou teste | Ação em caso de falha |
| --- | --- | --- | --- |
| Estrutura da API | `daily.time` e três medidas | Listas obrigatórias presentes | Interromper e registrar a resposta |
| Alinhamento | Listas diárias | Todas com mesmo tamanho | Investigar antes de criar linhas |
| Campos obrigatórios | Cidade, UF, coordenadas, data | Nenhum NULL ou vazio | Corrigir configuração ou bloquear carga |
| Datas | `data` | Data válida entre 01 e 30/10/2026 | Identificar e rejeitar registro |
| Cobertura | `data` | Exatamente 30 dias consecutivos | Relatar lacunas e revisar a fonte |
| Duplicidade | `cidade`, `uf`, `data` | Uma linha por combinação | Investigar e bloquear repetição |
| Tipos e unidades | Três variáveis | Numéricos em °C/mm, ou NULL | Registrar valor incompatível; não inventar correção |
| Temperaturas | Mínima, máxima | Mínima ≤ máxima quando presentes | Investigar e impedir carga inconsistente |
| Precipitação | `precipitacao_mm` | Maior ou igual a zero quando presente | Investigar e rejeitar valor negativo |
| Ausências | Três variáveis | Contar NULL por coluna | Preservar NULL e informar cobertura |
| Plausibilidade | Mínima, máxima | Sinalizar valores fora de -30 a 60 °C | Investigar fonte; faixa ampla de triagem, não limite climatológico local |

**Checagens adicionais:** conferir `daily_units` da API (`°C`, `mm` e datas ISO), fuso retornado, coordenadas efetivas, elevação e carimbo UTC da coleta. Incompatibilidades de unidades ou fuso interromperão a carga; ausência de metadados opcionais será sinalizada. A faixa de plausibilidade é de triagem, não um limite oficial do INMET.

**Zero não equivale a ausência de informação:** 0 mm indica precipitação nula no registro disponível; NULL indica falta de dado. Não se preencherão ausências automaticamente.

## 4. Plano de análise e produto final

### 4.1. Perguntas, indicadores e visuais

| Pergunta | Campos necessários | Consulta/cálculo planejado | Indicador e unidade | Gráfico/tabela | Utilidade para moradores |
| --- | --- | --- | --- | --- | --- |
| Quanto choveu? | Cidade, data, precipitação | `SUM(precipitacao_mm)` no período | Chuva acumulada (mm) | Cartão e barras diárias | Comparar o volume acumulado entre dias |
| Em quantos dias choveu? | Cidade, data, precipitação | `COUNT(*) FILTER (WHERE precipitacao_mm >= 1)` | Dias com chuva (dias) | Cartão e tabela | Entender a frequência de registros positivos |
| Qual foi o dia de maior chuva? | Cidade, data, precipitação | `MAX(precipitacao_mm)` e data associada | Máximo diário (mm e data) | Cartão e barras diárias | Identificar o maior valor no recorte |

**Critérios dos indicadores:**

1. **Acumulado:** soma em mm dos dias com valores disponíveis; `SUM` ignora NULL. Comparar `COUNT(precipitacao_mm)` com `COUNT(*)` para informar a cobertura. Não representa volume de alagamento.
2. **Dias com chuva:** contar datas cuja precipitação seja maior ou igual a 1 mm; ignorar NULL e informar o número de dias com valor disponível. Evita contabilizar traços de precipitação inferiores a 1 mm como dia chuvoso; não é contagem de alagamentos.
3. **Maior dia:** obter a maior precipitação não nula e sua data, adotando desempate cronológico ou informando empates. Se não houver dados válidos, exibir “sem dados”, nunca 0 mm fictício. O valor descreve apenas o extremo do período.

**Indicadores complementares recomendados na devolutiva:** (a) maior soma de precipitação em **três dias consecutivos** (mm), janela móvel `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` com três dias válidos; (b) média das temperaturas máximas diárias (°C) com cobertura de dados válidos. Eles oferecem uma leitura da concentração da chuva e uma finalidade explícita à variável de temperatura. Os três indicadores iniciais permanecem documentados para manter a rastreabilidade da versão avaliada.

**Dois gráficos planejados:** barras para a precipitação diária (mm) e linhas para as temperaturas mínima e máxima ao longo das datas (°C). **Tabela consultável:** data, cidade e três medidas meteorológicas. Os dados serão ordenados cronologicamente, com fonte e unidades explícitas. Poderá ser oferecido filtro de dias para recalcular a seleção. **Não se antecipam resultados numéricos nesta fase de planejamento.**

### 4.2. Wireframe em Streamlit

A disposição prevista contém título, localidade e período, três cartões de KPI, dois gráficos, tabela de registros e espaço para fonte, unidades, explicações e limitações.

![Wireframe do painel](wireframe.svg)

### 4.3. Comunicação extensionista

A **Defesa Civil de Juiz de Fora é uma referência institucional de potencial diálogo**, não uma parceira formalmente comprometida com o projeto. Os pluviômetros mantidos pela Prefeitura e pelo Cemaden captam variação espacial entre bairros que um único ponto em grade não reproduz. O painel deverá explicar isso e direcionar dúvidas de risco aos canais oficiais.

O painel deverá ajudar moradores a consultar registros históricos em linguagem simples, com explicação de mm, °C, datas, totais e limites. Na apresentação ao público, serão colhidas dúvidas e sugestões de clareza, sem exposição de nomes, contatos ou imagens pessoais sem autorização. A fonte representa dados meteorológicos históricos em grade, não necessariamente medições diretas de estação local. Não serão emitidas previsões, alertas ou conclusões sobre alagamentos baseadas apenas nesses indicadores; informações de risco dependerão das fontes oficiais.

## 5. GitHub — documentação e tarefas

**Estrutura verificada:** pastas `src/` (Python), `dados/` (JSON, CSV e DuckDB), `sql/` (consultas), `tests/` (testes) e `docs/` (atividades e evidências). A documentação de planejamento está em `docs/escopo-1/AE2-2/`.

**Capturas reais do GitHub (quando a página permite coleta automatizada):**

![Estrutura de diretórios](../../evidencias/github_estrutura.png)

![Lista das issues](../../evidencias/github_issues.png)

![Issue 1 — coleta, critério de conclusão e responsável](../../evidencias/github_issue_1.png)

![Issue 4 — banco DuckDB, critério de conclusão e responsável](../../evidencias/github_issue_4.png)

**Evidências visuais do repositório:** [issues e seus critérios de conclusão](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues), [estrutura de diretórios](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora); as capturas obtidas na verificação automatizada, quando disponíveis, estão em `docs/evidencias/github_issues.png` e `docs/evidencias/github_estrutura.png`. As issues foram verificadas individualmente e contêm descrição e critério de conclusão; não se atribuiu responsável nominal quando não consta.


O repositório contém o desenho e os diagramas em `docs/escopo-1/AE2-2/`, o README e as pastas `src/`, `dados/` e `sql/`. O documento descreve a **solução planejada**, embora o repositório também reúna implementações de etapas posteriores.

As **sete issues** da implementação possuem descrição e condição de conclusão: [#1 coleta](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/1), [#2 JSON original](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/2), [#3 pandas e qualidade](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/3), [#4 DuckDB](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/4), [#5 SQL e KPIs](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/5), [#6 Streamlit](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/6) e [#7 documentação e comunicação](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues/7).

**Fonte:** [Open-Meteo — API histórica](https://open-meteo.com/en/docs/historical-weather-api).

## Referências institucionais para contextualização (fontes distintas dos dados da API)

- [Cemaden: previsão de risco geo-hidrológico em 02/10/2026](https://www.gov.br/cemaden/pt-br/assuntos/riscos-geo-hidrologicos/previsao-de-riscos-geo-hidrologicos-para-os-dias-01-10-02-10-03-10-e-04-10-2026)
- [INMET: destaques meteorológicos de outubro de 2026](https://portal.inmet.gov.br/noticias/nota-sobre-os-destaques-meteorol%C3%B3gicos-de-outubro-de-2026)
- [Notícia local citando dados do INMET: 305,5 mm e média de 117,6 mm](https://www.acessa.com/cidade/2026/11/amp/344824-juiz-de-fora-tem-dois-alertas-de-tempestades-e-registra-quase-o-dobro-da-chuva-esperada-em-tres-meses.html)
- [Cemaden: rede pluviométrica e manutenção em Juiz de Fora](https://www.gov.br/cemaden/pt-br/assuntos/noticias-cemaden/equipes-tecnicas-do-cemaden-prosseguem-na-manutencao-de-equipamentos-na-regiao-de-juiz-de-fora)

**Nota de comparabilidade:** a referência de **305,5 mm** diz respeito à estação do INMET e ao mês completo de outubro; **214,5 mm** é a soma obtida da grade Open-Meteo de **01 a 30/10/2026**. Nem o ponto espacial nem a cobertura temporal coincidem. É incorreto tomar sua diferença como erro de medição ou comparar diretamente os 214,5 mm à normal mensal de 117,6 mm para classificar o mês da grade. A normal ajuda a contextualizar os dados independentes da estação, sem substituir os indicadores calculados.
