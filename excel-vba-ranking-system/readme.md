# Sistema de Ranking de Orçamento de fornecedor em Excel VBA

Projeto desenvolvido para automatizar análise de cotações e gerar ranking por:

- Produto
- Marca
- Fornecedor
- Preço

## Desafio

O cliente já possuía uma planilha complexa com várias abas e precisava incluir lógica de ranking comparativo dos fornecedores.

Foi necessário reestruturar a base de dados para suportar a nova solução.

## Alterações realizadas

### Ajustes em abas existentes
- CadProd → inclusão da coluna Marca
- Cotação → inclusão da coluna Marca
- TabComp1 e TabComp2 → inclusão da coluna Medida

### Novas abas criadas
- Ranking
- Sel Ranking (com base auxiliar protegida do usuário)

## Melhorias adicionais
- Inclusão de logomarca e dados comerciais em Relato2
- Exibição do valor total das compras
- Ajuste do VBA para exportação dos pedidos para Excel

## Tecnologias usadas
- Microsoft Excel Avançado
- VBA (Visual Basic for Applications)

## Resultado
Automatização do processo de comparação de fornecedores e geração de relatórios para tomada de decisão.

