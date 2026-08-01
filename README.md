# It! Wheel — Site institucional da roda-gigante de Itapema

Site institucional da **It! Wheel**, a roda-gigante de 60 metros que é o novo cartão-postal de Itapema/SC, desenvolvido durante minha atuação na **Quax Websites**.

🔗 **Site no ar:** [itwheel.com.br](https://itwheel.com.br)

![Home da It! Wheel](docs/home.png)

---

## Sobre o projeto

A It! Wheel é uma atração turística de grande porte no litoral de Santa Catarina — 60 metros de altura, 30 cabines e forte apelo noturno com iluminação em LED.

O site precisava resolver duas coisas ao mesmo tempo, para públicos diferentes:

1. **Contar a história do projeto** para o visitante e para a imprensa, num momento em que a atração ainda estava sendo construída
2. **Operar como canal comercial** desde o primeiro dia — ingressos, promoções, espaço para patrocinadores e recrutamento da equipe que vai trabalhar na atração

Como o público-alvo é turista, o site também precisava funcionar bem em conexão móvel e atender visitantes de fora do país.

## O que foi entregue

**Site público**
- Home com banners, vídeo, diferenciais e chamada para ingressos
- Seção institucional e página "conheça Itapema", voltada ao turista
- Galeria de fotos do projeto e da obra
- Blog com categorias e carregamento incremental via AJAX
- Ingressos, promoções, parceiros e FAQ
- Trabalhe conosco com listagem de vagas e cadastro de candidatos
- Formulário de contato e newsletter
- **Suporte a múltiplos idiomas**, com resolução automática por URL, cookie e idioma do navegador

**Painel administrativo**
- Banners, galeria, promoções, parceiros e FAQ
- Blog com categorias
- **Banners de publicidade com medição de cliques**, para prestação de contas aos patrocinadores
- Vagas e candidatos
- Controle de páginas e metadados de SEO
- Usuários com permissão por módulo

## Arquitetura

Arquitetura MVC em PHP construída sob medida:

```
Requisição
   → Front controller (URL amigável + sanitização de entrada)
      → Resolução de idioma (URL → cookie → navegador)
         → Roteamento orientado a dados (permalink → controller)
            → Controller → Model → View
```

A camada de views é dividida em seções reutilizáveis, o que permite montar páginas novas combinando blocos já existentes.

## Destaques técnicos

| Área | Implementação |
|---|---|
| **Multi-idioma** | Resolução em cascata (URL → cookie → `Accept-Language`), com persistência da preferência do visitante |
| **Imagens** | Elemento `<picture>` gerado dinamicamente, servindo WebP com fallback JPG/PNG e arte separada para mobile e desktop |
| **Performance** | Carregamento sob demanda, priorização da imagem principal e minificação de CSS/JS |
| **Mídia patrocinada** | Banners de publicidade com registro de cliques por peça |
| **Segurança** | Sanitização de entrada e saída, proteção CSRF, rate limiting por identificador nos formulários, validação de upload por whitelist e headers HTTP de segurança |
| **SEO** | Sitemap e robots dinâmicos, metadados por página gerenciados pelo painel |
| **PWA** | Manifest e conjunto completo de ícones para instalação em dispositivos móveis |

## Stack

`PHP` · `MySQL` · `JavaScript` · `jQuery` · `CSS3` · `Apache` · `WebP` · `Git`

---

## Sobre o código-fonte

Este repositório é um **case study**. O código não é público porque o projeto pertence ao cliente e o sistema está em produção — publicar o fonte de um site ativo, incluindo seu painel administrativo, exporia a aplicação sem benefício para ninguém.

Se você é recrutador ou tech lead e quiser conversar sobre as decisões técnicas, detalhes de implementação ou ver trechos específicos, é só me chamar.

---

## English summary

Corporate website for **It! Wheel**, a 60-metre observation wheel in Itapema, Brazil. Built with a custom PHP MVC architecture and MySQL, the site serves a dual purpose: telling the story of an attraction still under construction, while operating as a commercial channel from day one — ticketing, promotions, sponsor placements and recruitment. Includes multi-language support resolved from URL, cookie and browser locale for international visitors, dynamically generated `<picture>` elements serving WebP with fallbacks and separate mobile artwork, and a sponsored-banner module with click tracking. Source code remains private: the project belongs to the client and the system is live in production.

---

**Marco Antônio da Conceição**
[LinkedIn](https://www.linkedin.com/in/marcoantonioconceicao/) · [GitHub](https://github.com/MarcoAntonioConceicao)
