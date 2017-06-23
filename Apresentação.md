# O que é o Analisa-SuSy?
O **ANALISA-SUSY** é um componente utilizado internamente ao [**SuSy - Submission System**](http://www.ic.unicamp.br/~susy/), sistema de submissão e correção automática de programas de alunos de disciplinas oferecidas pelo Instituto de Computação da UNICAMP, cujo propósito é coletar métricas estáticas de códigos escritos na linguagem C. O componente produz como resultado uma análise de uma seleção de métricas estáticas de software em um formato de saída simples e direto.

## Veja como é fácil utilizar o Analisa-SuSy
Atualmente, o componente Analisa-SuSy está integrado ao SuSy em uma turma de demonstração, conforme abaixo, e em uma turma da disciplina MC202 - Estrutura de Dados da UNICAMP. Nas instruções a seguir, o funcionamento do Analisa-SuSy é testado na disciplina demonstrativa MC999 em duas tarefas: a saber, tarefas 98 e 99. 

Na tarefa 99, o componente provê métricas de software para somente um código fonte em C. Na tarefa 98, por sua vez, as métricas são coletas para um conjunto de códigos fonte em C submetidos em conjunto. As tarefas são acessíveis pelos links:

*[Tarefa 98](https://susy.ic.unicamp.br:9999/mc999/98)
*[Tarefa 99](https://susy.ic.unicamp.br:9999/mc999/99)

As páginas de submissão de tarefas são exemplificadas pelas imagens a seguir.

%![alt](https://github.com/jnortiz/Analisa-SuSy/blob/f8cacd238d6a5afd57e1251b04a163af0a18d3bd/imagem%202.png)
![alt](https://github.com/jnortiz/Analisa-SuSy/blob/f8cacd238d6a5afd57e1251b04a163af0a18d3bd/imagem1.png)
![alt](https://github.com/jnortiz/Analisa-SuSy/blob/f8cacd238d6a5afd57e1251b04a163af0a18d3bd/imagem3.png)

## Ajuda e Suporte da ferramenta
* O funcionamento do programa pode ser visto na página: Veja como utilizar o Analisa-Susy
* Instalação pode ser vista na página: [Configurando o ambiente](https://github.com/jnortiz/Analisa-SuSy/wiki/Configurando-ambiente).
* Definição de métricas pode ser vista na página: [Métricas](https://github.com/jnortiz/Analisa-SuSy/wiki/M%C3%A9tricas).

## Sobre o componente
* Escrito em Java.
* Utiliza em seu núcleo a ferramenta [CCSM](https://github.com/bright-tools/ccsm) - Ferramenta para coletar métricas simples do código C.
* Código livre, pode ser baixada e utilizada gratuitamente.
* Pode ser utilizada fora do SuSy em modo **Standalone** por linha de comando (sem interface gráfica).
* Funciona no Linux, Windows e OSX.

O público alvo da ferramenta são alunos iniciantes a tecnologia da linguagem C, e que estão necessitando escrever algoritmos para disciplinas ou um trabalho de conclusão de curso.

Você é Professor, Estudante, Desenvolvedor ou Usuário? Veja como você pode contribuir com o projeto.