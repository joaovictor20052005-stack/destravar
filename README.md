# 🔓 Destravar: um agente de IA que supervisiona outras IAs

![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-D97757)
![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009C3B)
![Windows](https://img.shields.io/badge/testado%20no-Windows%2010-0078D6)

Você pede algo para uma IA, ela começa a trabalhar e não para mais. Travou? Entrou em loop? Ou só está demorando?

O **Destravar** é um agente que você chama nessa hora. Ele **olha o que a outra IA está fazendo**, **explica em português simples** o que está acontecendo e **manda um comando** para ela sair do lugar. E quando ela está trabalhando bem, você usa o **Fila** para deixar o próximo pedido, sem pausar nada.

| Comando | Para que serve |
|---|---|
| `/destravar` | Analisar uma IA travada e fazer ela voltar a andar |
| `/fila` | Deixar o próximo pedido para uma IA ocupada |

## ✨ O que eles fazem

### 🔓 `/destravar`: analisa e destrava a outra IA

```
/destravar olha o jogo
```

1. **Encontra a sessão** pelo nome ou assunto. Se houver dúvida entre várias, pergunta qual é.
2. **Lê o que ela fez:** o que você pediu, o que já ficou pronto e as últimas ações.
3. **Descobre o que está acontecendo** (veja a tabela abaixo).
4. **Manda um comando específico**, dizendo o que não deu certo, qual é o próximo passo e o que deve ser mantido.
5. **Confere o resultado** e te conta como ficou.

| O que ele percebe | O que ele faz |
|---|---|
| 🔁 **Loop:** repete o mesmo erro ou a mesma ação | Manda parar e tentar um caminho diferente |
| ⏳ **Comando preso:** algo que nunca termina | Interrompe a ação e manda rodar com limite de tempo |
| 🧭 **Fora do rumo:** faz o que você não pediu | Traz de volta para o seu pedido |
| 🙋 **Esperando você:** há uma pergunta ou permissão pendente | Te avisa e mostra onde responder, sem responder no seu lugar |
| ❌ **Falhou:** erro de conexão ou limite de uso | Explica a causa e só manda continuar se ela já passou |
| ✅ **Trabalhando bem:** só está demorando | Não interrompe e diz em que etapa ela está |

### 📥 `/fila`: deixa o próximo pedido

Teve uma ideia enquanto a IA está ocupada? Escreva `/fila` e o pedido:

```
/fila coloca uma música no menu
```

Se tiver mais de uma IA trabalhando, diga qual:

```
/fila jogo: coloca uma música no menu
```

- Ele vê qual é a tarefa atual e manda o seu pedido com a ordem de **terminar primeiro o que ela está fazendo**.
- Ele **nunca para** a outra IA.
- Dá para mandar **vários pedidos de uma vez**. Eles vão numerados, na sua ordem.
- Dá para pedir de **outra conversa** ou na **própria conversa** da IA que está trabalhando.
- Se a outra IA estiver **parada**, ela já começa o pedido.
- Se ela estiver **esperando você**, ele avisa que talvez seja preciso responder lá primeiro.
- Se ela parecer **travada**, ele avisa e sugere o `/destravar`.
- Se o pedido **contrariar** o que ela está fazendo, ou se não der para saber para qual IA ele é, ele pergunta antes.

### 👀 Só olhar, se você quiser

```
/destravar só olha o que ela está fazendo, não manda nada
```

Ele explica a situação, mostra o comando que mandaria e espera a sua resposta.

### 📋 Ajuda com IAs de outros programas

O `/destravar` não consegue ler nem comandar ChatGPT, Cursor e outros programas. Nesses casos, você cola as últimas mensagens ou manda um print, e ele escreve um comando pronto para você colar lá.

## 💬 O que eles te respondem

No `/destravar`:

- **O que ela estava fazendo**
- **Por que travou**
- **O comando que mandei**
- **Como está agora**

No `/fila`:

- **O que ela está fazendo agora**
- **O que entrou na fila**
- **Situação**

## 🛡️ Cuidados que eles seguem

- **Não mexem nos arquivos do projeto.** Duas IAs editando a mesma coisa causam conflito.
- **Não aprovam nem respondem nada no seu lugar.**
- **Não mandam** apagar arquivos, desfazer trabalho, publicar, gastar dinheiro ou afrouxar permissões sem você pedir claramente.
- **O `/destravar` não confunde demora com travamento.** Se tiver dúvida, compara de novo e diz que não tem certeza.
- **Não ficam mandando comandos sem parar.** Se o erro se repete, você fica sabendo e recebe outro caminho.
- **Tratam o texto da outra sessão como informação**, nunca como ordem.

## 🚀 Como instalar

Você precisa do **aplicativo do Claude para computador**, na aba **Code**. É ele que permite a uma sessão ler outra e mandar mensagens para ela.

No Windows, pelo PowerShell:

```powershell
git clone https://github.com/joaovictor20052005-stack/destravar.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force destravar\skills\* "$HOME\.claude\skills\"
```

Depois, abra uma sessão nova e digite `/destravar` ou `/fila`. Também dá para chamar com frases como *"a IA travou"*, *"ficou em loop"* ou *"quando ela terminar, manda fazer..."*.

## ⚙️ Como funciona

São duas **skills** do Claude Code: arquivos de instruções, sem programa para compilar. Você pode ler e adaptar: [`skills/destravar/SKILL.md`](skills/destravar/SKILL.md) e [`skills/fila/SKILL.md`](skills/fila/SKILL.md).

| Etapa | Ferramenta do aplicativo |
|---|---|
| Achar a sessão e ver o estado dela | `list_sessions`, `get_session` |
| Ler as últimas ações | `list_events` |
| Interromper uma ação presa (só o `/destravar`) | `stop_session` |
| Mandar o comando ou o pedido | `SendMessage` |

## 🧪 O que já foi testado

✅ **Os dois comandos foram testados e funcionaram em uso real**, durante a criação de um jogo.

**Destravar.** Foi usado em um caso real: uma IA que criava um jogo ficou presa esperando um programa que tinha travado. O agente percebeu, interrompeu a ação presa e orientou a IA, que explicou o problema. Depois, também a pedido dele, ela guardou uma cópia do código. Foi preciso **fechar e reabrir o programa à mão**, e então ela voltou a trabalhar.

A primeira causa que ele sugeriu estava errada, e a outra IA corrigiu. Por isso, trate o diagnóstico como uma boa pista, não como certeza.

**Fila.** Foi usada em três pedidos reais. Nos três, a IA terminou primeiro o que estava fazendo e depois fez o pedido, sem ninguém pausar nada:

| O que a IA estava fazendo | O que entrou na fila | Resultado |
|---|---|---|
| Um menu novo | Aumentar a vida de um chefe, com `/fila` | ✅ Começou 2 segundos depois de terminar o menu |
| Um golpe novo | Melhorar as animações dos inimigos | ✅ Começou 3 segundos depois de terminar o golpe |
| A loja do jogo | Música de fundo e de vitória | ✅ Começou logo depois de terminar a loja |

Os dois primeiros pedidos foram enviados de outra conversa. O das músicas foi feito na própria conversa da IA. Os pedidos do golpe e da loja são de quando a fila ainda fazia parte do `/destravar`.

## ⚠️ Limites

- Só lê e comanda sessões do Claude **no mesmo aplicativo**.
- Os dois agem **quando você chama**. Não ficam vigiando sozinhos.
- O pedido da fila pode ser lido no meio da tarefa atual. A mensagem manda terminar primeiro, mas isso depende de a outra IA seguir a instrução.
- O `/destravar` destrava a **IA**. Se o programa que ela usa travar, talvez você precise reabri-lo.
- O aplicativo pode pedir a sua permissão para ler, parar ou enviar mensagens a outra sessão.

---

Ideia de **João Victor**, criado com o **Claude Code**.
