Para as métricas de software definidas na página [Métricas](https://github.com/jnortiz/Analisa-SuSy/wiki/Métricas), algumas são exibidas no contexto global do programa: número de funções, número de ocorrências das palavras reservadas do C `case`, `break`, `goto` e `continue`, e o número de variáveis globais. Considerando que o componente Analisa-SuSy coleta métricas de software para um conjunto de arquivos de entrada, a densidade de comentários é dada por arquivo submetido na linguagem C.

No escopo de cada função do programa, o número de pontos de retorno da função é listado, bem como o número de caminhos independentes do programa, isto é, a complexidade ciclomática, o número de chamadas para a função em questão, o número de parâmetros da função, o nível de aninhamento e, por fim, o tamanho da função e a propensão a erros. O tamanho da função é também referenciado como volume de Halstead. A propensão a erros é sinônimo de dificuldade de Halstead.

### Exemplo 1
<PRE>
Aviso(s):
	O arquivo de código test.error não pertence a linguagem C.

Métricas globais
	Número de funções:  2
	Número de ocorrências de 'case':  0
	Número de ocorrências de 'break':  0
	Número de ocorrências de 'goto':  0
	Número de ocorrências de 'continue':  0
	Número de variáveis globais:  0
Função  main
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  1
	Número de chamadas para esta função (> 0):  0
	Número de parâmetros da função (0-5):  0
	Nível de aninhamento da função (0-4):  0
	Tamanho da implementação (20-1000):  11,6
	Propensão a erros:  0,6

Para mais informações, acesse a <a href="https://github.com/jnortiz/Analisa-SuSy/wiki/Métricas" target="_blank" >página</a> que descreve as métricas acima.
</PRE>

### Exemplo 2
<PRE>
Métricas globais
	Número de funções:  8
	Número de ocorrências de 'case':  8
	Número de ocorrências de 'break':  10
	Número de ocorrências de 'goto':  0
	Número de ocorrências de 'continue':  0
	Número de variáveis globais:  2
Função  absolute_value
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  30
	Propensão a erros:  4,1
Função  basicStrategy
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  7
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  523,1
	Propensão a erros:  3,8
Função  blackjack
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  9
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  3
	Tamanho da implementação (20-1000):  253,4
	Propensão a erros:  2,4
Função  crupie
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  78,8
	Propensão a erros:  1,7
Função  hit
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  10
	Número de chamadas para esta função (> 0):  2
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  504,3
	Propensão a erros:  3,5
Função  main
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  21
	Número de chamadas para esta função (> 0):  0
	Número de parâmetros da função (0-5):  0
	Nível de aninhamento da função (0-4):  8
	Tamanho da implementação (20-1000):  2415,4
	Propensão a erros:  6,7
Função  printCards
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  5
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  353
	Propensão a erros:  3,5
Função  valor
	Número de ocorrências de 'return':  1
	Complexidade em termos de caminhos independentes (1-10):  10
	Número de chamadas para esta função (> 0):  3
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  3
	Tamanho da implementação (20-1000):  500,1
	Propensão a erros:  10

Para mais informações, acesse a <a href="https://github.com/jnortiz/Analisa-SuSy/wiki/Métricas" target="_blank" >página</a> que descreve as métricas acima.
</PRE>