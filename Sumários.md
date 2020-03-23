- [Aula 01 - Apresentação](#aula-01---apresenta%c3%a7%c3%a3o)
- [Aula 02 - Evolução no desenvolvimento de software](#aula-02---evolu%c3%a7%c3%a3o-no-desenvolvimento-de-software)
- [Aula 03 - Desenho de uma aplicação que apresenta informação meteorológica](#aula-03---desenho-de-uma-aplica%c3%a7%c3%a3o-que-apresenta-informa%c3%a7%c3%a3o-meteorol%c3%b3gica)
- [Aula 04 - Desenho de uma aplicação que apresenta informação meteorológica - Continuação](#aula-04---desenho-de-uma-aplica%c3%a7%c3%a3o-que-apresenta-informa%c3%a7%c3%a3o-meteorol%c3%b3gica---continua%c3%a7%c3%a3o)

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

# Aula 03 - Desenho de uma aplicação que apresenta informação meteorológica

_06-03-2020 (14:00/15h30 - G.0.15)_

- Aplicações com fonte de dados, e.g. Base de Dados, ficheiros, Web API, ou outra.
- Distinção entre Web APP (`->` GUI) e Web API (`->` dados em Json, XML, CSV, ou outro)

---

- Exemplo de utilização da [Weather Web API](https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx)

- Objetivo da aplicação:
  - Poder fazer *queries* sobre informação meteorológica
    - 1º objetivo: Obter temperaturas máximas entre duas datas em numa dada localização
  - Desenho da aplicação
    - Abordagem Test Driven Development (TDD)
      - Classe de testes: `WeatherQueriesTest`
      - Classe com os *queries*: `WeatherSearch`

- Desenho de testes unitários
  - Servem como especificação formal dos requisitos do código
  - Normalmente levam a um melhor "desenho" do código, uma vez que o código tem que ser testável isoladamente.
  - Se realizados antes do código podem servir para influenciar o próprio desenho do código a testar
  - Deve testar o código nas situações de utilização correta e incorreta
  - As verificações (asserções) devem ser mais específicas ou genéricas, consoante o código/dados a testar está totalmente no controlo de quem o testa ou não
  - O desenho dos testes deve respeitar os seguintes princípios para cada teste:
    - São automáticos (não requerem qualquer intervenção humana)
    - Podem correr isoladamente
    - É independente de outros testes
    - É independente da ordem com que os testes correm

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1920v-LI41D/commit/fe99da84b94738696918bdedc1799062c746bf27)
- [Weather API](https://www.worldweatheronline.com/developer/api/docs/historical-weather-api.aspx)

---

# Aula 04 - Desenho de uma aplicação que apresenta informação meteorológica - Continuação

_09-03-2020 (15:30/18h30 - G.0.15)_

- Continuação do desenho da aplicação para obtenção de dados meteorológicos:
  - Desenho da classe `DailyWeatherInfo` para representarem os dados retornados pela API
  - Definição da interface `WeatherApi` 
    - Definição do método `public Iterable<WeatherInfo> pastWeather(LocalDate fromDate, LocalDate toDate, String location)`
  - Desenho da classe `WorldWeatherOnlineApi` que implementa `WeatherApi` e que tem a responsabilidade de acesso aos dados da World Weather API

  - Classe `WeatherSearch`renomeada para `WeatherQueries`
    - Passa a receber no construtor uma implementação de `WeatherApi` - Injeção de dependências
    - Definição dos métodos:
      - `public Iterable<Integer> getMaxTemperatures(LocalDate fromDate, LocalDate toDate, String location)`
      - `Iterable<DailyWeatherInfo> getDailyWeatherInfoWithMaxTemperaturesAbove(LocalDate fromDate, LocalDate toDate, String location, int thresholdTemp)`
  - Teste à implementação dos métodos de `WeatherQueries` na classe `WeatherQueriesTest`
    - Definição da classe `MemoryWeatherApi` com uma implementação em memória da interface `WeatherApi` para uso exclusivo nos testes.

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1920v-LI41D/commit/6c5e78e625d80100e6b5f9aec82679f1a8790f2b)
- [Weather API](https://www.worldweatheronline.com/developer/api/docs/historical-weather-api.aspx)

---

