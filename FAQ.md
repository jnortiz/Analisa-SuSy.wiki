# <strong>Como instalar?</strong><br>
Consultar a página: [Configurando o ambiente](https://github.com/jnortiz/Analisa-SuSy/wiki/Configurando-ambiente).

# <strong>Como executar?</strong><br>
Consultar a página: [Apresentação](https://github.com/jnortiz/Analisa-SuSy/wiki/Apresenta%C3%A7%C3%A3o).

# <strong>Quais os tipos de métricas utilizados?</strong><br>
Consultar a página: [Métricas](https://github.com/jnortiz/Analisa-SuSy/wiki/M%C3%A9tricas).

# <strong>O que é Complexidade Ciclomática?</strong><br>
Complexidade ciclomática (ou complexidade condicional) é uma métrica de software usada para indicar a complexidade de um programa de computador. Desenvolvida por Thomas J. McCabe em 1976, ela mede a quantidade de caminhos de execução independentes a partir de um código fonte.

Essa complexidade é computada através do grafo de fluxo de controle do programa: os nós do grafo correspondem a grupos indivisíveis de comandos, e uma aresta direcionada conecta dois nós se o segundo comando pode ser executado imediatamente após o primeiro. A complexidade ciclomática também pode ser aplicada a funções, módulos, métodos ou classes individuais de um programa.

A complexidade ciclomática de uma seção do código fonte é a quantidade de caminhos independentes pelo código. Por exemplo, se o código fonte não contém estruturas de controle senão sequenciais a complexidade é 1, já que há somente um caminho válido através do código. Se o código possui somente uma estrutura de seleção contendo somente uma condição, então há dois caminhos possíveis, aquele quando a condição é avaliada em verdadeiro, e aquele quando a condição é avaliada em falso.

# <strong>O que são métricas de Halstead?</strong><br>
As métricas de complexidade de Halstead foram desenvolvidas por Maurice Halstead como um
meio de determinar uma medida quantitativa da complexidade diretamente a partir dos
operadores e os operandos contidos no módulo de um programa a partir do código fonte.
Porque são aplicadas ao código, são mais freqüentemente utilizadas como métrica de
manutenção. Contudo, existem evidências de que as métricas de Halstead também são úteis
durante o desenvolvimento para avaliar a qualidade do código em aplicações computacionais
densas ou para acompanhar as tendências de complexidade.

# <strong>O que são métricas de HIS?</strong><br>
HIS, acrônimo para Hersteller Initiative Software, é uma iniciativa de fábricas de software que, a partir de 2005, elaborou um [documento](http://docplayer.net/6136232-His-source-code-metrics.html) com recomendações a cerca de métricas de software a serem adotadas na avaliação de um software. Neste documento, limites e valores são sugeridos como sendo os valores ideias para um determinado conjunto de métricas. Na saída do componente Analisa-SuSy, algumas métricas de HIS e seus valores esperados são exibidos, a saber, o número de pontos de retorno e parâmetros, e o nível de aninhamento de uma função.
