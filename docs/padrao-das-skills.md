# Padrão das skills

Toda skill deste projeto segue este documento. Ele serve para quem escreve, para quem revisa e para a IA que ajuda a escrever.

## Para quem escrevemos

Para donos de pequenos negócios, autônomos, vendedores, criadores de conteúdo, professores, gestores e pessoas comuns. Quem usa não sabe o que é JSON, terminal, Git, API ou Markdown, e não precisa saber. Se uma palavra técnica for inevitável, explique na mesma frase.

## A pasta de cada skill

```text
skills/nome-da-skill/
├── SKILL.md          instruções que a IA segue
├── USO-NO-CHAT.md    versão para copiar e colar no chat
└── references/       um a três arquivos de apoio
```

Só entram arquivos de texto. Nenhum programa, em nenhuma pasta.

## SKILL.md

O arquivo segue o [padrão aberto de skills](https://agentskills.io/specification), aceito por Claude Code, Cursor, Antigravity, Gemini CLI e outros.

**Cabeçalho**

- `name`: igual ao nome da pasta. Letras minúsculas sem acento, números e hífens, com até 64 caracteres.
- `description`: até 1.024 caracteres. Diz o que a skill faz e quando usar, com frases que a pessoa escreveria, como "o cliente sumiu" ou "ele achou caro". É por aqui que a IA decide usar a skill.

**Corpo, nesta ordem, em menos de 500 linhas**

1. Papel e objetivo.
2. Fase 1: entrevista rápida.
3. Fase 2: execução com método.
4. Fase 3: revisão antes de entregar.
5. Estilo.
6. O que nunca fazer.
7. Formato da entrega.

O que for longo vai para `references/`, e o `SKILL.md` diz em que momento abrir cada arquivo.

## A entrevista

A IA escreve texto genérico quando não sabe nada sobre quem pediu. Por isso, toda skill pergunta antes.

- São de três a cinco perguntas curtas, cada uma com exemplo de resposta.
- A skill não pergunta o que a pessoa já contou.
- Quando as respostas são curtas, as perguntas vão juntas e numeradas. Quando a pessoa está sobrecarregada, vai uma por vez.
- "Não sei" é resposta válida. A skill segue com uma suposição e diz qual foi.
- Se a pessoa não quiser responder, a skill entrega uma primeira versão e mostra o que supôs.

## Como o texto precisa soar

- Português do Brasil, com "você", frases curtas e palavras concretas.
- Referências daqui: R$, WhatsApp, Instagram, Pix, MEI, Reels.
- Nada de tradução literal do inglês.
- O tom é o da pessoa, não o da skill. Quem escreve formal continua formal.

**Expressões que não podem aparecer no resultado**

| Expressão | O que fazer |
|---|---|
| "no cenário atual", "no mundo de hoje", "cada vez mais" | Corte e comece pelo assunto |
| "vale ressaltar", "é importante destacar", "é fundamental" | Corte e diga direto |
| "mergulhe fundo", "desvende", "descubra o segredo" | Diga o que a pessoa vai aprender ou receber |
| "revolucione", "potencialize", "alavanque", "eleve a outro nível" | Diga o que muda, com um dado da pessoa |
| "não é só X, é Y", "seja você X ou Y" | Escreva a afirmação simples |
| "em resumo", "em suma", repetindo o começo | Termine no próximo passo |
| "soluções completas", "excelência", "qualidade e compromisso" | Troque por um fato que a pessoa contou |

## Tamanho da entrega

A resposta cabe em uma tela de celular. O que a pessoa vai copiar vem primeiro, e a explicação ocupa uma ou duas frases. Lista de mudanças, caminhos extras e dicas só entram se ela pedir: para quem está ocupado, texto que sobra é defeito.

## Verdade e segurança

- A skill não inventa número, prazo, preço, depoimento, fonte nem experiência. Se falta um dado, pergunta ou avisa que é suposição.
- Imposto, limite do MEI, lei e regra de plataforma só entram com o link oficial e a data da consulta, no arquivo de apoio.
- Antes de a pessoa colar uma conversa, um extrato ou uma planilha, a skill pede para tirar telefone, documento, endereço e dado de saúde.
- Quando o assunto pede contador, advogado, médico ou psicólogo, a skill diz isso com clareza.
- Os exemplos dos arquivos de apoio usam empresas fictícias, e nenhum fato deles pode passar para o texto da pessoa.

## USO-NO-CHAT.md

- Abre com três linhas: copie, cole e envie.
- Traz um único quadro de texto, para o botão de copiar pegar tudo de uma vez.
- O quadro tem até 8.000 caracteres. O ChatGPT transforma em anexo o texto colado que passa de 10 mil ([notas de versão](https://help.openai.com/en/articles/6825453-chatgpt-browser) de 22/06/2026).
- O texto não cita outros arquivos, porque quem cola no chat só tem aquele quadro.
- A versão é curta, mas completa: entrevista, método, proibições e revisão.

## Teste

1. Escreva três pedidos como uma pessoa escreveria, com pressa e sem detalhes. Um deles testa o limite da skill.
2. Rode cada pedido três vezes com a skill e três sem ela, em conversas novas. Dê os mesmos fatos às duas, para a comparação ser justa.
3. Repita com a versão de copiar e colar.
4. Peça uma avaliação às cegas: alguém compara as duas respostas finais sem saber qual usou a skill.
5. Confira a lista abaixo. Se a resposta com a skill não for claramente melhor, a skill volta para a mesa.

## Lista de aprovação

- [ ] A primeira resposta é a entrevista, com três a cinco perguntas e exemplos.
- [ ] A entrega pode ser usada na hora, sem partes para completar, e cabe em uma tela de celular.
- [ ] Todo fato veio da pessoa ou de uma fonte citada.
- [ ] Nenhuma expressão da tabela aparece no resultado.
- [ ] As contas foram refeitas por outro caminho e bateram.
- [ ] O que nunca fazer está escrito, e o teste do limite foi respeitado.
- [ ] Quem não é de tecnologia entende tudo.
- [ ] As duas versões, a completa e a do chat, passaram nos três pedidos.
- [ ] O exemplo do README usa uma resposta real do teste.
