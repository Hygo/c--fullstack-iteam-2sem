# 📚 Aulas

Slides das aulas em PDF. Esta pasta cresce aos poucos: cada aula só aparece aqui depois de ministrada.

| Aula | Tema | Seções | Slides | Atividades para fixar |
|------|------|--------|--------|-----------------------|
| 1 | Introdução ao C++ I | 1.1 a 1.3 | [Aula_01_Modulo08_Cpp.pdf](aula-01/Aula_01_Modulo08_Cpp.pdf) | [`unidade-01/`](../unidade-01/exercicios.md): nível fácil (F1 a F5) |
| 2 | Introdução ao C++ II | 1.4 a 1.6 | [Aula_02_Modulo08_Cpp.pdf](aula-02/Aula_02_Modulo08_Cpp.pdf) | [`unidade-01/`](../unidade-01/exercicios.md): níveis intermediário e difícil (I1 a I5, D1 a D5) |
| 5 | Funções e ponteiros I | 3.1 a 3.4 | [Aula_05_Modulo08_Cpp.pdf](aula-05/Aula_05_Modulo08_Cpp.pdf) | [`unidade-03/`](../unidade-03/exercicios.md): F1, F2, F4, I2 e I3 |
| 6 | Funções e ponteiros II | 3.5 a 3.8 | [Aula_06_Modulo08_Cpp.pdf](aula-06/Aula_06_Modulo08_Cpp.pdf) | [`unidade-03/`](../unidade-03/exercicios.md): F3, F5, I1, I4, I5 e D1 a D5 |
| 7 | Programação orientada a objetos I | 4.1 a 4.4 | [Aula_07_Modulo08_Cpp.pdf](aula-07/Aula_07_Modulo08_Cpp.pdf) | [`unidade-04/`](../unidade-04/exercicios.md): F1 a F4, I1, I5 e D2 |
| 8 | Programação orientada a objetos II | 4.5 a 4.8 | [Aula_08_Modulo08_Cpp.pdf](aula-08/Aula_08_Modulo08_Cpp.pdf) | [`unidade-04/`](../unidade-04/exercicios.md): F5, I2 a I4, D1, D3, D4 e D5 |
| 9 | Bibliotecas e recursos avançados I | 5.1 a 5.4 | [Aula_09_Modulo08_Cpp.pdf](aula-09/Aula_09_Modulo08_Cpp.pdf) | [`unidade-05/`](../unidade-05/exercicios.md): F1, F2, F4, F5, I1, I4 e I5 |
| 10 | Bibliotecas e recursos avançados II | 5.5 a 5.8 | [Aula_10_Modulo08_Cpp.pdf](aula-10/Aula_10_Modulo08_Cpp.pdf) | [`unidade-05/`](../unidade-05/exercicios.md): F3, I2, I3 e D1 a D5 |

As Aulas 1 e 2 formam a **unidade 1**; as Aulas 5 e 6, a **unidade 3**; as Aulas 7 e 8, a **unidade 4**; as Aulas 9 e 10, a **unidade 5**. As atividades das unidades 1 a 5 já estão liberadas. Os slides das Aulas 3 e 4 (unidade 2) entram nesta pasta depois de cada aula.

## Aula 1 – Introdução ao C++ I

- **1.1 História e evolução do C++:** da linguagem *C with Classes* (1979) ao C++ (1983) e ao padrão C++17, que usamos no curso.
- **1.2 Ambiente de desenvolvimento:** editor, compilador e depurador; como conferir a instalação (`g++ --version`) e compilar com `g++ -std=c++17 -Wall -Wextra main.cpp -o programa`. O passo a passo de instalação está em [`unidade-01/INSTALACAO-DO-COMPILADOR.md`](../unidade-01/INSTALACAO-DO-COMPILADOR.md).
- **1.3 Variáveis e identificadores:** declarar e inicializar (`int x{0};`), escolher o tipo adequado e usar os operadores (`=` atribui, `==` compara; `/` entre inteiros é divisão inteira).
- **Exemplos 1 a 3:** primeiro programa completo, declaração e inicialização, expressões aritméticas.
- **Atividades 1 a 3 (feitas em sala):** instalação e compilação, variáveis e tipos, operadores.

