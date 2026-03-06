# DESAFIO-QA-BEEDOO-2026

Este repositório contém a entrega do desafio prático de Quality Assurance (QA) para a Beedoo, realizado em 2026. O objetivo principal foi analisar, modelar testes, executar e documentar o processo para uma aplicação simples de cadastro e listagem de cursos.

---

## 🔍 Análise Inicial da Aplicação

### Objetivo da Aplicação
Acredito que o objetivo desta aplicação seja servir de plataforma simples para a **gestão de cursos** educacionais ou corporativos. Ela permite que administradores ou instrutores registrem novas opções de aprendizado (cadastrando detalhes como nome, vagas, datas, tipo e instrutor) e disponibilizem esses cursos em um catálogo visual para acompanhamento (listagem).

### Principais Fluxos Disponíveis
Durante a exploração, identifiquei dois grandes fluxos principais:
1. **Fluxo de Cadastro de Cursos:** Um formulário que coleta informações detalhadas sobre o curso. Notei que há um comportamento dinâmico interessante: mudar o "Tipo de curso" para "Presencial" revela um campo adicional de "Endereço".
2. **Fluxo de Listagem e Gerenciamento:** Uma página estilo _dashboard_ onde os cursos cadastrados são exibidos em formatos de _cards_ (cartões), oferecendo também a ação de exclusão do curso.

### Pontos Críticos do Sistema para Teste
Considerando a arquitetura aparente e o propósito do sistema, os pontos mais críticos que demandaram foco na modelagem de testes foram:
* **Validação de Inputs Essenciais:** Garantir que o sistema não permita o cadastro de cursos em branco, sem título, ou com datas inconsistentes (ex: data de fim anterior à de início), pois isso corromperia a utilidade do catálogo.
* **Comportamento Dinâmico da Interface (Tipo de Curso):** A transição entre tipos de curso (Online vs Presencial) precisa ser robusta, não apenas escondendo e mostrando campos, mas garantindo que dados obrigatórios específicos de cada modalidade sejam cobrados adequadamente.
* **Sincronização de Estado (Persistência e UI):** Ações destrutivas (como a exclusão de um curso) e ações de criação precisam refletir instantaneamente a mudança na interface, mantendo a consistência do que o usuário vê vs o estado real dos dados.

---

## 📝 Documentação dos Testes e Decisões

### Decisões Tomadas para a Criação dos Testes
Para a modelagem, optei por focar em cenários que simulam tanto o **fluxo feliz (Happy Path)** esperado por um usuário comum, quanto **fluxos de exceção e limites**. 
* Utilizei o formato **Gherkin (BDD)** pela sua fácil legibilidade e padrão da indústria, o que facilita o entendimento das regras de negócio implícitas na tela.
* Englobei testes negativos críticos (tentativa de envio em branco) e testes de comportamento dinâmico (campos condicionais baseados no tipo do curso).

### Planilha de Cenários e Casos de Teste
Os cenários modelados, incluindo fluxos principais, negativos e casos de borda, foram registrados em formato tabular.

👉 **[Acesse os Casos de Teste Aqui](https://drive.google.com/drive/folders/1aPn9AJug4tBiy129GDV5p8BjCyPf-P9C?usp=sharing)**

---

## 🐛 Relatório de Bugs Encontrados

Após a execução dos casos de teste, identifiquei comportamentos inesperados e quebras de validação. O detalhamento contendo passos para reproduzir, severidade e logs está no relatório dedicado.

👉 **[Acesse o Relatório de Bugs Aqui](https://drive.google.com/drive/folders/1sjBwWLMh8pZUuu4Ow8h-ZMnAFrDHq2Wt?usp=sharing)**

---

## 📸 Evidências da Execução

A execução dos testes foi documentada através de capturas de tela e vídeos de uso demonstrando os fluxos e os bugs relatados. As evidências (incluindo falhas de validação e problemas de refresh da UI) estão hospedadas na pasta de logs e capturas do projeto.

👉 **Evidência principal em vídeo(Cadastro e Listagem) e as Capturas de erros:** Disponível na pasta de evidências compartilhada gravado durante a exploração com automação assistida. [Evidências da Execução](https://drive.google.com/drive/folders/1tYhKftgh-8eqKBvKVdv5lrrMxdsiGsXE?usp=drive_link)
