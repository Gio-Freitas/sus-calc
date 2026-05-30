# SUS Calc

Calculadora do questionário System Usability Scale (SUS) feita em React.

Atividade da disciplina Modelagem de Interfaces — UI/UX (PUC Goiás — ADS).

## Funcionalidades

- Formulário com os 10 itens do SUS (escala de 1 a 5)
- Cálculo do escore SUS (0 a 100)
- Classificação do resultado com cor (Ruim, OK, Regular, Bom, Excelente)
- Histórico de respondentes com a média geral
- Botão para limpar o histórico

## Como rodar

Precisa do Node.js 18 ou superior.

```bash
npm install
npm run dev
```

Depois é só abrir http://localhost:5173 no navegador.

## Observação sobre os testes do Apêndice A

Segui a fórmula oficial do SUS que está na Seção 2.3 do enunciado. Os conjuntos 3 e 4
do Apêndice A batem certinho (100 e 0). Os conjuntos 1 e 2 dão 60 e 90 no app, e não
65 e 85 como diz o enunciado — isso acontece porque a soma dos valores ajustados no
enunciado está errada nesses dois casos (somando os próprios valores que ele lista, dá
24 e 36, que resultam em 60 e 90). Ou seja, o cálculo do app está correto.

## Discente

Nome: Giovanna Castro Freitas
Matrícula: 2024.10.120.010-73
