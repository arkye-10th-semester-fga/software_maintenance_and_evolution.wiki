# Clean Code

* Concepção _clean code_:
	* Robert C. Martin (2008) entrevistou:
		* Ward Cunningham
		* Dave Thomas
	* Kent Beck (2007)

* Três valores:
	1. **Expressividade**: Pode ser lido como uma prosa
	1. **Simplicidade**: Reduzir quantidade de informação que o leitor deve compreender para fazer alterações
	1. **Flexibilidade**: Facilidade de estender a aplicação sem fazer grandes alterações na estrutura já implementada.
		* **Consequências Locais**: Alterações fiquem encapsuladas em partes do programa
		* **Minimizar Duplicações**
		* **Proximidade da Lógica e Dados**
		* **Simetria**: Uma vez entedida uma das partes, entenda rapidamente as demais

* Não será obtido em uma primeira tentativa

* **Nomes**:
	* Nomes que revelam intenção
	* Diferenças significativas
	* Nomes temporários
	* Nome único por conceito
	* Nome dos métodos

* Métodos bem nomeados não necessitam de comentários explicativos
* Se possuírem uma única tarefa, não necessita documentar
* Se houver testes bem executados, garante-se a corretude

## Técnicas para Métodos

* **Composição de Métodos**: Compor métodos em chamadas para outros métodos rigorosamente no mesmo nível de abstração.
* **Métodos Explicativos**: Nome específico do contexto em que será invocado.
* **Métodos como Condicionais**: Encapsula expressão booleana
* **Evitar Estruturas Encadeadas**: Chamadas de métodos logo em seguida de um condicional
* **Cláusulas Guarda**: Retornar condição mais relevante
* **Objeto Método**: Encapsula lógica de um método em um objeto
* **Minimizar os Argumentos**:
	* **Evitar _Flags_ como Argumentos**
	* **Objeto como Parâmetro**
	* **Parâmetros como Variável de Instância**
* **Uso de Exceções**

## Classes

* **Princípio da Responsabilidade Única**
* **Coesão**
* **Acoplamentos entre Classes**:
	* **Lei de Demeter**: Um método `M` de uma classe `C` só deveria chamar um método:
		* Da própria classe
		* De um objeto criado por `M`
		* De um objeto passado como argumento para `M`
		* De um objeto guardado em uma variável de instância de `C`
* **Métodos Invejosos**: Grande acoplamento com outra classe
* **Delegação de Tarefa**
* **Objeto Centralizador**
* **Princípio da Inversão de Dependência**:
	* Classes de alto nível não devem depender de classes de baixo nível. Ambas deveriam depender de abstrações.
	* Abstrações não devem depender de detalhes. Detalhes devem depender de abstrações.

## Métricas

* **NC**: Número de Chamadas
* **NEC**: Número de Chamadas Externas
* **ECR**: Taxa de Chamadas Externas
* **NCC**: Número de Classes Chamadas
* **NRA**: Número de Atributos Alcançáveis
* **MaxNesting**: Nível Máximo de Estruturas Encadeadas
* **CYCLO**: Complexidade Ciclomática
* **NR**: Número de Parâmetros
* **NRP**: Número de Repasses de Parâmetros
* **LOC**: Número de Linhas
* **NOA**: Número de Atributos
* **NOM**: Número de Métodos
* **SLOC**: Soma do Número de Linhas
* **AMLOC**: Média do Número de Linhas por Método
* **LCOM4**: Falta de Coesão entre Métodos

## Cenários

* **Método Grande**
* **Método com Muitos Fluxos Condicionais**
* **Método com Muitos Parâmetros**
* **Muita Passagem de Parâmetros Pela Classe**
* **Método Invejoso**
* **Método Dispersamente Acoplado**
* **Classe Pouco Coesa**


# SOLID

* **S**: Single-responsibility Principle (SRP)
* **O**: Open-Closed Principle
* **L**: Liskov Substitution Principle
* **I**: Interface Segregation Principle
* **D**: Dependency Inversion Principle

* Objetivos:
	* Fácil de manter, adaptar e ajustar
	* Testável
	* Compreensível
	* Extensível
	* Reaproveitamento
	* Utilizável
* Evita problemas:
	* Dificuldade em testar
	* Código sem estrutura padronizada (macarrão)
	* Dificuldade de isolar funcionalidades (acoplamento alto)
	* Duplicação de código
	* Fragilidade de código (pequena mudança gera grandes efeitos colaterais)

## Single-responsibility Principle

* `A class should have one, and only one, reason to change`
* Única responsabilidade
* Responsabilidade não é função, significa pontos de mudança

## Open-Closed Principle

* `Modules (classes, functions, etc.) should be open for extension, but closed for modification.`
* Classe após pronta não deve ser mexida. Deve ser extensível
* Classe abstrata com herança e sobrescrita de métodos

## Liskov Substitution Principle

* `Let q(x) be a property provable about objects x of type T. Then q(y) should be provable for objects y of type S, where S is a subtype of T.`
* Uma classe base deve poder ser substituída por sua classe derivada
* Classes derivadas devem ser utilizáveis através da interface da classe base, sem a necessidade do usuário saber a diferença

## Interface Segregation Principle

* `States that no client should be forced to depend on methods it does no use.`
* Classes não devem ser forçados a depender de métodos que não usam
* Muitas interfaces simples é melhor do que uma única interface genérica

## Dependency Inversion Principle

* `High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions.`

* Dependa de uma abstração e não de uma implementação
