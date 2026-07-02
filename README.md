# Exercício Integrador: Central de Alertas

**Autor:** Gui Rocha  
**Disciplina:** POO - 2026.1  

Este repositório contém a solução do "Exercício Integrador: Central de Alertas". [cite_start]O projeto foi desenvolvido em C++17 com o objetivo de unificar os principais conceitos de Orientação a Objetos exigidos na especificação: interface pura, classes abstratas, herança, polimorfismo dinâmico e ponteiros inteligentes[cite: 10].

Abaixo está o detalhamento de como a arquitetura do código soluciona as demandas do enunciado:

## 1. Interface Pura e Destrutor Virtual
[cite_start]O projeto inicia com a definição da classe `formatavel`[cite: 49]. [cite_start]Conforme a especificação para uma "interface pura", ela atua apenas como um contrato, não possuindo estado (atributos) ou implementações base[cite: 16, 17, 53]. [cite_start]Ela contém o método virtual puro `formatar()`, obrigando as classes derivadas a implementá-lo [cite: 19, 50][cite_start], além de um destrutor virtual garantindo o descarte seguro em cascata[cite: 51].

## 2. Classe Abstrata, Estado e Tratamento de Erros
[cite_start]A classe base `alerta` herda de `formatavel` e funciona como uma "classe abstrata" por manter o método `tipo()` como virtual puro[cite: 54, 55]. [cite_start]Ao contrário da interface, esta classe possui "estado" através dos atributos privados `origem_` e `severidade_`[cite: 23, 25]. [cite_start]O construtor é responsável por validar as regras de negócio, lançando uma exceção (`std::invalid_argument`) caso a severidade informada não esteja entre 1 e 3[cite: 28, 55].

## 3. Padrão Template Method
[cite_start]Para garantir a padronização das mensagens no console, a classe `alerta` implementa o método `exibir()` marcado expressamente como "NÃO-VIRTUAL"[cite: 30, 55]. [cite_start]Utilizando o padrão "Template Method", esse método dita a estrutura exata da saída esperada (`[tipo()] origem_: formatar()`), mas delega o preenchimento dessas informações aos métodos virtuais que serão resolvidos em tempo de execução pelas subclasses[cite: 26, 55].

## 4. Herança, Sobrescrita e o modificador Final
[cite_start]O sistema possui três especializações principais: `alerta_info`, `alerta_aviso` e `alerta_critico`[cite: 38, 39]. Todas utilizam `override` para sobrescrever `tipo()` e `formatar()`[cite: 127]. O detalhe técnico exigido é a restrição da classe `alerta_critico`, que é marcada explicitamente como `final`, bloqueando qualquer possibilidade de herança futura a partir dela[cite: 40, 74].

## 5. Polimorfismo Dinâmico e Ponteiros Inteligentes
[cite_start]O gerenciamento dos alertas é centralizado na classe `central`, que armazena os objetos através de um `std::vector<std::unique_ptr<alerta>>`[cite: 91]. [cite_start]Essa abordagem atende à exigência de aplicar "polimorfismo dinâmico" sem o uso de `new/delete` manuais[cite: 10, 127, 129]. [cite_start]Ao utilizar `std::move` no método de registro, garantimos a transferência de posse segura (recebimento por valor) para dentro da central [cite: 93, 129][cite_start], que pode então iterar a coleção chamando `exibir()` para cada elemento polimórfico[cite: 127, 129].

## Compilação e Execução
[cite_start]O projeto utiliza CMake e obedece às restrições de compilação sem warnings (-Wall -Wextra) e com a verificação de memória ativada (-fsanitize)[cite: 129].

```bash
mkdir build
cd build
cmake ..
make
./central_alertas