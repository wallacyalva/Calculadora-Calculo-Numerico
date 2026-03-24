# 🧮 Calculadora de Equações Não Lineares (Módulos de Cálculo Numérico)

Este projeto foi desenvolvido para auxiliar na resolução de exercícios de **Cálculo Numérico**, especificamente para a determinação de raízes de funções não lineares através dos métodos da **Bisseção** e de **Newton-Raphson**.

O foco principal é a precisão matemática e a visualização gráfica, garantindo que erros de ponto flutuante comuns do JavaScript não interfiram nos resultados acadêmicos.

## 🚀 Funcionalidades

-   **Método da Bisseção:** Refinamento de raízes através da divisão sucessiva de intervalos $[a, b]$, com atualização lógica baseada no sinal de $f(x_m)$.
-   **Método de Newton-Raphson:** Aproximação rápida utilizando a derivada $f'(x)$ e uma estimativa inicial $x_0$.
-   **Derivação Automática:** Cálculo em tempo real da derivada da função inserida.
-   **Busca de Raízes:** Modo de localização automática que identifica intervalos com mudança de sinal (Teorema de Bolzano) e marca no gráfico.
-   **Gráfico Interativo:** Visualização da curva da função com controle de zoom dinâmico.
-   **Tabela de Iterações:** Exibição detalhada de cada passo do cálculo, incluindo o erro relativo aproximado.

## 🛠️ Tecnologias Utilizadas

-   [Math.js](https://mathjs.org/): Biblioteca fundamental para manipulação de expressões algébricas e cálculos com `BigNumber` (alta precisão).
-   [Chart.js](https://www.chartjs.org/): Renderização dinâmica dos gráficos das funções e marcação das raízes.
-   [Bootstrap 5](https://getbootstrap.com/): Framework de CSS para garantir uma interface responsiva, limpa e moderna.

## 📋 Como Usar

1.  **Escolha o Método:** No menu suspenso, selecione entre Bisseção ou Newton-Raphson.
2.  **Insira a Equação:** Digite a função no formato padrão (Ex: `x^3 - 2.2*x^2 - 2.15*x + 5.1`).
3.  **Defina o Erro:** Informe a tolerância desejada (Ex: `5%` ou `0.001`).
4.  **Entrada de Dados:**
    * Para **Bisseção**, insira o intervalo separado por vírgula no campo `Intervalo [a, b]`.
    * Para **Newton-Raphson**, insira apenas o valor inicial no campo `x0`.
    * *Dica:* Deixe o campo vazio e clique em calcular para localizar as raízes automaticamente no gráfico.
5.  **Zoom:** Ajuste o fator de escala para observar melhor o cruzamento da curva com o eixo X.

## ⚖️ Licença

Este projeto foi desenvolvido para fins didáticos na disciplina de Cálculo Numérico - **UNIVALI**.

---
Desenvolvido por Wallacy.