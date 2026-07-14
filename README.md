# Copa do Mundo Tech - Álbum de Figurinhas (Alura)

Este projeto é um **Álbum de Figurinhas Virtual e Interativo** desenvolvido durante a **Imersão Inteligência Artificial da Alura (Edição 2026 / Julho)**. Ele funciona como uma homenagem interativa aos grandes nomes do desenvolvimento de software e da inteligência artificial, reunindo personalidades nacionais e internacionais organizadas em categorias tecnológicas.

---

## 🎯 Objetivo do Projeto

O objetivo principal deste projeto é criar uma experiência visual e interativa premium de colecionador. O usuário pode folhear o álbum de forma realista, ver as figurinhas dos maiores nomes da tecnologia e interagir com o álbum tanto de forma visual (efeitos de flip 3D) quanto auditiva (efeitos sonoros dinâmicos de virada de folha).

Além disso, o frontend foi preparado para se integrar com uma API de backend, permitindo carregar de forma dinâmica as imagens e os dados das figurinhas a partir de um servidor externo (como uma API em FastAPI), exemplificando um cenário real de aplicação web integrada.

---

## 🛠️ Tecnologias Utilizadas

O projeto adota uma arquitetura limpa e moderna utilizando tecnologias nativas da web (Vanilla Tech Stack):

