Welcome to the Analisa-SuSy wiki!

See: [Documents](https://drive.google.com/drive/folders/0B0GCXlrkAQIYTmt5WE14OVRmSEU)

***

Learn more about [How It Works](https://github.com/jnortiz/Analisa-SuSy/wiki) and [How To Use](https://github.com/jnortiz/Analisa-SuSy/wiki).

# Uso genérico
A linha de comando ao usar um banco de dados de compilação é:
<pre> ccsm [ccsm options] <source0> [... <sourceN>] </pre>
Se não estiver usando um banco de dados de compilação, use:
<pre> ccsm [ccsm options] <source0> [... <sourceN>] -- [compiler options]</pre>
# Obtendo ajuda na linha de comando
Uma lista atual de opções CCSM pode ser exibida executando com a --help opção:
<pre> ccsm --help </pre>
# Usando arquivos de resposta
Os arquivos de resposta podem ser usados ​​para evitar a necessidade de especificar uma longa lista de opções na linha de comando. Ao usar arquivos de resposta, as opções de linha de comando estão contidas em um arquivo de texto e esse arquivo de texto é referenciado na linha de comando usando a notação @filename.

Por exemplo:
<pre> ccsm @opts.txt -- </pre>
NOTA: Os arquivos de resposta não podem ser usados ​​após o --separador. Se você deseja evitar ter que especificar uma longa lista de opções do compilador, é necessário usar um banco de dados de compilação em vez de arquivos de resposta.

# Excluindo arquivos dos resultados
Os arquivos podem ser excluídos dos resultados usando a -exclude-fileopção. Esta opção aceita uma lista separada por vírgulas de padrões regex que serão usados ​​para excluir. Por exemplo:
<pre> --exclude-file=comment.h$$,free.h$$ </pre>

Exclui arquivos com nomes que terminam comment.he aqueles que terminam free.h

<pre> --exclude-file=.h$$ </pre>

Exclui todos os arquivos com nomes que terminam .h(provavelmente a maioria dos arquivos de cabeçalho)


