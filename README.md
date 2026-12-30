# Portfólio | Diego Gonçalves

Portfólio pessoal montado ao vivo por uma equipe de agentes animados: cada um tem seu cursor, desenha as caixas e digita os textos conforme a página rola.

## Destaques

- Agentes com nome, cor e fila de trabalho própria. O próximo elemento vai para quem está livre.
- Conversa interativa que compara a resposta de um robô com a de um agente humanizado.
- Trajetória em barras proporcionais ao tempo.
- Todo o conteúdo principal está no HTML, e quem prefere menos movimento no sistema vê a página pronta, sem animação.

## Tecnologias

HTML, CSS e JavaScript puro, sem dependências e sem build.

## Como rodar

```bash
npx serve .
```

## Onde editar

Tudo fica em `index.html`:

- `CERTS`: certificações, da mais recente para a mais antiga. O quarto campo, opcional, é o link da credencial. As primeiras aparecem na página; as outras, no botão "Ver mais".
- `curriculo-diego-goncalves.pdf`, `resume-diego-goncalves.pdf` e `curriculum-diego-goncalves.pdf`: currículo em português, inglês e espanhol. O botão baixa o do idioma aberto. Para atualizar, substitua o arquivo com o mesmo nome.
- `TEC`: tecnologias da faixa em movimento.
- `TEXTOS`: traduções, uma linha por frase em português, inglês e espanhol. Ao mudar um texto no HTML, mude também a primeira coluna. Para abrir direto em um idioma, use `?lang=en` ou `?lang=es`.
- `MSGS`: mensagens e respostas da conversa.
- `EQUIPE`: nomes e cores dos agentes.
- `data-b` escolhe o agente preferido de um elemento, e `data-diz` é o comentário dele ao terminar.

Fonte Archivo, licença OFL (`fonts/LICENSE-Archivo.txt`).
