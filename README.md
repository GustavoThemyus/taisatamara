# Site da Taisa Tamara, Fisioterapeuta

**No ar:** https://espacotaisatamara.com.br

Landing page e cartão de visitas digital da fisioterapeuta Taisa Tamara, de
João Pessoa/PB, que atende atletas, traumato-ortopedia e pós-operatório de
cirurgias faciais. Pensada primeiro para o celular, com contato e agendamento
pelo WhatsApp. É um site estático, sem backend e sem banco de dados.

## Funcionalidades

- **Agendamento pelo WhatsApp:** formulário com validação que abre a conversa com
  os dados já escritos na mensagem.
- **Mapa do corpo interativo:** o paciente toca na região que dói e vai direto ao
  tratamento correspondente.
- **Tratamentos em acordeão:** etapas de cada um e botão de WhatsApp com mensagem
  sobre o tema.
- **Depoimentos em carrossel:** avaliações de pacientes publicadas no Google.
- **Perguntas frequentes** em acordeão.
- **Apresentação:** áreas de atuação, trajetória, formação e etapas do
  atendimento.
- **Navegação:** menu com destaque da seção atual, gaveta no celular e barra fixa
  com WhatsApp e Agendar.
- **Contato:** endereço com link para o mapa, horários, e-mail e Instagram.

## Tecnologias

- HTML5 semântico, com `<details>` nativo nos acordeões
- TypeScript em modo estrito, dividido em módulos, sem framework de interface
- Tailwind CSS v4, com os tokens de cor e fonte no próprio CSS
- Vite para desenvolvimento e build
- SVG para o logo, os ícones e o mapa do corpo
- IntersectionObserver para o menu ativo e as animações de entrada
- Fontes Marcellus e DM Sans, pelo Google Fonts
- Imagens em WebP
- Cloudflare Pages para hospedagem, com domínio próprio e HTTPS
- Git e GitHub

## Acessibilidade e responsividade

- Layout para celular, tablet e desktop
- Áreas de toque de pelo menos 44px
- Navegação por teclado
- Respeito à preferência de movimento reduzido
- Contraste de texto ajustado sobre os fundos escuros

## Rodar

```bash
npm install
```

```bash
npm run dev
```

Para abrir no celular, na mesma rede Wi-Fi: `npm run dev -- --host`

## Publicar

Cada push na branch `main` publica o site automaticamente pela Cloudflare Pages.
O endereço `taisatamara.pages.dev` continua funcionando junto com o domínio.

Para conferir o build antes de enviar:

```bash
npm run build
```

## Dados pendentes

**[PREENCHER.md](PREENCHER.md)** lista o que ainda está provisório e onde trocar.

## Como está organizado

```
index.html              todo o conteúdo e a marcação do site
src/main.ts             inicialização dos módulos
src/config.ts           número e mensagens do WhatsApp
src/modules/            menu, formulário, tratamentos, mapa do corpo, depoimentos e animações
src/styles/main.css     cores, tipografia e componentes (Tailwind v4)
public/                 ícone e fotos, veja o LEIA-ME em public/imagens
```

## Autor

Desenvolvido por **Gustavo Themyus**

[LinkedIn](https://www.linkedin.com/in/gustavothemyus/) · [GitHub](https://github.com/GustavoThemyus)
