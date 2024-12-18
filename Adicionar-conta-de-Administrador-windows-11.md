1º Passo.
aperte as teclas (SIMBOLO WINDOS + R);
<br>
![image](https://github.com/user-attachments/assets/d7f22883-184e-4458-b237-ba3d62881fdc)
<br>
2ºPasso.
depois digite o seguinte comando==> control userpassword2 (e aperte a tecla [Enter]);<br>
irá aparecer uma tela como essa imagem abaixo:<br>
![{99BE7976-460F-4DAD-9BED-AF43205BEF3F}](https://github.com/user-attachments/assets/81338bc7-3ca6-44e6-a69b-18ba8881d7d5)
<br>
*3º Passo.
 click no botão Adicionar conforme está circulado na imagem abaixo:<br>
 ![image](https://github.com/user-attachments/assets/fc031c45-1276-43ea-b7eb-baf2a2a5fead)<br>
*4º Passo.
** irá aparecer uma tela para adicionar uma conta de e-mail da microsoft, mas iremos escolher<br>
** a opção ==> "Entrar sem uma conta Microsoft(não recomendado)" <br>
** veja na imagem abaixo circulado em vermelho:<br>
** ![image](https://github.com/user-attachments/assets/e269e1aa-f8d9-47ec-832b-93b2629998d2)
<br>
** Click no botão para inserir usuário local conforme está circulado na imagem abaixo:<br>
** ![image](https://github.com/user-attachments/assets/a5e7d1cf-e702-47ba-951d-c96ae89bdd05)
<br>
*5º Passo.
** digite usuário e senha e dica da senha conforme imagem abaixo:
<br>
** ![{8B7BC2B7-CDB7-4F5D-9DB9-2C25F40C5CF4}](https://github.com/user-attachments/assets/14fea3cb-cd0c-4c05-80cc-1b8507a3d254)<br>
e resultado: <br>
![{75F72DFB-5591-474E-A9F5-57DC5F1688C3}](https://github.com/user-attachments/assets/28958df5-4cd0-428b-b4e4-8509c7272f6c)<br>
pronto!!! Temos a conta criada com sucesso!!!

***

# Alterar Conta para Administrador

***
iremos clicar em Propriedades (conforme a está marcado em vermelho na imagem abaixo:
<br>
![image](https://github.com/user-attachments/assets/1df5c26f-fd1b-435a-a9c9-3f92ec05f254)
<br>
depois iremos clicar na aba Associação de Grupo escolher dentre as opções a opção Administrador:<br>
![image](https://github.com/user-attachments/assets/b0d753d2-8ba5-48d2-88a4-6eb07a5f3a21)
<br> depois click nos botões aplicar e ok: <br>
![image](https://github.com/user-attachments/assets/aa4b8300-78fc-42e5-8088-23ae617a0816)


***

# Utilizando A Linha de comando CLI

***
1º Passo.
Click com o botão direito do mouse e dentre as opções escolha a opção Terminal Administrator:<br>
![image](https://github.com/user-attachments/assets/3bc0a687-7b8c-446b-b299-52baaa5cd2c4)
<br>
irá aparecer essa tela:<br>
![image](https://github.com/user-attachments/assets/72dc9287-9a2a-4815-b5dd-fb2e2b5b37a3)

***
## Criando Novo Usuário

***
comando para criar um novo user via terminal Admin:
net user <nome-do-usuario> <senha-do-usuario> /add /act:yes /expires:never [Aperta a tecla Enter]
Exemplo:<br>
![image](https://github.com/user-attachments/assets/58dffa6e-0ee5-47a6-b94c-3b734c41f061)
<br>
Resultado:<br>
![image](https://github.com/user-attachments/assets/126b1c00-ee8f-433e-9709-f2b44f16d50e)

***

## Adicionar Usuário no Grupo de Administradores Via Terminal

***
comando:
net localgroup administrators /add <nome-do-usuario><br>

_**OBS: observar se o sistema Windows está em inglês ou português se estiver em português trocar o administrators por administradores <br>**_
exemplo:<br>
![image](https://github.com/user-attachments/assets/da90c939-1df6-44bc-9af9-d3e8ad64ef91)<br>
Resultado:
<br>
![image](https://github.com/user-attachments/assets/9cae8032-c928-419d-89dc-fee4d1fdff02)

