
# Instalar NVM-Windows, Node.js e NPM
1. Siga as instruções de instalação no [repositório windows-nvm](https://github.com/coreybutler/nvm-windows#installation--upgrades). É recomendável usar o instalador, mas se você tiver uma compreensão mais avançada das suas necessidades, considere realizar uma instalação manual. O instalador vai redirecionar você para a [páginas de versões](https://github.com/coreybutler/nvm-windows/releases) da versão mais recente.

 2. Baixe o arquivo nvm-setup.zip para obter a versão mais recente.

 3. Depois de baixado, abra o arquivo zip e abra o arquivo_** nvm-setup.exe.**_

 4. O assistente de instalação Setup-NVM-for-Windows guiará você pelas etapas de instalação, incluindo a escolha do diretório onde NVM-Windows e Node.js serão instalados.


  ![image](https://user-images.githubusercontent.com/68756450/224417977-69e1615d-f4ab-4969-9697-8197014e46f4.png)

  5. Quando a instalação for concluída. Abra o PowerShell (é recomendável abrir com permissões de Administrador com privilégios elevados) e tente usar windows-nvm para listar quais versões do Node estão instaladas no momento (não deve haver nenhuma neste momento): nvm ls

 
![image](https://user-images.githubusercontent.com/68756450/224418196-7e666bd3-6f3a-4dc5-be48-19b17155abe4.png)

 6. Instale a versão mais recente do LTS estável do Node.js (recomendada) examinando primeiro qual é o número de versão atual do LTS: nvm list available, em seguida, instale o número de versão do LTS com: nvm install <version> (substitua <version> pelo número, ou seja: nvm install 12.14.0).
![image](https://user-images.githubusercontent.com/68756450/224418514-b997e602-5d52-4a9a-930d-b2a78bf7c2b2.png)

 6. Liste quais versões do Node estão instaladas: nvm ls ... agora você deve ver listadas as duas versões que acabou de instalar.
 
   ![image](https://user-images.githubusercontent.com/68756450/224418684-da124e39-d89d-4c58-8570-0d937b433b59.png)

 7.  Depois de instalar os números de versão do Node.js de que você precisa, selecione a versão que deseja usar inserindo nvm use <version> (substituindo <version> pelo número, ou seja: nvm use 12.9.0).

 
 `AVISO`

[Problema de acesso negado](https://github.com/coreybutler/nvm-windows/issues/700) no nvm-windows versão [1.1.9](https://github.com/coreybutler/nvm-windows/releases/tag/1.1.9), a alternância da versão do nó requer o PowerShell elevado (executado como administrador). É recomendável usar a [versão 1.1.7](https://github.com/coreybutler/nvm-windows/releases/tag/1.1.7) para evitar esse problema

 8. Para alterar a versão do Node.js que você deseja usar para um projeto, crie um diretório de projeto mkdir NodeTest e insira o diretório cd NodeTest. Em seguida, digite nvm use <version> substituindo <version> pelo número de versão que deseja usar (como v10.16.3).

 9. Verifique qual versão do NPM está instalada com: npm --version, este número de versão será alterado automaticamente para qualquer versão do NPM associada à sua versão atual do Node.js.
