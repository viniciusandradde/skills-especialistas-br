# Um especialista dentro do seu ChatGPT, Claude ou Gemini

Copie um texto, cole no chat e a IA passa a trabalhar como um especialista em vendas, conteúdo, finanças ou estudos, em português do Brasil. Ela pergunta primeiro e só depois escreve. É de graça e não precisa instalar nada.

Cada texto desses se chama **skill**. No Claude e no Gemini, o nome que aparece é "habilidade". As deste projeto foram pensadas para quem atende no WhatsApp, recebe por Pix, grava vídeo com o celular, dá aula ou cuida do próprio negócio.

> **Duas das 11 já estão prontas.** As outras saem de duas em duas, e cada uma só entra depois de testada. Abaixo do nome aparece a situação: pronta, próxima ou na fila. Enquanto uma skill não fica pronta, o nome dela leva à ficha com o que ela vai perguntar e entregar.

## Escolha a sua

### Marketing e vendas

| Skill | Quando usar e para quem serve |
|---|---|
| [copywriter-ofertas](docs/plano-do-catalogo.md#copywriter-ofertas)<br>Próxima | Você precisa vender em um texto: página, anúncio, bio ou panfleto.<br>*Para pequenos negócios, autônomos e profissionais de marketing.* |
| [atendimento-vendas-whatsapp](skills/atendimento-vendas-whatsapp/USO-NO-CHAT.md)<br>**Pronta** | O cliente perguntou o preço e sumiu, achou caro ou ficou de pensar.<br>*Para lojas, prestadores de serviço, clínicas e vendedores.* |
| [analista-trafego-pago](docs/plano-do-catalogo.md#analista-trafego-pago)<br>Na fila | Você paga anúncio e não sabe se está dando retorno.<br>*Para quem anuncia no Instagram, no Facebook ou no Google.* |
| [seo-negocios-locais](docs/plano-do-catalogo.md#seo-negocios-locais)<br>Na fila | Ninguém da sua cidade acha o seu negócio no Google.<br>*Para comércio, serviços e consultórios de bairro.* |

### Criação de conteúdo e escrita

| Skill | Quando usar e para quem serve |
|---|---|
| [roteirista-videos-curtos](docs/plano-do-catalogo.md#roteirista-videos-curtos)<br>Próxima | Você tem a ideia do vídeo e trava na hora de gravar.<br>*Para quem publica Reels, TikTok ou Shorts.* |
| [estrategista-youtube](docs/plano-do-catalogo.md#estrategista-youtube)<br>Na fila | O vídeo aparece para muita gente e quase ninguém clica.<br>*Para criadores, professores e empresas com canal.* |
| [humanizador-ptbr](skills/humanizador-ptbr/USO-NO-CHAT.md)<br>**Pronta** | O texto ficou com cara de robô.<br>*Para quem usa IA para escrever post, e-mail, proposta ou artigo.* |

### Negócios, finanças e gestão

| Skill | Quando usar e para quem serve |
|---|---|
| [cfo-de-bolso](docs/plano-do-catalogo.md#cfo-de-bolso)<br>Na fila | Você vende bem e não vê a cor do dinheiro.<br>*Para MEI, autônomos e pequenas empresas.* |
| [estrategista-apresentacoes](docs/plano-do-catalogo.md#estrategista-apresentacoes)<br>Na fila | A reunião está marcada e as ideias ainda estão soltas.<br>*Para gestores, consultores e quem vende por proposta.* |

### Produtividade e aprendizado

| Skill | Quando usar e para quem serve |
|---|---|
| [organizador-anti-sobrecarga](docs/plano-do-catalogo.md#organizador-anti-sobrecarga)<br>Na fila | Há coisa demais para fazer e você não sabe por onde começar.<br>*Para quem tem rotina corrida, com ou sem TDAH.* |
| [professor-particular](docs/plano-do-catalogo.md#professor-particular)<br>Na fila | Você precisa aprender um assunto, ou ensinar.<br>*Para estudantes, pais, professores e quem voltou a estudar.* |

## Como usar (mesmo sem saber nada de tecnologia)

### No chat: copiar e colar

1. Toque no nome da skill, na tabela.
2. No quadro de texto, toque no botão de copiar: são dois quadradinhos, no canto direito.
3. Cole no ChatGPT, no Claude ou no Gemini e envie.

Ela faz de três a cinco perguntas curtas, já com exemplos de resposta. Responda do seu jeito, como em uma conversa. Se não souber alguma, escreva "não sei" e ela segue.

Funciona no celular e no computador, também na versão gratuita. Para tratar de outro assunto, abra uma conversa nova e cole de novo.

### Guardada no Claude ou no Gemini: sem colar toda vez

Serve para conta pessoal. No Claude, vale também a gratuita. A instalação é no computador, e o primeiro passo é baixar o arquivo da skill:

| Skill | Arquivo |
|---|---|
| humanizador-ptbr | [baixar](https://github.com/viniciusandradde/skills-especialistas-br/releases/latest/download/humanizador-ptbr.zip) |
| atendimento-vendas-whatsapp | [baixar](https://github.com/viniciusandradde/skills-especialistas-br/releases/latest/download/atendimento-vendas-whatsapp.zip) |

**No Claude**

1. Em **Configurações**, **Recursos**, ligue **Execução de código e criação de arquivos**.
2. Abra **Plugins**, **Adicionar**, **Fazer upload do plugin** e escolha o arquivo baixado, sem extrair. Se você ainda vê **Personalizar** no menu, entre em **Habilidades**, clique em **+** e em **Criar habilidade**.
3. Peça normalmente: "a cliente pediu orçamento e sumiu, o que eu mando?".

**No Gemini** (a partir de 18 anos)

1. Extraia o arquivo baixado. Vai aparecer uma pasta com o nome da skill.
2. Em gemini.google.com, abra **Personalizar**, **Habilidades**, **Criar**, **Fazer upload** e escolha a pasta.
3. Clique em **Criar**. Em qualquer conversa, digite `/` e escolha a skill.

Nomes dos menus conferidos em 29/12/2026 na ajuda do [Claude](https://support.claude.com/pt/articles/12512180) e do [Gemini](https://support.google.com/gemini/answer/17094296?hl=pt-BR). No ChatGPT, a ajuda oficial só cita planos de empresa, saúde e ensino: nos outros, use o copiar e colar.

### Com um comando: opção rápida

Para quem já usa Claude Code, Cursor, Antigravity ou Gemini CLI, e tem o Node.js 22.20 ou mais novo:

```bash
npx skills add viniciusandradde/skills-especialistas-br
```

O comando mostra a lista e você marca as que quer. Depois, basta pedir em português, sem decorar nome: "a cliente pediu orçamento e sumiu, o que eu mando?".

## Antes e depois

O pedido é o mesmo nos dois casos: **"Escreva uma mensagem para uma cliente que pediu orçamento no WhatsApp e sumiu."**

### Sem a skill

A IA responde na hora:

> Oi, [nome]! Tudo bem? 😊
>
> Passando para saber se você conseguiu ver o orçamento de [produto/serviço] que te enviei. Ficou alguma dúvida ou tem algo que você queira ajustar?
>
> Se preferir deixar para outro momento, sem problema, é só me avisar.

É educada, mas serve para qualquer empresa e ainda vem com partes para você completar.

### Com a `atendimento-vendas-whatsapp`

Ela pergunta antes. Quem responde aqui é o Paulo, que limpa sofás:

| A skill pergunta | O Paulo responde |
|---|---|
| O que você vende, e por quanto? | Limpeza de sofá em casa. O de três lugares sai por R$ 220. |
| O que aconteceu até agora? | A Renata perguntou se mancha de café sai. Eu disse que sim, e que quanto antes limpar, melhor. Passei o preço e faz três dias que ela não responde. |
| O que você quer que ela faça agora? | Escolher o dia. |
| O que você pode oferecer, e o que não pode? | Tenho quinta à tarde e sábado de manhã. Não dou desconto. |

E então escreve:

> Oi, Renata! Aqui é o Paulo, da limpeza de sofá. Sobre a mancha de café: quanto antes for limpa, melhor ela sai. Tenho quinta à tarde e sábado de manhã. Qual dos dois fica melhor para você?

A mensagem retoma a dúvida da cliente, oferece dois horários e faz uma pergunta só. Tudo o que está nela veio das respostas do Paulo: nenhum desconto ou prazo foi inventado.

*Paulo, Renata e a empresa são fictícios. O texto "sem a skill" é o começo de uma resposta real do Claude a esse pedido, em 29/12/2026. O texto "com a skill" foi escrito à mão e mostra o resultado que ela precisa alcançar. Quando a skill ficar pronta, entra aqui a resposta do teste.*

## É seguro?

- **Só tem texto.** Nenhum programa, nada que rode no seu computador. Você pode ler tudo antes de usar.
- **Confira o endereço.** Este projeto fica em `github.com/viniciusandradde/skills-especialistas-br`. Em dezembro de 2026, a empresa de segurança JFrog encontrou [cerca de 10 mil skills falsas](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/), com nomes de skills conhecidas, que mandavam a IA rodar um programa para roubar senhas no Windows.
- **Não cole dado de cliente.** Tire telefone, documento, endereço e extrato com CPF. O primeiro nome basta.
- **Ela não substitui um profissional.** Em assunto de imposto, contrato ou saúde, use a skill para organizar as dúvidas e leve a quem é da área.

## Participe

Uma skill ajudou você? Deixe uma estrela no alto desta página: é assim que outras pessoas encontram o projeto. E, se você conhece alguém que passa o dia respondendo cliente no WhatsApp, mande o link.

Algo saiu com cara de robô, ou falta uma skill para o seu trabalho? [Conte o que aconteceu](CONTRIBUTING.md). Não precisa saber programar.

## Quem faz

Criado por **Vinicius Andrade** ([@viniciusandradde](https://github.com/viniciusandradde)) · [VSA Soluções em Tecnologia](https://vsatecnologia.com.br).

Licença [MIT](LICENSE): use, adapte e compartilhe, inclusive em trabalho pago. Só mantenha o aviso de autoria nas cópias.

Projeto independente, sem ligação com a OpenAI, a Anthropic ou o Google.