## Aula 2 – Introdução ao C++ II

- **1.4 Entrada e saída com `iostream`:** `std::cin`, `std::cout` e `std::cerr`; verificar se a leitura funcionou antes de usar o valor (`if (!(std::cin >> idade))`); ler frases com `std::getline` e cuidar do que sobra no *buffer* (`std::cin >> std::ws`).
- **1.5 Comentários e documentação:** comentar o motivo, não repetir a instrução; cabeçalho com objetivo, entradas, saídas e instruções de compilação.
- **1.6 Prática e síntese da unidade.**
- **Exemplos 4 a 6:** leitura de idade com validação, nome completo com `getline`, comentários úteis.
- **Atividades 4 e 5 (feitas em sala):** entrada e saída formatada (`<iomanip>`, `std::fixed` e `std::setprecision`) e documentação de um programa anterior.
- **Projeto integrador:** *Calculadora de consumo* (produto, preço, quantidade e desconto, com validação e resumo da compra). Na lista de atividades é a **D1**.

## Aula 5 – Funções e ponteiros I

- **3.1 Definição e chamada de funções:** protótipo (declaração), definição e chamada; `void` para funções que só executam uma ação.
- **3.2 Parâmetros e retorno:** parâmetro (na assinatura) × argumento (na chamada); `return` e tipo de retorno.
- **3.3 Passagem por valor e por referência:** cópia × o próprio objeto; as três formas de passar um argumento (valor, `T&` e `const T&`) e as mensagens reais do compilador quando se usa a errada.
- **3.4 Ponteiros e endereços:** `int*`, `&`, `*` e `nullptr`; quiz de rastreio de memória (valor apontado × endereço guardado); ponteiros como parâmetros de função; armadilhas (ponteiro não inicializado, `nullptr` desreferenciado e ponteiro pendurado), com um aviso real do `g++`.
- **Exemplos 15 a 18, 18B e 18C:** declaração, definição e chamada; retorno × `void`; valor × referência; endereço e desreferenciação; `trocar` com ponteiros; validação de `nullptr`.
- **Atividades 1 e 2 (feitas em sala):** funções de soma, subtração, multiplicação e divisão (com divisor zero) e troca de valores por valor × por referência. Fecha com um exercício rápido de declaração e desreferenciação de ponteiros.

## Aula 6 – Funções e ponteiros II

- **3.5 Aritmética de ponteiros em arrays:** `p + 1` avança um elemento (não um byte); `*(p + i)` equivale a `p[i]`; `p - v` dá a distância em elementos; o acesso só vale dentro do array. Quiz com resposta em diagrama de memória e arrays em funções (ponteiro + tamanho, `const int*` para só ler).
- **3.6 Memória dinâmica:** `new[]` cria e `delete[]` libera; `nullptr` depois de liberar; leitura de notas com tamanho conhecido só na execução; vazamento de memória (relatório real do `g++ -fsanitize=address`) e comparação com `std::vector`, que se libera sozinho.
- **3.7 Recursão:** caso-base e progressão; fatorial recursivo, chamadas empilhadas e o limite do `unsigned long long` (0 a 20).
- **Exemplos 19, 19B, 20, 20B e 21:** percorrer um array por ponteiro, arrays em funções, `new[]`/`delete[]`, notas com memória dinâmica e fatorial recursivo.
- **Atividades 3 a 5 (feitas em sala):** ponteiros e arrays, memória dinâmica (com a versão em `std::vector`) e recursividade (fatorial recursivo × iterativo).
- **Projeto integrador:** *Análise de notas* (funções, referência, ponteiros e memória dinâmica; versão com array dinâmico e versão com `std::vector`). Na lista de atividades é a **D1**. Fecha com a síntese da unidade.

