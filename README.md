O apk esta dentro de uma pasta

# 📱 Calculadora de IMC - Android

Um aplicativo nativo para Android desenvolvido em Java com o objetivo de calcular o Índice de Massa Corporal (IMC) do usuário e fornecer uma classificação detalhada com base no resultado.

## 📝 Sobre o Projeto
Este projeto foi desenvolvido para colocar em prática conceitos fundamentais do desenvolvimento Android, como a navegação entre múltiplas telas (Activities), passagem de dados e validação de entradas do usuário. 

O usuário insere seu nome, peso e altura, e o aplicativo realiza o cálculo do IMC, direcionando para uma tela de resultados que exibe a classificação (ex: Peso Normal, Sobrepeso) e uma mensagem personalizada.

## ✨ Funcionalidades
* **Cálculo de IMC:** Utiliza a fórmula padrão `peso / (altura * altura)`.
* **Múltiplas Telas:** Navegação clara entre a tela de entrada de dados (`MainActivity`) e a tela de resumo (`ResultadoActivity`).
* **Passagem de Dados:** Uso de `Intents` para transportar as informações inseridas pelo usuário de uma Activity para outra.
* **Validação de Campos:** Prevenção de falhas e crashes caso o usuário tente calcular com campos em branco.
* **Classificação Inteligente:** Retorno visual detalhado das categorias do IMC com dicas de saúde.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Java
* **Interface:** XML (LinearLayouts, TextViews, EditTexts, Buttons)
* **IDE:** Android Studio
* **Sistema Operacional Alvo:** Android
