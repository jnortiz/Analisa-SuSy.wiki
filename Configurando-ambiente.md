# Requisitos de software
* Java JDK 1.8
* CMake
* GCC/G++ >= 4.8.0
* Subversion 1.7
* Python 2 >= 2.7

***

# Build e execução do Analisa-SuSy
1. Clonando o repositório Analisa-SuSy:<br/>
	`git@github.com:jnortiz/Analisa-SuSy.git`
2. No diretório do projeto Analisa-SuSy, execute o comando:<br/>
	`mvn clean install -Dmaven.test.skip=true`
3. Ajuste o *target* do Clang para a localização do módulo CCSM:<br/>
	`nano {dir_analisa-susy}/llvm/tools/clang/tools/CMakeList.txt`
4. Crie uma pasta que será o destino da *build*:<br/>
	`mkdir {dir_analisa-susy}/build`
5. Acesse o diretório de build criado no passo anterior e gere o makefile:<br/>
	`cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release ../llvm`
6. Adicione o CCSM ao *path* do sistema:<br/>
	export PATH=$PATH:{dir_analisa-susy}/build/bin
	echo "PATH=$PATH:{dir_analisa-susy}/build/bin" > /etc/profile.d/AnalisaSuSy.sh && chmod 755 /etc/profile.d/AnalisaSuSy.sh
7. Construa o pacote do CCSM:<br/>
	`make`
8. Por fim, execute o Analisa-SuSy:<br/>
`java -jar {dir_analisa-susy}/AnalisaSuSy.jar -f {filepath}`

Caso o Analisa-SuSy seja instalado no ambiente de um usuário que não tem privilégio de *root*, no passo 6, adicione o caminho para o diretório de *build* no arquivo do sistema ~/.bashrc.