# Minha Árvore de Natal — versão GitHub Pages

Site estático, gratuito e pronto para publicação no **GitHub Pages**. Não precisa de Node.js,
framework, compilação, banco de dados ou serviço pago.

## O que vem nesta versão

- Página inicial com árvore de Natal decorada.
- Escolha de presentes/enfeites gratuitos.
- Formulário para enviar mensagens.
- Mensagens prontas por categoria.
- Som festivo original ao concluir o envio (gerado no próprio navegador).
- Controle para ativar/desativar o som.
- Botão de compartilhamento.
- Layout adaptado para celular e computador.

## Publicar pelo site do GitHub

1. Entre em https://github.com e crie um repositório novo.
2. Dê um nome ao repositório, por exemplo `minha-arvore`.
3. Deixe o repositório **Public** e crie-o sem adicionar arquivos.
4. Extraia este ZIP no celular ou computador.
5. Dentro do repositório, envie os arquivos e a pasta raiz desta versão:
   - `index.html`
   - `.nojekyll`
   - `README.md`
6. No repositório, abra **Settings → Pages**.
7. Em **Build and deployment**, escolha **Deploy from a branch**.
8. Em **Branch**, selecione `main` e a pasta `/ (root)`, depois clique em **Save**.
9. Aguarde o GitHub concluir a publicação. O endereço ficará parecido com:
   `https://SEU-USUARIO.github.io/minha-arvore/`

Se o repositório tiver outro nome, o endereço usará esse nome.

## Publicar pelo Termux

Depois de extrair o ZIP, entre na pasta que contém `index.html` e execute
(substitua os valores de exemplo):

```bash
pkg update -y
pkg install git -y
git init
git add .
git commit -m "Publica Minha Árvore de Natal"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
git push -u origin main
```

Depois ative o GitHub Pages em **Settings → Pages**, usando `main` e `/(root)`.

## Como o som funciona

O efeito sonoro é sintetizado pelo navegador com Web Audio API. Assim, não depende de
arquivo MP3 externo nem de caminho especial, e funciona também no GitHub Pages. O navegador
pode exigir que a pessoa interaja com a página antes de permitir áudio.

## Limitação importante sobre as mensagens

Esta é uma versão estática: as mensagens ficam guardadas no armazenamento local do navegador
(`localStorage`). Portanto, elas aparecem apenas no mesmo navegador/dispositivo que as enviou.
O GitHub Pages hospeda o site, mas não é um banco de dados e não sincroniza mensagens entre
visitantes. Para uma árvore realmente compartilhada entre várias pessoas, será necessário
conectar um backend com plano gratuito, como Supabase ou Firebase.

## Gratuito

O código desta versão não contém recursos pagos, checkout, assinatura ou dependência de API
paga. O GitHub Pages pode hospedar sites estáticos públicos gratuitamente, sujeito às regras
e limites atuais do GitHub.
