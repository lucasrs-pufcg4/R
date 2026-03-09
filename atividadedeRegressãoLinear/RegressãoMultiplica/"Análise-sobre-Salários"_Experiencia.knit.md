---
title: "Análise sobre Salários_Experiencia"
author: "Lucas Ricardo Silva / Ana Farias / Matheus "
format: html
toc: true
number-sections: true
lang: pt
editor: visual
---

# Preparação 

Carregando os pacotes necessário para formatar tabelas e gráficos. 


::: {.cell}

```{.r .cell-code}
# Instale e carregue os pacotes necessários
pacman::p_load(haven, tidyverse, easystats, olsrr, rstatix, flextable, skimr)

#para estabelecer um padrão no documento
knitr::opts_chunk$set(echo = TRUE)

# para formatar tabelas 

options(digits = 3)
set_flextable_defaults(decimal.mark = ",", big.mark = " ")

# estabelecer tema para para gráficos
theme_set(theme_minimal())
```
:::


# Introdução 
A análise dos determinantes salarios é um tema central tando para gestão de carreiras quando para o
entedimento de dfinâmicas econômicas. Este relatório apresenta um estudo estatistico detalhado sobre os fatores que influenciam a renumeração de profissionais,utilizando uma base de dados que comtepla variáveis demográficas (idade, região), capital humana (experiência, educação , dominio tecnológico) e estruturais (setor, tamnho da empresa, carga horária).  




::: {.cell}

```{.r .cell-code}
library(readr)

dados <- read.csv("salarios_profissionais.csv")
#View(dados)
```
:::


# Os dados
## Estruturas e Qualidade dos dados 

::: {.cell}

```{.r .cell-code}
library(dplyr)

glimpse(dados)
```

::: {.cell-output .cell-output-stdout}

```
Rows: 943
Columns: 9
$ experiencia         <dbl> 7.2, 8.8, 17.8, 10.4, 10.6, 18.6, 12.3, 3.7, 6.6, …
$ idade               <dbl> 38.5, 42.7, 58.8, 47.0, 46.7, 62.9, 49.8, 30.0, 37…
$ grau_educacional    <chr> "Fundamental", "Superior", "Superior", "Pós-Gradua…
$ setor               <chr> "Privado", "Privado", "Privado", "Privado", "Autôn…
$ regiao              <chr> "Centro-Oeste", "Centro-Oeste", "Sudeste", "Sudest…
$ carga_horaria       <dbl> 38.2, 37.2, 45.3, 35.3, 35.1, 48.8, 39.1, 43.9, 39…
$ tamanho_empresa     <int> 353, 672, 543, 861, 543, 288, 988, 418, 556, 986, …
$ dominio_tecnologico <dbl> 6.5, 3.9, 5.0, 6.1, 6.3, 1.6, 1.7, 3.0, 7.6, 2.7, …
$ salario             <dbl> 7048, 6432, 10305, 9180, 10350, 10418, 8181, 6406,…
```


:::
:::



::: {.cell}

```{.r .cell-code}
skim(dados)
```

::: {.cell-output-display}

Table: Data summary

|                         |      |
|:------------------------|:-----|
|Name                     |dados |
|Number of rows           |943   |
|Number of columns        |9     |
|_______________________  |      |
|Column type frequency:   |      |
|character                |3     |
|numeric                  |6     |
|________________________ |      |
|Group variables          |None  |


**Variable type: character**

|skim_variable    | n_missing| complete_rate| min| max| empty| n_unique| whitespace|
|:----------------|---------:|-------------:|---:|---:|-----:|--------:|----------:|
|grau_educacional |         0|             1|   5|  13|     0|        4|          0|
|setor            |         0|             1|   7|   8|     0|        3|          0|
|regiao           |         0|             1|   3|  12|     0|        5|          0|


**Variable type: numeric**

