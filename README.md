<div align="center">

# Otakore · Tela de cadastro

**Tela de cadastro para uma comunidade de anime, com layout dividido, validação de senha, botão de login social e versão mobile.**

[![Demo ao vivo](https://img.shields.io/badge/demo-ao%20vivo-C200FB?style=flat-square)](https://betobelch.github.io/otakore-login/)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](LICENSE)

🇧🇷 Português · [🇺🇸 English](README.en.md)

</div>

![Tela de cadastro da Otakore: formulário em fundo escuro com detalhes roxos à esquerda e ilustração em estilo anime à direita](docs/captura.png)

> Projeto de estudo de front-end (2026). Não há back-end: nada é enviado nem salvo.

## O problema

A tela de cadastro é o primeiro contato de alguém com um produto e um dos pontos em que mais gente desiste. Ela precisa
ter a identidade da marca, pedir só o necessário, avisar sobre erros antes do envio e funcionar bem no celular.

## A solução

Uma página única, em HTML, CSS e JavaScript puro:

- **Layout dividido:** formulário à esquerda e ilustração temática à direita. Abaixo de 900 px, só o formulário aparece.
- **Cadastro com e-mail, nome, senha e confirmação**, com validação no navegador (campos obrigatórios, e-mail válido, mínimo de 6 caracteres) e checagem de que as senhas coincidem.
- **Botão "Entrar com o Google"** (simulado), pronto para receber uma integração OAuth.
- **Acessível e amigável a gerenciadores de senha:** cada campo tem rótulo para leitores de tela e `autocomplete` correto (`email`, `username`, `new-password`).
- **Identidade visual** em preto e roxo, com Playfair Display no logo e Inter no texto.

<p align="center"><img src="docs/mobile.png" alt="Versão mobile da tela de cadastro, com o formulário ocupando a largura da tela" width="260"></p>

## Tecnologias

HTML5, CSS3 (Flexbox e media queries) e JavaScript puro, com Google Fonts. Sem frameworks nem build.

## Resultado

- **Demo no ar** em [betobelch.github.io/otakore-login](https://betobelch.github.io/otakore-login/).
- **Nenhuma senha no console:** o código registrava a senha digitada em texto puro no console do navegador. Isso foi removido; a demonstração não guarda nem envia nada.
- **Versão mobile corrigida:** em telas pequenas, o link "Já tem uma conta?" ficava por cima do título. Agora o cabeçalho volta ao fluxo normal da página. Confirmado a 390 px, sem rolagem lateral.
- **Textos revisados:** erros de digitação ("Ensira") e botões metade em inglês ("Sign Up", "Sign in") corrigidos.

## Próximos passos

- Integração com um serviço de autenticação (Firebase Auth, Supabase ou back-end próprio) e OAuth real do Google.
- Mensagens de erro junto de cada campo, no lugar do `alert`.
- Tela de login separada da tela de cadastro.

## Como rodar

Abra `index.html` no navegador. Não há dependências.

## Estrutura

```
index.html            página, estilos e script
anime-girl-dark.jpg   ilustração da lateral
docs/                 capturas de tela
```

## Licença e créditos

Código sob a [licença MIT](LICENSE). A ilustração é de terceiros (a assinatura do artista aparece na imagem) e não
está coberta pela licença: ela é usada apenas como estudo. Para um projeto real, troque-a por uma imagem própria ou
licenciada.

---

<div align="center">

Feito por **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
