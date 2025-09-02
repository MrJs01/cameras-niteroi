# Monitor de Câmeras — Niterói

Este repositório contém um código organizado em **HTML, CSS e JavaScript** para visualização das câmeras públicas da cidade de **Niterói/RJ**.  
O objetivo é apenas **disponibilizar de forma estruturada** algo que já está **público na internet**, facilitando a navegação e o monitoramento.

---

## ⚠️ Aviso Importante
- Todo o conteúdo de vídeo exibido neste projeto **já é público** e está disponível através do portal oficial da Prefeitura de Niterói.  
- Este repositório **não coleta, armazena ou modifica** as transmissões originais.  
- O uso deste código é de **inteira responsabilidade de quem utilizar**.  
- Não há nenhuma garantia de funcionamento contínuo, já que as fontes de vídeo podem ser alteradas ou removidas pelo servidor original.

---

## 🚀 Funcionalidades
- Exibição em grade (grid) de até **40 câmeras simultâneas**.  
- Controles globais e individuais para:
  - ▶️ Reproduzir / ⏸️ Pausar  
  - 🔇 Silenciar / 🔊 Ativar som  
  - ⛶ Tela cheia  
  - 🔁 Recarregar vídeo  
- **Autoplay + Loop** (ativável por checkbox).  
- **Anotações locais** para cada câmera (armazenadas no `localStorage`).  
- Carregamento otimizado com **IntersectionObserver** (vídeos só carregam quando entram na tela).  

---

## 📂 Estrutura
O projeto consiste em um único arquivo:

- `index.html` → Contém todo o código (HTML, CSS e JavaScript integrados).

Basta abrir o arquivo no navegador para utilizar.

---

## 🛠️ Como usar
1. Clone ou baixe este repositório.  
2. Abra o arquivo `index.html` no navegador.  
3. Interaja com os vídeos e anotações conforme desejar.  

---

## 📜 Licença
Este projeto não possui licença formal, pois apenas organiza conteúdo público já disponível.  
O código pode ser utilizado, modificado e distribuído, mas sempre lembrando que **o uso é de responsabilidade do usuário**.

---
