# Verificação: My Hall e venda de matrículas

Data da verificação: 2025.
Repositório analisado: Benranha/aw.tecnologia-v2.

## Pergunta

Qual o estado atual do My Hall no ambiente Stein e se já foi implantada a venda de matrículas com planos anuais em 12 vezes.

## O que foi verificado

1. Busca por "My Hall" em todos os arquivos do repositório: nenhuma ocorrência.
2. Busca por "Stein" (maiúscula e minúscula) em todos os arquivos de código e configuração: nenhuma ocorrência.
3. Busca por "matrícula", "parcela", "plano" e "anual": uma única ocorrência de "matrícula", em components/Sections.tsx (linha 113), dentro do item "Escolas e cursos" da seção "Para quem". É texto de marketing, não código de venda.
4. Revisão dos componentes: não existe rota de API, banco de dados, provedor de pagamento nem módulo de matrícula em nenhum arquivo. components/Demo.tsx é uma demonstração de controle de pedidos, estoque e histórico, com dados de exemplo, sem plano ou pagamento.

## Conclusão

- Este repositório é o site institucional da AW Tecnologia, não o produto My Hall.
- Não há referência ao ambiente Stein em lugar nenhum do código.
- A venda de matrículas com plano anual em 12 vezes não está implementada aqui.

## O que falta para responder de fato

- O repositório onde o My Hall mora (este não é ele).
- O que é o ambiente Stein: pode ser um ambiente de testes, um servidor ou um projeto na Vercel com esse nome.
- Com o repositório certo em mãos, conferir se existe módulo de matrícula, plano anual e parcelamento em 12x, e se ele está publicado no ambiente Stein.