# Exercício Integrador: Central de Alertas

**Autor:** Gui Rocha  
**Disciplina:** POO - 2026.1  

[cite_start]Este repositório contém a implementação do "Exercício Integrador: Central de Alertas"[cite: 1, 3], desenvolvido em C++17. [cite_start]O projeto soluciona a proposta "integra todos os conceitos vistos nas aulas: interface pura, classe abstrata, herança, override, final, padrão Template Method e polimorfismo dinâmico via vector<unique_ptr<Base>>."[cite: 10].

Abaixo está o detalhamento de como a implementação atende a cada requisito do enunciado:

## 1. Interface Pura e Destrutor Virtual
* [cite_start]**Enunciado:** "1. formatavel interface pura" [cite: 49][cite_start], com "Método virtual puro: string formatar() const" [cite: 50] [cite_start]e "Destrutor virtual = default."[cite: 51]. [cite_start]"Sem atributos, sem implementação além do destrutor."[cite: 53].
* **Implementação:** A classe `formatavel` foi criada no arquivo `alerta.hpp` estritamente como uma interface (sem atributos), garantindo a base polimórfica segura através da declaração do `virtual ~formatavel() = default;`.

## 2. Classe Abstrata e Encapsulamento
* [cite_start]**Enunciado:** "2. alerta classe abstrata (herda formatavel)"[cite: 54]. [cite_start]Possui construtor que "lança std::invalid_argument se sev < 1 ou sev > 3"[cite: 55].
* **Implementação:** O arquivo `alerta.cpp` valida os limites da severidade diretamente no construtor. [cite_start]A classe é abstrata por herdar `formatar()` sem implementá-lo e por declarar o método "virtual puro" [cite: 55] de `tipo()`. [cite_start]Seus atributos permanecem protegidos sob o modificador `private`[cite: 55].

## 3. Padrão Template Method
* [cite_start]**Enunciado:** O método "exibir() const" [cite: 55] [cite_start]é do tipo "void NÃO-VIRTUAL"[cite: 55]. [cite_start]O enunciado exige: "Template Method: imprime '[tipo()] origem_: formatar()'"[cite: 55].
* **Implementação:** Na classe `alerta`, o método `exibir()` define o esqueleto do algoritmo de impressão. Ele não é virtual, impedindo sobrescritas, mas delega os detalhes internamente chamando dinamicamente `tipo()` e `formatar()`, implementados pelas subclasses derivadas.

## 4. Herança, Override e palavra-chave Final
* [cite_start]**Enunciado:** Para a classe "alerta_critico final" [cite: 67][cite_start], "tipo () override retorna 'CRITICO'." [cite: 71, 72] [cite_start]e "Classe marcada como final: não pode ser estendida."[cite: 74]. [cite_start]As classes "alerta_aviso" [cite: 75] [cite_start]e "alerta_info" [cite: 80] não são finais.
* **Implementação:** A declaração `class alerta_critico final : public alerta` garante o bloqueio exigido de extensão. Todas as três subclasses utilizam `override` para sobrescrever `tipo()` e `formatar()`, além de repassarem os níveis de severidade adequados (3, 2 e 1, respectivamente) ao construtor da classe base[cite: 70, 78, 82].

## 5. Polimorfismo Dinâmico e Gerenciamento de Memória
* [cite_start]**Enunciado:** "central gerencia o vetor de alertas" [cite: 89] [cite_start]através de "std::vector<std::unique_ptr<alerta>> alertas_"[cite: 91]. [cite_start]O método registrar "recebe por valor (move)"[cite: 93].
* **Implementação:** A gestão de memória é feita de forma segura sem vazamentos (`new`/`delete`), utilizando pontes inteligentes (`std::unique_ptr`). Em `central.cpp`, o método `registrar` realiza a transferência de posse via `std::move()`, e `exibir_todos()` itera pelo vetor invocando os comportamentos polimórficos de cada alerta registrado.

## Compilação e Execução
O projeto utiliza CMake e foi configurado para obedecer rigorosamente às flags estipuladas no Checklist do exercício.

```bash
mkdir build
cd build
cmake ..
make
./central_alertas
