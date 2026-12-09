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

Regras comuns aos dois catálogos:

- Os campos são separados por `|`, e os espaços em volta deles são ignorados.
- Linhas em branco e linhas que começam com `#` são ignoradas.
- Uma linha com problema não interrompe a execução: ela é ignorada e gera um aviso com o número da linha.

### Catálogo de dependências (modos `dependencias-completo` e `c2`)

| Operação | Formato | `dependencias-completo` | `c2` |
|---|---|---|---|
| Classificar dependência | `describe dependency \| groupId:artifactId \| categoria [\| cor [\| descricao]]` | sim | sim |
| Ignorar dependência | `remove dependency \| groupId:artifactId` | sim | sim |
| Acrescentar contêiner | `add container \| id \| nome [\| tecnologia [\| descricao [\| tipo]]]` | não | sim |
| Acrescentar relação | `add relationship \| origem \| destino \| tecnologia \| descricao` | não | sim |
| Remover contêiner | `remove container \| id` | não | sim |
| Remover relação | `remove relationship \| origem \| destino` | não | sim |

- **Categoria:** uma das categorias da ferramenta (`web`, `persistencia`, `seguranca`, `observabilidade`, `infraestrutura`, `teste`, `utilitario`, `nao-classificada`) ou um nome novo, que vira uma categoria nova.
- **Cor:** opcional, em hexadecimal (`#rgb` a `#rrggbbaa`). Em branco, a categoria mantém a cor que já tem.
- **Tipo de contêiner:** `externo` (padrão quando omitido), `interno`, `banco`, `mensageria` ou `interface`.
- **Ids:** os ids de contêiner só aceitam letras, dígitos e `_`. Na relação, `origem` e `destino` são ids de contêineres que já existem no diagrama ou que o catálogo acrescenta.
- **Relação:** a tecnologia e a descrição são obrigatórias. Uma relação acrescentada para um par que já existe substitui a relação derivada.
- **Linhas repetidas:** se a mesma dependência, contêiner ou relação aparece em mais de uma linha, vale a última.
- **Ordem de aplicação no `c2`:** primeiro `add container`, depois `add relationship`, `remove container` (que remove também as relações do contêiner) e `remove relationship`, qualquer que seja a ordem das linhas no arquivo.

Exemplo completo:

```text
# Classificação de dependências
describe dependency | org.springframework.boot:spring-boot-starter-web | web
describe dependency | com.example:pagamentos-client | Integracao | #fde68a | Cliente do gateway de pagamentos
describe dependency | org.projectlombok:lombok | utilitario

# Dependências que não devem aparecer
remove dependency | org.springframework.boot:spring-boot-devtools

# Contêineres que o pom.xml não mostra
add container | ext_frontend  | Front-end Web | Angular | Interface usada pelos clientes | interface
add container | ext_pagamento | Gateway de Pagamento | REST | Serviço de pagamentos de terceiros
add container | fila_eventos  | Fila de Eventos | RabbitMQ | Eventos entre os serviços | mensageria

# Comunicação que só existe em execução
add relationship | ext_frontend    | api_gateway   | HTTPS/JSON | Envia as requisições do usuário
add relationship | visits_service  | ext_pagamento | HTTPS/REST | Cobra as consultas
add relationship | visits_service  | fila_eventos  | AMQP       | Publica as consultas agendadas

# Correções no que foi derivado
remove container    | admin_server
remove relationship | api_gateway | discovery_server
```

Os ids de contêiner do exemplo (`api_gateway`, `visits_service` etc.) são ilustrativos. Os ids reais do seu projeto estão listados em comentários no fim do `c2.mmd`. Esses comentários também listam as dependências não identificadas, cada uma com a linha `remove dependency` pronta para copiar no catálogo, e as linhas do catálogo que foram aplicadas ou ignoradas.

O formato antigo de classificação, sem o prefixo `describe dependency` (`groupId:artifactId | categoria | cor | descricao`), ainda é aceito.

### Catálogo de entidades (modo `er`)

| Operação | Formato |
|---|---|
| Acrescentar entidade | `add entity \| Nome [\| tabela]` |
| Acrescentar atributo | `add attribute \| Entidade \| tipo \| nome [\| marcadores]` |
| Acrescentar relação | `add relationship \| Origem \| Destino \| cardinalidade \| rotulo [\| marcadores]` |
| Remover entidade | `remove entity \| Nome` |
| Remover atributo | `remove attribute \| Entidade \| nome` |
| Remover relação | `remove relationship \| Origem \| Destino \| rotulo` |

- **Marcadores de atributo** (separados por vírgula): `pk`, `fk`, `nullable` e `column=<nome-da-coluna>`. Um `?` no fim do tipo (`String?`) também marca o atributo como opcional. Uma chave primária nunca é opcional.
- **`column=`:** o diagrama mostra o atributo com o nome da coluna no banco, e o nome do campo Java fica num comentário `%%` logo acima. Por exemplo, `add attribute | AuditLog | Long | visitId | fk, column=visit_id` gera `Long visit_id FK`. Se o nome da coluna for igual ao do atributo, o marcador não muda nada.
- **Cardinalidade:** `many-to-one`, `one-to-many`, `one-to-one` ou `many-to-many`. Maiúsculas, hífens e sublinhados não importam, então `ManyToOne` e `many_to_one` também são aceitos.
- **Marcadores de relação** (separados por vírgula):
  - `required`: a relação é obrigatória. Só vale para `many-to-one` e `one-to-one`.
  - `dotted`: a linha é desenhada pontilhada, como as relações inferidas.

Exemplo completo:

```text
# Entidades que não são @Entity no código
add entity | AuditLog | audit_log
add entity | Owner

# Atributos
add attribute | AuditLog | Long          | id         | pk
add attribute | AuditLog | LocalDateTime | createdAt  | column=created_at
add attribute | AuditLog | Long          | visitId    | fk, column=visit_id
add attribute | Visit    | String        | notes      | nullable
add attribute | Visit    | String?       | observacao

# Relações
add relationship | AuditLog | Visit | many-to-one  | visit | required
add relationship | Owner    | Pet   | one-to-many  | pets
add relationship | Vet      | Visit | many-to-many | visits | dotted

# Correções no que foi derivado
remove attribute    | Pet  | internalCode
remove relationship | Pet  | Owner | owner
remove entity       | BaseEntity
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
- O diagrama de entidades só funciona com código que usa as anotações JPA (`@Entity`, `@Id`, `@ManyToOne` etc.). Entidades mapeadas de outra forma (XML do JPA, Spring Data JDBC, MongoDB, SQL escrito à mão) não aparecem e precisam ser declaradas no catálogo.
- O diagrama de entidades não trata herança: `@MappedSuperclass`, `@Inheritance` e `extends` entre entidades são ignorados, então os atributos herdados de uma superclasse não aparecem na subclasse. Eles podem ser acrescentados no catálogo.

## Contexto

Trabalho de Conclusão de Curso em Ciência da Computação na PUCRS (2026), de Ricardo Rossa Batista e João Filipe Farah da Rocha, com orientação do Prof. Marco Aurélio Souza Mangan.

## Licença

[MIT](LICENSE).
