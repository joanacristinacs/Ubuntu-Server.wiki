# 1.1 Introdução
O Ubuntu Server é uma distribuição Linux amplamente reconhecida e utilizada em servidores. Criada pela Canonical Ltd., esta versão do Ubuntu é especialmente ajustada para operações em servidores, proporcionando uma plataforma segura, robusta e de alto desempenho para hospedagem de websites, aplicativos, bancos de dados e diversos serviços de rede.

## 1.2 Baixar o .iso
Acesse o [site oficial](https://ubuntu.com/download/server) do Ubuntu Server e faça o download do arquivo .iso em seu computador. <br>

![Captura de tela 2024-06-17 151953](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/b03b697a-3e64-4aae-9887-8f62115c71cd) <br>

Espere até que o download seja finalizado para continuar com a instalação.

## 1.3 Criando a máquina virtual no VirtualBox
Neste estágio, vamos criar e configurar nossa máquina virtual utilizando o VirtualBox.

Esta é a tela principal do VM VirtualBox. Para adicionar uma nova máquina virtual, em “Máquina” após clique no botão "Novo". <br>

![Captura de tela 2024-06-17 152217](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/03c37a2c-a1d5-4dd9-bbc5-9aac82353f2d) <br>

Nesta etapa, você precisará selecionar um nome para sua máquina, definir a pasta onde ela será armazenada e escolher o arquivo .iso. Esse arquivo .iso foi baixado do site oficial e está na sua pasta de Downloads, a menos que você o tenha movido para outro local.

![Captura de tela 2024-06-17 152325](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/eb9d8089-6a97-42a3-b4df-a82758357459)


Na próxima etapa, as opções de usuário e senha vêm preenchidas por padrão. Escolha um nome para seu servidor e clique em "Próximo". <br>

![Captura de tela 2024-06-17 152422](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/c5f9c55a-c930-45e0-bbfb-0ee7caeaaf14) <br>


Nesta fase, apresentamos as informações de hardware da máquina virtual. Você deve ajustar as configurações conforme as limitações do seu computador. <br>

![Captura de tela 2024-06-17 152502](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/d7d4959f-eee8-4b61-8437-b94b2c242c04) <br>

Aqui, você escolhe o tamanho do disco para a sua máquina virtual. Mais uma vez, a seleção deve levar em conta as limitações do seu computador. <br>

![Captura de tela 2024-06-17 152530](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/88858f83-818d-43fc-a340-24e989b4e0fa) <br>

Aqui está um resumo da máquina virtual que acabamos de criar. Clique em "Finalizar" para concluir.
![Captura de tela 2024-06-17 152537](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/074728ea-a2f7-4cfd-98d6-d92e126a4fe8)

1.4 Instalação do Ubuntu Server 24.04
Agora que a máquina virtual foi criada, vamos iniciar a instalação do Ubuntu Server 24.04. <br>
![Captura de tela 2024-06-17 152644](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/05e3390a-6252-4d96-b2f5-df0a18f80911) <br>

Para começar, selecione o idioma utilizando as teclas de seta para cima e para baixo para navegar pelas opções disponíveis. Após fazer sua escolha, pressione a tecla "Enter" para confirmar e avançar com a instalação. <br>

![Captura de tela 2024-06-17 153327](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/53eef43c-17f0-4119-9636-c658e7e273a6) <br>

Escolha o idioma do teclado, clique "Concluído" para prosseguir. <br>

![Captura de tela 2024-06-17 153422](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/dec8002e-b4b4-4aa8-bfe5-8675262e83ce) <br>

Aqui temos o tipo de instalação, escolha a "Ubuntu Server" e clique em “Concluído”. <br>

![Captura de tela 2024-06-17 153456](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/77b6cebc-47c0-493b-817d-d814f681bd53)
<br>

Neste estágio, as informações de rede são automaticamente obtidas assim que você estiver conectado à internet. No entanto, se você estiver sem conexão, basta clicar em "Continuar sem rede" para prosseguir. <br>

![Captura de tela 2024-06-17 153528](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/83ad9f97-8e8b-4902-8b6b-d10d041bfc09) <br>


Como não vamos fazer configurações de proxy no momento, pularemos esta parte, clique em "Concluído". <br>

![Captura de tela 2024-06-17 153549](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/0d7f942a-29cc-4a99-84f4-38f86b479690) <br>

Também não faremos alterações aqui, "Concluído". <br>

![Captura de tela 2024-06-17 153615](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/3e80f698-e1a9-4313-8232-0efc20c74162) <br>

Mais uma vez, clique em "Concluído". <br>

![Captura de tela 2024-06-17 153632](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/40e525ec-c5f9-4f4f-81d7-45cc90da7b29) <br>

Nesta etapa são configurações de disco, as quais não faremos alterações, clique em "Concluído". <br>

![Captura de tela 2024-06-17 153655](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/b80c1265-a8b0-43ee-939e-b8ecf834737d) <br>

Aqui você é perguntado se está certo das suas configurações e deseja continuar, clique em "Continue". <br>

![Captura de tela 2024-06-17 153724](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/d11fb603-290d-4230-b911-495dce24d223) <br>

Nesta parte você preencherá os campos com seu nome, nome do servidor, nome de utilizador (login) e uma senha. <br>

![Captura de tela 2024-06-17 153853](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/36a5bbec-83eb-4641-847f-23670ea58eac) <br>


Aqui você é perguntado se deseja fazer update para o Ubuntu Pro, porém continuaremos com a versão normal, mantenha a opção "skip for now" selecionada e clique em "Continue". <br>

![Captura de tela 2024-06-17 153933](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/96d18fa7-0581-42dc-aba3-91c260584f97) <br>


Neste ponto, ele verifica se você quer instalar o serviço SSH. Como vamos fazer isso mais tarde, mantenha essa opção desativada e clique em "Concluído". <br>

![Captura de tela 2024-06-17 154010](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/060064f5-b07e-4f90-8b90-309ac2762e56) <br>


Aqui, na janela de instalação, você encontrará os pacotes populares do Ubuntu. Embora não tenhamos planos de usá-los agora, basta clicar em "Concluído". <br>

![Captura de tela 2024-06-17 154033](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/95edb8d0-f670-491e-8df6-5caabd0a19ef) <br>


Nesse momento a instalação está em andamento, aguarde... <br>

![Captura de tela 2024-06-17 154106](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/3da3ccdd-3c7d-4337-8d38-6f9b81c35961) <br>


Instalação concluída! <br>
![Captura de tela 2024-06-17 155117](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/46281e10-166b-4430-ae91-cec8a1c678b7) <br>


Pronto! A instalação foi finalizada e o servidor está preparado para as próximas etapas. Você pode acessá-lo utilizando o nome de usuário e a senha definidos nas etapas anteriores.

# 2. Iniciando com o Ubuntu Server

Neste ponto, após a criação da máquina virtual e a instalação bem-sucedida do Ubuntu Server, estamos prontos para iniciar a configuração e implementação do nosso servidor.

## 2.1 Ajustes na Placa de Rede

Colocar a placa de rede em modo bridge permite que a máquina host atue como uma ponte entre a sua própria rede e a rede da máquina virtual (guest). O modo promíscuo permite que a máquina virtual receba pacotes destinados a endereços MAC diferentes do seu próprio endereço. <br>

https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/b4ccdb39-d312-4e51-9db7-e5797d213527 <br>

## 2.2 Atualizando e Instalando Pacotes

Após finalizar a instalação do Ubuntu Server, é fundamental realizar algumas configurações adicionais para garantir que o sistema esteja atualizado, seguro e preparado para uso.

### 2.2.1 Atualização de Pacotes

Para atualizar a lista de pacotes disponíveis e garantir que todos os pacotes instalados estejam na versão mais recente, execute o comando:

```bash
sudo apt update && sudo apt upgrade
```

### 2.2.2 Instalação de Pacotes Adicionais

Para instalar o pacote `net-tools`, que inclui utilitários de rede como `ifconfig` e `netstat`, utilize o comando:

```bash
sudo apt install net-tools
```

Após a instalação, você pode verificar se o `net-tools` foi instalado corretamente utilizando o comando `ifconfig` para exibir as informações de rede ou `netstat` para visualizar estatísticas de rede.

Para instalar o navegador de texto `links`, que permite navegar na internet diretamente do terminal, use o seguinte comando:

```bash
sudo apt install links
```

Depois de completar essas etapas, seu Ubuntu Server estará atualizado e equipado com ferramentas essenciais para a administração de rede. Certifique-se de manter o sistema sempre atualizado para garantir a máxima segurança e desempenho.

# 3. Apache

O Apache HTTP Server, frequentemente referido apenas como Apache, destaca-se como um dos servidores web mais populares e amplamente adotados globalmente. Desenvolvido e mantido pela Apache Software Foundation, este software de código aberto e multiplataforma possibilita a entrega eficiente e segura de conteúdo web.

## 3.1 Instalação
Primeiramente, você deve acessar seu servidor com privilégios de superusuário. Depois, utilize o comando apt para instalar o pacote apache2 e a documentação do Apache.

```bash
sudo su     
apt install apache2 apache2-doc
```

## 3.2 Habilitando UTF-8 no Apache
Para assegurar que o Apache entregue páginas com a codificação UTF-8 por padrão, você deve editar o arquivo de configuração de charset.

```bash
cd /etc/apache2     
nano conf-available/charset.conf
```

Adicione ou descomente “AddDefaultCharset UTF-8”: <br>

![Captura de tela 2024-06-17 161131](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/447c6c31-f4f3-4cc6-bc8a-c2a8a16c1682) <br>

## 3.3 Adicionando um novo site
Copie a configuração padrão do site para criar uma nova configuração para app.joana.com.

```bash
cp sites-available/000-default.conf sites-available/app.joana.com.conf
```
Modifique o novo arquivo de configuração do site.

```bash
nano sites-available/app.joana.com.conf
```
Modifique o conteúdo do arquivo para ajustar à configuração do seu novo site:

![Captura de tela 2024-06-17 161833](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/948bcf00-78ba-4e25-80ae-dd29189e62d6)

## 3.4 Ativar o Novo Site e Desativar o Site Padrão
Ative o novo site e desative o site padrão.

```bash
a2ensite app.joana.com.conf     
a2dissite 000-default.conf
```

## 3.5 Criar Diretório e Arquivo HTML do Site
Crie o diretório principal para os documentos do seu novo site e adicione um arquivo index.html.

```bash
 mkdir /var/www/app.joana.com     
 nano /var/www/app.joana.com/index.html
```

Adicione algum conteúdo HTML básico ao arquivo index.html. <br>

![Captura de tela 2024-06-17 163011](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/a149f263-9860-459f-8990-60efed215d53)

<br>


## 3.6 Reiniciando o Serviço Apache
Depois de aplicar todas as configurações, é necessário reiniciar o Apache para que as alterações sejam aplicadas e tenham efeito com o comando:

```bash
systemctl restart apache2
```

Verifique se o Apache está funcionando corretamente.

```bash
 systemctl status apache2
```

## 3.7 Testando o Servidor Web
Por fim, vamos testar o servidor web acessando o endereço 127.0.0.1, basta digitar o comando abaixo:

```bash
 links 127.0.0.1
```
a saída será o site que adicionamos:
<br>

![Captura de tela 2024-06-17 163340](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/d1a96da7-b729-459f-b70d-bbd894b19ce3)

<br>

# 4. DNS
O BIND9, que significa Berkeley Internet Name Domain version 9, é amplamente reconhecido como um dos servidores de nomes de domínio (DNS) mais utilizados globalmente. Desenvolvido pela Internet Systems Consortium (ISC), o BIND9 é um software de código aberto que desempenha um papel crucial na infraestrutura da Internet ao possibilitar a tradução de nomes de domínio em endereços IP e vice-versa.

## 4.1 Instalação
Primeiramente, você deve acessar seu servidor com privilégios de superusuário. Depois, utilize o comando apt para instalar o BIND9, juntamente com algumas utilidades adicionais e a documentação:

```bash
 sudo su
 apt install bind9 bind9utils bind9-doc
```

## 4.2 Configurando a Rede
Vamos ajustar as configurações de rede para adotar um endereço IP fixo.

Edite o arquivo 50-cloud-init.yaml para configurar um IP estático digitando o seguintes comandos:

```bash
cd /etc/netplan
nano 50-cloud-init.yaml
```

<br>

![Captura de tela 2024-06-17 164231](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/a831c11e-0a9f-4e21-a9f3-d0755c327d4d)

<br>

Aplique as configurações de rede:

```bash
netplan apply
Verifique se o IP foi configurado corretamente:
```

ip a
4.3 Configurando o BIND
1. Vamos acessar o diretório de configuração do BIND e fazer alterações nos arquivos de configuração.

```bash
cd /etc/bind
ls -la
```

2.  Vamos configurar as zonas DNS.

```bash
nano named.conf.local
Adicione as configurações para a zona direta e a zona reversa:
```

![Captura de tela 2024-06-17 164928](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/b04a1079-bc43-496f-8194-984fd101c430)

3. Vamos adicionar um servidor de encaminhamento DNS.

```bash
 nano named.conf.options
```

Adicione a seguinte configuração no arquivo: <br>
![Captura de tela 2024-06-17 165138](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/aa46eb03-c9ab-4e65-b9e0-11d07ae87422) 
<br>

4. Vamos criar os arquivos de zona necessários.

```bash
cp db.local db.joana.com
nano db.joana.com
```

Edite o arquivo "db.joana.com" para configurar a zona direta:
<br>
![Captura de tela 2024-06-17 165624](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/60137cc0-7172-49cd-8ec4-63312ab5ae89)
<br>

Copie o arquivo de exemplo db.0 para criar o arquivo de zona reversa:

```bash
 cp db.0 db.1.168.192.in-addr.arpa
 nano db.1.168.192.in-addr.arpa
```

Edite o arquivo "db.1.168.192.in-addr.arpa" para configurar a zona reversa:
<br>
![Captura de tela 2024-06-17 165659](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/acaa67db-f9e5-466b-a137-13a9ca50e141)
<br>

5. Configurando o resolv.conf

Abra o arquivo resolv.conf com o comando:

```bash
 nano /etc/resolv.conf
```

Em seguida, insira a linha abaixo para definir o servidor DNS:

```bash
 nameserver 192.168.1.254
```

6. Atualizando o arquivo hosts

Edite o arquivo hosts com o comando:

```bash
 nano /etc/hosts
Adicione a entrada para o servidor DNS:
```
 192.168.1.254 www.joana.com

## 4.4 Reiniciando o serviço BIND
Para aplicar as configurações, reinicie o serviço BIND:

```bash
  systemctl restart bind9
```

Verifique o status do BIND para garantir que esteja funcionando corretamente:

```bash
  systemctl status bind9
```

## 4.5 Testando a configuração DNS
Use o nslookup para testar a configuração DNS:

```bash
 nslookup servidor.joana.com
```
<br>

![Captura de tela 2024-06-17 170632](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/f961149e-f4ba-426f-a7cb-bc0f816e497b)
<br>

Ao seguir esses passos, você completará a instalação e configuração do servidor DNS BIND no seu Ubuntu Server. Essas configurações iniciais asseguram que o servidor DNS esteja preparado para traduzir nomes de domínio em endereços IP e vice-versa, tornando-o plenamente funcional para resolver consultas de DNS.


# 5. PROFTPD
O ProFTPD (Professional FTP Daemon) é um servidor FTP altamente configurável e eficiente, amplamente utilizado em sistemas Unix e similares, incluindo Linux. Este servidor foi desenvolvido com foco em segurança, desempenho e flexibilidade, tornando-se uma escolha popular para administradores de sistemas e provedores de serviços de internet (ISPs) que necessitam de um servidor FTP robusto e confiável.

5.1 Instalação
Primeiramente, você deve acessar seu servidor com privilégios de superusuário. Depois, utilize o comando apt para instalar o pacote ProFTPD e sua documentação.

```bash
sudo su
apt install proftpd proftpd-doc
```

5.2 Configurando o ProFTPD
1 - Navegue até o diretório de configuração do ProFTPD:

```bash
cd /etc/proftpd
```

2 - Faça um cópia de segurança do arquivo de configuração padrão:

```bash
cp proftpd.conf proftpd.conf.backup
```

3 - Edite o arquivo de configuração do ProFTPD:

```bash
nano proftpd.conf
```

Dentro do arquivo, altere as seguintes configurações:
<br>
![Captura de tela 2024-06-17 174555](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/bd15b3be-4dfb-438e-8330-a298cc596c74)
<br>

### Configurações feitas:

- **UseIPv6 off:** Desligue o suporte a IPv6 para simplificar a configuração do sistema.
- **ServerName "joana-server":** Especifique o nome do servidor FTP.
- **DefaultRoot ~:** Defina o diretório raiz padrão para os usuários FTP, restringindo o acesso apenas a esse diretório.
- **RequireValidShell off:** Permita que usuários com shells inválidos se conectem, útil para usuários FTP que não necessitam de acesso ao shell.
- **MaxInstances 2:** Limite o número de conexões simultâneas a 2 (ajuste este valor conforme necessário).


## 5.3 Adicionando um usuário
Vamos adicionar um novo usuário FTP utilizando o comando:

```bash
sudo adduser user1
```

## 5.4 Adicionando uma pasta para o usuário
Vamos acessar o diretório do novo usuário e configurar uma pasta específica para FTP.
<br> 

```bash
cd /home/user1
mkdir ftp
```

Vamos modificar o arquivo /etc/passwd para definir o diretório FTP e impedir o login do usuário.
<br> 

```bash
nano /etc/passwd
```

Encontre a linha correspondente ao usuário user1 e modifique-a para:
<br> 

```bash
user1:x:1001:1001:Usuario FTP 01,,,:/home/user1/ftp:/bin/nologin
```

<br> 
Ajuste as permissões da pasta ftp:

```bash
chown user1:user1 ftp
chmod 770 ftp
```

## 5.5 Reiniciando o ProFTPD
Depois de realizar todas as configurações, é necessário reiniciar o ProFTPD para que as alterações entrem em vigor.

```bash
 systemctl restart proftpd
Verifique o status do ProFTPD para garantir que esteja funcionando corretamente:
```

```bash
 systemctl status proftpd
```

## 5.6 Testando a Configuração
Vamos criar alguns arquivos de teste no diretório FTP:
<br> 

```bash
touch ftp/onepiece.mov <br> 
touch ftp/one-piece.jpg
```

<br> 
Ao seguir estes passos, você terá instalado e configurado o servidor FTP ProFTPD no seu Ubuntu Server. Essas configurações iniciais asseguram que o servidor esteja preparado para realizar transferências de arquivos de maneira segura e eficiente.

# 6. Samba
O Samba é um pacote de software livre amplamente usado em sistemas operacionais baseados em Unix, como Linux, para oferecer serviços de compartilhamento de arquivos e impressoras. Com o Samba, é possível configurar um servidor de arquivos acessível por máquinas Windows, além de permitir que servidores Linux se integrem a domínios Windows como controladores de domínio ou membros. O Samba também oferece várias funcionalidades avançadas, como a implementação de um controlador de domínio Active Directory, integração com serviços LDAP, autenticação via Kerberos e gerenciamento de permissões e quotas de usuários.

## 6.1 Instalação
Primeiramente, você deve acessar seu servidor com privilégios de superusuário. Depois, utilize o comando apt para instalar o Samba e seus pacotes comuns.

```bash
  sudo su
  apt install samba samba-common
```

## 6.2 Configurando o Samba
1. Vamos entrar no diretório onde estão armazenados os arquivos de configuração do Samba.
<br>

```bash
 cd /etc/samba
```

<br>
2. É altamente recomendado criar uma cópia de segurança do arquivo de configuração original do Samba antes de realizar qualquer modificação.
<br>

```bash
 cp smb.conf smb.conf.backup
```

<br>
3. Vamos configurá-lo de acordo com as suas necessidades.
<br>

```bash
 nano smb.conf
```

<br>

## Explicação das Configurações:

- `[public]`: O nome do compartilhamento que é acessível publicamente.
- `comment`: Uma descrição ou observação sobre o compartilhamento.
- `path`: O caminho para o diretório que está sendo compartilhado.
- `browsable`: Determina se o compartilhamento é visível para outros na rede.
- `guest ok`: Permite que usuários convidados acessem o compartilhamento.
- `read only`: Define se o compartilhamento está configurado apenas para leitura.
- `create mask`: Especifica as permissões padrão aplicadas a novos arquivos criados dentro do compartilhamento.
- `[joana]`: O nome do compartilhamento que é restrito para determinados usuários.
- `valid users`: Lista de usuários autorizados a acessar o compartilhamento.

## 6.3 Configurando as Pastas para Compartilhamento

### 6.3.1 Configurando uma Pasta Pública

1. Crie o diretório para a pasta pública:
    ```bash
    mkdir -p /srv/samba/public
    ```
2. Ajuste as permissões do diretório para permitir acesso público:
    ```bash
    chown -R nobody:nogroup /srv/samba/public
    chmod -R 0775 /srv/samba/public
    ```

### 6.3.2 Configurando uma Pasta Privada

1. Defina a senha do usuário para acesso ao Samba:
    ```bash
    smbpasswd -a joana
    ```
2. Crie um diretório para a pasta privada:
    ```bash
    mkdir -p /srv/samba/joana
    ```
    Ajuste as permissões do diretório para permitir acesso exclusivo ao usuário criado:
    ```bash
    chown -R joana:joana /srv/samba/joana
    chmod -R 0770 /srv/samba/joana
    ```

## 6.4 Reiniciando o Serviço Samba

Após fazer todas as configurações, precisamos reiniciar o serviço Samba para aplicar as alterações:
```bash
systemctl restart smbd
```

Vamos verificar se o serviço Samba está em execução e sem erros:
```bash
systemctl status smbd
```

Seguindo esses passos, você conseguiu instalar e configurar o Samba no seu servidor Ubuntu com sucesso. Agora, seu servidor está pronto para compartilhar arquivos tanto de maneira pública quanto de forma privada e segura. O Samba facilita a interoperabilidade entre sistemas Linux e Windows, tornando a gestão desses compartilhamentos eficiente e simples.

# 7. ISC DHCP Server
O ISC DHCP Server é uma implementação robusta e amplamente adotada do protocolo DHCP (Dynamic Host Configuration Protocol), desenvolvida pelo Internet Systems Consortium (ISC). Este software de código aberto é essencial para redes de qualquer tamanho, oferecendo uma solução confiável para a atribuição dinâmica de endereços IP e outras configurações de rede para dispositivos conectados.

O ISC DHCP Server automatiza a distribuição de endereços IP e outras configurações de rede, como servidores DNS, gateways e máscaras de sub-rede, para computadores e dispositivos na rede. Isso simplifica a administração e aumenta a eficiência da rede. Além disso, ele suporta tanto o DHCPv4 quanto o DHCPv6, permitindo a configuração de redes que utilizam IPv4 ou IPv6.

## 7. Configurando o ISC DHCP Server

### 7.1 Instalação

Primeiramente, acesse seu servidor com privilégios de superusuário. Em seguida, utilize o comando apt para instalar o pacote isc-dhcp-server:

```bash
sudo su
apt install isc-dhcp-server
```

### 7.2 Configurando o ISC DHCP Server

1. Especifique qual interface de rede será usada pelo servidor DHCP para fornecer endereços IP. Edite o arquivo `/etc/default/isc-dhcp-server`:

    ```bash
    nano /etc/default/isc-dhcp-server
    ```

2. Configure o arquivo com as seguintes linhas para definir a interface de rede usada pelo servidor DHCP:

    ```plaintext
    INTERFACESv4="eth0"
    INTERFACESv6=""
    ```

    **Nota:** Substitua `eth0` pela interface de rede apropriada do seu servidor. Você pode verificar as interfaces de rede disponíveis com o comando `ip a`.

3. Após definir a interface, edite o arquivo de configuração principal do servidor DHCP, localizado em `/etc/dhcp/dhcpd.conf`, para configurar o escopo de IP e outras opções de rede:

    ```bash
    nano /etc/dhcp/dhcpd.conf
    ```

    Adicione ou ajuste as seguintes linhas conforme necessário:

    ```plaintext
    default-lease-time 600;
    max-lease-time 7200;
    subnet 192.168.1.0 netmask 255.255.255.0 {
        range 192.168.1.100 192.168.1.200;
        option routers 192.168.1.1;
        option subnet-mask 255.255.255.0;
        option domain-name-servers 8.8.8.8, 8.8.4.4;
        option domain-name "example.com";
    }
    ```

    **Nota:** Ajuste os valores de acordo com as necessidades da sua rede.

4. Reinicie o serviço do DHCP para aplicar as novas configurações:

    ```bash
    systemctl restart isc-dhcp-server
    ```

5. Verifique o status do servidor DHCP para garantir que ele está em execução e sem erros:

    ```bash
    systemctl status isc-dhcp-server
    ```

Seguindo esses passos, você terá o ISC DHCP Server instalado e configurado no seu servidor, pronto para distribuir endereços IP e outras configurações de rede para os dispositivos conectados.

## 7.2 Configurando o ISC DHCP Server

1. Primeiramente, especifique qual interface de rede será usada pelo servidor DHCP para fornecer endereços IP. Edite o arquivo `/etc/default/isc-dhcp-server`:

    ```bash
    nano /etc/default/isc-dhcp-server
    ```

2. Configure o arquivo com as seguintes linhas para definir a interface de rede usada pelo servidor DHCP:

    ```plaintext
    INTERFACESv4="eth0"
    INTERFACESv6=""
    ```

    **Nota:** Substitua `eth0` pela interface de rede apropriada do seu servidor. Você pode verificar as interfaces de rede disponíveis com o comando `ip a`.

3. Antes de editar o arquivo de configuração do DHCP, é uma boa prática fazer um backup do arquivo original:

    ```bash
    cd /etc/dhcp
    cp dhcpd.conf dhcpd.conf.backup
    ```

4. Edite o arquivo de configuração `/etc/dhcp/dhcpd.conf` para definir as opções de configuração do DHCP. Use o comando abaixo para abrir o arquivo:

    ```bash
    nano /etc/dhcp/dhcpd.conf
    ```

5. Adicione ou edite as seguintes configurações conforme necessário:

    ```plaintext
    default-lease-time 600;
    max-lease-time 7200;
    subnet 192.168.1.0 netmask 255.255.255.0 {
        range 192.168.1.100 192.168.1.200;
        option routers 192.168.1.1;
        option subnet-mask 255.255.255.0;
        option domain-name-servers 8.8.8.8, 8.8.4.4;
        option domain-name "example.com";
    }
    ```

    **Nota:** Ajuste os valores de acordo com as necessidades da sua rede.

6. Após definir a interface, reinicie o serviço do DHCP para aplicar as novas configurações:

    ```bash
    systemctl restart isc-dhcp-server
    ```

7. Verifique o status do servidor DHCP para garantir que ele está em execução e sem erros:

    ```bash
    systemctl status isc-dhcp-server
    ```

Seguindo esses passos, você terá o ISC DHCP Server instalado e configurado no seu servidor, pronto para distribuir endereços IP e outras configurações de rede para os dispositivos conectados.
<br>
![Captura de tela 2024-06-17 194741](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/b9160b4a-4bf0-49ec-9c77-c973d1d309d7)
<br>

## Explicação:

- `default-lease-time`: Tempo padrão, em segundos, para a concessão de um endereço IP.
- `max-lease-time`: Tempo máximo, em segundos, para a concessão de um endereço IP.
- `ddns-update-style`: Modo de atualização do DNS (neste caso, definido como "none").
- `authoritative`: Indica que este servidor DHCP é o principal na rede.
- `subnet`: Define a sub-rede e sua máscara de sub-rede correspondente.
- `range`: Intervalo de endereços IP que serão atribuídos.
- `option subnet-mask`: Máscara de sub-rede.
- `option routers`: Endereço IP do roteador (gateway).
- `option domain-name`: Nome do domínio.
- `option domain-name-servers`: Endereços dos servidores DNS.

## 7.3 Reiniciando o Serviço DHCP

Reinicie o serviço ISC DHCP Server para aplicar as mudanças:

```bash
systemctl restart isc-dhcp-server
```

Verifique o status do serviço para garantir que está funcionando corretamente:

```bash
systemctl status isc-dhcp-server
```

Ao seguir esses passos, você configurou com sucesso o ISC DHCP Server em seu servidor Ubuntu. Agora, esse servidor pode atribuir automaticamente endereços IP e outras configurações de rede aos dispositivos clientes na rede, facilitando a administração da rede.

# 8. Squid

O Squid é um software proxy amplamente usado, de código aberto, conhecido por melhorar o desempenho e a segurança das redes. Ele atua como um cache de proxy, armazenando conteúdos da web e outros serviços frequentemente acessados. Isso resulta em tempos de carregamento de páginas mais rápidos e menor uso da largura de banda da rede. Além do caching, o Squid fornece recursos avançados de controle de acesso, permitindo a filtragem de conteúdo e a aplicação de políticas de uso da internet.

## 8. Instalando e Configurando o Squid

### 8.1 Instalação

Primeiramente, acesse seu servidor com privilégios de superusuário. Em seguida, utilize o comando apt para instalar o Squid:

```bash
sudo su
apt install squid
```

### 8.2 Configurando o Squid

1. É uma boa prática fazer um backup do arquivo de configuração original antes de fazer alterações:

    ```bash
    cd /etc/squid
    cp squid.conf squid.conf.backup
    ```

2. Abra o arquivo de configuração do Squid com o nano:

    ```bash
    nano squid.conf
    ```

   Faça as seguintes alterações no arquivo:

    ```plaintext
    http_port 3128
    visible_hostname joana
    cache_mgr joana@joana.com
    error_directory /usr/share/squid/errors/Portuguese
    cache_dir ufs /var/spool/squid 1000 16 256
    cache_mem 

```plaintext
    maximum_object_size 512 MB
    cache_swap_low 70
    cache_swap_high 95
    acl blocked_websites dstdomain "/etc/squid/blocked.acl"
    http_access deny blocked_websites
    acl Safe_ports port 80
    acl Safe_ports port 21
    acl Safe_ports port 443
    acl CONNECT method CONNECT
    http_access deny !Safe_ports
    acl localnet src 172.16.0.0/24
    http_access allow localnet
    http_access deny all
    ```

### Explicação das Configurações:

- `http_port 3128`: Especifica a porta onde o Squid estará escutando as solicitações.
- `visible_hostname joana`: Define o nome visível do servidor Squid.
- `cache_mgr joana@joana.com`: Determina o email do administrador do cache.
- `error_directory /usr/share/squid/errors/Portuguese`: Especifica o diretório onde estão os arquivos de erros em português.
- `cache_dir ufs /var/spool/squid 1000 16 256`: Configura o diretório de cache e suas propriedades.
- `cache_mem 1024 MB`: Define a quantidade de memória alocada para armazenar objetos em cache.
- `maximum_object_size_in_memory 64 KB`: Define o tamanho máximo de um objeto armazenado na memória.
- `maximum_object_size 512 MB`: Especifica o tamanho máximo de um objeto armazenado no cache.
- `cache_swap_low 70` e `cache_swap_high 95`: Configuram os limites mínimo e máximo de uso do espaço de cache em disco.
- `acl blocked_websites dstdomain "/etc/squid/blocked.acl"`: Define uma ACL para domínios de sites bloqueados.
- `http_access deny blocked_websites`: Bloqueia o acesso aos sites definidos na ACL.
- `acl Safe_ports`: Define portas seguras para conexões HTTP, FTP e HTTPS.
- `acl CONNECT method CONNECT`: Especifica o método CONNECT para conexões seguras.
- `http_access deny !Safe_ports`: Bloqueia o acesso a portas que não são seguras.
- `acl localnet src 172.16.0.0/24`: Define uma ACL para a rede local.
- `http_access allow localnet`: Permite o acesso HTTP para a rede local.
- `http_access deny all`: Bloqueia todo o acesso HTTP que não esteja permitido explicitamente.

### 8.3 Reiniciando o Serviço Squid

Reinicie o serviço Squid para aplicar as mudanças:

```bash
systemctl restart squid
```

Verifique o status do serviço para garantir que está funcionando corretamente:

```bash
systemctl status squid
```

Ao seguir esses passos, você terá instalado e configurado o Squid no seu servidor Ubuntu com sucesso. O Squid agora estará pronto para gerenciar e filtrar o tráfego da rede, proporcionando uma navegação mais segura e eficiente.
