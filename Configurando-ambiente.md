# Requisitos
* Java 1.8
* CMake
* GCC/G++ >= 4.8.0

***

1. Download do pacote Analisa-Susy:
	`wget https://www.dropbox.com/s/w6itoxk56dlx29z/Analisa-SuSy.zip?dl=0`
2. Descompactar no diretório de destino
3. Ajustar target do Clang para a localização do CCSM
	`nano {dir_analisa-susy}/llvm/tools/clang/tools/CMakeList.txt`
4. Criar destino da build 
	`mkdir {dir_analisa-susy}/build`
5. Acessar diretório de build e gerar makefile
	`cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release ../llvm`
6. Adicionar CCSM ao path do sistema
	export PATH=$PATH:{dir_analisa-susy}/build/bin
	echo "PATH=$PATH:{dir_analisa-susy}/build/bin" > /etc/profile.d/AnalisaSuSy.sh && chmod 755 /etc/profile.d/AnalisaSuSy.sh
7. Construir pacote do CCSM
	`make`
 
***

[Link da versão mais recente do Analisa-Susy](https://www.dropbox.com/s/ykc6lb5z2eovf23/Analisa-SuSy.jar?dl=0)

Instrução para execução do Analisa-SuSy
`java -jar {dir_analisa-susy}/AnalisaSuSy.jar -f {filepath}`