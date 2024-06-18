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

sudo su     
apt install apache2 apache2-doc
## 3.2 Habilitando UTF-8 no Apache
Para assegurar que o Apache entregue páginas com a codificação UTF-8 por padrão, você deve editar o arquivo de configuração de charset.

cd /etc/apache2     
nano conf-available/charset.conf

Adicione ou descomente “AddDefaultCharset UTF-8”: <br>

![Captura de tela 2024-06-17 161131](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/447c6c31-f4f3-4cc6-bc8a-c2a8a16c1682) <br>

## 3.3 Adicionando um novo site
Copie a configuração padrão do site para criar uma nova configuração para app.joana.com.

cp sites-available/000-default.conf sites-available/app.joana.com.conf

Modifique o novo arquivo de configuração do site.
nano sites-available/app.joana.com.conf

Modifique o conteúdo do arquivo para ajustar à configuração do seu novo site:

![Captura de tela 2024-06-17 161833](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/948bcf00-78ba-4e25-80ae-dd29189e62d6)

## 3.4 Ativar o Novo Site e Desativar o Site Padrão
Ative o novo site e desative o site padrão.

a2ensite app.joana.com.conf     
a2dissite 000-default.conf

## 3.5 Criar Diretório e Arquivo HTML do Site
Crie o diretório principal para os documentos do seu novo site e adicione um arquivo index.html.

 mkdir /var/www/app.joana.com     
 nano /var/www/app.joana.com/index.html

Adicione algum conteúdo HTML básico ao arquivo index.html. <br>

![Captura de tela 2024-06-17 163011](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/a149f263-9860-459f-8990-60efed215d53)

<br>


## 3.6 Reiniciando o Serviço Apache
Depois de aplicar todas as configurações, é necessário reiniciar o Apache para que as alterações sejam aplicadas e tenham efeito com o comando:

 systemctl restart apache2
Verifique se o Apache está funcionando corretamente.

 systemctl status apache2

## 3.7 Testando o Servidor Web
Por fim, vamos testar o servidor web acessando o endereço 127.0.0.1, basta digitar o comando abaixo:

 links 127.0.0.1
a saída será o site que adicionamos:

<br>
![Captura de tela 2024-06-17 163011](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/7357a0d3-a0e9-4d91-bd6c-03804e921911)<br>


<br>
![Captura de tela 2024-06-17 163340](https://github.com/joanacristinacs/Ubuntu-Server/assets/114433945/6b9a6d77-4ed2-4b9d-b5df-0ea604ba865e) <br>