## Aula 7 – Programação orientada a objetos I

- **4.1 Classes e objetos:** classe = dados (atributos) + operações (métodos); objeto = instância da classe. A `ContaBancaria` mostra a classe protegendo a própria regra de negócio: o saldo é privado e só muda por métodos que validam o valor.
- **4.2 Construtores e destrutores:** lista de inicialização no construtor; destrutor executado no fim da vida do objeto (RAII). Quiz de ciclo de vida: a ordem das mensagens em escopos aninhados (a destruição segue a ordem inversa) e o objeto criado com `new` que nunca é destruído.
- **4.3 Encapsulamento:** `public` (interface), `private` (estado interno) e `protected` (também visível nas derivadas); a mensagem real do compilador ao tentar alterar um atributo privado.
- **4.4 Herança simples, múltipla e virtual:** `Funcionario` e `Gerente` (ordem de construção e de destruição); herança de duas bases; a ambiguidade real do diamante sem `virtual` e a solução com herança virtual (uma única subinstância da base).
- **Exemplos 22, 22B, 23, 24, 25, 25B e 26:** criação de objetos, conta bancária, ciclo de vida, controle de acesso, herança simples e múltipla, funcionário e gerente, herança virtual.
- **Atividades 1 a 4 (feitas em sala):** classe `Livro` com `emprestar` e `devolver`; `Marcador` que registra construção e destruição; `Conta` com saldo privado, depósito e saque validados; `Pessoa`, `Estudante`, `Trabalhador` e a classe que combina os dois papéis. Fecha com composição × herança.

## Aula 8 – Programação orientada a objetos II

- **4.5 Polimorfismo e funções virtuais:** `virtual`, `override` e classe abstrata (`= 0`, método puro); `void imprimir(const Forma& forma)` aceitando qualquer forma; `Retangulo` e `Circulo` calculando a área por despacho dinâmico. Caça ao erro: `delete` por ponteiro para a base sem destrutor virtual, com o aviso real do `g++` (`-Wdelete-non-virtual-dtor`).
- **4.6 Sobrecarga de operadores:** `+` para somar pontos e `Dinheiro` com `+`, `<` e `<<` (guardado em centavos, em `long`); o leitor espera que `+` some. Cada expressão é lida como uma chamada de função.
- **4.7 Templates:** função genérica (`maior<T>`), classe genérica `Caixa<T>` e `Pilha<T>` sobre `std::vector`, usada com `int` e `std::string`; as operações usadas pelo template (aqui, `<`) precisam existir para cada tipo.
- **Exemplos 27, 27B, 28, 28B, 29, 30 e 30B:** despacho dinâmico, formas geométricas, soma de pontos, dinheiro com operadores, template de função, template de classe, pilha genérica.
- **Atividades 5 a 7 (feitas em sala):** polimorfismo (`Forma` abstrata), sobrecarga de operador (`Vetor2D` com `+`) e templates (`menor` e `Par<T>`).
- **Projeto integrador:** *Cadastro orientado a objetos* (produtos com atributos privados e construtor que sanea entradas inválidas, produto perecível derivado, descrição polimórfica, operador para combinar quantidades e `Par<T>`). Na lista de atividades é a **D1**. Fecha com a síntese da unidade 4.

## Aula 9 – Bibliotecas e recursos avançados I

