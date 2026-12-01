# Observatório Climático Local — Juiz de Fora/MG

**Autora:** Thalita Ferreira Lima de Paula  
**Projeto Integrador Extensionista 2** · Repositório: https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora

## Sobre o projeto

O Observatório Climático Local organiza dados históricos de precipitação e temperatura de Juiz de Fora, com atenção à necessidade de informações claras para moradores de áreas sujeitas a alagamentos. A proposta é facilitar a consulta e a compreensão dos registros, apresentando indicadores e gráficos em linguagem acessível.

O projeto não substitui os avisos oficiais da Defesa Civil: **registros de chuva não indicam, por si só, a ocorrência de alagamentos**.

## Recorte e resultados

- **Localidade:** Juiz de Fora, Minas Gerais.
- **Período:** 1º a 30 de outubro de 2026 (30 dias consecutivos).
- **Fonte:** API histórica [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api).
- **Variáveis:** temperatura mínima diária (°C), temperatura máxima diária (°C) e precipitação diária (mm).
- **Chuva acumulada:** 214,5 mm.
- **Dias com precipitação ≥ 1 mm:** 22 de 30 dias válidos (oito dias com menos de 1 mm).
- **Maior precipitação diária:** 29,1 mm, em 30 de outubro.
- **Maior acumulado de três dias:** 58,2 mm, de 3 a 5 de outubro.
- **Média das máximas diárias:** 24,97 °C.

Os 30 registros foram armazenados na tabela `clima_diario`, em DuckDB. A validação identificou zero duplicidades e zero valores ausentes nas três variáveis.

## Tecnologias

| Etapa | Ferramenta |
| --- | --- |
| Coleta e preservação da resposta original | Python, Requests, JSON |
| Preparação e verificação dos dados | pandas |
| Armazenamento | DuckDB |
| Consultas e indicadores | SQL |
| Painel de visualização | Streamlit |
| Versionamento e execução automatizada | GitHub e GitHub Actions |

## Executar o projeto

É necessário Python 3.10 ou superior e conexão à internet para a coleta.

```bash
python -m venv .venv
# No Windows PowerShell: .venv\Scripts\Activate.ps1
# No Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
python src/coleta.py
python src/banco.py
python src/gerar_resultados.py
python -m unittest discover -s tests -v
streamlit run src/app.py
```

O painel permite escolher um intervalo de dias, visualizar os resultados correspondentes e baixar a tabela selecionada em CSV. Ele consulta o banco em modo de leitura, sem repetir a coleta.

A pasta `dados/` contém a resposta original da API, o CSV diário, os metadados de coleta, o relatório de qualidade e o banco DuckDB. Os arquivos podem ser reproduzidos pelos scripts. A chave composta `(cidade, uf, data)` evita duplicações em novas cargas.

## Proveniência e contexto regional

A consulta requisitou (-21.764, -43.350), mas a grade retornada pela Open-Meteo tem coordenadas (-21.75747, -43.384613) e elevação de 704 m; fonte, unidades, fuso e data de coleta estão em `dados/metadados_coleta.json`. Notícias baseadas em dados do INMET registraram 305,5 mm no mês completo, contra normal mensal de 117,6 mm. **Não se misturam os números do INMET com a soma de 214,5 mm da Open-Meteo (1º a 30/10)**: instrumentos, pontos e recortes diferem. O Cemaden e a Defesa Civil disponibilizam observações/alertas locais, que não foram integrados ao banco. Não existe parceria formal com a Defesa Civil.

## Entrega das atividades

Cada atividade possui um relatório próprio, disponível em PDF e em formato Word editável. **Para enviar à faculdade, anexe o PDF correspondente e informe o endereço deste repositório.** O relatório de consolidação descreve os resultados da implementação e a comunicação inicial com cinco pessoas, sem afirmar que houve avaliação formal de um site público.

## Arquivos e entregas

