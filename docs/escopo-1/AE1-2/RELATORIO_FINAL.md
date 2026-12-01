# Atividade de Estudo 1 — Relatório técnico e analítico

**Autora:** Thalita Ferreira Lima de Paula · **Repositório:** https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora

**Observatório Climático Local | Juiz de Fora (MG)**  
**Período analisado:** 1º a 30 de outubro de 2026

## 1. Contextualização e continuidade do planejamento

O Observatório Climático Local foi planejado para facilitar o acesso a informações históricas de chuva e temperatura em Juiz de Fora. O público beneficiário são moradores da cidade, especialmente pessoas interessadas nas condições de chuva em áreas suscetíveis a alagamentos. O projeto organiza os dados de forma compreensível, sem confundir chuva registrada com ocorrência de inundação.

Foi mantido o recorte definido no planejamento: **uma localidade**, com referência em **-21.764, -43.350**, **30 dias consecutivos** e três variáveis diárias: precipitação (mm), temperatura mínima (°C) e temperatura máxima (°C). As perguntas analíticas e seus indicadores são: **quanto choveu no período?** (soma da precipitação, em mm); **em quantos dias houve chuva?** (dias com precipitação de pelo menos 1 mm); e **qual foi o dia de maior chuva?** (maior acumulado diário em mm e sua data). Não foi necessário alterar esse recorte.

## 2. Fonte, coleta e arquivos gerados

Os registros foram obtidos da **API histórica da Open-Meteo**, por requisição HTTP com **Python e Requests**. A data e a hora UTC da **coleta mais recente** são preservadas em `dados/metadados_coleta.json` (campo `coletado_em_utc`), sem confundir o momento da consulta com o período meteorológico analisado. Os parâmetros foram: `latitude=-21.764`; `longitude=-43.350`; `start_date=2026-10-01`; `end_date=2026-10-30`; `daily=temperature_2m_min,temperature_2m_max,precipitation_sum`; e `timezone=America/Sao_Paulo`.

A resposta recebida foi preservada em `dados/original_open_meteo.json`. Os parâmetros e o momento da coleta constam em `dados/metadados_coleta.json`. O tratamento produziu `dados/clima_diario.csv`, `dados/qualidade.json` e o banco `dados/clima.duckdb`. A resposta da API contém **30 datas** no objeto `daily`.

## 3. Tratamento, qualidade e armazenamento

Com **pandas**, os arrays diários do JSON foram convertidos em uma tabela. A coluna `time` passou a `data`, e as variáveis foram padronizadas como `temperatura_min`, `temperatura_max` e `precipitacao_mm`. As datas foram convertidas e conferidas; os valores meteorológicos foram convertidos para tipos numéricos. O processo verifica cobertura do período, valores ausentes, duplicações, precipitação negativa e temperatura mínima superior à máxima. Dados ausentes são mantidos como ausentes, sem substituição por zero.

**Estrutura da tabela principal `clima_diario` (DuckDB):**

| Campo | Tipo | Significado |
| --- | --- | --- |
| `cidade`, `uf` | VARCHAR | Município e unidade federativa |
| `latitude`, `longitude` | DOUBLE | Coordenadas utilizadas na consulta |
| `data` | DATE | Dia do registro meteorológico |
| `temperatura_min`, `temperatura_max` | DOUBLE | Mínima e máxima diárias, em °C |
| `precipitacao_mm` | DOUBLE | Precipitação acumulada diária, em mm |

A chave primária é **(`cidade`, `uf`, `data`)**: uma linha por cidade e dia. A carga usa `INSERT ... ON CONFLICT DO UPDATE`, de modo que uma nova execução atualiza o mesmo registro, em vez de criar duplicatas.

A validação foi ampliada para conferir **fuso, unidades meteorológicas e metadados do ponto de grade**. A API devolveu -21.75747, -43.384613 e elevação de 704 m, diferentes das coordenadas solicitadas (-21.764, -43.350); a origem e a hora UTC permanecem no arquivo de metadados.

**Evidência da qualidade e da carga:**

| Verificação | Resultado |
| --- | ---: |
| Datas esperadas / registros carregados | 30 / 30 |
| Datas distintas / registros duplicados | 30 / 0 |
| Valores ausentes em temperatura mínima, máxima e precipitação | 0 / 0 / 0 |
| Registros no banco após a carga | 30 |

**Amostra da tabela carregada (dados reais, com datas e unidades):**

| Data | Mín. (°C) | Máx. (°C) | Chuva (mm) |
| --- | ---: | ---: | ---: |
| 01/10/2026 | 17,6 | 30,5 | 12,1 |
| 15/10/2026 | 18,1 | 28,3 | 4,7 |
| 30/10/2026 | 16,9 | 26,2 | 29,1 |

O arquivo de qualidade não registra inconsistências para esse recorte. O código interrompe a carga quando identifica problemas estruturais ou valores incompatíveis; não corrige números meteorológicos por suposição.

## 4. Consultas SQL, indicadores e interpretação

As consultas abaixo utilizam a tabela persistente, com filtro para **Juiz de Fora, de 01 a 30/10/2026**. A íntegra comentada está em `sql/consultas.sql`.

**Pergunta 1 — Quanto choveu no período?**
```sql
SELECT ROUND(SUM(precipitacao_mm), 1) AS chuva_total_mm,
       COUNT(*) AS registros, COUNT(precipitacao_mm) AS dias_validos
FROM clima_diario
WHERE cidade = 'Juiz de Fora'
  AND data BETWEEN DATE '2026-10-01' AND DATE '2026-10-30';
```
**Resultado:** **214,5 mm**, com **30 registros e 30 valores válidos**. É a soma da chuva diária disponível para a área de referência, e não um volume de inundação.