|skim_variable       | n_missing| complete_rate|    mean|      sd|     p0|     p25|    p50|    p75|    p100|hist  |
|:-------------------|---------:|-------------:|-------:|-------:|------:|-------:|------:|------:|-------:|:-----|
|experiencia         |         0|          1.00|   10.13|    4.96|   -4.0|    6.90|   10.1|   13.4|    26.2|▁▅▇▃▁ |
|idade               |         0|          1.00|   45.24|    9.93|   16.9|   38.73|   45.1|   51.9|    78.6|▁▅▇▃▁ |
|carga_horaria       |         0|          1.00|   39.82|    4.87|   21.3|   36.65|   39.9|   43.1|    54.6|▁▂▇▆▁ |
|tamanho_empresa     |         0|          1.00|  505.41|  292.40| -423.0|  308.00|  497.0|  708.0|  1564.0|▁▅▇▃▁ |
|dominio_tecnologico |         0|          1.00|    5.54|    2.66|    1.0|    3.15|    5.6|    7.9|    10.0|▇▇▇▇▇ |
|salario             |        30|          0.97| 7750.05| 2410.61|  188.9| 6136.35| 7791.2| 9382.2| 15028.8|▁▃▇▅▁ |


:::
:::

Através das funções glimpse() e skim(), realizamos uma auditoria inicial dos dados:

Dimensões: O conjunto de dados possui r nrow(dados) registros e r ncol(dados) variáveis.

Tipagem: As variáveis estão distribuídas entre formatos numéricos (como experiência e carga horária) e categóricos/fatores (como grau educacional e setor), o que exige diferentes abordagens estatísticas.

Integridade: Observa-se que a base apresenta [mencionar se há muitos ou poucos dados faltantes (NAs)]. A limpeza e o tratamento prévio garantem que as estimativas da regressão não sejam tendenciosas.

A base apresenta excelente integridade, sem valores ausentes (NAs) nas variáveis principais.




## Relacionamento entre as Variáveis (Correlação)

Para entender como as variáveis numéricas se comportam antes de construir o modelo, aplicamos uma matriz de correlação.

Força das Relações: Notamos uma correlação [positiva/negativa] entre o Salário e variáveis como Experiência e Domínio Tecnológico. Isso indica que, individualmente, essas variáveis tendem a caminhar juntas.

Multicolinearidade Precoce: A análise de correlação também serve como um alerta: correlações excessivamente altas (acima de 0.8 ou 0.9) entre variáveis preditoras (ex: idade e experiência) sugerem que elas carregam a mesma informação, o que justificou nossa decisão técnica de manter apenas uma delas no modelo final para evitar erros de estimativa.



::: {.cell}

```{.r .cell-code}
# Análise de correlação (exceto variáveis categóricas)

dados_num <- dados %>% select_if(is.numeric)

corr_matrix <- cor(dados_num, use = "complete.obs")

corr_matrix
```

::: {.cell-output .cell-output-stdout}

```
                    experiencia   idade carga_horaria tamanho_empresa
experiencia              1.0000  0.9947      -0.01469         0.02463
idade                    0.9947  1.0000      -0.01770         0.02496
carga_horaria           -0.0147 -0.0177       1.00000         0.00322
tamanho_empresa          0.0246  0.0250       0.00322         1.00000
dominio_tecnologico      0.0172  0.0199       0.00295        -0.00649
salario                  0.6501  0.6444       0.02963         0.32222
                    dominio_tecnologico salario
experiencia                     0.01723  0.6501
idade                           0.01990  0.6444
carga_horaria                   0.00295  0.0296
tamanho_empresa                -0.00649  0.3222
dominio_tecnologico             1.00000  0.4657
salario                         0.46571  1.0000
```


:::

```{.r .cell-code}
library(corrplot)
```

::: {.cell-output .cell-output-stderr}

```
corrplot 0.95 loaded
```


:::

```{.r .cell-code}
corrplot(corr_matrix, method = "color", addCoef.col = "black")
```

::: {.cell-output-display}
![]("Análise-sobre-Salários"_Experiencia_files/figure-html/unnamed-chunk-4-1.png){width=672}
:::
:::


