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
	Número de ocorrências de 'return' (0-1):  1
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
	Número de funções:  16
	Número de ocorrências de 'case':  0
	Número de ocorrências de 'break':  1
	Número de ocorrências de 'goto':  0
	Número de ocorrências de 'continue':  0
	Número de variáveis globais:  14
Função  approx_equal
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  4
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  3
	Nível de aninhamento da função (0-4):  0
	Tamanho da implementação (20-1000):  138,3
	Propensão a erros:  3,6
Função  decode
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  301,8
	Propensão a erros:  3,3
Função  encode
	Número de ocorrências de 'return' (0-1):  2
	Complexidade em termos de caminhos independentes (1-10):  5
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  432,4
	Propensão a erros:  4,9
Função  generate_complex_number
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  1
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  0
	Nível de aninhamento da função (0-4):  0
	Tamanho da implementação (20-1000):  129,4
	Propensão a erros:  3,5
Função  gram_schmidt
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  8
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  4
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  1105,6
	Propensão a erros:  2,7
Função  gram_schmidt_for_mu_16
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  10
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  4
	Nível de aninhamento da função (0-4):  3
	Tamanho da implementação (20-1000):  1192,2
	Propensão a erros:  2,1
Função  lll_reduction
	Número de ocorrências de 'return' (0-1):  2
	Complexidade em termos de caminhos independentes (1-10):  16
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  5
	Tamanho da implementação (20-1000):  3138
	Propensão a erros:  4,1
Função  main
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  0
	Número de parâmetros da função (0-5):  0
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  199
	Propensão a erros:  2,1
Função  print_matrix
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  3
	Número de chamadas para esta função (> 0):  0
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  150,1
	Propensão a erros:  2,2
Função  reduce
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  4
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  4
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  510,8
	Propensão a erros:  3,3
Função  root_of_unity
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  1
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  0
	Tamanho da implementação (20-1000):  24
	Propensão a erros:  2
Função  rounding
	Número de ocorrências de 'return' (0-1):  2
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  69,1
	Propensão a erros:  3,6
Função  scalar_product
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  2
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  110,3
	Propensão a erros:  3,5
Função  setup_alpha_into_A
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  3
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  2
	Nível de aninhamento da função (0-4):  2
	Tamanho da implementação (20-1000):  300,8
	Propensão a erros:  3,1
Função  test_encoding_decoding
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  1
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  1
	Nível de aninhamento da função (0-4):  0
	Tamanho da implementação (20-1000):  83,7
	Propensão a erros:  0,4
Função  test_several_values
	Número de ocorrências de 'return' (0-1):  1
	Complexidade em termos de caminhos independentes (1-10):  2
	Número de chamadas para esta função (> 0):  1
	Número de parâmetros da função (0-5):  0
	Nível de aninhamento da função (0-4):  1
	Tamanho da implementação (20-1000):  206,3
	Propensão a erros:  2,7

Para mais informações, acesse a <a href="https://github.com/jnortiz/Analisa-SuSy/wiki/Métricas" target="_blank" >página</a> que descreve as métricas acima.
</PRE>