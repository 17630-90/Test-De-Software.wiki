# Manual de Instalação do JDK 24 (Java Development Kit)

## 📌 Introdução
O **JDK (Java Development Kit)** é o kit de desenvolvimento oficial da linguagem **Java**.  
A versão **24** é a mais recente (lançamento previsto para setembro de 2025) e é necessária para rodar ferramentas como o **Apache NetBeans**, **Eclipse**, **IntelliJ IDEA** e outras aplicações Java.  

Este manual mostra como instalar o **JDK 24 no Windows e no Linux**, configurar variáveis de ambiente e verificar a instalação.

---

## 🖥️ 1. Instalação no Windows

### 🔹 Passo 1: Baixar o JDK
- Acesse o site oficial da Oracle:  
👉 [https://www.oracle.com/java/technologies/javase-downloads.html](https://www.oracle.com/java/technologies/javase-downloads.html)  
- Clique em **Download JDK 24**.  
- Escolha a versão **Windows x64 Installer (.msi ou .exe)**.  

---

### 🔹 Passo 2: Executar o Instalador
- Localize o arquivo baixado (ex.: `jdk-24_windows-x64_bin.exe`).  
- Clique duas vezes para executar.  
- A janela de instalação será exibida. Clique em **Next**.  

---

### 🔹 Passo 3: Escolher Diretório de Instalação
- O caminho padrão é:  

C:\Program Files\Java\jdk-24


- Clique em **Next** e aguarde a instalação.  

---

### 🔹 Passo 4: Configurar Variáveis de Ambiente
1. Abra o menu iniciar, digite **variáveis de ambiente** e clique em **Editar variáveis de ambiente do sistema**.  
2. Clique em **Variáveis de Ambiente**.  
3. Em **Variáveis do Sistema**, encontre a variável `Path` e clique em **Editar**.  
4. Adicione o seguinte caminho:  



C:\Program Files\Java\jdk-24\bin


5. Clique em **OK** para salvar.  

---

### 🔹 Passo 5: Verificar Instalação
Abra o **Prompt de Comando (cmd)** e digite:  

```bash
java -version


Se aparecer algo como:

java version "24"
Java(TM) SE Runtime Environment (build 24+...)
Java HotSpot(TM) 64-Bit Server VM (build 24+...)


✅ O JDK 24 está instalado com sucesso!

🐧 2. Instalação no Linux (Ubuntu/Debian)
🔹 Passo 1: Atualizar Pacotes

Abra o terminal e execute:

sudo apt update && sudo apt upgrade -y

🔹 Passo 2: Instalar o JDK 24

Assim que a versão 24 for disponibilizada nos repositórios, instale com:

sudo apt install openjdk-24-jdk -y


Se não estiver nos repositórios ainda, baixe do site oficial:
👉 [https://www.oracle.com/java/technologies/javase-downloads.html](https://www.oracle.com/java/technologies/javase-downloads.html?utm_source=chatgpt.com)

Baixe o arquivo .tar.gz e extraia:

cd ~/Downloads
tar -xvzf jdk-24_linux-x64_bin.tar.gz
sudo mv jdk-24 /usr/lib/jvm/

🔹 Passo 3: Configurar Variáveis de Ambiente

Edite o arquivo bashrc:

nano ~/.bashrc


Adicione no final:

export JAVA_HOME=/usr/lib/jvm/jdk-24
export PATH=$PATH:$JAVA_HOME/bin


Salve e aplique as mudanças:

source ~/.bashrc

🔹 Passo 4: Verificar Instalação

No terminal, digite:

java -version


Se aparecer algo como:

openjdk version "24"
OpenJDK Runtime Environment (build 24+...)
OpenJDK 64-Bit Server VM (build 24+...)


✅ O JDK 24 está pronto para uso!

