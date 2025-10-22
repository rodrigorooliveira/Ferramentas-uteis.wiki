# aparece o seguinte erro:
Geralmente aparece o seguinte erro ao instalar o node.js ou nvm:
<img width="1015" height="614" alt="image" src="https://github.com/user-attachments/assets/3fa7689b-fe5f-4712-ad70-c58981ce0e40" />
## fazendo o ajuste para que ele volte a funcionar:
vá até ao PowerShell do windows como administrador<br>
para fazer isso basta na busca do windows digitar power shell:

<img width="857" height="152" alt="image" src="https://github.com/user-attachments/assets/b7651481-cddc-4de2-a3fa-539c18937993" /><br>
### irá aparecer o ícone do powershell:<br><br>
<img width="959" height="981" alt="image" src="https://github.com/user-attachments/assets/9589a30f-e822-4b87-a996-ef5ea90e96ff" /><br>
### Click com o botão direito do mouse
para poder usar os privilégios de administrador: <br>
<img width="592" height="608" alt="image" src="https://github.com/user-attachments/assets/64206fdf-4086-48e1-bf8d-2bdcca25549d" /><br>
## Comandos
### comando 1:
_Get-ExecutionPolicy_
### comando 2:
_Set-ExecutionPolicy RemoteSigned -Scope CurrentUser_ <br>
### Resultado:
<img width="389" height="76" alt="image" src="https://github.com/user-attachments/assets/8644d1ef-ac60-49bb-bb07-2af71d137b4e" /><br>
no primeiro comando irá aparecer que está restrigindo. <br>
vamos no segundo comando alterar essa restrição. <br>
<img width="536" height="56" alt="image" src="https://github.com/user-attachments/assets/55642745-4e2a-41d6-ad5f-e7d07ef29a3e" />
<br>
### Pronto feche a janela do PowerShell e depois abra novamente
agora pode digitar o comando ==> npm -v <br>
que irá aparecer assim:
<img width="1093" height="632" alt="image" src="https://github.com/user-attachments/assets/20ed35f9-8808-41c3-b4bd-3f91321fe2e9" />


