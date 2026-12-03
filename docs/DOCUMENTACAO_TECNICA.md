# Documentação técnica e diagnóstico

**Projeto** Student Success Platform  
**Base da revisão** `student-success-platform-main.zip`, versão recebida em 2 de dezembro de 2026  
**Escopo** Código Python, configuração, README, dois CSVs e execução local do painel. Os caminhos e linhas neste documento se referem à versão do ZIP analisado.

## 1. Objetivo e estágio

A aplicação reúne indicadores de alunos e oferece uma fila inicial de atenção. A equipe pode usar o painel para identificar sinais de baixa participação, abrir um perfil e escolher uma ação de acompanhamento. O código implementa um protótipo de leitura, com dados sintéticos e regras explícitas. A demonstração ainda carece de registro de contatos feitos, responsáveis, prazos e desfechos, necessários para acompanhar as intervenções da equipe.

O score mede cinco indicadores ponderados. O rótulo “risco” expressa a faixa desse score na regra atual. A base sintética não contém desfechos de evasão, cancelamento ou retenção para medir a capacidade preditiva da regra. Qualquer decisão que afete um aluno deve passar por revisão humana.

## 2. Arquitetura da versão recebida

```mermaid
flowchart TD
    A["Cadastro e indicadores CSV"] --> R["Leitura e processamento em app.py"]
    B["Histórico semanal CSV"] --> R
    R --> S["Score e faixa de risco"]
    S --> P["Cards, monitoramento e ranking"]
    S --> I["Perfil individual"]
    R --> I
    I --> G["Alertas, recomendações e tendência"]
```

| Componente | Comportamento e evidência |
| --- | --- |
| `app.py` | Arquivo principal com 432 linhas lógicas. Contém leitura, indicadores, filtros, ranking, seleção, montagem de três gráficos e cálculo de tendência. Usa Streamlit para os controles, Pandas para dados e Plotly para gráficos. |
| `src/scoring.py` | `calcular_score` e `classificar_risco` são funções independentes da interface. |
| `src/recommendations.py` | `identificar_problemas` avalia cada indicador. `gerar_recomendacoes` recebe somente o texto da faixa de risco. |
| `gerar_dados.py` | Usa Faker com locale `pt_BR` e o módulo `random` para gerar 500 registros. |
| `gerar_historico.py` | Lê o cadastro em `data/alunos.csv` e grava oito registros por aluno em `data/historico.csv`. |
| `requirements.txt` | Declara Streamlit, Pandas, Plotly e Faker sem versões fixadas. |
| `.gitignore` | Ignora ambientes virtuais, caches e `.streamlit/secrets.toml`. |
| Infraestrutura | O ZIP contém uma aplicação Streamlit, arquivos locais e um link de demonstração no README. O inventário não inclui API independente, banco, login, suíte de testes nem configuração de CI. |

Por interação, o script volta a ler os dois arquivos e a calcular os scores por linha (`app.py:27–42`). Com a amostra atual, a execução local completou os fluxos verificados. Adote cache ou cálculo vetorizado se medições mostrarem necessidade. Se houver cache, vincule a atualização à versão dos arquivos ou a uma política explícita de invalidação.

## 3. Contrato de dados observado

### Cadastro atual — `data/alunos.csv`

| Campo | Tipo observado | Significado e faixa |
| --- | --- | --- |
| `id` | Inteiro | Identificador único no arquivo. IDs observados de 1 a 500. |
| `nome` | Texto | Nome exibido. Pode se repetir. |
| `progresso` | Inteiro | Percentual de 0 a 100. |
| `presenca` | Inteiro | Percentual. A base e o gerador usam 20 a 100. A escala do indicador é percentual. |
| `entregas` | Inteiro | Percentual de 0 a 100. |
| `satisfacao` | Inteiro | Nota de 1 a 10 na base e no gerador. |
| `participacao_comunidade` | Inteiro | Percentual de 0 a 100. |

### Histórico — `data/historico.csv`

| Campo | Tipo observado | Significado e faixa |
| --- | --- | --- |
| `id_aluno` | Inteiro | Referência esperada a `alunos.id`. |
| `nome` | Texto | Nome copiado do cadastro pelo gerador. O painel atual usa este campo na consulta do histórico. |
| `semana` | Inteiro | Índice de 1 a 8, sem data de referência. A chave esperada para a demonstração é `(id_aluno, semana)`. |
| `presenca`, `entregas`, `participacao_comunidade` | Inteiro | Percentuais de 0 a 100. |

Cada medida semanal é simulada a partir do respectivo valor atual, aplicando uma variação aleatória inteira entre −20 e +20 e limitando o resultado a 0–100. Cada semana recebe seu próprio sorteio. A semana 8 pode divergir do valor exibido no perfil. O histórico não contém progresso ou satisfação, então exibe a evolução de três indicadores, enquanto o score atual usa cinco.

### Integridade verificada no ZIP

