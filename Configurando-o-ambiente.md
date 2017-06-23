# Requisitos de software
* Java JDK 1.8
* CMake
* GCC/G++ >= 4.8.0
* Subversion 1.7
* Python 2 >= 2.7
* Maven

***

# Build das dependências do Analisa-SuSy

Aqui, `{dir_analisa-susy}` é o caminho absoluto para a pasta em que as dependências do Analisa-SuSy foram salvas. As instruções a seguir assumem o sistema operacional Linux.

1. Faça o *download* das dependências do Analisa-SuSy através do link abaixo. As dependências são o módulo [CCSM](https://github.com/bright-tools/ccsm) e a última versão do [projeto LLVM](http://llvm.org/) com data anterior à publicação do CCSM. O arquivo `Analisa-SuSy.zip` contém duas pastas: `llvm` e `ccsm`.<br/>

padding-left: 4em;`wget http://http://www.ic.unicamp.br/~jheyne.ortiz/Analisa-SuSy.zip`

2. Ajuste o *target* do Clang, o compilador do projeto LLVM, para a localização do módulo CCSM modificando a linha `set(CCSM_DIR {dir_analisa-susy}/ccsm)` com o devido valor de `{dir_analisa-susy}`:<br/>

	`nano {dir_analisa-susy}/llvm/tools/clang/tools/CMakeList.txt`

Neste caso, `nano` pode ser substituído pelo editor de texto de sua preferência.

3. Crie uma pasta que será o destino da *build* no mesmo diretório em que as dependências foram salvas:<br/>

	`mkdir {dir_analisa-susy}/build`

4. Acesse o diretório de build criado no passo anterior e gere o makefile:<br/>

	`cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release ../llvm`

5. Adicione o CCSM ao *path* do sistema:<br/>

	`export PATH=$PATH:{dir_analisa-susy}/build/bin`<br>
	`su`<br>
	`echo "PATH=$PATH:{dir_analisa-susy}/build/bin" > /etc/profile.d/AnalisaSuSy.sh`<br>
	`chmod 755 /etc/profile.d/AnalisaSuSy.sh`<br>

7. Construa o pacote do CCSM:<br/>

	`make`

Caso o Analisa-SuSy venha a ser instalado no ambiente de um usuário sem permissão de *root*, em vez de executar o passo 5, escreva `export PATH=$PATH:{dir_analisa-susy}/build/bin` no arquivo do sistema ~/.bashrc:

	`nano ~/.bashrc`

Neste ponto, o módulo CCSM deve estar instalado no sistema. Para testar a instalação do CCSM, execute o comando `ccsm` em um terminal a partir de qualquer localização no sistema de diretórios.

***

# Instalação do Analisa-SuSy

1. Clonando o repositório Analisa-SuSy:<br/>
	`git clone https://github.com/jnortiz/Analisa-SuSy`
2. No diretório do projeto Analisa-SuSy, execute o comando:<br/>
	`mvn clean install -Dmaven.test.skip=true`

# Executando o Analisa-SuSy

Partindo da premissa que o módulo CCSM foi construído corretamente e que o repositório do projeto Analisa-SuSy foi clonado para o diretório `{proj_analisa-susy}`, o componente Analisa-SuSy pode ser executado em modo *standalone* via linha de comando:

	`java -jar {proj_analisa-susy}/Analisa-SuSy/target/AnalisaSusy.jar -f {filepath}`