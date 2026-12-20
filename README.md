# Quem o arquivo registra? Obras e metadados literários no cyberespaço e no espaço atlântico do Sul Global (1990–2020)
# Carlos André Cordeiro de Oliveira

MVP de **análise exploratória e pré-processamento de dados**. O projeto articula ciência de dados com *Cultural Analytics* e *Critical Code Studies*: as consultas, filtros e regras de limpeza são tratados como decisões interpretativas, documentadas e comparadas com alternativas.

**Dataset:** Obras literárias do Wikidata (CC0) e World Development Indicators do Banco Mundial (CC BY 4.0), coletados em 20/12/2026 e versionados em `data/raw/` no repositório [literary-atlantic-global-south](https://github.com/literaturaandre-byte/literary-atlantic-global-south).

**Versão entregue:** 20/12/2026

**Google Colab:** https://colab.research.google.com/drive/1IhkDtnPHi08XOZ7d9UmlhL5AWdO1vAS1

## Problema e perguntas

A pergunta de partida é: *quais fatores passíveis de análise de dados mais influenciam a produção literária no Sul Global no século XXI ou na contemporaneidade?* Como não existe uma base aberta e comparável de **produção** literária, o trabalho investiga o **registro** de obras literárias no Wikidata e sua relação com indicadores do Banco Mundial, nos países das Américas, da Europa e da África.

- **H1:** o número de obras registradas por milhão de habitantes está positivamente associado ao PIB per capita (PPC) e ao acesso à internet.
- **H2:** países do Sul Global (África, América Latina e Caribe) têm, em mediana, menos obras registradas por milhão de habitantes do que os do Norte Global.
- **H3:** os registros do Sul Global têm metadados menos completos, e o filtro de línguas europeias exclui uma parcela maior das obras do Sul.

## Principais resultados

| Hipótese | Resultado |
|---|---|
| H1 | Sustentada de forma fraca: Spearman ≈ 0,29 (PIB) e 0,35 (internet). PIB e internet são muito correlacionados entre si (ρ = 0,89). |
| H2 | Sustentada nos dois critérios de Sul Global, mas a magnitude depende do critério: a razão entre as medianas do Norte e do Sul é de cerca de 20 (critério regional) e de cerca de 6 (critério de renda). |
| H3 | Parcialmente sustentada quanto à completude (diferenças de cerca de 1 ponto percentual). Não sustentada quanto ao filtro de línguas, que exclui mais o Norte (23,3%) do que o Sul (7,6%). |

Resultado transversal: **58,8% das obras do período não têm país de origem** no Wikidata. O campo "país" mistura Estados, subdivisões, cidades, línguas e até um povo. Os detalhes, as limitações e os próximos passos estão na seção 6 do notebook.

## Dados

| Fonte | Licença | Coleta |
|---|---|---|
| [Wikidata](https://www.wikidata.org/), via [Wikidata Query Service](https://query.wikidata.org/) | CC0 1.0 | 20/12/2026 |
| Banco Mundial, [World Development Indicators](https://datatopics.worldbank.org/world-development-indicators/) (API v2): SP.POP.TOTL, NY.GDP.PCAP.PP.KD, IT.NET.USER.ZS | CC BY 4.0 (verificada por indicador) | 20/12/2026 (base atualizada em 16/12/2026) |

- Nenhuma fonte exige conta, chave ou credencial.
- Não há dados pessoais: não foram coletados títulos, autores nem dados de pessoas, apenas identificadores de obras, datas, países e línguas.
- O dicionário completo das variáveis está na seção 2.2 do notebook.

**Atribuição exigida (CC BY 4.0):** World Bank, *World Development Indicators* (2026), indicadores SP.POP.TOTL, NY.GDP.PCAP.PP.KD e IT.NET.USER.ZS. O indicador de internet tem como fonte primária a União Internacional de Telecomunicações (UIT).

## Como executar

1. Clique no selo **Abrir no Colab**, acima.
2. No Colab, use **Ambiente de execução → Executar tudo**.

Não é preciso instalar pacotes, fazer upload de arquivos nem informar credenciais. O notebook lê os dados pelas URLs públicas deste repositório, **fixadas no commit** `2e7dca6`, e por isso sempre usa exatamente os mesmos arquivos. Não há operações aleatórias, então a execução é determinística.

**Dependências:** Python 3, pandas, NumPy e Matplotlib, todos pré-instalados no Colab. A versão entregue foi executada com Python 3.13, pandas 2.2.3, NumPy 2.1.3 e Matplotlib 3.10.0. As versões efetivas de cada execução são impressas na seção 3.

**Refazer a coleta (opcional):** `notebooks/00_coleta_dados.ipynb` documenta e executa a coleta. Como o Wikidata é editado continuamente, uma nova coleta produz números ligeiramente diferentes. A análise usa a versão fixada em `data/raw/`.

## Estrutura do repositório

```
literary-atlantic-global-south/
├── data/
│   ├── raw/                      dados brutos da coleta de 20/12/2026 (nunca editados)
│   │   ├── wikidata_obras_1990_2020.csv
│   │   ├── wikidata_rotulos.csv
│   │   ├── metadados_coleta_wikidata.json
│   │   ├── banco_mundial_indicadores_1990_2020.csv
│   │   ├── banco_mundial_paises.csv
│   │   └── metadados_coleta_banco_mundial.json
│   └── processed/                saídas opcionais do pré-processamento (regeneradas pelo notebook)
├── notebooks/
│   ├── 00_coleta_dados.ipynb                    coleta documentada (Wikidata e Banco Mundial)
│   └── MVP_literary_atlantic_global_south.ipynb relatório: análise exploratória e pré-processamento
├── LICENSE                       MIT (código)
└── README.md
```

## Decisões de pré-processamento

| Decisão | Escolha | Alternativas comparadas |
|---|---|---|
| D1 — Datas | Remover linhas repetidas, descartar datas menos precisas que o ano e manter a data mais antiga de cada obra | Data mais antiga × mais recente |
| D2 — País | Códigos ISO com dados no Banco Mundial + 25 subdivisões e cidades mapeadas (conferidas pelo rótulo) | Mapeamento estrito × com subdivisões |
| D3 — Sul Global | Critério regional (principal) e critério de renda (sensibilidade) | Regional × renda |
| D4 — Línguas | 4 códigos-base + 20 variantes conferidas | Só códigos-base × lista de variantes × expressão regular |

Não há escalonamento nem imputação, e a divisão em treino e teste não se aplica, porque o objetivo é descritivo. As justificativas estão na seção 5.1.

## Licenças

- **Código:** MIT (ver `LICENSE`).
- **Dados:** mantêm as licenças de origem: Wikidata em CC0 1.0 e Banco Mundial em CC BY 4.0, com os termos adicionais do Banco Mundial.

##  Declaração de uso parcial de inteligência artificial

Este trabalho foi desenvolvido com assistência parcial e crítica de um modelo de linguagem (Claude, opus 5.5, da Anthropic), usado como tutor socrático de programação para dados. O assistente colaborou com a reformulação das perguntas e o desenho da coleta em duas partes. Também auxiliou na verificação de licenças em fontes primárias.

O autor definiu o problema de pesquisa, o recorte metodológico e os critérios teóricos; aprovou, revisou ou alterou cada decisão; executou a coleta e o notebook no Google Colab; e revisou os textos e as saídas. Os números citados nas interpretações foram conferidos contra as saídas deste notebook, executado sobre os dados versionados no repositório. A responsabilidade pelo conteúdo, pelas escolhas metodológicas e pelas conclusões é do autor.