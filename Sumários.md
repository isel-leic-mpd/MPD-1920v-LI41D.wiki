- [Aula 01 - Apresentação](#aula-01---apresenta%c3%a7%c3%a3o)
- [Aula 02 - Evolução no desenvolvimento de software](#aula-02---evolu%c3%a7%c3%a3o-no-desenvolvimento-de-software)

---

# Aula 01 - Apresentação

_28-02-2020 (14:00/15h30 - G.0.15)_

**Sumário**

- Página no Github
- Regras de Avaliação
- Bibliografia recomendada
- Âmbito da disciplina de Modelação e Padrões de Desenho

---

# Aula 02 - Evolução no desenvolvimento de software

_02-03-2020 (17:00/18h30 - G.0.15)_

**Sumário**

- Vantagens do **Desenvolvimento de Sw por Componentes**:
  - Redução da complexidade;
  - Promover a **reutilização**.
- Atributos de qualidade de software:
  - Facilidade de manutenção
  - Legibilidade do código
  - Flexibilidade e Extensibilidade
  - Reutilização
- Paradigma funcional, construções como: **Funções de 1ª classe**, **Funções de Ordem Superior**, outras.
- Paradigma _Object Oriented_.
- Evolução das linguagens OO que passam a incluir construções do paradigma funcional (e.g. lambdas)

- Breve introdução ao conceito de **Padrão de Desenho** -- **desenho** de uma solução para um **problema recorrente**:
  - Descreve as características do problema;
  - Desenho da solução (NÃO código).
- Breve referência a alguns padrões de desenho object-oriented: 
  - _Composite_ – e.g. composição de componentes em Android `View` e `ViewGroup`
  - _Observer_ – e.g. eventos e subscritores em Android `class Example implements OnClickListener { ... button.setOnClickListener(this); ... }`
  - _Decorator_ – e.g. encadeamento de _streams_ de IO.
  - etc
- Existem 23 padrões de desenho OO catalogados no livro do **Eric Gamma** et al.
- Conceito de **aplicação empresarial** (referência a **Martin Fowler**)
- Padrões de Desenho para aplicações empresariais
- Relativizar a importância dos padrões de desenho OO em linguagens "híbridas" (linguagens OO com construções funcionais, tais como lambdas.
- Muitos padrões de desenho são simplificados pelo uso de funções de 1ª classe.
- Introdução à Programação Assíncrona.
- Atenção ao **Número crescente de bibliotecas com APIs assíncronas**.
- Promover a **concorrência** sem a programação explícita com _threads_ (aspetos internos tratados em Programação Concorrente)

- Princípios **básicos** do desenvolvimento de *software*
  - Dividir um problema "grande" e difícil de lidar em vários sub-problemas de pequena complexidade.
  - Princípio da responsabilidade única
    - Qualquer construção no código (módulo, package, classe, campo, método, parâmetro, variável) deve ter 'apenas' uma responsabilidade que deve ser clara intuída pelo nome que lhe atribuímos

---

**Recursos**

- [Design patterns](https://en.wikipedia.org/wiki/Design_Patterns)
- Princípios [SOLID](https://en.wikipedia.org/wiki/SOLID)

---
