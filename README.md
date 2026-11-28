# CONSERPAV BIG DATA

Projeto desenvolvido nas disciplinas de Inteligência Artificial e Big Data e Ciência de Dados
(Análise e Desenvolvimento de Sistemas, UniBalsas Centro Universitário).

**Etapa atual:** TED 04 – Integração dos resultados, ética, LGPD e Data Storytelling (**versão final**, Documento Técnico v4.0).

| Etapa | Tema | Material |
|---|---|---|
| TED 01 | Prospecção, diagnóstico e seleção dos dados | `projeto/docs/TED01-BIG-DATA.pdf`, `projeto/docs/ted01-materia-IA.pdf`, `projeto/src/analise01.ipynb` |
| TED 02 | Limpeza, saneamento e análise exploratória | `projeto/docs/TED-02-BIG-DATA.pdf`, `projeto/src/TED02.ipynb` |
| TED 03 | Modelagem preditiva e Machine Learning | `projeto/src/TED03.ipynb`, `projeto/docs/TED3-ALEX-1.pdf` e gráficos em `projeto/data/` |
| TED 04 | Integração, ética, LGPD e Data Storytelling | [Documento final](projeto/docs/TED4-ALEX-1.pdf) e `projeto/src/TED04.ipynb` |

## Integrantes

- Andrei Pereira Lima
- Carlos Oliveira Lopes
- Kaio Moreira Morais
- Priscila Ferreira Dias Santos
- Ywd Rhavell Ferreira Carvalho

## Descrição do problema

A Conserpav, empresa do setor de obras e pavimentação, controla a frequência e o fechamento
de pagamento dos trabalhadores de forma manual (cadernos, anotações e planilhas). Isso gera
erros de soma, perda de informações, retrabalho no fechamento da folha e dificuldade de
consultar períodos anteriores, além de dificultar a previsão dos custos de mão de obra.

A solução proposta é um sistema web para registro de frequência (diária completa, meia diária
e ausência), cálculo automático de pagamentos, histórico e previsão de custos com IA.

## Conjunto de dados utilizado

**RAIS – Relação Anual de Informações Sociais, microdados de vínculos, ano-base 2023.**

| Item | Descrição |
|---|---|
| Recorte | Maranhão (`sigla_uf = 'MA'`) e CNAE 2.0 divisões 41, 42 e 43 (construção) |
| Registros | 97.971 (de 1.265.961 no Maranhão e 82.966.522 no Brasil) |
| Atributos | 67 (55 após a limpeza da TED 02) |
| Formato | CSV (`projeto/data/base_de_dados.csv`, codificação latin-1) |
| Tabela de origem | `basedosdados.br_me_rais.microdados_vinculos` |

O notebook da TED 02 documenta e executa a limpeza e a análise exploratória. As TEDs
03 e 04 repetem a remoção das 12 colunas e aplicam os filtros próprios da modelagem.

## Fonte dos dados e condições de uso

