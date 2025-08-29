# Manual de Instalação do Apache NetBeans 27

## 📌 Introdução
O **Apache NetBeans 27** é um ambiente de desenvolvimento integrado (IDE) que oferece suporte a várias linguagens de programação, incluindo **Java, PHP, HTML5, JavaScript e C/C++**.  

Este manual apresenta o **passo a passo de instalação do Apache NetBeans 27 no Windows e no Linux**, incluindo links oficiais, telas exibidas e botões que devem ser clicados.

---

## 🖥️ 1. Instalação no Windows

### 🔹 Passo 1: Baixar o NetBeans
- Acesse o site oficial: [https://netbeans.apache.org/download/index.html](https://netbeans.apache.org/download/index.html)  
- Escolha a versão **Apache NetBeans 27 (binário)** para **Windows**.  
- Clique em **Download**.  

---

### 🔹 Passo 2: Verificar Pré-Requisitos
- O NetBeans requer o **Java Development Kit (JDK)** instalado.  
- Baixe a versão recomendada (**JDK 21 ou superior**) em:  
  👉 [https://www.oracle.com/java/technologies/javase-downloads.html](https://www.oracle.com/java/technologies/javase-downloads.html)  

Após instalar, confirme a versão com:  

```bash
java -version



🔹 Passo 3: Executar o Instalador

Localize o arquivo .exe baixado.

Clique duas vezes para iniciar o instalador.

Se o Windows exibir um alerta de segurança, clique em Run ou Executar.

🔹 Passo 4: Selecionar Componentes

Escolha os pacotes que deseja instalar (Java SE, PHP, HTML5, C/C++).

Clique em Next.

🔹 Passo 5: Escolher Diretório de Instalação

O padrão é:

C:\Program Files\NetBeans-27


Clique em Next para continuar.

🔹 Passo 6: Instalar

Clique em Install.

Aguarde a instalação ser concluída.

🔹 Passo 7: Finalizar Instalação

Clique em Finish.

O NetBeans pode ser iniciado pelo menu iniciar ou pelo atalho criado na área de trabalho.

🐧 2. Instalação no Linux (Ubuntu/Debian)
🔹 Passo 1: Baixar o NetBeans

Acesse: https://netbeans.apache.org/download/index.html

Baixe o pacote Linux (binário).

O arquivo virá no formato .zip.

🔹 Passo 2: Verificar Pré-Requisitos

Certifique-se de ter o JDK 21 ou superior instalado:

sudo apt update
sudo apt install openjdk-21-jdk


Verifique a versão:

java -version

🔹 Passo 3: Extrair o Arquivo

Navegue até a pasta de downloads e extraia:

cd ~/Downloads
unzip apache-netbeans-27-bin.zip -d ~/netbeans

🔹 Passo 4: Executar o NetBeans

Entre na pasta bin e rode o script:

cd ~/netbeans/netbeans/bin
./netbeans

🔹 Passo 5: Criar Atalho (Opcional)

Para facilitar, crie um atalho no Linux:

sudo nano /usr/share/applications/netbeans.desktop


Cole o seguinte conteúdo:

[Desktop Entry]
Name=Apache NetBeans 27
Exec=/home/SEU_USUARIO/netbeans/netbeans/bin/netbeans
Icon=/home/SEU_USUARIO/netbeans/netbeans/nb/netbeans.png
Type=Application
Categories=Development;IDE;


Salve (CTRL+O, Enter, CTRL+X) e o NetBeans aparecerá no menu de aplicativos.

🚀 3. Primeira Inicialização

Ao abrir o NetBeans pela primeira vez, selecione o JDK instalado.

A tela inicial exibirá Projetos Recentes e atalhos para criar novos projetos.