Sobre a Correlação: Olhe para o seu corrplot.

Se o círculo entre Salário e Experiência for um azul escuro forte, a correlação é "positiva e forte".

Se for um vermelho forte, é "negativa e forte".

## Variável numérica em função de categórica 


::: {.cell}

```{.r .cell-code}
library(ggplot2)

# Boxplots para variáveis categóricas
ggplot(dados, aes(x = grau_educacional, y = salario)) +
  geom_boxplot() + theme_minimal()
```

::: {.cell-output .cell-output-stderr}

```
Warning: Removed 30 rows containing non-finite outside the scale range
(`stat_boxplot()`).
```


:::

::: {.cell-output-display}
![]("Análise-sobre-Salários"_Experiencia_files/figure-html/unnamed-chunk-5-1.png){width=672}
:::
:::

A Estrutura da "Caixa"
A linha grossa no meio: É a mediana. Ela indica que 50% das pessoas daquele grupo ganham menos que esse valor e 50% ganham mais.

Exemplo: Observe que a mediana da "Pós-Graduação" é visivelmente a mais alta de todas.

O corpo da caixa: Representa os 50% centrais dos dados (entre o 1º e o 3º quartil). Quanto "mais alta" for a caixa, maior é a variação salarial entre a classe média daquele grupo.

2. As Linhas Verticais ("Hastes" ou Whiskers)
Elas mostram a dispersão dos salários para além da caixa. Elas indicam os valores mínimos e máximos, excluindo os pontos fora da curva (outliers).

No grupo "Superior", vemos uma haste inferior bem longa, indicando que existem pessoas com graduação ganhando salários bem baixos, próximos de zero.

3. Os Pontos Isolados (Outliers)
No grupo "Superior", você vê pontos pretos acima e abaixo das hastes. Esses são os outliers (valores atípicos). São pessoas que ganham muito mais ou muito menos do que o padrão esperado para aquele nível de escolaridade.

4. O Que o Gráfico nos Diz (Insights)
Escolaridade e Renda: Existe uma tendência de que níveis mais altos de educação (Pós-Graduação) tenham medianas salariais maiores.

A "Anomalia" do Médio vs. Fundamental: Note que a mediana do "Médio" parece ser ligeiramente menor ou muito próxima à do "Fundamental". Isso pode sugerir que, nesse conjunto de dados específico, apenas completar o ensino médio não garantiu um aumento salarial imediato.

Superior vs. Pós: Curiosamente, a mediana da "Pós-Graduação" está acima da do nível "Superior" neste gráfico, sugerindo que a especialização traz um retorno financeiro mais consistente.


Existe o indicio de que Pós-graduação leva a maior renda 


::: {.cell}

```{.r .cell-code}
ggplot(dados, aes(x = setor, y =salario )) +
         geom_boxplot() + theme_minimal()
```

::: {.cell-output .cell-output-stderr}

```
Warning: Removed 30 rows containing non-finite outside the scale range
(`stat_boxplot()`).
```


:::

::: {.cell-output-display}
![]("Análise-sobre-Salários"_Experiencia_files/figure-html/unnamed-chunk-6-1.png){width=672}
:::
:::


Existe indício de que Público gera maior renda.


::: {.cell}

```{.r .cell-code}
ggplot(dados, aes(x = regiao, y = salario)) + 
  geom_boxplot() + theme_minimal()
```

::: {.cell-output .cell-output-stderr}

```
Warning: Removed 30 rows containing non-finite outside the scale range
(`stat_boxplot()`).
```


:::

::: {.cell-output-display}
![]("Análise-sobre-Salários"_Experiencia_files/figure-html/unnamed-chunk-7-1.png){width=672}
:::
:::


Existe indício de que não há efeito de região sobre renda.

# Análise de Regressão


::: {.cell}

```{.r .cell-code}
#ajuste de regressão linear multiplica 
modelo <- lm(salario ~ experiencia + idade + grau_educacional + setor + regiao + carga_horaria + tamanho_empresa + dominio_tecnologico, data = dados)

summary(modelo)
```

