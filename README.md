# ⚙️ Pré-processador da Linguagem C (Simulador Web)

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

> **Contexto Acadêmico:** Trabalho 01 desenvolvido para a disciplina de Paradigmas de Programação.  
> **Professor:** Bazilio  

Este projeto é um simulador de um **pré-processador da linguagem C**, desenvolvido inteiramente com tecnologias web front-end (HTML, CSS e JavaScript). A aplicação oferece uma interface amigável com um editor em abas, permitindo que o usuário escreva códigos, processe as diretivas e simule a execução do resultado final em um terminal virtual.

---

## ✨ Funcionalidades

O simulador realiza as principais etapas da fase de pré-processamento de um compilador C:

- [x] **Gestão de Múltiplos Arquivos:** Editor com suporte a abas para criar arquivos `.c` e `.h`.
- [x] **Expansão de Includes:** Inclusão do conteúdo de arquivos locais referenciados via `#include "arquivo.h"`.
- [x] **Separação de Includes de Sistema:** Tratamento diferenciado para bibliotecas padrão (ex: `<stdio.h>`).
- [x] **Expansão de Macros:** Substituição de constantes definidas com `#define`.
- [x] **Remoção de Comentários:** Limpeza de comentários de linha (`//`) e de bloco (`/* */`).
- [x] **Minificação:** Remoção de espaços em branco e quebras de linha desnecessárias, gerando um código limpo (linha única).
- [x] **Simulador de Execução:** Um terminal virtual que interpreta as saídas de comandos `printf`.

---

## 🔍 Exemplo de Funcionamento

**Entrada (`main.c`):**
```c
#include <stdio.h>
#include "meu_header.h"
#define PI 3.14

// Função principal
int main() {
    printf("O valor de PI eh: %f", PI);
    return 0;
}
```
**Saída Pré-processada (Minificada):**
```c
#include <stdio.h> int main(){printf("O valor de PI eh: %f", 3.14);return 0;}
```
## 🚀 Como Usar (Localmente)
Como o projeto é Client-Side puro, não é necessária nenhuma instalação de servidor ou dependência complexa.

1. Clone o repositório ou baixe o arquivo .zip:
   ```Bash
   git clone [https://github.com/YasminCaetanoCC/Trabalho_01_Pre_processador_de_C.git](https://github.com/YasminCaetanoCC/Trabalho_01_Pre_processador_de_C.git)
   ```
2. Abra o simulador: Dê um duplo clique no arquivo index.html para abri-no no seu navegador de preferência.

3. Escreva seu código: Utilize a aba principal (main.c) para programar.

4. Adicione cabeçalhos: Clique no botão + para criar novas abas (ex: meu_header.h) e referencie-os usando #include "meu_header.h".

5. Pré-processe: Clique no botão de "Play" (▶) no centro da tela. O código limpo aparecerá na caixa à direita.

6. Simule a Execução: Clique no link Deseja executar?... abaixo da caixa de saída para abrir o terminal virtual.

---
## ⚠️ Limitações da Execução
A tela de "Execução" (executar.html) não é um compilador C real, mas sim uma simulação visual voltada para fins didáticos.

- Ela não processa lógicas de programação complexas (loops, condicionais).

- Ela não possui alocação real de variáveis na memória ou formatação estrita (%d, %s).

- Seu foco é simular a saída no console baseada em instruções simples como o printf.

---

## 📁 Estrutura do Projeto
```
📦 Trabalho_01_Pre_processador_de_C
 ┣ 📜 index.html       # Página principal (editor de entrada e saída)
 ┣ 📜 style.css        # Estilização da página principal
 ┣ 📜 script.js        # Lógica central (abas, expansões, minificação e limpeza)
 ┣ 📜 executar.html    # Página do terminal virtual
 ┣ 📜 executar.css     # Estilização do terminal
 ┗ 📜 executar.js      # Lógica de simulação de impressão (printf) no terminal
```
## 👥 Grupo / Autores
- Carolina Teixeira
- Leticia Urbano
- Yasmin Caetano
