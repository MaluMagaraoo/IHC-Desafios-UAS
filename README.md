# Avaliação Final – Interação Humano-Computador (IHC)

## Identificação do Estudante

- **Nome:** Maria Luiza Magarão
- **Matrícula:** 22408637
- **Curso:** Ciência da Computação
- **Polo:** Asa Norte
- **Data de Entrega:** 11/06/2026

## Descrição Geral

Este repositório reúne as atividades desenvolvidas durante a disciplina de Interação Humano-Computador (IHC),
contemplando os desafios das Unidades de Aprendizagem UA1, UA2, UA3 e UA4.

---

## UA1 – Introdução à IHC e seus benefícios

### Objetivo

Analisar uma interface com problemas de navegabilidade e propor melhorias com base nos princípios de IHC,
identificando erros de usabilidade e apresentando uma solução visual comparativa (antes e depois).

### Solução Desenvolvida

Foi analisada a interface de um Sistema de Folha de Pagamento que apresentava problemas graves de navegabilidade:
botões com rótulos vagos ("Avançar" e "Retornar"), ausência de feedback visual de perigo para ação destrutiva
e tipografia inadequada. A solução proposta substituiu os rótulos por textos claros ("Confirmar exclusão" e "Cancelar"),
adicionou ícone de alerta, destacou o botão de confirmação em vermelho e corrigiu a tipografia.

### Arquivos Entregues

- `Desafio01.html`

---

## UA2 – Interface, interação e Affordance

### Objetivo

Identificar o tipo de interface e os equipamentos mais adequados para um sistema utilizado por funcionários
com deficiência visual, justificando a escolha com base nos princípios de acessibilidade e IHC.

### Solução Desenvolvida

Foi proposta uma Interface de Voz (VUI — Voice User Interface) combinada com suporte a leitores de tela
(NVDA/JAWS), alinhada ao princípio Perceptível do WCAG 2.1. Os equipamentos indicados foram: computador
desktop ou notebook, teclado físico, fones de ouvido, microfone, leitor de tela e, opcionalmente, display Braille.

### Arquivos Entregues

- `Desafio02.html`

---

## UA3 – Storyboarding e prototipação de interfaces

### Objetivo

Apresentar o passo a passo do processo de design centrado no usuário para desenvolver uma solução
computacional que auxilie Ricardo — usuário com deficiência visual progressiva — a se locomover
com autonomia em ambientes desconhecidos.

### Solução Desenvolvida

Foi construído um processo de design em 6 etapas (pesquisa, análise, ideação, prototipação, teste e refinamento),
com definição de persona, cenário de uso e proposta de solução: um aplicativo mobile de navegação assistiva
com feedback por voz e vibração háptica integrada ao smartwatch do usuário.

### Ferramentas Utilizadas

- HTML e CSS (prototipação visual)
- Claude — Anthropic (auxílio no desenvolvimento)

### Arquivos Entregues

- `Desafio03.html`

---

## UA4 – TypeScript

### Objetivo

Modelar um sistema de vendas online utilizando Programação Orientada a Objetos em TypeScript,
criando classes que abstraiam entidades do mundo real para o ambiente digital.

### Funcionalidades Implementadas

- Classe `Produto` com 6 atributos tipados: `nome`, `descricao`, `valorComercial`, `fabricante`, `categoria` e `emEstoque`
- Método `exibirInfo()` para exibir os dados do produto no console
- Classe `Venda` que recebe um array de `Produto` no construtor
- Método `somarValores()` que utiliza `reduce` para calcular o valor total da venda
- Método `exibirResumo()` que lista todos os produtos e exibe o total
- Instanciação de 3 produtos (Cadeira Ergonômica, Monitor UltraWide e Teclado Mecânico) e realização da venda

### Tecnologias Utilizadas

- TypeScript (apresentado em formato HTML com código documentado)

### Arquivos Entregues

- `Desafio04.html`

---

## Considerações Finais

Ao longo das atividades, foi possível compreender na prática como os princípios de IHC impactam diretamente
a experiência do usuário. A UA1 reforçou a importância de rótulos claros e feedback visual; a UA2 evidenciou
que acessibilidade não é opcional, mas um requisito fundamental de design; a UA3 demonstrou como o processo
de design centrado no usuário guia decisões mais assertivas; e a UA4 conectou os conceitos de IHC com a
implementação técnica, mostrando como a modelagem orientada a objetos reflete entidades do mundo real.

---

## Declaração de Autoria
 
Declaro que este trabalho foi desenvolvido por mim, com auxílio da ferramenta de Inteligência Artificial
Claude (Anthropic), utilizada como suporte para estruturação, desenvolvimento visual e revisão dos conteúdos.
Todas as respostas, análises e decisões de design presentes neste repositório foram compreendidas,
revisadas e validadas por mim, respeitando as normas acadêmicas e de integridade estabelecidas pela instituição.

**Nome do Estudante:** Maria Luiza Magarão

**Data:** 11/06/2026