- **5.1 Containers da STL:** `vector` (sequência contígua), `list` (lista encadeada), `map` (chaves ordenadas) e `unordered_map` (tabela hash, sem ordem garantida); a escolha depende de acesso, inserção, ordenação e consumo de memória.
- **5.2 Iteradores e algoritmos:** `begin()` é o primeiro elemento e `end()` a posição depois do último (nunca se desreferencia `end()`); `std::sort` (exige acesso aleatório; a `list` tem o seu `sort()`), `std::find` e `std::count_if` com lambda.
- **5.3 Manipulação de strings:** concatenar com `+`, `size()` (conta unidades de armazenamento, não caracteres visuais em UTF-8), `find()` (devolve `std::string::npos` quando não encontra) e `substr(posição, tamanho)`.
- **5.4 Arquivos com `fstream`:** `ofstream` grava, `ifstream` lê e `fstream` faz as duas coisas; verificar a abertura e a leitura; caminhos relativos partem do diretório de execução.
- **Exemplos 31 a 34:** `vector`, `map` e `unordered_map` no mesmo programa; `sort`, `find` e `count_if`; operações com `string`; gravação e leitura de um arquivo texto.
- **Atividades 1 a 4 (feitas em sala):** notas em um `vector` (`sort` e `count_if`); `map` × `unordered_map` (a ordem das chaves); `find` e `substr` com tratamento do trecho ausente; arquivo texto com a média das notas. Fecha com a escolha do container adequado.

## Aula 10 – Bibliotecas e recursos avançados II

- **5.5 Namespaces:** agrupam nomes e evitam conflitos; operador `::` (`escola::dobro(6)`); prefira `std::cout` a `using namespace std;`, que deve ser evitado em arquivos de cabeçalho.
- **5.6 Expressões lambda:** a lista de captura decide o que a lambda enxerga: `[]` nada, `[x]` uma cópia (mudar `x` depois não afeta a lambda) e `[&x]` o próprio objeto (que precisa continuar existindo).
- **5.7 Smart pointers (`<memory>`):** `unique_ptr` (posse exclusiva), `shared_ptr` (posse compartilhada, com contagem de referências) e `weak_ptr` (observa sem prolongar a vida do objeto); prefira `make_unique` e `make_shared` e evite ciclos de `shared_ptr`.
- **Exemplos 35 a 37:** namespace próprio, captura por valor e por referência, os três smart pointers.
- **Atividades 5 a 7 (feitas em sala):** namespace `calculo` (`media`, `quadrado` e `dobro`); filtros com lambdas e captura; smart pointers com uma classe que avisa quando é criada e destruída (`use_count()` e `expired()`).
- **Projeto integrador:** *Cadastro de alunos* (`vector`, `std::string`, `sort` e `copy_if` com lambda, namespace `escola` e `fstream` para salvar e recarregar, validando arquivo inexistente, dado inválido e lista vazia; no fim, onde um smart pointer seria apropriado). Na lista de atividades é a **D1**. Nos slides ele aparece como "projeto final" da aula; o projeto final do curso, em equipes, é outro e ainda não foi liberado. Fecha com a apresentação dos projetos, a síntese da unidade 5 e a revisão geral do módulo.

## Depois da aula

As atividades de fixação estão em [`unidade-01/exercicios.md`](../unidade-01/exercicios.md).

### Depois da Aula 1: nível fácil

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F1 – Primeiro programa, compilado com avisos | Atividade 1 da aula |
| 🟢 F2 – Variáveis e tipos: ficha de matrícula | Atividade 2 da aula |
| 🟢 F3 – Operadores aritméticos e divisão por zero | Atividade 3 da aula |
| 🟢 F4 – Conversor de temperatura | Seções 1.3 (tipos) e operadores; atenção à divisão inteira |
| 🟢 F5 – Troca de variáveis: achando o defeito | Seção 1.3 (atribuição); o enunciado apresenta o `std::swap` |

### Depois da Aula 2: níveis intermediário e difícil

