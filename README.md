# 🧮 SVP EDU v2.0 — Calculadora de Equações Web

Uma calculadora educacional moderna, responsiva e interativa desenvolvida em HTML, CSS e JavaScript puro (Vanilla). Focada em auxiliar estudantes a compreenderem equações do 1º e 2º grau através de resoluções passo a passo, explicações teóricas integradas e exportação de resultados para estudo offline.
     
 • 📖 Documentação • 🧮 1º Grau • 📐 2º Grau • 📚 Teoria

---

## 🌟 Visão Geral

O SVP EDU v2.0 evoluiu para uma aplicação web (Single Page Application). Sem necessidade de instalações complexas, a ferramenta resolve equações matemáticas detalhando cada etapa geométrica e algébrica. O novo design "Dark Mode" conta com animações fluidas, validação de dados em tempo real e foco total na experiência didática do aluno.

## ✨ Destaques Principais

* **Acesso Universal:** Roda nativamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).
* **Live Preview:** A equação é montada visualmente na tela conforme o usuário digita os coeficientes.
* **Resolução Animada:** O passo a passo surge com animações suaves (`fadeUp`, `stepIn`), facilitando o acompanhamento lógico.
* **Painel Teórico Expansível:** Conceitos matemáticos, casos de uso e exemplos resolvidos em um menu acordeão elegante.
* **Identidade Visual Premium:** Uso de fontes acadêmicas (`Playfair Display`, `JetBrains Mono`) e paleta de cores focada em redução de fadiga visual.
* **Exportação Inteligente:** Salva todo o progresso e explicações em um arquivo `.txt` usando a API nativa de Blob do JavaScript.
* **Sistema de Tags Dinâmicas:** Classificação visual imediata do discriminante (Delta) com cores intuitivas (Verde/Amarelo/Vermelho).

---

## 🧮 Equações de 1º Grau

### Forma Geral
$ax + b = 0$

Onde:
* **a** = coeficiente angular (condição obrigatória: a ≠ 0)
* **b** = termo independente
* **x** = incógnita (raiz geométrica onde a reta cruza o eixo X)

### Resolução Passo a Passo
1. Equação original: $ax + b = 0$
2. Isolar x passando b para o lado direito: $ax = -b$
3. Dividir ambos os lados por a: $x = \frac{-b}{a}$
4. Resultado final calculado.

---

## 📐 Equações de 2º Grau

### Forma Geral
$ax^2 + bx + c = 0$

Onde:
* **a** = coeficiente de x² (condição obrigatória: a ≠ 0)
* **b** = coeficiente de x
* **c** = termo independente

### Fórmula de Bhaskara e Discriminante
Primeiro, calcula-se o Discriminante (Δ):
$\Delta = b^2 - 4ac$

Com base no Δ, calcula-se as raízes:
$x = \frac{-b \pm \sqrt{\Delta}}{2a}$

### Análise Automática do Discriminante
* **Δ > 0:** (Verde) A parábola cruza o eixo X duas vezes. Duas raízes reais e distintas.
* **Δ = 0:** (Amarelo) A parábola apenas toca o eixo X. Uma raiz real dupla.
* **Δ < 0:** (Vermelho) A parábola não toca o eixo X. Nenhuma raiz real. O sistema interrompe a conta preventivamente.

---

## 🛠️ Tecnologias Utilizadas

| Componente | Tecnologia | Propósito |
| :--- | :--- | :--- |
| **Estrutura** | HTML5 | Semântica e estrutura de blocos da Single Page Application |
| **Estilização** | CSS3 (Variáveis/Keyframes) | Design Dark Mode, responsividade, tipografia e animações fluidas |
| **Lógica** | JavaScript (ES6+) | Cálculos matemáticos, manipulação do DOM e eventos |
| **Matemática** | Math Object (JS Nativo) | Cálculos de raiz quadrada (`Math.sqrt`) e potências (`Math.pow`) |
| **I/O e Exportação** | Blob API / URL API | Geração de arquivos `.txt` diretamente no lado do cliente |

---

## 🏗️ Arquitetura e Estrutura

### Fluxo de Funcionamento (Client-Side)

1. Usuário digita nos inputs `<input type="number">`.
2. Função `oninput` dispara `prevEq()` atualizando a formatação visual ($ax^2+bx+c=0$) em tempo real.
3. Clique em **Calcular** engatilha validações de campos vazios e verificação de zeros (se $a=0$).
4. Cálculo matemático executado em memória.
5. Injeção de componentes HTML (`innerHTML`) via template strings construindo a `<div class="step">` com animações.
6. Clique em **Guardar Estudo** converte as variáveis de resultado para Blob e invoca download via tag `<a>` fantasma.

---

## 📋 Instalação e Execução

### Diferencial desta Versão
A versão 2.0 não requer Python, `pip`, ou criação de ambientes virtuais. É uma aplicação puramente Client-Side.

### Passos

1. Clone o repositório:
`git clone https://github.com/luisguigui/calculadora-de-equa-do-2-grau-e-1-grau.git`
2. Navegue até a pasta do projeto.
3. Dê um duplo clique no arquivo `index.html`.
4. O projeto abrirá instantaneamente no seu navegador padrão.

---

## 🐛 Troubleshooting

* **Problema:** "O arquivo .txt não faz download ao clicar em Guardar Estudo."
  * **Causa:** O navegador pode estar bloqueando downloads automáticos.
  * **Solução:** Verifique a barra de endereços (ícone de pop-up) e permita downloads para o arquivo local.
* **Problema:** "A interface quebrou no celular."
  * **Causa:** O painel lateral (Sidebar) tem posicionamento fixo (`fixed`).
  * **Solução:** A versão atual é otimizada para Desktop/Tablets horizontais. Acesse por um monitor para a melhor experiência.
* **Problema:** "O número aparece com muitos zeros infinitos (ex: 3.33333333)."
  * **Solução:** O sistema já trata isso usando a função `n(v)` que limita e arredonda dinamicamente casas decimais muito longas, garantindo limpeza visual.

---

## ✒️ Autor

**Luis Guilherme Gomes Bernardes**
*Graduando em Análise e Desenvolvimento de Sistemas (ADS)*

🐙 GitHub: [@luisguigui](https://github.com/luisguigui)
💼 Foco Profissional: Desenvolvimento Web, Engenharia de Software e Tecnologias Emergentes.

---

## 📄 Licença

Este projeto está sob a licença MIT. Use livremente para fins educacionais e aprimore o ensino da matemática!
🌟 Se esta ferramenta foi útil para seus estudos, considere dar uma ⭐ no repositório!