| Checagem | Resultado |
| --- | --- |
| Cadastro | 500 registros e 500 IDs únicos. |
| Histórico | 4.000 registros e 8 semanas distintas por ID para todos os 500 alunos. |
| Nulos, linhas duplicadas e chaves semanais repetidas | Zero nas verificações. |
| Integridade entre arquivos | Zero históricos órfãos, zero alunos sem histórico e zero nomes divergentes ao comparar pelo ID. |
| Homônimos | Dois nomes repetidos, envolvendo quatro registros válidos. O agrupamento indevido por nome gera 16 linhas em cada um dos dois perfis afetados. |

A base analisada atende às verificações acima. A aplicação ainda não aplica esse contrato ao carregar dados. Para um piloto, também é necessário definir de onde vem cada indicador, sua janela de medição, o denominador e o tratamento de situações como aluno recém-matriculado, atividade ainda indisponível e pesquisa de satisfação sem resposta.

## 4. Regras de cálculo

### Score e faixa

| Indicador | Peso | Valor usado no score |
| --- | --- | --- |
| Progresso | 25% | Percentual |
| Presença | 25% | Percentual |
| Entregas | 20% | Percentual |
| Satisfação | 15% | Nota multiplicada por 10 |
| Participação na comunidade | 15% | Percentual |

O score é a soma dos cinco valores ponderados e recebe arredondamento de uma casa decimal antes da classificação em `src/scoring.py:1–20`. Exemplo com progresso 60, presença 80, entregas 70, satisfação 8 e participação 40. O cálculo é 15 + 20 + 14 + 12 + 6 = **67,0**, com risco **Médio**.

| Faixa de score arredondado | Risco |
| --- | --- |
| Abaixo de 40 | Alto |
| A partir de 40 e abaixo de 70 | Médio |
| A partir de 70 | Baixo |

Resultado na amostra, usando o código atual. Média de **53,2**, mínimo de **19,5**, máximo de **83,2**, com **73 alunos em Alto risco (14,6%)**, **383 em Médio (76,6%)** e **44 em Baixo (8,8%)**. Essas proporções descrevem os dados sintéticos do ZIP.

### Alertas e recomendações

| Ponto de atenção | Condição |
| --- | --- |
| Progresso baixo | Progresso menor que 40% |
| Presença baixa | Presença menor que 50% |
| Poucas entregas | Entregas abaixo de 50% |
| Satisfação baixa | Nota menor ou igual a 5 |
| Participação baixa | Participação abaixo de 40% |

Os alertas são independentes do score. Na base recebida, 24 dos 44 alunos em Baixo risco têm pelo menos um alerta. Esse resultado é compatível com a média ponderada e ajuda a explicar por que a interface precisa distinguir alerta pontual de faixa geral.

A faixa Alta sugere contato, investigação e plano de acompanhamento. A Média sugere monitorar indicadores e incentivar participação. A Baixa sugere acompanhamento periódico e reconhecimento. Os alertas identificados no perfil ainda não mudam essas recomendações (`src/recommendations.py:33–52`, `app.py:252–284`).

### Tendência semanal

O painel ordena o histórico filtrado por semana, calcula a média das três métricas nas três primeiras linhas e nas três últimas, e subtrai a média inicial da final (`app.py:345–347`, `381–432`). Num perfil com oito semanas completas e únicas, isso compara as semanas 1–3 às semanas 6–8. A diferença está em **pontos percentuais**.

| Variação | Classificação atual |
| --- | --- |
| Igual ou menor que −10 p.p. | Queda |
| Entre −10 e +10 p.p., sem incluir os extremos | Estável |
| Igual ou maior que +10 p.p. | Melhora |

O código usa quantidade de linhas para construir as janelas, sem exigir seis semanas distintas ou validar completude. A regra de negócio proposta no checklist define janelas independentes, tratamento para histórico insuficiente e a cobertura mínima necessária.

## 5. Fluxos e semântica da interface

| Tela ou bloco | Comportamento verificado |
| --- | --- |
| Cards | Total de linhas de alunos, média dos scores e contagens por risco. Calculados sobre toda a base. |
| Monitoramento | Filtro Todos, Alto, Médio ou Baixo. Atua somente sobre a primeira tabela. |
| Distribuição | Gráfico de barras da base completa, com rótulos de quantidade. |
| Alunos que precisam de atenção | Dez menores scores da base completa. Inclui qualquer faixa se a base tiver poucos alunos em Alto risco. Há empate no conjunto atual e a seleção ainda não define um desempate de negócio. |
| Perfil individual | Mostra score, risco, satisfação, alertas, recomendações e radar. Atualmente, a seleção retorna o primeiro registro com o nome escolhido. |
| Evolução e tendência | Gráfico de três séries semanais, com classificação textual. Compartilha a consulta atual por nome. |

O filtro, o ranking e a ficha individual são controles independentes. Caso a intenção seja usar o painel como fila de trabalho, vale decidir se a seleção individual será vinculada à tabela e se os cards devem exibir dados globais ou do recorte.

## 6. Diagnóstico detalhado

