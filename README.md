# Redes de Computadores II: sockets em Python

Programas cliente-servidor desenvolvidos na disciplina Redes de Computadores II da UFVJM. Cada exercício tem um servidor e um cliente que se comunicam por TCP ou UDP, usando só os módulos `socket`, `threading` e `logging` da biblioteca padrão do Python.

| Exercício | Protocolo | O que faz | Porta |
| --- | --- | --- | --- |
| [01-mensagem-tcp](01-mensagem-tcp) | TCP | O cliente envia uma mensagem. O servidor rejeita mensagens vazias, confirma o recebimento e atende cada conexão em uma thread própria. | 9898 |
| [02-eco-udp](02-eco-udp) | UDP | Cliente de eco interativo, com limite de 64 KB por mensagem e tempo de espera de 5 segundos pela resposta. | 9693 |
| [03-chat-tcp](03-chat-tcp) | TCP | Chat entre dois clientes. O servidor repassa cada mensagem para o outro cliente. | 9999 |
| [04-servidor-de-hora-tcp](04-servidor-de-hora-tcp) | TCP | Servidor de hora: `h` devolve a hora atual e `stop` encerra a conexão. Cada requisição é registrada em `log_info.log`. | 9197 |

Todos os servidores escutam apenas em `localhost`.

## Como rodar

Requisitos: Python 3.10 ou mais recente. Não há dependências externas.

Abra dois terminais na pasta do exercício. Inicie primeiro o servidor e depois o cliente:

```bash
cd 01-mensagem-tcp
python servidor.py   # terminal 1
python cliente.py    # terminal 2
```

O exercício 03 precisa de dois clientes, então abra três terminais. Digite `sair` para fechar o chat ou o cliente UDP.

## Equipe

Américo Lucas Pereira Vilefort, Rafael Meira de Menezes e Livia Moreira.