| Material | Acesso |
| --- | --- |
| Planejamento da AE2-2 | [PDF](docs/escopo-1/AE2-2/PLANEJAMENTO.pdf) · [Word](docs/escopo-1/AE2-2/PLANEJAMENTO.docx) |
| Implementação e análise da AE1-2 | [PDF](docs/escopo-1/AE1-2/RELATORIO_FINAL.pdf) · [Word](docs/escopo-1/AE1-2/RELATORIO_FINAL.docx) |
| Relatório de consolidação | [PDF](docs/final/RELATORIO_FINAL.pdf) · [Word](docs/final/RELATORIO_FINAL.docx) |
| Resultados e verificações | [Evidências de execução](docs/escopo-1/AE1-2/RESULTADOS_EXECUCAO.md) |
| Painel em funcionamento | [Captura do Streamlit](docs/evidencias/dashboard_streamlit.png) |
| Gráficos | [Precipitação](docs/graficos/precipitacao_diaria.svg) · [Temperaturas](docs/graficos/temperaturas_diarias.svg) |
| Comunicação com a comunidade | [Devolutiva](docs/devolutiva/RELATO_REAL.md) · [Guia de leitura](docs/devolutiva/GUIA_PARA_MORADORES.md) |

Os códigos estão em `src/`, as consultas em `sql/`, os testes em `tests/` e a documentação em `docs/`. O planejamento e a execução podem ser acompanhados nas [sete issues do projeto](https://github.com/ThalitaFelima/observatorio-climatico-juiz-de-fora/issues).

## Devolutiva à comunidade

Entre **17 e 20 de novembro de 2026**, conversei com cinco pessoas e apresentei a API, o banco de dados e os benefícios do observatório. O retorno foi positivo: elas consideraram importante reunir essas informações, mas chamaram a atenção para a dificuldade de acesso aos registros. A observação reforçou a necessidade de manter o painel simples, divulgar como consultá-lo e explicar os indicadores sem excesso de termos técnicos. O encontro e as contribuições estão descritos no [registro da devolutiva](docs/devolutiva/RELATO_REAL.md).

## Limitações e fontes

A consulta utiliza um ponto de referência na cidade, não dados específicos de todos os bairros. A Open-Meteo trabalha com dados históricos em grade, de modo que a localização efetiva do dado pode diferir das coordenadas solicitadas. O intervalo de 30 dias é útil para um exercício de análise, mas não permite identificar tendências climáticas de longo prazo nem confirmar episódios de inundação.

- [Open-Meteo — API histórica](https://open-meteo.com/en/docs/historical-weather-api)
- [Prefeitura de Juiz de Fora — suscetibilidade a inundações](https://sisurb.pjf.mg.gov.br/server/rest/services/SISURB_dcivil/inundacao/MapServer/0)

## Referências institucionais para contextualização (fontes distintas dos dados da API)

- [Cemaden: previsão de risco geo-hidrológico em 02/10/2026](https://www.gov.br/cemaden/pt-br/assuntos/riscos-geo-hidrologicos/previsao-de-riscos-geo-hidrologicos-para-os-dias-01-10-02-10-03-10-e-04-10-2026)
- [INMET: destaques meteorológicos de outubro de 2026](https://portal.inmet.gov.br/noticias/nota-sobre-os-destaques-meteorol%C3%B3gicos-de-outubro-de-2026)
- [Notícia local citando dados do INMET: 305,5 mm e média de 117,6 mm](https://www.acessa.com/cidade/2026/11/amp/344824-juiz-de-fora-tem-dois-alertas-de-tempestades-e-registra-quase-o-dobro-da-chuva-esperada-em-tres-meses.html)
- [Cemaden: rede pluviométrica e manutenção em Juiz de Fora](https://www.gov.br/cemaden/pt-br/assuntos/noticias-cemaden/equipes-tecnicas-do-cemaden-prosseguem-na-manutencao-de-equipamentos-na-regiao-de-juiz-de-fora)

**Nota de comparabilidade:** a referência de **305,5 mm** diz respeito à estação do INMET e ao mês completo de outubro; **214,5 mm** é a soma obtida da grade Open-Meteo de **01 a 30/10/2026**. Nem o ponto espacial nem a cobertura temporal coincidem. É incorreto tomar sua diferença como erro de medição ou comparar diretamente os 214,5 mm à normal mensal de 117,6 mm para classificar o mês da grade. A normal ajuda a contextualizar os dados independentes da estação, sem substituir os indicadores calculados.
