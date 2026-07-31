# mcp-hello-world — MCP Server MuleSoft (tool `say-hello`)

Aplicação Mule mínima que atua como **MCP Server** (Model Context Protocol) usando o
**MCP Connector** com transporte **Streamable HTTP**. Expõe uma única tool, `say-hello`,
que recebe um `name` e devolve uma saudação. É o *upstream* que o **Omni Gateway** vai
publicar e proteger como um MCP Server instance.

## Arquitetura da demo

```
Cliente MCP  ──►  Omni Gateway (AKS)  ──►  mcp-hello-world (este app)
(Claude/Inspector)   /mcp + políticas         tool: say-hello
```

## Pré-requisitos

- Anypoint Studio 7.x **ou** Anypoint Code Builder
- Mule Runtime **4.12.0** (EE) — última versão lançada
- JDK 17 e Maven 3.9+ (para build via linha de comando)
- Acesso ao Exchange da MuleSoft para baixar o MCP Connector

### Versões dos pacotes (mais recentes — junho/2026)

| Pacote | Versão | Observação |
|---|---|---|
| Mule Runtime | `4.12.0` | `minMuleVersion` no mule-artifact.json |
| MCP Connector | `1.5.0` | requer Mule 4.9.6+, JDK 17, MCP Protocol 2025-06-18 |
| HTTP Connector | `1.11.1` | a linha 1.11 exige Mule runtime 4.10.0+ |
| mule-maven-plugin | `4.10.0` | suporta Mule 4.12.0; Java 8/11/17/21; Maven 3.9.0–3.9.15 |

> Se precisar permanecer no **Mule 4.9 LTS**, troque o HTTP Connector para a linha
> `1.10.x` (a 1.11 não roda em 4.9) e mantenha o MCP Connector `1.5.0`.

## Estrutura

```
mcp-hello-world/
├── pom.xml
├── mule-artifact.json
└── src/main/
    ├── mule/mcp-hello-world.xml      # MCP server + tool say-hello + /health
    └── resources/
        ├── application.properties    # http.port, mcp.endpoint.path
        └── log4j2.xml
```

## A tool `say-hello`

| Campo | Valor |
|---|---|
| Nome | `say-hello` |
| Parâmetro | `name` (string, obrigatório) |
| Endpoint MCP | `http://<host>:8081/mcp` |
| Resposta | `Olá, <name>! Bem-vindo(a) ao MuleSoft Meetup — Omni Gateway no AKS. 🚀` |

## Rodando localmente

```bash
# build
mvn clean package

# rodar com o Mule Maven Plugin (runtime standalone) ou direto no Studio (Run As > Mule Application)
mvn mule:run
```

O servidor sobe em `http://localhost:8081/mcp`. Health-check em `http://localhost:8081/health`.

## Testando o MCP server

### Opção A — MCP Inspector (recomendado p/ demo)

```bash
npx @modelcontextprotocol/inspector
```

No Inspector, escolha **Transport: Streamable HTTP**, URL `http://localhost:8081/mcp`,
clique **Connect**, abra **Tools**, selecione `say-hello`, informe `{ "name": "Guilherme" }`
e execute. Você verá a saudação retornada.

### Opção B — Conectar via Claude Desktop / Cliente MCP

Aponte o cliente para o endpoint publicado pelo **Omni Gateway** (não diretamente para o
app), para passar pelas políticas de segurança. Veja o guia
`../GUIA-Omni-Gateway-AKS.md` (seção MCP).

## Deploy

Este app pode rodar em CloudHub 2.0, Runtime Fabric ou qualquer runtime Mule alcançável
pelo Omni Gateway. Para a demo, basta estar acessível pela rede do cluster AKS (ex.: outro
serviço no cluster, CloudHub 2.0, ou exposto via túnel). O Omni Gateway o referencia como
**Upstream URL** ao criar o MCP Server instance.

> Versões dos connectors (`pom.xml`) podem precisar de ajuste para a última disponível no
> Exchange. Confira em Exchange > "MCP Connector" e "HTTP Connector".
