# 🇮🇹 Di Leone Moda Italiana

<p align="center">
  <img src="imagem/icone/favicon.ico" width="100" alt="Di Leone Moda">
</p>

<h3 align="center">Elegância, tradição e identidade italiana.</h3>

<p align="center">
  Uma experiência digital de moda inspirada na sofisticação italiana, desenvolvida para apresentar coleções, produtos e facilitar o contato com clientes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white">
</p>

---

## 1. Sobre o projeto

O **Di Leone Moda Italiana** é um projeto de desenvolvimento web voltado à apresentação e comercialização de peças de vestuário.

A proposta é unir uma identidade visual sofisticada, inspirada na tradição italiana, a uma experiência de navegação intuitiva e adaptável a diferentes dispositivos.

O projeto contempla uma vitrine digital, páginas individuais de produtos, apresentação de coleções e recursos de contato e direcionamento para compra.

## 2. Objetivos

- Desenvolver uma plataforma de apresentação de produtos de moda.
- Construir uma identidade visual elegante e consistente.
- Proporcionar navegação simples e responsiva.
- Disponibilizar conteúdo em diferentes idiomas.
- Facilitar o contato entre clientes e a marca.
- Estruturar uma experiência de compra integrada aos canais digitais.

## 3. Funcionalidades

### 3.1. Página inicial

- Apresentação institucional da marca.
- Identidade visual baseada na moda italiana.
- Navegação entre as páginas do projeto.
- Destaques e apresentação de coleções.
- Seção de contato e redes sociais.

### 3.2. Coleções e produtos

- Página dedicada à apresentação das coleções.
- Páginas individuais para cada produto.
- Apresentação de características, materiais e informações das peças.
- Imagens ilustrativas dos produtos.
- Navegação integrada entre catálogo e detalhes.

**Produtos disponíveis no projeto:**

| Produto | Página |
|---|---|
| Camisa Roma | `camisa_roma.html` |
| Camisa Polo Tricolor | `camisa_polo_tricolor.html` |

### 3.3. Internacionalização

O site possui suporte a quatro idiomas:

- 🇪🇸 Espanhol
- 🇧🇷 Português (Brasil)
- 🇬🇧 Inglês
- 🇮🇹 Italiano

O seletor de idiomas permite alterar o conteúdo da interface, utilizando bandeiras para facilitar a identificação.

A preferência de idioma é armazenada no navegador por meio do `localStorage`, permitindo preservar a escolha durante a navegação.

### 3.4. Experiência de compra

As páginas de produtos possuem modal de compra com:

- Seleção de tamanho: S, M, L, XL e XXL.
- Integração com WhatsApp.
- Direcionamento para Instagram.
- Estrutura preparada para integração com PayPal.
- Validação da seleção de tamanho antes de continuar.
- Mensagem de compra personalizada com as informações do produto.

### 3.5. Informações e atendimento

- Informações sobre os produtos.
- Detalhes de materiais e características.
- Informações sobre trocas e devoluções.
- Links para atendimento via WhatsApp.
- Integração com Instagram.

## 4. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estruturação das páginas |
| CSS3 | Estilização e identidade visual |
| JavaScript | Interatividade e internacionalização |
| Bootstrap 5.3.3 | Layout responsivo e componentes |
| Google Fonts | Tipografia personalizada |
| LocalStorage | Persistência da preferência de idioma |
| GitHub Pages | Hospedagem do projeto |

### Bibliotecas e recursos externos

- Bootstrap 5.3.3 via CDN.
- Bootstrap Icons/componentes quando utilizados pela interface.
- Google Fonts: Cormorant Garamond e Montserrat.
- FlagCDN para bandeiras do seletor de idiomas.

## 5. Identidade visual

A identidade visual foi desenvolvida para transmitir sofisticação, tradição e elegância.

**Paleta de cores:**

| Cor | Código | Aplicação |
|---|---|---|
| Ivory | `#eee8dc` | Fundo principal |
| Cream | `#f6f1e8` | Superfícies e elementos |
| Gold | `#9a6c22` | Destaques e detalhes |
| Gold Light | `#b58a42` | Elementos complementares |
| Brown | `#5d4934` | Textos e navegação |
| Ink | `#27231e` | Contraste e tipografia |

**Tipografia:**

- Cormorant Garamond: títulos e elementos de destaque.
- Montserrat: textos, informações e componentes da interface.

## 6. Estrutura do projeto

```text
dileonemoda/
│
├── bootstrap-5.0.2-dist/
│
├── imagem/
│   └── ...
│
├── index.html
├── home.html
├── colecoes.html
├── camisa_roma.html
├── camisa_polo_tricolor.html
│
├── CNAME
└── README.md
```

**Principais arquivos:**

| Arquivo | Descrição |
|---|---|
| `index.html` | Redirecionamento para a página inicial |
| `home.html` | Página principal da marca |
| `colecoes.html` | Apresentação das coleções |
| `camisa_roma.html` | Página do produto Camisa Roma |
| `camisa_polo_tricolor.html` | Página do produto Camisa Polo Tricolor |
| `imagem/` | Imagens, logotipos e recursos visuais |
| `CNAME` | Configuração do domínio personalizado |

## 7. Ambiente de desenvolvimento

O projeto utiliza tecnologias web tradicionais, dispensando a necessidade de instalação de frameworks ou ambientes de execução específicos.

**Requisitos:**
- Navegador atualizado.
- Editor de código, como Visual Studio Code.
- Git para controle de versão.

## 8. Instalação e execução

Clone o repositório:

```bash
git clone https://github.com/DiLeoneLucas/dileonemoda.git
```

Acesse a pasta:

```bash
cd dileonemoda
```

Abra o arquivo `index.html` no navegador ou utilize a extensão Live Server do Visual Studio Code.

## 9. Publicação

O projeto utiliza GitHub Pages para hospedagem, permitindo disponibilizar as páginas diretamente pela internet.

O repositório também contempla configuração de domínio personalizado por meio do arquivo `CNAME`.

**Acesso ao projeto:**

🌐 https://dileonemoda.com/

💻 https://github.com/DiLeoneLucas/dileonemoda

## 10. Segurança e boas práticas

- Utilização de HTTPS nos recursos externos.
- Links externos configurados com `noopener noreferrer` quando aplicável.
- Separação lógica entre conteúdo, apresentação e interatividade.
- Utilização de componentes responsivos.
- Validação de informações antes do direcionamento para compra.
- Armazenamento local apenas de preferências de navegação.

**Observação:** o projeto é uma aplicação front-end estática. O processamento de pagamentos depende de serviços externos e de links de pagamento devidamente configurados.

---

<p align="center">
  Desenvolvido por <strong>Lucas Fernandes Di Leone</strong>
  <br>
  <sub>Di Leone Moda Italiana · Elegância que atravessa gerações.</sub>
</p>