| Atividade | Combina com |
|-----------|-------------|
| 🟡 I1 – Média de notas com formatação | Atividade 4 da aula (`std::fixed` e `std::setprecision`) |
| 🟡 I2 – Refatorando para ficar legível | Atividade 5 da aula (nomes claros e cabeçalho) |
| 🟡 I3 – Cadastro rápido: o bug do `getline` | Exemplo 5 (`getline` e o *buffer*) |
| 🟡 I4 – Calculadora de IMC com validação | Exemplo 4 (validar a leitura) e formatação da saída |
| 🟡 I5 – Explorando tipos: tamanhos e limites | Seção 1.3 (tipos); o enunciado apresenta `sizeof` e `std::numeric_limits` |
| 🔴 D1 – Projeto da unidade: Calculadora de consumo | Projeto integrador da aula |
| 🔴 D2 – Nota fiscal alinhada | Seções 1.4 e 1.6; o enunciado apresenta `std::setw`, `std::left` e `std::right` |
| 🔴 D3 – Conversão encadeada de unidades | Operadores (Aula 1) e formatação da saída |
| 🔴 D4 – Dinheiro sem surpresa | Precisão do `double` (Aula 1) e formatação da saída |
| 🔴 D5 – Relógio: segundos para dias, horas, minutos e segundos | Divisão inteira e resto; o enunciado apresenta `std::setfill` e `std::setw` |

### Depois da Aula 5: unidade 3

As atividades estão em [`unidade-03/exercicios.md`](../unidade-03/exercicios.md).

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F1 – Calculadora organizada em funções | Atividade 1 da aula (protótipo, definição e chamada) |
| 🟢 F2 – Trocar dois valores: por valor ou por referência? | Atividade 2 da aula e Exemplo 17 |
| 🟢 F4 – Funções com retorno e funções `void` | Seção 3.2 e Exemplo 16 |
| 🟡 I2 – Estatísticas devolvidas por referência | Seção 3.3 (`const T&` para entrada e `T&` para saída) |
| 🟡 I3 – Funções que recebem e devolvem ponteiros | Exemplos 18B e 18C (ponteiros como parâmetros e `nullptr`) |

### Depois da Aula 6: unidade 3

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F3 – Percorrendo um array por índice e por ponteiro | Atividade 3 da aula e Exemplo 19 |
| 🟢 F5 – Fatorial recursivo e iterativo | Atividade 5 da aula e Exemplo 21 |
| 🟡 I1 – Array dinâmico com `new[]` e depois `std::vector` | Atividade 4 da aula e Exemplo 20B |
| 🟡 I4 – Fibonacci recursivo e o custo das chamadas | Seção 3.7 (recursão e caso-base) |
| 🟡 I5 – Inverter um array com dois ponteiros | Seção 3.5 (aritmética de ponteiros) e Exemplo 19B |
| 🔴 D1 – Projeto da unidade: Análise de notas da turma | Projeto integrador da aula |
| 🔴 D2 – Busca binária recursiva e iterativa | Seções 3.5 e 3.7 (faixas de um array e recursão) |
| 🔴 D3 – Matriz dinâmica e sua transposta | Seção 3.6 (`new`/`delete[]`) |
| 🔴 D4 – Torre de Hanói | Seção 3.7 (recursão com duas chamadas) |
| 🔴 D5 – Mini-biblioteca de strings C com ponteiros | Seção 3.5 (ponteiros e aritmética em `char*`) |

### Depois da Aula 7: unidade 4

As atividades estão em [`unidade-04/exercicios.md`](../unidade-04/exercicios.md).

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F1 – Classe `Livro`: emprestar e devolver | Atividade 1 da aula e Exemplo 22 |
| 🟢 F2 – Ordem de construtores e destrutores | Atividade 2 da aula e Exemplo 23 (ciclo de vida) |
| 🟢 F3 – Conta bancária com encapsulamento | Atividade 3 da aula e Exemplos 22B e 24 |
| 🟢 F4 – Classe `Retangulo` com métodos `const` | Seções 4.1 e 4.3 (construtor que valida e métodos de consulta) |
| 🟡 I1 – Herança simples: `Pessoa`, `Estudante` e `Trabalhador` | Atividade 4 da aula e Exemplos 25 e 25B |
| 🟡 I5 – `Buffer`: uma classe que cuida da própria memória | Seção 4.2 (destrutor e RAII) e Exemplo 23 |
| 🔴 D2 – Herança múltipla e o problema do diamante | Seção 4.4 e Exemplo 26 (herança virtual) |

