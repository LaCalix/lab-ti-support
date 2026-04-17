<img width="275" height="183" alt="VirtualBox" src="https://github.com/user-attachments/assets/3613251d-91df-4fbc-bc18-6e325e97fbe9" />

# 🖥️ Laboratório de Virtualização com VirtualBox

Documentação técnica completa para criação e configuração de uma máquina virtual utilizando o Oracle VM VirtualBox. Este guia foi desenvolvido com foco em ambientes de estudo, testes e simulações, sendo ideal para profissionais e estudantes de TI.

---

## 📑 Sumário

- [1. Visão Geral](#1-visão-geral)
- [2. Pré-requisitos](#2-pré-requisitos)
- [3. Instalação do VirtualBox](#3-instalação-do-virtualbox)
- [4. Criação da Máquina Virtual](#4-criação-da-máquina-virtual)
- [5. Configuração da Máquina Virtual](#5-configuração-da-máquina-virtual)
- [6. Montagem da ISO](#6-montagem-da-iso)
- [7. Instalação do Sistema Operacional](#7-instalação-do-sistema-operacional)
- [8. Validação do Ambiente](#8-validação-do-ambiente)
- [9. Troubleshooting (Problemas Comuns)](#9-troubleshooting-problemas-comuns)
- [10. Boas Práticas](#10-boas-práticas)

---

## 1. 📌 Visão Geral

Este laboratório tem como objetivo demonstrar o processo completo de virtualização utilizando o VirtualBox, desde a instalação da ferramenta até a validação de uma máquina virtual funcional.

A virtualização permite executar múltiplos sistemas operacionais em um único computador físico, sendo amplamente utilizada em ambientes de testes, segurança da informação e infraestrutura.

---

## 2. ⚙️ Pré-requisitos

Antes de iniciar, certifique-se de possuir:

### Hardware
- Processador com suporte à virtualização (Intel VT-x ou AMD-V)
- Mínimo de 8 GB de RAM (recomendado)
- Pelo menos 50 GB de espaço livre em disco

### Software
- Sistema operacional host (Windows, Linux ou macOS)
- Arquivo ISO do sistema operacional desejado:
  - Windows 10/11 **ou**
  - Distribuição Linux (Ubuntu, Debian, etc.)

### Observação importante
> ⚠️ A virtualização deve estar habilitada na BIOS/UEFI do seu computador.

---

## 3. 💿 Instalação do VirtualBox

### Passo a passo:

1. Acesse o site oficial:
   - https://www.virtualbox.org

2. Faça o download da versão compatível com seu sistema operacional.

3. Execute o instalador.

4. Siga as etapas padrão:
   - Next → Next → Install → Finish

5. Instale também o **Extension Pack** correspondente à versão baixada:
   - Vá em **File > Preferences > Extensions**
   - Clique em **Add (+)** e selecione o arquivo

---

## 4. 🖥️ Criação da Máquina Virtual

1. Abra o VirtualBox
2. Clique em **"New" (Nova)**

### Configure os seguintes parâmetros:

- **Name (Nome):** Ex: `Lab-Windows` ou `Lab-Linux`
- **Type (Tipo):**
  - Microsoft Windows ou Linux
- **Version (Versão):**
  - Windows 10/11 ou Ubuntu (64-bit)

Clique em **Next**

---

## 5. 🔧 Configuração da Máquina Virtual

### 🧠 Memória RAM

- Mínimo: 2048 MB (2 GB)
- Recomendado: 4096 MB (4 GB) ou mais

> 💡 Dica: Não ultrapasse 50% da RAM total do seu computador.

---

### ⚙️ Processador (CPU)

Após criar a VM:

1. Selecione a VM → Clique em **Settings**
2. Vá em **System > Processor**

- Configure:
  - 2 CPUs (mínimo)
  - 4 CPUs (recomendado, se disponível)

---

### 💾 Disco Rígido

Durante a criação:

1. Selecione:
   - **Create a virtual hard disk now**

2. Tipo:
   - VDI (VirtualBox Disk Image)

3. Alocação:
   - **Dynamically allocated**

4. Tamanho:
   - Mínimo: 30 GB
   - Recomendado: 50 GB+

---

## 6. 📀 Montagem da ISO

1. Selecione a VM → Clique em **Settings**
2. Vá em **Storage**

3. Em "Controller IDE":
   - Clique em **Empty**
   - Clique no ícone de disco → **Choose a disk file**

4. Selecione o arquivo ISO do sistema operacional

---

## 7. 🚀 Instalação do Sistema Operacional

1. Selecione a VM
2. Clique em **Start**

A máquina virtual será iniciada a partir da ISO.

---

### 🪟 Para Windows:

1. Escolha idioma e formato
2. Clique em **Install Now**
3. Insira a chave (ou ignore)
4. Selecione versão
5. Escolha:
   - **Custom: Install Windows only**
6. Selecione o disco virtual
7. Aguarde a instalação

---

### 🐧 Para Linux (Ubuntu):

1. Selecione **Install Ubuntu**
2. Configure idioma e teclado
3. Escolha:
   - **Normal Installation**
4. Selecione:
   - **Erase disk and install Ubuntu**
5. Configure usuário e senha
6. Aguarde a instalação

---

## 8. ✅ Validação do Ambiente

Após a instalação:

### Verifique:

- Sistema inicia corretamente
- Interface gráfica funcional
- Acesso à internet (NAT ou Bridge)

---

### Instalar Guest Additions

1. Com a VM ligada:
   - Menu → **Devices > Insert Guest Additions CD Image**

2. Execute o instalador dentro da VM

3. Reinicie a máquina

> 💡 Benefícios:
- Melhor resolução de tela
- Integração de mouse
- Melhor desempenho

---

## 9. 🛠️ Troubleshooting (Problemas Comuns)

### ❌ Erro: VT-x/AMD-V não disponível

**Solução:**
- Ativar virtualização na BIOS/UEFI
- Desativar Hyper-V (no Windows)

---

### ❌ Tela preta ao iniciar VM

**Solução:**
- Alterar controlador gráfico:
  - Settings → Display → Graphics Controller → VMSVGA

---

### ❌ VM muito lenta

**Solução:**
- Aumentar RAM e CPU
- Fechar programas no host
- Usar SSD (se possível)

---

### ❌ ISO não inicia

**Solução:**
- Verificar se a ISO está corretamente montada
- Testar outro arquivo ISO

---

### ❌ Sem internet na VM

**Solução:**
- Settings → Network:
  - Modo NAT (padrão)
  - Ou Bridge Adapter

---

## 10. 📚 Boas Práticas

- ✔️ Criar snapshots antes de alterações importantes
- ✔️ Nomear VMs de forma padronizada
- ✔️ Manter ISOs organizadas
- ✔️ Atualizar sistema operacional da VM
- ✔️ Monitorar uso de recursos

---

## 🎯 Conclusão

Este laboratório fornece uma base sólida para ambientes virtualizados, sendo essencial para:

- Estudos em infraestrutura
- Testes de sistemas
- Prática em segurança da informação
- Simulação de redes e servidores

---

## 👨‍💻 Autor

Projeto desenvolvido para fins de estudo e portfólio na área de Tecnologia da Informação.

**Luiz Augusto Calixto Freitas**

Estudante de Análise e Desenvolvimento de Sistemas, com foco em Infraestrutura e Segurança da Informação.

Projeto desenvolvido para fins de estudo, prática em virtualização e composição de portfólio técnico.

---
