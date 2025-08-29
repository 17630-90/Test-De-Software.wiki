# Manual de Instalação do XAMPP

## Introdução
O **XAMPP** é um pacote que reúne Apache, MySQL (MariaDB), PHP e Perl em uma única instalação simples, ideal para desenvolvedores que desejam configurar rapidamente um ambiente de desenvolvimento local.  

Este manual apresenta o **passo a passo da instalação do XAMPP no Windows e no Linux**, incluindo links oficiais, telas exibidas e os botões que devem ser clicados.

---

## 1. Instalação no Windows

### Passo 1: Baixar o XAMPP
- Acesse o site oficial: [https://www.apachefriends.org/pt_br/index.html](https://www.apachefriends.org/pt_br/index.html)  
- Clique no botão **Download** para a versão desejada (por exemplo, PHP 8.x.x).  

📷 *Tela exibida*: Página do Apache Friends com botões de download para Windows, Linux e OS X.  

---

### Passo 2: Executar o Instalador
- Após o download, localize o arquivo `.exe` no diretório de downloads.  
- Clique duas vezes para executar.  
- Pode aparecer um aviso do Windows (Controle de Conta de Usuário - UAC). Clique em **Sim** para permitir.  

📷 *Tela exibida*: Janela de boas-vindas do instalador XAMPP.  
- Clique em **Next** para continuar.  

---

### Passo 3: Selecionar Componentes
- Marque os componentes que deseja instalar (por padrão todos já vêm selecionados: Apache, MySQL, PHP, phpMyAdmin, etc.).  
- Clique em **Next**.  

📷 *Tela exibida*: Lista de componentes com caixas de seleção.  

---

### Passo 4: Escolher Diretório de Instalação
- O diretório padrão é `C:\xampp`.  
- Clique em **Next** para manter ou escolha outro diretório.  

📷 *Tela exibida*: Campo para selecionar a pasta de instalação.  

---

### Passo 5: Processo de Instalação
- Clique em **Next** e depois em **Install**.  
- Aguarde a barra de progresso completar a instalação.  

📷 *Tela exibida*: Barra de progresso da instalação.  

---

### Passo 6: Finalizar Instalação
- Marque a opção **Do you want to start the Control Panel now?** para abrir o painel do XAMPP imediatamente.  
- Clique em **Finish**.  

📷 *Tela exibida*: Janela final com botão **Finish**.  

---

### Passo 7: Iniciar os Serviços
- O **XAMPP Control Panel** será aberto.  
- Clique em **Start** para o **Apache** e o **MySQL**.  
- Se o status mudar para verde, os serviços estão ativos.  

📷 *Tela exibida*: Painel com botões **Start**, **Stop**, **Config** e **Admin**.  

---

## 2. Instalação no Linux (Ubuntu/Debian)

### Passo 1: Baixar o XAMPP
- Acesse o site oficial: [https://www.apachefriends.org/pt_br/index.html](https://www.apachefriends.org/pt_br/index.html)  
- Clique em **Linux** para baixar o arquivo `.run`.  

📷 *Tela exibida*: Página de download do Apache Friends.  

---

### Passo 2: Tornar o Arquivo Executável
Abra o terminal e navegue até a pasta de downloads:  

```bash
cd ~/Downloads
chmod +x xampp-linux-x64-8.x.x-0-installer.run