**Pergunta 2 — Em quantos dias houve precipitação acima de zero?**
```sql
SELECT COUNT(*) FILTER (WHERE precipitacao_mm >= 1) AS dias_chuva,
       COUNT(precipitacao_mm) AS dias_validos
FROM clima_diario
WHERE cidade = 'Juiz de Fora'
  AND data BETWEEN DATE '2026-10-01' AND DATE '2026-10-30';
```
**Resultado:** **22 dias com chuva (≥ 1 mm), de 30 dias válidos**. Oito dias tiveram menos de 1 mm e deixam de ser contados como dias chuvosos pelo novo limiar. Valores nulos continuam excluídos dos cálculos.

**Pergunta 3 — Qual foi o maior acumulado diário e em que data ocorreu?**
```sql
SELECT data, precipitacao_mm AS maior_chuva_mm
FROM clima_diario
WHERE cidade = 'Juiz de Fora'
  AND data BETWEEN DATE '2026-10-01' AND DATE '2026-10-30'
  AND precipitacao_mm IS NOT NULL
ORDER BY precipitacao_mm DESC, data ASC LIMIT 1;
```
**Resultado:** **29,1 mm em 30/10/2026**. Esse foi o maior valor diário do recorte, sem comprovar ocorrência de alagamento.

### Análises adicionais recomendadas

A **maior soma em três dias consecutivos** foi de **58,2 mm (03 a 05/10/2026)**, calculada apenas com janelas completas e valores válidos; a **média das máximas diárias** foi **24,97 °C**. São indicadores complementares de concentração da chuva e comportamento térmico; não comprovam inundações.

## 5. Critérios de sucesso, relevância e limitações

O planejamento previa uma base com 30 dias consecutivos, três variáveis, uma tabela sem duplicações e três perguntas respondidas por SQL. **Esses critérios técnicos foram atendidos** na base publicada. A comunicação por meio de um painel acessível e a avaliação do uso pela comunidade pertencem à continuidade do projeto, não sendo condição para esta etapa da atividade.

A escolha de outubro foi contextualizada por fontes externas: notícias locais que citam o INMET registram **305,5 mm no mês completo de outubro**, contra a média mensal de **117,6 mm** (aproximadamente 2,60 vezes a normal); o Cemaden publicou avaliação de risco hidrológico regional naquele período. Essa série do INMET **não é diretamente comparável** à grade Open-Meteo de 01 a 30/10 que totalizou 214,5 mm.

A apresentação dos valores pode ajudar moradores a comparar a frequência e a intensidade das chuvas e a compreender melhor os registros históricos. Entretanto, os dados da Open-Meteo são **históricos e provenientes de grade/modelagem**, não necessariamente medições de uma estação instalada na localidade exata. Uma única referência espacial e 30 dias não descrevem diferenças entre bairros, não demonstram eventos de alagamento e não permitem identificar tendências climáticas de longo prazo. **Esta análise não é uma previsão meteorológica nem um sistema de alerta.**

O projeto utiliza informações meteorológicas públicas. Eventuais contribuições de moradores devem ser relatadas sem expor nomes, contatos ou outros dados pessoais sem autorização. O painel deve remeter a fontes oficiais quando o assunto envolver riscos e alertas.

**Evidências no repositório:** `dados/metadados_coleta.json` (requisição e data), `dados/original_open_meteo.json` (resposta original), `dados/qualidade.json` (validações), `dados/clima_diario.csv` e `dados/clima.duckdb` (registros), `sql/consultas.sql` (cálculos), `docs/escopo-1/AE1-2/RESULTADOS_EXECUCAO.md` (resultados).  
**Fonte:** Open-Meteo — https://open-meteo.com/en/docs/historical-weather-api

## Referências institucionais para contextualização (fontes distintas dos dados da API)

- [Cemaden: previsão de risco geo-hidrológico em 02/10/2026](https://www.gov.br/cemaden/pt-br/assuntos/riscos-geo-hidrologicos/previsao-de-riscos-geo-hidrologicos-para-os-dias-01-10-02-10-03-10-e-04-10-2026)
- [INMET: destaques meteorológicos de outubro de 2026](https://portal.inmet.gov.br/noticias/nota-sobre-os-destaques-meteorol%C3%B3gicos-de-outubro-de-2026)
- [Notícia local citando dados do INMET: 305,5 mm e média de 117,6 mm](https://www.acessa.com/cidade/2026/11/amp/344824-juiz-de-fora-tem-dois-alertas-de-tempestades-e-registra-quase-o-dobro-da-chuva-esperada-em-tres-meses.html)
- [Cemaden: rede pluviométrica e manutenção em Juiz de Fora](https://www.gov.br/cemaden/pt-br/assuntos/noticias-cemaden/equipes-tecnicas-do-cemaden-prosseguem-na-manutencao-de-equipamentos-na-regiao-de-juiz-de-fora)

**Nota de comparabilidade:** a referência de **305,5 mm** diz respeito à estação do INMET e ao mês completo de outubro; **214,5 mm** é a soma obtida da grade Open-Meteo de **01 a 30/10/2026**. Nem o ponto espacial nem a cobertura temporal coincidem. É incorreto tomar sua diferença como erro de medição ou comparar diretamente os 214,5 mm à normal mensal de 117,6 mm para classificar o mês da grade. A normal ajuda a contextualizar os dados independentes da estação, sem substituir os indicadores calculados.
