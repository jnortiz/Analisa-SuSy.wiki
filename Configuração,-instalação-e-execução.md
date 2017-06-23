# Requisitos de software
* Java JDK 1.8
* CMake
* GCC/G++ >= 4.8.0
* Subversion 1.7
* Python 2 >= 2.7
* Maven 3.0.*
* GNU Make 3.79.*
* zlib >= 1.2.3.4

***

# Build das dependências do Analisa-SuSy

Aqui, `{dir_analisa-susy}` é o caminho absoluto para a pasta em que as dependências do Analisa-SuSy foram salvas. As instruções a seguir assumem o sistema operacional Linux.

1. Faça o *download* das dependências do Analisa-SuSy através do link abaixo. As dependências são o módulo [CCSM](https://github.com/bright-tools/ccsm) e a última versão do [projeto LLVM](http://llvm.org/) com data anterior à publicação do CCSM. O arquivo `Analisa-SuSy.zip` contém duas pastas: `llvm` e `ccsm`.

	`wget http://http://www.ic.unicamp.br/~jheyne.ortiz/Analisa-SuSy.zip`

2. Ajuste o *target* do Clang, o compilador do projeto LLVM, para a localização do módulo CCSM modificando a linha `set(CCSM_DIR {dir_analisa-susy}/ccsm)` com o devido valor de `{dir_analisa-susy}`:

	`nano {dir_analisa-susy}/llvm/tools/clang/tools/CMakeList.txt`

Neste caso, `nano` pode ser substituído pelo editor de texto de sua preferência.

3. Crie uma pasta que será o destino da *build* no mesmo diretório em que as dependências foram salvas:

	`mkdir {dir_analisa-susy}/build`

4. Acesse o diretório de build criado no passo anterior e gere o makefile:

	`cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release ../llvm`

5. Adicione o CCSM ao *path* do sistema:

	`export PATH=$PATH:{dir_analisa-susy}/build/bin`<br>
	`su`<br>
	`echo "PATH=$PATH:{dir_analisa-susy}/build/bin" > /etc/profile.d/AnalisaSuSy.sh`<br>
	`chmod 755 /etc/profile.d/AnalisaSuSy.sh`<br>

7. Construa o pacote do CCSM:

	`make`

Caso o Analisa-SuSy venha a ser instalado no ambiente de um usuário sem permissão de *root*, em vez de executar o passo 5, escreva `export PATH=$PATH:{dir_analisa-susy}/build/bin` no arquivo do sistema `~/.bashrc`:</br>

	nano ~/.bashrc

Neste ponto, o módulo CCSM deve estar instalado no sistema. Para testar a instalação do CCSM, execute o comando `ccsm` em um terminal a partir de qualquer localização no sistema de diretórios.

***

# Instalação do Analisa-SuSy

1. Clonando o repositório Analisa-SuSy:

	`git clone https://github.com/jnortiz/Analisa-SuSy`

2. No diretório do projeto Analisa-SuSy, execute o comando:

	`mvn clean install -Dmaven.test.skip=true`

Após esse passo, a pasta `target` deverá ser criada contendo o arquivo `.jar` a ser executado no passo a seguir.

# Executando o Analisa-SuSy

Partindo da premissa que o módulo CCSM foi construído corretamente e que o repositório do projeto Analisa-SuSy foi clonado para o diretório `{proj_analisa-susy}`, o componente Analisa-SuSy pode ser executado em modo *standalone* via linha de comando:</br>

	java -jar {proj_analisa-susy}/Analisa-SuSy/target/AnalisaSusy.jar -f {filepath}

Na linha de comando acima, `{filepath}` é o caminho absoluto para um arquivo de entrada. Esse arquivo de entrada deve conter o caminho absoluto para arquivos de texto com extensão `.c` ou `.h` a serem analisados pelo Analisa-SuSy. Por exemplo, suponha um arquivo com nome `carregados.txt` cujo caminho absoluto é `/home/user/Analisa-SuSy/carregados.txt`. Ainda, suponha que o conteúdo do arquivo `carregados.txt` é:
```
	/home/user/c_files/prog1.c
	/home/user/c_files/prog2.c
	/home/user/c_files/prog2.h
```
e que o componente Analisa-SuSy esteja instalado na `home` do usuário `user`.

Então, o componente Analisa-SuSy será executado através da seguinte linha de comando:

	java -jar /home/user/Analisa-SuSy/target/analisaSusy-jar-with-dependencies -f /home/user/Analisa-SuSy/carregados.txt

Como resultado, o Analisa-SuSy exibirá informações de métricas de software para os arquivos em linguagem C `prog1.c`, `prog2.c` e `prog2.h` no formato definido em [Saída do Analisa-SuSy](https://github.com/jnortiz/Analisa-SuSy/wiki/Sa%C3%ADda-do-Analisa-SuSy).