# Amigo secreto da família

Sorteio simples de amigo secreto: um gerador local produz **um link por pessoa**, e cada link mostra só o resultado daquela pessoa.

Sem servidor, sem banco de dados, sem dependências. Apenas dois arquivos HTML.

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html` | A página que a família acessa. É **o único arquivo que vai para o GitHub Pages**. |
| `gerador.html` | Ferramenta local que você abre no seu computador para sortear. Não publique. |

O sorteio fica dentro do link, no trecho depois do `#` (ex.: `.../#p=eyJ2Ijox...`). Esse trecho nunca é enviado ao servidor: ele é lido apenas pelo navegador de quem abre o link.

## Estado atual

O site já está publicado em **https://felipe-agomes.github.io/amigo-secreto/** (repositório: `felipe-agomes/amigo-secreto`, branch `main`, GitHub Pages na raiz).

Para atualizar depois:

```bash
cd ~/Work/amigo-secreto
git add -A
git commit -m "ajuste"
git push
```

O GitHub Pages publica a nova versão automaticamente em cerca de um minuto.

## Como publicar do zero (referência)

1. Crie um repositório público chamado `amigo-secreto` na sua conta.
2. Suba **somente** o `index.html` (e este README):
   ```bash
   git init -b main
   git add index.html README.md
   git commit -m "Amigo secreto"
   git remote add origin https://github.com/<seu-usuario>/amigo-secreto.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)`**.
4. Em cerca de um minuto o site fica disponível em:
   `https://<seu-usuario>.github.io/amigo-secreto/`
5. Abra o `gerador.html` no seu computador, confira se a URL acima está no campo "URL do site publicado", cole os nomes e clique em **Sortear**.

> O arquivo `gerador.html` está no `.gitignore` justamente para não ser publicado por engano. Ele não contém dados, mas não precisa ficar online.

## Como usar

1. Cole os nomes, **um por linha**.
2. Clique em **Sortear**.
3. Envie para cada pessoa apenas o link dela (botão **Copiar** em cada linha, ou **Copiar todos**).
4. Clique em **Baixar .txt** para guardar a lista como backup.

Regras do sorteio:

- Ninguém tira a si mesmo.
- Todos dão e recebem exatamente um presente.
- **Quem sorteia também não vê:** por padrão, o gerador não mostra quem tirou quem, nem para você. Se quiser conferir os pares, é só ligar a opção **"Mostrar quem tirou quem"** — os links, o "Copiar todos" e o `.txt` continuam trazendo apenas nome + link.
- Nomes repetidos são recusados (use apelidos, ex.: "João (tio)").

## Avisos

- **Quem tiver o link consegue ver o resultado.** O sigilo é combinado na família, não é criptográfico.
- **Não sorteie duas vezes sem querer:** um novo sorteio gera links totalmente diferentes. Se perder um link, o jeito é refazer o sorteio e reenviar para todos.
- Funciona com 2 pessoas ou mais. Com exatamente 2, cada uma tira a outra (inevitável).
- Os nomes e os links não saem do seu computador: o gerador roda inteiramente no navegador.
