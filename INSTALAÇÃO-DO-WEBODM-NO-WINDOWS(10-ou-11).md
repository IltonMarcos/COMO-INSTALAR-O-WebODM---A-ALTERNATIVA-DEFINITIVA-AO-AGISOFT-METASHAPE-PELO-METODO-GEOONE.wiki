## INSTALAÇÃO DO WEBODM NO WINDOWS(10 ou 11)
    

### 1. REQUISITOS E PREPARAÇÃO PARA INSTALAÇÃO


**IMPORTANTE**: Estes requisitos podem mudar no decorrer da evolução do software, faz-se necessária, portanto, a verificação junto aos sites oficiais, tanto do [WebODM](https://www.opendronemap.org/webodm/download/), quanto dos listados abaixo. 

***

**BACK-END e SOFTWARES EXIGIDOS:**

=> [WSL 2](https://docs.microsoft.com/pt-br/windows/wsl/install). Um subsistema Linux no Windows

=> [DOCKER DESKTOP](https://docs.docker.com/desktop/windows/install)

=> [GIT](https://git-scm.com/downloads)

***

**SISTEMA:**

Lembrando que será necessária a virtualização do sistema e a instalação do backend WSL2 e isso exigirá:

=> Para o Windows 11 64-bit: Home ou Pro a versão 21H2 ou mais novo, ou Enterprise/Education com as versões 21H2 ou mais novo;
=> Para o Windows 10 64-bit: pode ser Home ou Pro 21H1 com a build 19043 ou mais alta, ou Enterprise/Education 20H2 com build 19042 mais nova.

***

**HARDWARE:**

=> PC ou Notebook com processador de 64bits com possibilidade de virtualização.

=> 16GB de memória RAM(recomenda-se mais), pois parte da memória estará dedicada ao Docker Desktop(veja documentação des app).

=> HD (preferivelmente um SSD) de 120GB acima(100GB é para processamentos pequenos).

    • Não é exigido um Graphic Card(Placa de Vídeo).
    • Não é possível instalar em sitemas de 32bits.


---
### 2. COMO VERIFICAR AS CONFIGURAÇÕES DO SEU COMPUTADOR

Tanto no Windows 10 quanto no 11, duas formas fáceis de verificar as configurações de seu computador são:


a) Clique com o botão direito do mouse sobre INICIAR(Bandeira do Windows) e escolhas "SISTEMA".



b) Clique com o botão esquerdo do mouse sobre INICIAR(Bandeira do Windows) e digite "Informações do Sistema" e em "Resumo do Sistema".


Faça a comparação com os itens requeridos (1).


### 3. INSTALAÇÃO PELO MÉTODO MAIS SIMPLES


#### PASSO 01: PREPARE O COMPUTADOR

##### 1) Habilite a virtualização do seu sistema

a) Para saber se a BIOS está virtualizada 

=> Clique com o botão direito do mouse sobre INICIAR(Bandeira do windows) e escolha "Gerenciador de Tarefas". Clique na ába "Desempenho", depois "CPU" e veja se a "Virtualização" está "Habilitada". 

![Gerenciador de Tarefas](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/gerenciador%20de%20tarefas.jpg)

Caso não esteja Habilitada vá para o item (b). Se Habilitada, vá para o item (c) abaixo. 


b) Habilitação Pela UEFI (ou Bios): 

=> O procedimento mais adequado de virtualização do sistema pela Bios é pesquisando como fazê-lo no modelo de sua placa-mãe. Em regra geral, reinicie o computador e na inicialização da BIOS tecle "Delete" para entrar na configuração. Em configuração, vá a Avançado, em seguida CPU e procure por virtualização. Nas opções, escolha Enabled. Salve e saia para reiniciar o computador já virtualizado.

[ENCONTRE AQUI UM TUTORIAL NO SITE DA MICROSOF QUE PODE AJUDÁ-LO](https://support.microsoft.com/pt-br/windows/habilitar-a-virtualiza%C3%A7%C3%A3o-windows-11-pcs-c5578302-6e43-4b4b-a449-8ced115f58e1)
 


=> Você também pode habilitar pelo PowerShell do Windows 10 ou do Terminal de Comandos do Windows 10. Lembre-se de acessá-los como Administrador - [CLIQUE AQUI](https://docs.microsoft.com/pt-br/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v).


c) CHECK OS RECURSOS ATIVOS DO SISTEMA

=> Clique com o botão esquerdo do mouse sobre INICIAR(Bandeira do Windows) e digite "ativar ou desativar recursos do Windows"
![](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Captura%20de%20Tela%20(2).png)

=> Marque os recurso de Hyper-V, Maquina virtual e Subsistema(Certamente você terá que reiniciar a máquina após confirmar estes recursos)

![](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/recursosAtivados.jpg)


d) ATUALIZE O SISTEMA

=> Clique com o botão esquerdo do mouse sobre INICIAR(Bandeira do Windows) e digite "Verificar se há atualização", clique em "Abrir".

=> Clique em "Verificar se há atualizações"

![](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/atualiza%C3%A7%C3%A3o.jpg)

Se houver atualizações realize-as e reinicie o computador

---

#### PASSO xx: PREPARE O COMPUTADOR

##### 1) XXXXXXXXXXXXXXXXXXXXX

O tutorial oficial preferível está [neste Link](https://github.com/OpenDroneMap/WebODM/#getting-started)


### 3. TESTE DE PROCESSAMENTO DE IMAGENS DE DRONE
