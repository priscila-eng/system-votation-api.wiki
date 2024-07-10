

## Desenvolvedores do projeto

- Alan Henrique Rangel Ferreira    - 190101270
- Alexandre Freitas Souza          - 212008375
- Bianca Neves da Silva            - 231013583
- Guilherme Ribeiro de Macedo      - 170162354
- Priscila Angel Rodrigues Silva   - 190094699

## Tarefas Realizadas Pelo Grupo
[Divisão das tarefas realizadas pelo grupo](https://docs.google.com/document/d/1P6isLxYLdOS10XbM5EdW45LyMYztqCcFKEa5t8C88gY/edit?usp=drivesdk)

## Slides
[Slide do projeto](https://www.canva.com/design/DAGKZ7XB6kM/_RB3bEVST3jmy_XJ32gHbw/edit?utm_content=DAGKZ7XB6kM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

![Ladeira Vote](https://ibb.co/j5W387Y)Welcome to the LadeiraSecurityVote wiki!

## Histórico e Versões da linguagem
Rust é uma linguagem de programação multiparadigma compilada desenvolvida pela Mozilla. A linguagem surgiu como um projeto pessoal de Graydon Hoare, que conseguiu apoio da organização em 2009 e o anunciou em 2010. Ela foi projetada para ser “segura, concorrente e prática”, mas, ao contrário de outras linguagens seguras, Rust não utiliza um coletor de lixo. Além disso, Rust possui suporte nativo ao WebAssembly, o que a torna uma escolha popular para o desenvolvimento de aplicações web de alto desempenho.

### Histórico
- O desenvolvimento de Rust começou em 2006, como um projeto pessoal de Graydon Hoare. Em 2009, a Mozilla reconheceu o projeto da linguagem e começou a patrocinar seu desenvolvimento. Em 2010, o projeto foi anunciado publicamente e o primeiro commit no repositório oficial foi feito.
- Em 2012, foi lançada a primeira versão pública de Rust, a versão 0.1, que começou a atrair a atenção da comunidade de desenvolvedores devido às suas características de segurança e performance.
### Compilador
- Nos primeiros anos de desenvolvimento, Rust usava um compilador original escrito em **OCaml**. Este compilador serviu como uma ferramenta de prototipagem rápida.
- Em 2011, a equipe decidiu reescrever o compilador em Rust. Este novo compilador, chamado **rustc**, substituiu a versão em OCaml. Ele conseguiu compilar-se pela primeira vez em 2011 e utiliza o **LLVM** como back-end. Foi lançada pela primeira vez uma versão numerada pré-alfa em 2012. Rust 1.0, a primeira versão estável, foi lançada em 15 de maio de 2015.
### Versões da linguagem
- Rust 1.0 (Maio de 2015): Esta versão marcou o lançamento da primeira versão estável de Rust. Com o lançamento do Rust 1.0 e do Rust 2015, a equipe se comprometeu com a compatibilidade com versões anteriores, garantindo uma base sólida para as pessoas construírem projetos em cima. Como é a edição padrão, não há como portar seu código para o Rust 2015; ele simplesmente é .

- Rust 1.15 (Fevereiro de 2017): Introduziu melhorias significativas no compilador, tornando-o mais rápido e eficiente. Esta versão também introduziu o suporte para compilação incremental, que permite compilar código de maneira mais rápida e eficiente.

- Rust 1.26 (Maio de 2018): Adicionou suporte para o uso de impl Trait, tornando a escrita de código genérico mais fácil e flexível.

- Rust 1.31 (Dezembro de 2018): Lançamento da edição 2018, introduziu mudanças no sistema de caminho e módulo, para simplificar o sistema de módulos e deixar mais claro o que está acontecendo.

- Rust 1.39 (Novembro de 2019): Introduziu as palavras-chaves async/await, facilitando a escrita de código assíncrono.

- Rust 1.45 (Julho de 2020): Melhorou a integração com o sistema de tipos e introduziu novas funcionalidades de ergonomia, facilitando ainda mais o desenvolvimento em Rust.
- Rust 1.56 (Outubro de 2021): A Rust 2021 Edition contém várias mudanças que trazem novos recursos e mais consistência à linguagem. Adições ao prelude (TryInto, TryFrom e FromIterator), array.into_iter() muda o significado de ser a chamada para IntoIterator::into_iter, entre outros aprimoramentos no compilador e na linguagem, e novos recursos para facilitar a manutenção de código de grandes projetos.
- Rust 1.82 (programada para ser lançada em outubro de 2024): Adições ao prelude (future, IntoFuture). O static_mut_refslint será um erro grave que não poderá ser desabilitado, isto impedirá que uma referência compartilhada ou mutável seja tomada para um static mut, entre outras mudanças que ainda estão em processo de desenvolvimento. 
## Projeto
O **System Votation** é um sistema de votação segura desenvolvido em Rust e utilizando tecnologia de blockchain. O objetivo deste projeto é garantir que cada voto seja único, seguro e registrado de forma imutável, permitindo um processo seguro de votação. O sistema é executado em um ambiente Docker, o que facilita a configuração, a implantação e a escalabilidade.
### Premissas
- Desenvolvimento de um sistema de votação baseado em blockchain usando Rust.
- Garantia de que cada eleitor possa votar apenas uma vez.
- Implementação de eleições com múltiplas opções de voto.

### Usuário Característico
O **Sistema de Votação** é destinado a:
- **Administradores de Eleição:** Responsáveis por criar e gerenciar eleições, definindo opções de voto e monitorando o processo eleitoral.
- **Eleitores:** Indivíduos que participam das eleições.

### Domínio
O sistema atende a instituições e grupo de pessoas que necessitam realizar eleições seguras e confiáveis, com integridade e transparência no processo de votação.

## Construtores
Em Rust, a linguagem não possui um conceito de construtores como encontrado em outras linguagens orientadas a objetos, como C++ ou Java. Em vez disso, a prática comum é utilizar uma função associada chamada new para criar novas instâncias de estruturas. Essa função new é definida dentro da implementação (impl) da estrutura e retorna uma nova instância dela. A função new não necessita de um parâmetro self, pois ela é chamada no contexto do tipo e não de uma instância específica.

Construtores Padrão
Rust oferece suporte a construtores padrão através do uso do trait Default. Quando um tipo implementa o trait Default, ele pode ser instanciado com valores padrão predefinidos. A implementação de Default envolve a definição de uma função default que retorna uma nova instância da estrutura com valores padrão.

Além disso, se todos os campos de uma estrutura implementarem Default, a própria estrutura pode derivar automaticamente o trait Default, o que simplifica a criação de instâncias com valores padrão.

Convenção new e Default
É uma prática recomendada em Rust que os tipos implementem tanto a função new quanto o trait Default, se for possível. A função new é uma convenção amplamente adotada e esperada pelos desenvolvedores Rust, e sua presença facilita a criação de novas instâncias de tipos. Quando o construtor básico não precisa de argumentos, ele deve ser implementado, mesmo que funcione da mesma maneira que a função default.

Vantagens da Implementação de Default
Implementar ou derivar o trait Default traz a vantagem de tornar o tipo compatível com várias funções da biblioteca padrão de Rust que exigem uma implementação Default. Isso inclui, por exemplo, as funções *or_default, que permitem criar valores padrão de forma conveniente e segura.

## Paradigmas da linguagem
Rust é uma linguagem de programação que combina paradigmas de programação imperativa, funcional e orientada a objetos, foi projetado para superar algumas das limitações e problemas comumente encontrados em C, especialmente no que diz respeito à segurança da memória e ao gerenciamento de recursos.
### Rust x C
- Rust tem um sistema de tipos robusto, garante a segurança da memória em tempo de compilação. Isso significa que muitas classes de erros comuns em C, como vazamentos de memória e ponteiros nulos, são prevenidos antes mesmo de o programa ser executado.
- Em C, o gerenciamento de memória é manual. O programador é responsável por alocar e desalocar memória usando funções como **malloc** e **free**. Isso pode levar a erros de uso após liberação (use-after-free), e vazamentos de memória.
```Rust
fn main() {
    let x = vec![1, 2, 3];
}
```
```C
int main() {
    int *x = malloc(3 * sizeof(int));
    free(x);
}
```
- Rust facilita a escrita de código concorrente seguro, pois garante que múltiplos threads não possam modificar dados ao mesmo tempo, a menos que explicitamente permitido.
-  A concorrência em C é gerida manualmente, geralmente usando bibliotecas como pthreads. Isso exige um cuidado extra para evitar condições de corrida e outros problemas de concorrência.
(colocar algum exemplo de codigo)
- Rust fornece abstrações de alto nível, como pattern matching, traits, e enums.
- C oferece um conjunto de abstrações mais básico e menos expressivo. Estruturas e funções são os principais meios de abstração em C.
```Rust
enum VoteOption {
    Option1,
    Option2,
}

fn process_vote(option: VoteOption) {
    match option {
        VoteOption::Option1 => println!("Vote for Option 1"),
        VoteOption::Option2 => println!("Vote for Option 2"),
    }
}
```

```C
enum VoteOption { Option1, Option2 };

void process_vote(enum VoteOption option) {
    switch (option) {
        case Option1:
            printf("Vote for Option 1\n");
            break;
        case Option2:
            printf("Vote for Option 2\n");
            break;
    }
}
```
No projeto, foi utilizado estruturas de dados como Election e Vote, que beneficiam das abstrações de alto nível de Rust. Exemplo da estrutura:
```Rust
use std::collections::HashSet;

pub struct Election {
    pub election_id: String,
    pub vote_options: HashSet<String>,
}

impl Election {
    pub fn new(election_id: String, vote_options: HashSet<String>) -> Self {
        Self {
            election_id,
            vote_options,
        }
    }
}
```
Em C, a mesma estrutura seria mais verbosa e menos segura.
```C
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char* election_id;
    char** vote_options;
    int num_options;
} Election;

Election* create_election(char* election_id, char** vote_options, int num_options) {
    Election* election = (Election*)malloc(sizeof(Election));
    election->election_id = strdup(election_id);
    election->vote_options = vote_options;
    election->num_options = num_options;
    return election;
}
```
Em Rust, o sistema de tipos e o borrow checker ajudam a garantir que cada eleitor possa votar apenas uma vez e que todos os votos sejam válidos. Este tipo de verificação é muito mais difícil de implementar de forma segura em C, onde o programador deve confiar apenas na lógica e testes rigorosos.
## Avaliação da linguagem
### Vantagens do Rust
#### Segurança de memória
- Rust oferece segurança de memória em tempo de compilação, evitando erros comuns em C, como ponteiros nulos, uso após liberação e vazamentos de memória.
- No sistema de votação, a segurança de memória garante que as informações de votação e eleições sejam gerenciadas de forma segura sem riscos de corrupção de dados.
#### Concorrência 
- O modelo de concorrência de Rust, combinado com o sistema de tipos, previne condições de corrida e outros problemas relacionados à concorrência.
- A verificação de empréstimo (borrow checker) de Rust assegura que múltiplos threads possam operar simultaneamente no sistema de votação sem causar inconsistências nos dados.
#### Desempenho
- Rust oferece desempenho comparável ao C, sendo adequado para sistemas de alto desempenho e com recursos limitados.
- Essa vantagem na linguagem permitiria que o sistema de votação processasse rapidamente grandes volumes de dados de eleições e votos. 
#### Abstrações e expressividade
- Rust proporciona abstrações de alto nível, como enums e traits, facilitando a escrita de código.
- O uso de enums simplificou a lógica de processamento de votos, tornando o código mais legível.
### Desvantagens do Rust
- Rust tende a ter tempos de compilação mais longos em comparação com outras linguagens. A compilação do sistema de votação não ficou tão rápido, para levantar toda a estrutura e compilar todos os módulos, leva algum tempo.
### Avaliação no contexto do projeto
- A segurança de memória e a concorrência segura foram cruciais para garantir a integridade e confiabilidade do sistema de votação. 
- O desempenho eficiente de Rust é um benefício, permitindo processar rapidamente dados de eleições e votos.
- A curva de aprendizado e os tempos de compilação mais longos foram os principais desafios encontrados.

## Custo
Custos de Projetos com Rust e Blockchain
Os projetos desenvolvidos com Rust e tecnologias de blockchain podem incorrer em diversos tipos de custos, que podem variar dependendo da complexidade e dos requisitos específicos do projeto.
1. Custo de Aprendizado: Alto

Rust  requer familiaridade com conceitos avançados de segurança de memória e propriedade. Programadores com experiência em C/C++ podem encontrar a transição mais suave, mas iniciantes podem enfrentar um desafio maior devido à rigidez do sistema de tipos e à abordagem única de gerenciamento de memória.

2. Custo de Compilação: Moderado

O compilador de Rust realiza análises estáticas detalhadas, o que pode resultar em tempos de compilação mais longos em comparação com linguagens de tipagem dinâmica.

3. Custo de Execução: Baixo

Uma vez compilado, o código Rust é altamente eficiente e pode ser executado em diferentes plataformas sem a necessidade de uma máquina virtual específica.

4. Custo de Manutenção: Baixo

Com foco em segurança, Rust facilita a manutenção do código ao longo do tempo. Recursos como gerenciamento de dependências através do Cargo e garantias de segurança durante a compilação ajudam a minimizar problemas comuns de manutenção.


## Referências

- [How to build a blockchain in rust](https://blog.logrocket.com/how-to-build-a-blockchain-in-rust/)
- [Como construir uma blockchain do zero em Rust](https://pt.w3d.community/jhonattanfarias/como-construir-uma-blockchain-do-zero-em-rust-50ld)
- [The Rust Edition Guide](https://doc.rust-lang.org/edition-guide/introduction.html)