### Depois da Aula 8: unidade 4

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F5 – Sobrecarga de operadores: `Vetor2D` | Atividade 6 da aula e Exemplo 28 |
| 🟡 I2 – Polimorfismo com `Forma` abstrata | Atividade 5 da aula e Exemplos 27 e 27B |
| 🟡 I3 – Templates de função: `menor`, `somaArray` e `trocar` | Atividade 7 da aula e Exemplo 29 |
| 🟡 I4 – Classe template `Par<A, B>` | Atividade 7 da aula e Exemplo 30 |
| 🔴 D1 – Projeto da unidade: Cadastro orientado a objetos | Projeto integrador da aula |
| 🔴 D3 – Folha de pagamento polimórfica | Seção 4.5 (ponteiros para a base, `override` e destrutor virtual) e Exemplo 27B |
| 🔴 D4 – Classe `Fracao` com operadores sobrecarregados | Seção 4.6 e Exemplo 28B |
| 🔴 D5 – Pilha genérica e verificador de parênteses | Seção 4.7 e Exemplo 30B |

### Depois da Aula 9: unidade 5

As atividades estão em [`unidade-05/exercicios.md`](../unidade-05/exercicios.md).

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F1 – Notas em um `vector`: `sort` e `count_if` | Atividade 1 da aula e Exemplo 32 |
| 🟢 F2 – Separando o nome: `find` e `substr` | Atividade 3 da aula e Exemplo 33 |
| 🟢 F4 – Alunos por código em um `std::map` | Atividade 2 da aula e Exemplo 31 |
| 🟢 F5 – Gravando e lendo um arquivo texto | Atividade 4 da aula e Exemplo 34 |
| 🟡 I1 – `map` × `unordered_map`: contando palavras | Atividade 2 da aula e Exemplo 31 |
| 🟡 I4 – Lendo um CSV com linhas inválidas | Seções 5.3 e 5.4 (`find`, `substr` e `fstream`) |
| 🟡 I5 – `std::list` e iteradores: remover, inserir e ordenar | Seções 5.1 e 5.2 (iteradores e `list`) |

### Depois da Aula 10: unidade 5

| Atividade | Combina com |
|-----------|-------------|
| 🟢 F3 – Organizando funções em namespaces | Atividade 5 da aula e Exemplo 35 |
| 🟡 I2 – Filtros com lambdas: captura por valor e por referência | Atividade 6 da aula e Exemplo 36 |
| 🟡 I3 – `unique_ptr`, `shared_ptr` e `weak_ptr` em ação | Atividade 7 da aula e Exemplo 37 |
| 🔴 D1 – Projeto da unidade: Cadastro de alunos | Projeto integrador da aula |
| 🔴 D2 – Ranking de palavras de um texto | Seções 5.1, 5.3 e 5.4 (`map`, strings e arquivo) e a lambda do `sort` (5.6) |
| 🔴 D3 – Árvore de tarefas: `shared_ptr` e `weak_ptr` sem ciclos | Seção 5.7 e Exemplo 37 |
| 🔴 D4 – Relatório de vendas só com algoritmos da STL | Seções 5.2 e 5.6 (algoritmos com lambdas) |
| 🔴 D5 – Analisador de arquivo de log | Seções 5.3, 5.4 e 5.6 (strings, arquivo e `sort` com lambda) |

## Como trazer as aulas novas para a sua cópia

Quando o professor avisar que há aula nova, na sua cópia do repositório:

```bash
git fetch professor
git checkout professor/main -- aulas
```

Detalhes (inclusive como configurar o remoto `professor`) em [COMO-OBTER-AS-ATIVIDADES.md](../COMO-OBTER-AS-ATIVIDADES.md).
