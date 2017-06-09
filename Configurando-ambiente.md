# Requisitos
* Java 1.8
* CMake
* GCC/G++ >= 4.8.0

***

1. Clonando repositório Analisa-Susy:<br/>
	`git@github.com:jnortiz/Analisa-SuSy.git`
2. No diretório do Analisa-Susy rode o comando abaixo:<br/>
	`mvn clean install -Dmaven.test.skip=true`
3. Ajustar target do Clang para a localização do CCSM:<br/>
	`nano {dir_analisa-susy}/llvm/tools/clang/tools/CMakeList.txt`
4. Criar destino da build:<br/>
	`mkdir {dir_analisa-susy}/build`
5. Acessar diretório de build e gerar makefile:<br/>
	`cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release ../llvm`
6. Adicionar CCSM ao path do sistema:<br/>
	export PATH=$PATH:{dir_analisa-susy}/build/bin
	echo "PATH=$PATH:{dir_analisa-susy}/build/bin" > /etc/profile.d/AnalisaSuSy.sh && chmod 755 /etc/profile.d/AnalisaSuSy.sh
7. Construir pacote do CCSM:<br/>
	`make`
8. Instrução para execução do Analisa-SuSy:<br/>
`java -jar {dir_analisa-susy}/AnalisaSuSy.jar -f {filepath}`