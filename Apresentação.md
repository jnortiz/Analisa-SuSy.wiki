# O que é o Analisa-SuSy?
O **Analisa-SuSy** é um componente utilizado internamente ao [**SuSy - Submission System**](http://www.ic.unicamp.br/~susy/), sistema de submissão e correção automática de programas de alunos de disciplinas oferecidas pelo Instituto de Computação da UNICAMP, cujo propósito é coletar métricas estáticas de códigos escritos na linguagem C. O componente produz como resultado uma análise de uma seleção de métricas estáticas de software em um formato de saída simples e direto.

## Utilizando o Analisa-SuSy
Atualmente, o componente Analisa-SuSy está integrado ao SuSy em uma turma de demonstração, conforme abaixo, e em uma turma da disciplina MC202 - Estrutura de Dados da UNICAMP. Nas instruções a seguir, o funcionamento do Analisa-SuSy é testado na disciplina demonstrativa MC999 em duas tarefas com códigos 98 e 99. 

Na tarefa 99, o componente provê métricas de software para somente um código fonte em C. Na tarefa 98, por sua vez, as métricas são coletas para um conjunto de códigos fonte em C submetidos em conjunto. As tarefas são acessíveis pelos links:

* [Tarefa 98](https://susy.ic.unicamp.br:9999/mc999/98)
* [Tarefa 99](https://susy.ic.unicamp.br:9999/mc999/99)

As páginas de submissão de tarefas são exemplificadas pelas imagens a seguir. Exemplos de saídas dos componente Analisa-SuSy podem ser vistos na página [Saída](https://github.com/jnortiz/Analisa-SuSy/wiki/Sa%C3%ADda-do-Analisa-SuSy).

![alt](https://github.com/jnortiz/Analisa-SuSy/blob/f8cacd238d6a5afd57e1251b04a163af0a18d3bd/imagem1.png)
![alt](https://github.com/jnortiz/Analisa-SuSy/blob/f8cacd238d6a5afd57e1251b04a163af0a18d3bd/imagem3.png)

## Ajuda e suporte da ferramenta

* Os passos de configuração, instalação e execução do Analisa-SuSy podem serem vistos na página: [Configurando o ambiente](https://github.com/jnortiz/Analisa-SuSy/wiki/Configura%C3%A7%C3%A3o,-instala%C3%A7%C3%A3o-e-execu%C3%A7%C3%A3o).
* As métricas avaliadas pelo Analisa-SuSy estão definidas na página: [Métricas](https://github.com/jnortiz/Analisa-SuSy/wiki/M%C3%A9tricas).

## Sobre o componente Analisa-SuSy
* Escrito na linguagem Java.
* Desenvolvido utilizando as metodologias BDD (Behavior-Driven Development) e Scrum.
* Utiliza em seu núcleo a ferramenta [CCSM](https://github.com/bright-tools/ccsm), que coleta métricas simples do código C, métricas de [Halstead](http://www.verifysoft.com/en_halstead_metrics.html) e [HIS](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&ved=0ahUKEwih5LyDlNTUAhUDOJAKHbNIBdIQFggtMAE&url=http%3A%2F%2Fdocplayer.net%2F6136232-His-source-code-metrics.html&usg=AFQjCNHOZs3Jda9QCYXG0UJ-URaFkegpIg).
* Código livre: download, uso e modificações livres e gratuitos.
* Pode ser utilizado fora do SuSy em modo **standalone** com interface via linha de comando.
* Compatível com os sistemas Linux, Windows e OSX.

O público alvo da ferramenta são alunos e alunas iniciantes na programação de computadores e mais especificamente, na programação com linguagem C. Sejam estudantes matriculados em disciplinas de introdução à programação de computadores, estudantes de iniciação científica ou aqueles desenvolvendo trabalhos de monografia e conclusão de curso.