# Comunicação cliente-servidor em TCP

Trabalho da faculdade (Análise e Desenvolvimento de Sistemas) de Comunicação de Dados: um servidor e um cliente Java que trocam mensagens por **socket TCP** na porta 12345, com `ServerSocket`, `Socket`, `BufferedReader` e `PrintWriter`.

```
Cliente                             Servidor
  ── conecta em localhost:12345 ──►  accept()
  ── "Olá, servidor!" ────────────►  reader.readLine()
  ◄── "Mensagem recebida com sucesso!"  writer.println()
  fecha                                fecha e espera o próximo cliente
```

O servidor aceita conexões em loop e atende uma por vez, fechando o socket a cada mensagem. O cliente envia uma mensagem fixa e imprime a resposta.

## Rodar

Em dois terminais:

```bash
# terminal 1 — servidor
cd src && javac Server.java && java Server

# terminal 2 — cliente
cd src && javac Client.java && java Client
```

O cliente usa `localhost` fixo; para testar em outra máquina, troque `hostname` em `src/Client.java`.

## Estrutura

- `src/Server.java`, `src/Client.java` — os dois programas
- `bin/` e `.class` em `src/` — resíduos de compilação da IDE

> Trabalho acadêmico do curso de ADS. O contexto acadêmico aparece também no README do perfil.