| Prioridade | Achado | Evidência e impacto |
| --- | --- | --- |
| P0 | A identidade visual e a consulta usam nome. | `app.py:216–223` mostra a primeira linha para nomes iguais e `app.py:345–347` agrega seus históricos. Confirmados dois perfis com 16 registros e uma mudança de classe de tendência em relação ao cálculo separado pelo ID do aluno exibido. Os outros dois alunos homônimos ficam sem seleção individual efetiva. |
| P0 | Um indicador ausente pode virar risco Baixo. | `src/scoring.py:1–20` propaga `NaN` e as comparações com 40 e 70 ficam falsas. Confirmado no painel ao retirar a presença do aluno selecionado. Valores fora da escala também passam pelo cálculo. Um progresso hipotético de 150, com os demais indicadores no máximo, gera 112,5. |
| P0 | A tendência aceita uma série ausente ou insuficiente. | Sem histórico, o painel exibiu “relativamente estável (+nan pontos)”. Com duas semanas, as janelas coincidiram e a interface indicou estabilidade de 0,0. A leitura deve exigir registros válidos e períodos distintos para afirmar tendência. |
| P1 | A carga de dados interrompe o painel em entradas comuns. | `app.py:27–28`, `35–42` e `216–223`. O teste local encontrou erro de arquivo quando o CSV histórico faltou, `KeyError` sem a coluna presença e exceção de seleção com o cadastro vazio. |
| P1 | Os geradores leem e escrevem em caminhos diferentes. | `gerar_dados.py:26` grava `alunos.csv` na raiz. `gerar_historico.py:5` lê `data/alunos.csv`. Em uma cópia temporária, gerar o cadastro deixou a entrada usada pelo histórico intacta. Ambos os scripts usam aleatoriedade sem semente configurada. |
| P1 | A reprodução do ambiente depende da resolução atual do instalador. | `requirements.txt:1–4` não fixa versão. Na combinação testada, o painel abriu e emitiu aviso para substituir `use_container_width` por `width`. O próprio pacote instalado forneceu essa indicação durante a execução. |
| P1 | A regra de negócio ainda depende de valores e rótulos espalhados pela interface. | Emojis e textos de risco funcionam como valores de controle no cálculo, no filtro e nas recomendações. Alterar a redação pode mudar a lógica de exibição. Use valores internos estáveis e traduza os rótulos na camada visual. |
| P1 | Não existe ciclo de tratamento das recomendações. | `app.py:268–284` apenas exibe sugestões. Sem registro de intervenção, a equipe não consegue acompanhar responsáveis, tentativas feitas ou resultados pelo painel. |
| Pré-piloto | O código da aplicação não faz autenticação ou autorização. | `app.py:19–42` carrega e apresenta a base no fluxo inicial, sem controles de identidade no ZIP. Antes de incorporar dados reais, defina acesso por perfil e turma e valide configurações do ambiente que hospedará o painel. |
| P2 | O README original precisa de atualização operacional. | Explica a finalidade do protótipo e o caráter demonstrativo da regra. Pode incluir instalação isolada para Windows, contrato dos CSVs, regeneração, comportamento dos filtros e limitações verificadas. A linha 96 contém um separador solto. O README entregue incorpora essas melhorias. |

## 7. Verificação local

| Verificação | Resultado |
| --- | --- |
| Sintaxe Python | Cinco arquivos `.py` analisados com sucesso. |
| Ambiente usado | Python 3.12.16, Streamlit 1.68.0, Pandas 2.2.3, Plotly 7.2.0 e Faker 40.69.0. Dependências instaladas em ambiente virtual para a revisão. |
| Interface com a base original | Teste local com `streamlit.testing.v1.AppTest` verificou execução sem exceções, cinco cards gerais, duas tabelas e três gráficos. A tabela inicial apresentou 500 linhas e o ranking apresentou 10. |
| Filtros | Todos 500, Alto 73, Médio 383 e Baixo 44. O total geral e o tamanho do ranking permaneceram iguais. |
| Regras | Fronteiras 39,9, 40, 69,9 e 70 verificadas. Valores ausentes, extremos e históricos insuficientes foram avaliados em cópias temporárias. |
| Geradores | O cadastro novo foi gravado na raiz e o histórico continuou lendo o cadastro anterior em `data/`. Na cópia, o script de histórico gerou 4.000 linhas. |

A validação foi local. O deploy indicado no README, o comportamento visual em telas pequenas e o acesso com contas reais permanecem sem verificação. As verificações exploratórias foram usadas para a análise e o checklist especifica a suíte de regressão a incorporar ao repositório.

## 8. Regeneração da demonstração enquanto o caminho estiver assim

O painel já funciona com os CSVs fornecidos. Para gerar uma nova amostra, trabalhe numa cópia do projeto. Execute primeiro `gerar_dados.py`, copie o arquivo `alunos.csv` gerado na raiz para `data/alunos.csv` e execute `gerar_historico.py` em seguida. O passo de cópia substitui o cadastro na cópia de trabalho e o segundo gerador reescreve o respectivo histórico. Confira 500 registros, 4.000 linhas históricas e a correspondência pelo ID antes de abrir o painel. A tarefa P1-02 propõe eliminar a cópia manual e controlar a semente.

## 9. Documentos relacionados

- [README para a raiz do projeto](../README.md)
- [Checklist priorizado](CHECKLIST_MELHORIAS.md)