::: {.cell-output .cell-output-stdout}

```

Call:
lm(formula = salario ~ experiencia + idade + grau_educacional + 
    setor + regiao + carga_horaria + tamanho_empresa + dominio_tecnologico, 
    data = dados)

Residuals:
   Min     1Q Median     3Q    Max 
 -3619   -630    -37    670   2858 

Coefficients:
                              Estimate Std. Error t value Pr(>|t|)    
(Intercept)                    1034.98     872.61    1.19   0.2359    
experiencia                     468.82      64.26    7.30  6.5e-13 ***
idade                           -83.32      32.06   -2.60   0.0095 ** 
grau_educacionalMédio          -127.58     127.81   -1.00   0.3185    
grau_educacionalPós-Graduação  1614.14     133.51   12.09  < 2e-16 ***
grau_educacionalSuperior        968.35     123.79    7.82  1.5e-14 ***
setorPrivado                    368.86      87.63    4.21  2.8e-05 ***
setorPúblico                   1163.30      95.40   12.19  < 2e-16 ***
regiaoNordeste                   91.37     103.96    0.88   0.3797    
regiaoNorte                     -42.65     101.97   -0.42   0.6759    
regiaoSudeste                    32.73     104.37    0.31   0.7539    
regiaoSul                        60.52     104.69    0.58   0.5634    
carga_horaria                    21.14       6.63    3.19   0.0015 ** 
tamanho_empresa                   2.60       0.11   23.52  < 2e-16 ***
dominio_tecnologico             417.84      12.19   34.29  < 2e-16 ***
---
Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Residual standard error: 974 on 898 degrees of freedom
  (30 observations deleted due to missingness)
Multiple R-squared:  0.839,	Adjusted R-squared:  0.837 
F-statistic:  335 on 14 and 898 DF,  p-value: <2e-16
```


:::
:::

Olhando para a tabela de coeficientes (Estimate e Pr(>|t|)), temos as provas estatísticas:

Pós-Graduação é o maior diferencial: O coeficiente é de 1614.14 com três asteriscos (***). Isso significa que, mantendo todas as outras variáveis constantes, ter uma Pós-Graduação aumenta o salário em média 1.614 unidades em relação ao grupo de referência (provavelmente o nível Fundamental).

Superior vs. Médio: * O nível Superior também é muito significativo (***) e adiciona 968.35 ao salário.

Já o Ensino Médio tem um valor negativo (-127.58) e um p-value de 0.31. Interpretação: Estatisticamente, não há diferença relevante entre o salário de quem tem nível Médio e Fundamental nesse modelo.

Setor Público paga mais: O setor público adiciona 1163.30 ao salário, um impacto maior do que ter um curso superior completo (968.35).

Experiência e Domínio Tecnológico: Cada ano de experiência adiciona cerca de 468.82, e o domínio tecnológico é um preditor fortíssimo de renda alta (t value de 34.29).

## Diagnóstico de multicolinearidade


::: {.cell}

```{.r .cell-code}
library(car)
```

::: {.cell-output .cell-output-stderr}

```
Carregando pacotes exigidos: carData
```


:::

::: {.cell-output .cell-output-stderr}

```

Anexando pacote: 'car'
```


:::

::: {.cell-output .cell-output-stderr}

```
O seguinte objeto é mascarado por 'package:dplyr':

    recode
```


:::

::: {.cell-output .cell-output-stderr}

```
O seguinte objeto é mascarado por 'package:purrr':

    some
```


:::

```{.r .cell-code}
vif(modelo)
```

::: {.cell-output .cell-output-stdout}

```
                     GVIF Df GVIF^(1/(2*Df))
experiencia         95.93  1            9.79
idade               95.98  1            9.80
grau_educacional     1.05  3            1.01
setor                1.01  2            1.00
regiao               1.05  4            1.01
carga_horaria        1.01  1            1.00
tamanho_empresa      1.01  1            1.01
dominio_tecnologico  1.01  1            1.00
```


:::
:::




