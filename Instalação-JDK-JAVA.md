# Visão geral da instalação do JDK

***

Observação
Se você instalar uma versão mais antiga do JDK quando já existir uma versão mais recente da mesma família de recursos, um erro será exibido, solicitando que você desinstale a versão mais recente do JDK caso seja necessário instalar uma versão mais antiga.
O JDK é instalado em , onde é o número da versão do recurso. Por exemplo, o JDK 25.0.1 é instalado em . C:/Program Files/Java/jdk-<FEATURE><FEATURE>C:/Program Files/Java/jdk-25

Instruções de instalação do JDK para Windows
Você executa um arquivo executável de instalação automática para descompactar e instalar o JDK em computadores Windows.

Instale o JDK em computadores Windows realizando as ações descritas nos tópicos a seguir:
Baixando o instalador do JDK
Em um navegador, acesse a página de downloads do Java SE Development Kit 11 e clique em "Aceitar Contrato de Licença" . No menu "Download" , clique no link de download correspondente à .exesua versão do Windows.

## Introdução ao uso do JDK
Selecione "Java Development Kit" no menu Iniciar do Windows para acessar informações relacionadas à Documentação de Referência.

Durante os processos de instalação e desinstalação do JDK, os itens do menu Iniciar são atualizados para que estejam associados à versão mais recente do JDK no sistema.
<img width="608" height="176" alt="image" src="https://github.com/user-attachments/assets/e9821db1-f09f-4853-8f20-1c3a237844a2" />


Baixe o arquivo . jdk-25.interim.update.patch_windows-x64_bin.exe

Observação
Verifique se o download do arquivo foi concluído com sucesso comparando o tamanho do arquivo na página de download com o tamanho disponível no seu computador.

Instalando o JDK a partir do instalador JDK .exe
Você precisa ter privilégios de administrador para instalar o JDK no Microsoft Windows.
Para executar o instalador do JDK:
1. Inicie o instalador do JDK 25 clicando duas vezes no ícone ou no nome do arquivo do instalador no local onde ele foi baixado.
2. Siga as instruções fornecidas pelo instalador.
3. Após a conclusão da instalação, exclua o arquivo baixado para liberar espaço em disco.

<img width="581" height="353" alt="image" src="https://github.com/user-attachments/assets/bed5728a-a206-4b38-914b-3231638f3f91" />

"C:\Program Files\Common Files\Oracle\Java\javapath\java.exe" 
"C:\Program Files\Common Files\Oracle\Java\javapath\javaw.exe"
"C:\Program Files\Common Files\Oracle\Java\javapath\javac.exe" 
"C:\Program Files\Common Files\Oracle\Java\javapath\jshell.exe"

***

## Instalando o JDK a partir do instalador MSI Enterprise
O JDK MSI Enterprise Installer é distribuído como um .msi instalador e executado com o mínimo de diálogos. Ele oferece suporte à instalação silenciosa do JDK e é personalizável por meio de parâmetros de linha de comando.

Você precisa ter permissões administrativas para instalar o JDK 25 .
1. Faça o download na página [de downloads do Java SE](https://www.oracle.com/java/technologies/downloads/) .jdk-25_windows-x64_bin.msi ==> https://www.oracle.com/java/technologies/downloads/
2. Clique duas vezes no .msiarquivo para executar o instalador.

***

## Instalando o JDK a partir da linha de comando

Você pode instalar o JDK baixando o instalador Oracle JDK MSI Enterprise apropriado para o seu sistema e executando-o a partir da linha de comando.

1. Faça o download na página [de downloads do Java SE](https://www.oracle.com/java/technologies/downloads/) .jdk-25_windows-x64_bin.msi
2. Abra um prompt do MS-DOS com permissões de administrador.
3. Execute um dos seguintes comandos, dependendo do tipo de instalação que deseja realizar:
### MODO INTERFACE USUÁRIO BÁSICO
_msiexec.exe /i jdk-25_windows-x64_bin.msi _
### MODO SILENCIOSO
_msiexec.exe jdk-25_windows-x64_bin.msi /qn _
### CRIANDO UM ARQUIVO DE LOG - PARA VERIFICAR SE A INSTALAÇÃO FOI BEM SUCEDIDA
Você pode usar um arquivo de log para verificar se a instalação foi bem-sucedida.

Para criar um arquivo de registro descrevendo a instalação, adicione o seguinte ao comando de instalação e role até o final do arquivo de registro para verificar. /L C:\path\setup.log
Segue abaixo comando para criar o arquivo de log
_msiexec.exe /i installer.msi /L C:\path\setup.log_
Neste exemplo, o registro é gravado no C:\path\setup.log arquivo.
## Instalando o JDK silenciosamente
Em vez de clicar duas vezes ou abrir o instalador do JDK, você pode realizar uma instalação silenciosa e não interativa do JDK usando argumentos de linha de comando.

Instale o JDK em modo silencioso usando o comando:
_jdk.exe /s_
<img width="587" height="212" alt="image" src="https://github.com/user-attachments/assets/b126a737-05e5-4db4-b7cb-34135825c093" />

