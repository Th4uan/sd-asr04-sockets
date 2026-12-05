# ASR 04 | Calculadora remota com sockets

O ponto de partida foi o [ClientServerBasics 2.0](https://github.com/professorfabio/ClientServerBasics-2.0), que envia texto sobre TCP e o devolve com um sufixo. Nesta versão o servidor interpreta a requisição e executa soma, subtração, multiplicação ou divisão. Um único pedido pode incluir várias operações, e a resposta mantém a ordem. Uma operação inválida tem um erro próprio e as demais continuam.

Use Python 3. Em dois terminais, dentro desta pasta:

```sh
python3 server.py
python3 client.py add:2:3 subtract:9:2 multiply:6:7 divide:7:2 divide:7:0
```

Os quatro resultados válidos são 5, 7, 42 e 3,5. A última operação retorna “divisão por zero”. A requisição é um objeto JSON com uma lista `operations` de objetos com campos `op`, `a` e `b`. Cada mensagem termina com uma quebra de linha. O servidor processa um pedido por conexão, sequencialmente, e devolve um quadro com a lista `results`.

Em duas máquinas da rede de laboratório, passe o IPv4 da máquina servidora em `--host` nos dois comandos, usando a mesma porta com `--port`. O padrão local usa 127.0.0.1.

Código local para revisão. A entrega pede o endereço do repositório no campo de texto do Turing.
