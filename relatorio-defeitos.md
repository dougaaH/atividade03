# 🐞 Relatório de Defeitos - Desafio "Caça aos Bugs"

**Autor:** [Seu Nome Aqui]  
**Data:** [Data de entrega]  
**Projeto:** Calculadora de Média com Bugs  
**Objetivo:** Identificar e registrar os defeitos encontrados no sistema intencionalmente defeituoso.

---

## 🧾 Lista de Defeitos Encontrados

| ID | Descrição do Defeito | Passos para Reproduzir | Resultado Esperado | Resultado Obtido | Severidade | Status |
|----|----------------------|------------------------|--------------------|------------------|-------------|---------|
| D01 | Cálculo incorreto da média (divisão por 2) | Inserir 3 notas (ex: 6, 7, 8) e clicar em “Calcular Média” | Exibir média correta (7.00) | Mostra média 10.50 | Alta | Aberto |
| D02 | Mensagem de aprovação invertida | Inserir notas baixas (ex: 4, 5, 5) e clicar em “Calcular Média” | Exibir “Reprovado” | Exibe “Aprovado” | Alta | Aberto |
| D03 | Falta de aviso ao deixar campos vazios | Clicar em “Calcular Média” com um ou mais campos vazios | Mostrar mensagem de erro solicitando o preenchimento | Não mostra nada | Média | Aberto |

---

## 🧩 Análise dos Defeitos

- **D01 (Alta)**: Cálculo incorreto pode afetar decisões importantes (ex: aprovação do aluno).  
- **D02 (Alta)**: Mensagem incorreta gera confusão sobre o resultado final.  
- **D03 (Média)**: Diminui a usabilidade e pode causar erros do usuário.  

---

## 💡 Sugestões de Correção

1. Corrigir o cálculo da média: `let media = (n1 + n2 + n3) / 3;`  
2. Inverter a condição de aprovação:  
   ```js
   if (media >= 6) { status = "Aprovado"; } else { status = "Reprovado"; }
