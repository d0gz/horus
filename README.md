# Horus

O Horus gera diagramas de um projeto Java Spring com Maven a partir das fontes que o próprio projeto já mantém: o `pom.xml` e o código-fonte. A saída é texto (Mermaid e PlantUML), então pode ser versionada junto com o código e gerada de novo sempre que o projeto mudar.

O Horus estende o [Assis](https://github.com/masmangan/assis), que gera o diagrama de classes UML.

> Princípio: o que as fontes não sustentam não é desenhado. O que é incerto aparece marcado, e o que fica de fora é registrado em comentários no próprio arquivo gerado.

## Diagramas

| Modo | Diagrama | Fonte | Arquivo gerado |
|---|---|---|---|
| `class` | Classes (UML) | código-fonte | `class-diagram.puml` |
| `er` | Entidades (ER) | classes `@Entity` (JPA) | `entity-diagram.mmd` |
| `dependencias` | Dependências diretas | `pom.xml` | `dependencies.mmd` |
| `dependencias-completo` | Dependências agrupadas por categoria | `pom.xml` | `pom.mmd` |
| `reator` | Módulos de um projeto multimódulo | `pom.xml` | `reator.mmd` |
| `c2` | Contêineres (nível 2 do Modelo C4) | `pom.xml` | `c2.mmd` |

Os arquivos `.mmd` abrem no [Mermaid Live Editor](https://mermaid.live), no GitHub e em editores com suporte a Mermaid.

## Requisitos

- Java 17 ou superior
- Maven 3

## Compilar

```bash
mvn package
```

O executável fica em `horus-cli/target/`.

## Usar

```bash
java -jar horus-cli/target/horus-cli-<versao>.jar <pasta-do-projeto> [opcoes]
```

Sem `--modo`, gera os diagramas de classes, de entidades, de dependências, de dependências por categoria e de contêineres. Por padrão, os arquivos vão para `docs/diagrams/src/`.

Exemplos:

```bash
# diagrama de contêineres
java -jar horus-cli.jar meu-projeto --modo=c2

# diagrama de entidades, inferindo relações pelo tipo do identificador (linhas pontilhadas)
java -jar horus-cli.jar meu-projeto --modo=er --inferred

# dependências por categoria, com um catálogo do usuário, gravando em outra pasta
java -jar horus-cli.jar meu-projeto --modo=dependencias-completo --catalogo=catalogo.txt -d saida
```

| Opção | Para que serve |
|---|---|
| `--modo=<modo>` | Diagrama a gerar (tabela acima) |
| `--catalogo=<arquivo>` | Catálogo do usuário (modos `er`, `dependencias-completo` e `c2`) |
| `--inferred` | Só no modo `er`: infere relações pelo tipo do identificador |
| `--bancos=compartilhado\|por-modulo` | Só no modo `c2`: um banco compartilhado (padrão) ou um por módulo |
| `--source-path <caminho>` | Onde estão os fontes Java |
| `-d <pasta>` | Onde gravar os diagramas |
| `--help`, `--version` | Ajuda e versão |

## Catálogo do usuário

O catálogo é um arquivo de texto, com uma operação por linha, que completa ou corrige o que as fontes não dizem. Ele é lido a cada execução e não altera a tabela de categorias da ferramenta. Tudo o que vem do catálogo aparece como "(declarado)".

Exemplo para os modos `dependencias-completo` e `c2`:

```text
describe dependency | groupId:artifactId | categoria | cor | descricao
remove dependency   | groupId:artifactId
add container       | id | nome | tecnologia | descricao | tipo
add relationship    | origem | destino | tecnologia | descricao
remove container    | id
remove relationship | origem | destino
```

O fim do `c2.mmd` lista, em comentários, os ids dos contêineres e as dependências não identificadas, cada uma com a linha pronta para copiar no catálogo.

Exemplo para o modo `er`:

```text
add entity       | Owner
add attribute    | Visit | String | notes | nullable
add relationship | AuditLog | Visit | many-to-one | visit
```

## Módulos

| Módulo | Função |
|---|---|
| `assis-core` | Diagrama de classes (Assis) |
| `assis-cli` | Linha de comando do Assis |
| `assis-pom` | Leitura do `pom.xml`: dependências, reator e contêineres (C2) |
| `assis-er` | Diagrama de entidades |
| `horus-cli` | Linha de comando única do Horus |
| `assis-by-example` | Exemplos do Assis |

## Limitações

- Só Java com Maven. O `pom.xml` é lido como foi declarado, sem resolver o POM efetivo nem as dependências transitivas.
- O C2 mostra o que o `pom.xml` declara. Comunicação que só existe em execução (por exemplo, chamadas HTTP entre serviços) e componentes fora do pom (como um front-end em outro repositório) precisam ser declarados no catálogo.
- O nível 3 do C4 (componentes) ainda não é gerado.

## Contexto

Trabalho de Conclusão de Curso em Ciência da Computação na PUCRS (2026), de Ricardo Rossa Batista e João Filipe Farah da Rocha, com orientação do Prof. Marco Aurélio Souza Mangan.

O uso de ferramentas de IA no desenvolvimento está descrito em [AI_ASSISTANCE.md](AI_ASSISTANCE.md).

## Licença

[MIT](LICENSE).