*   **HTML5:** Estruturação semântica das páginas do álbum (capa, páginas internas, contracapa e slots das figurinhas).
*   **CSS3:** Estilização responsiva com design futurista/neon, variáveis CSS (`:root`), efeitos de gradiente radial, sombras dinâmicas de lombada e interações baseadas em cursores reais (`grab` e `grabbing`).
*   **JavaScript (Vanilla ES6):** Lógica da aplicação, tratamento de eventos complexos de arraste e teclado, e integração com a API.
*   **[St.PageFlip](https://github.com/Nodonisko/StPageFlip):** Biblioteca utilizada via CDN para simular a animação realista em 3D de virar as páginas do livro/álbum.
*   **Web Audio API:** Sintetizador de efeitos sonoros nativo do navegador para gerar som de papel virando em tempo de execução, eliminando a necessidade de baixar arquivos de áudio externos.

---

## 📂 Arquivos do Projeto e suas Funcionalidades

Todos os arquivos de desenvolvimento da aplicação estão localizados na pasta [i-arq-ia-alura-album-main](file:///c:/dev/imersaoIA/i-arq-ia-alura-album-main):

### 1. [`index.html`](file:///c:/dev/imersaoIA/i-arq-ia-alura-album-main/index.html)
É a estrutura principal do projeto. Define toda a marcação semântica e os elementos visuais do álbum:
*   **Estrutura do Álbum (`.flip-book`):** Contém a capa, contracapa e as 6 páginas dedicadas a categorias de figurinhas:
    *   **Pág. 1 - Inteligência Artificial:** Pioneiros como Alan Turing, John McCarthy, Sam Altman, Geoffrey Hinton e Yann LeCun.
    *   **Pág. 2 - Python:** Arquitetos como Guido van Rossum, Tim Peters, Raymond Hettinger, Travis Oliphant e Wes McKinney.
    *   **Pág. 3 - Banco de Dados:** Criadores como Edgar F. Codd, Larry Ellison, Michael Widenius, Salvatore Sanfilippo e Eliot Horowitz.
    *   **Pág. 4 - Sistemas Operacionais:** Ícones como Linus Torvalds, Dennis Ritchie, Richard Stallman, Bill Gates e Steve Jobs.
    *   **Pág. 5 & 6 - Brasil (Vol. 1 & 2):** Celebridades e educadores tech brasileiros, como Paulo Silveira, Guilherme Silveira, Gustavo Guanabara, Maurício Aniche, Andre David, Guilherme Lima, Gi Space Coding, Vinicius Neves, Rafaela Ballerini e um slot especial interativo ("Você") para o usuário.
*   **Interface de Controle:** Inclui botões flutuantes para silenciar/ativar o som (`#sound-toggle`) e setas de navegação lateral (`#btn-prev` e `#btn-next`).
*   **Scripts:** Carrega a biblioteca de animação via CDN e a lógica customizada (`app.js`).

### 2. [`style.css`](file:///c:/dev/imersaoIA/i-arq-ia-alura-album-main/style.css)
Arquivo de estilo responsável pela identidade visual e efeitos visuais premium da aplicação:
*   **Paleta de Cores Moderna:** Utiliza variáveis CSS (`--color-blue-universe`, `--color-deep-blue`, `--color-tech-blue`, etc.) criando um tema espacial e futurista (azul neon e preto fosco).
*   **Sombras e Lombadas:** Adiciona gradientes lineares nas bordas internas das páginas pares e ímpares para simular a dobra realista de um livro físico no centro.
*   **Efeitos de Hover e Cursores:** Estiliza os botões de controle com efeitos glow (sombra neon) e altera o cursor do mouse para `grab` (mão aberta) e `grabbing` (mão fechada ao arrastar) a fim de enriquecer o feedback visual.
*   **Slots de Figurinhas (`.sticker-slot`):** Formata as molduras das figurinhas com estilo minimalista, bordas pontilhadas e efeitos especiais holográficos para figurinhas raras (como as marcadas com `.special-slot`).

### 3. [`app.js`](file:///c:/dev/imersaoIA/i-arq-ia-alura-album-main/app.js)
Contém toda a lógica e inteligência da aplicação frontend, dividido em três frentes:
*   **Integração com API (`preencherFigurinhas`):** Faz uma requisição `GET` assíncrona para o endpoint `/figurinhas` na API local (`http://localhost:8000`), converte o payload JSON em figurinhas e injeta as tags `<img>` dinamicamente nos slots correspondentes baseado no número ID do slot (ex: `#01` -> ID 1).
*   **Controles de Página do Livro:** Configura o objeto `St.PageFlip`, ajusta dimensões, velocidade de transição e desativa os cliques acidentais na borda. Implementa a lógica matemática que calcula os deltas de arraste do mouse/toque (`mousedown`/`touchstart`) para iniciar o flip de forma limpa apenas se o movimento for superior a 10 pixels.
*   **Efeito Sonoro Dinâmico (`playPaperTurnSound`):** Gera um som de papel folheando sintetizado por meio da **Web Audio API**. Cria ondas de ruído branco (White Noise), aplica um envelope de ganho dinâmico (rampa rápida de subida e decaimento suave) e filtros passabanda e passabaixa dinâmicos para simular o atrito e deslocamento de ar do papel em movimento.

---

## ⚡ Como Funciona a Integração com o Backend

O arquivo `app.js` tenta buscar as imagens das figurinhas dinamicamente de uma API Python rodando localmente (FastAPI + Uvicorn).

1.  O script faz a chamada para `GET http://localhost:8000/figurinhas`.
2.  A API retorna um array JSON no seguinte formato:
    ```json
    [
      {
        "id": 1,
        "nome": "Alan Turing",
        "imagem_url": "/imgs/01-alan-turing.jpg"
      },
      ...
    ]
    ```
3.  O frontend localiza o elemento `.sticker-slot` com o texto `#01`, cria uma tag `<img>` apontando para `http://localhost:8000/imgs/01-alan-turing.jpg`, e adiciona a classe `.slot-preenchido` para animar a entrada da figurinha no álbum.
4.  Se a API não estiver ativa, o álbum exibe os slots vazios normalmente (estilo cinza/pontilhado) e exibe um aviso amigável no console do desenvolvedor.

---

## 🚀 Como Executar o Projeto

Para abrir e interagir com o álbum na sua máquina local:

1.  **Apenas Frontend (Sem Figurinhas dinâmicas do Backend):**
    *   Navegue até a pasta do projeto e abra o arquivo `index.html` diretamente em seu navegador (ou utilizando uma extensão como o *Live Server* do VS Code).
    *   Você conseguirá folhear o álbum, interagir com os botões de navegação, teclado (Setas Esquerda/Direita) e escutar os efeitos sonoros de papel.

2.  **Frontend + Backend (Com Carregamento de Figurinhas):**
    *   Certifique-se de que o servidor backend está sendo executado na porta `8000`.
    *   Navegue até a pasta do backend e inicie-o:
        ```bash
        cd backend/dia-3
        uvicorn main:app --reload
        ```
    *   Ao recarregar o `index.html`, o álbum fará o fetch automático e exibirá as fotos de todos os integrantes de cada página.