- Fonte original: [microdados RAIS e CAGED do MTE/PDET](https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/estatisticas-trabalho/microdados-rais-e-caged).
- Tabela harmonizada: [RAIS na Base dos Dados](https://basedosdados.org/dataset/3e7c4d58-96ba-448e-b053-d385a829ef00?table=86b69f96-0bfe-45da-833b-6edc9a0af213), processada pela Base dos Dados e acessível via BigQuery.
- Os [termos da Base dos Dados](https://basedosdados.org/terms) remetem às condições de uso dos titulares dos dados. O aviso de licença no site do MTE se refere ao conteúdo do site. O CSV incluído é o recorte harmonizado usado nos experimentos. A disponibilização pública da fonte e os termos de uso são referências distintas. Consulte as condições da fonte antes de redistribuir o arquivo.

## Como obter os dados

O recorte usado nos experimentos está em `projeto/data/base_de_dados.csv`.
Para obter o recorte diretamente da fonte, execute a consulta no [BigQuery](https://console.cloud.google.com/bigquery) com um projeto habilitado:

```sql
SELECT *
FROM `basedosdados.br_me_rais.microdados_vinculos`
WHERE ano = 2023
  AND sigla_uf = 'MA'
  AND SUBSTR(CAST(cnae_2 AS STRING), 1, 2) IN ('41', '42', '43')
```

Exporte o resultado com cabeçalho para `projeto/data/base_de_dados.csv`. Os notebooks
originais leem o CSV com codificação Latin-1. Se o arquivo exportado estiver em UTF-8 e
contiver texto não ASCII, converta-o para Latin-1 antes de executar. Confira se o recorte
tem 97.971 linhas e 67 colunas. O BigQuery pode retornar as linhas em outra ordem e a
fonte pode revisar os dados. Uma nova extração pode alterar a divisão de treino e teste
e, portanto, as métricas, mesmo com a mesma semente. Os microdados brutos também estão
disponíveis pelo MTE/PDET no link acima.

## Como executar

Requer Python 3.10 ou superior (testado com 3.13).

```bash
cd projeto
pip install -r requirements.txt
cd src
jupyter notebook
```

Abra e execute `TED02.ipynb` para conferir a limpeza, as estatísticas e os quatro gráficos
exploratórios. Execute `TED03.ipynb` para treinar e avaliar os modelos e `TED04.ipynb` para
repetir a análise de privacidade, testar a variável sexo e gerar as seis figuras finais.
Os notebooks leem `../data/base_de_dados.csv`. As TEDs 03 e 04 usam semente 42 e gravam
suas figuras em `projeto/data/`.

O notebook `projeto/src/analise01.ipynb` reproduz a análise preliminar da TED 01
(registros, nulos, duplicidades e estatísticas de remuneração e idade).

## Principais achados

**TED 01/02 (análise e limpeza):** 58 das 67 colunas sem nulos, 5 colunas totalmente vazias,
542 registros duplicados (0,55%; 543 após a remoção das colunas) e 11.840 vínculos (12,09%)
com remuneração média igual a zero. A TED 02 foi conservadora: removeu 12 colunas e nenhuma
linha. A remuneração é assimétrica à direita e varia muito por ocupação (mediana de R$ 1.394,80
para servente de obras a R$ 3.418,13 para mestre de construção civil) e por divisão CNAE.

**TED 03 (modelagem):** regressão para estimar `valor_remuneracao_media` com 8 variáveis
(ocupação, setor, sexo, porte do estabelecimento, tipo de vínculo, idade, horas contratadas e
tempo de emprego). Para o modelo, duplicidades e remunerações iguais a zero foram excluídas,
restando 85.755 registros (68.604 para treino e 17.151 para teste).

| Modelo | MAE (R$) | RMSE (R$) | R² |
|---|---|---|---|
| DummyRegressor (baseline) | 995,09 | 1.687,01 | 0,000 |
| LinearRegression | 634,03 | 1.222,34 | 0,475 |

A validação cruzada de 5 partes deu R² médio de 0,482 (desvio de 0,017), sem sinal de
sobreajuste relevante. O modelo erra mais nos salários altos (acima de R$ 5.000 o MAE é de
R$ 2.967,36). A análise completa está no notebook e no Documento Técnico v3.0.

**TED 04 (integração, ética e LGPD):** o modelo é uma referência salarial por função e perfil,
não uma previsão do custo da Conserpav. Retirar a variável `sexo` quase não altera o desempenho
(R² de 0,475 para 0,472; MAE de R$ 634,03 para R$ 634,95), e trocar apenas o código de sexo reduz a
estimativa em R$ 308,48 em média, por isso a recomendação é excluí-la. Sem nomes, ainda há risco de
reidentificação: 54,5% dos vínculos ficam únicos combinando sete atributos, e a base contém dados
sensíveis (raça/cor e deficiência). A análise completa está em [documento final](projeto/docs/TED4-ALEX-1.pdf).

## Limitações

A base registra vínculos formais e remuneração mensal média declarada anualmente. Ela não
possui identificação de obra ou de trabalhador, frequência diária, meia diária nem valor de
diária. Seus resultados servem como referência do setor no Maranhão, não como retrato das
obras da Conserpav. Por isso, o modelo da TED 03 é uma referência salarial por função e perfil,
e não uma previsão do custo de mão de obra da empresa, que dependerá do histórico gerado pelo
próprio sistema.

## Ética, privacidade e LGPD

O recorte da RAIS não traz nome nem CPF. A combinação de atributos pode, porém, tornar
um vínculo único no recorte. A análise usa dados agregados nos materiais finais e
trata raça/cor e informações sobre deficiência com cuidado adicional. Dados de
trabalhadores da Conserpav e credenciais ficam fora do Git. Consulte a seção 38 do
[documento final](projeto/docs/TED4-ALEX-1.pdf).

## Estrutura do repositório

```
CONSERPAV-BIG-DATA/
├── README.md
└── projeto/
    ├── requirements.txt
    ├── data/
    │   ├── base_de_dados.csv
    │   ├── grafico_comparacao_metricas.png
    │   ├── grafico_real_vs_previsto.png
    │   ├── grafico_distribuicao_residuos.png
    │   └── fig_*.png   (figuras da TED 04)
    ├── docs/
    │   ├── TED01-BIG-DATA.pdf
    │   ├── ted01-materia-IA.pdf
    │   ├── TED-02-BIG-DATA.pdf
    │   ├── TED3-ALEX-1.pdf
    │   └── TED4-ALEX-1.pdf
    └── src/
        ├── analise01.ipynb
        ├── TED02.ipynb
        ├── TED03.ipynb
        └── TED04.ipynb
```
