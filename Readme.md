🌐 Site Institucional Moderno e Responsivo

Este é um template de site institucional de baixa complexidade, focado em um design moderno, limpo e profissional, ideal para apresentação de empresas e serviços. O projeto é totalmente estático (HTML, CSS e JS) e pronto para ser publicado em qualquer serviço de hospedagem, como GitHub Pages ou Vercel.

🎯 Objetivo

Criar uma presença digital elegante e informativa, apresentando a empresa, seus valores e serviços de forma clara, com foco total na experiência do usuário (UX) e na responsividade em todos os dispositivos.

✨ Funcionalidades

O site é composto por uma única página (Single Page Application - SPA) com navegação fluida para as seguintes seções:

Home (Hero): Título chamativo e um Call to Action (CTA) principal.

Sobre Nós: Detalhes da empresa, incluindo a apresentação da Missão, Visão e Valores em cards organizados.

Serviços: Lista visual de até seis serviços oferecidos.

Contato: Formulário de contato simulado (sem backend) e um botão de WhatsApp com mensagem pré-definida.

Footer Institucional: Direitos autorais, links rápidos e ícones de redes sociais.

Header Fixo: Navegação persistente e responsiva (menu hamburguer no mobile).

💻 Tecnologias Utilizadas

Este projeto foi construído utilizando as seguintes tecnologias:

HTML5: Estrutura semântica da página.

Tailwind CSS: Framework de utilitários CSS para estilização rápida, moderna e totalmente responsiva. (Carregado via CDN).

JavaScript (Vanilla JS): Pequenos scripts para navegação, controle do menu mobile e ação do botão WhatsApp.

Google Fonts: Fonte 'Inter' para tipografia limpa e moderna.

🚀 Como Executar o Projeto

Como o site é 100% estático, não requer nenhuma configuração de servidor.

Clone o Repositório (ou baixe o arquivo index.html).

Abra o arquivo index.html diretamente em seu navegador (Chrome, Firefox, Edge, etc.).

O site estará funcional imediatamente.

🎨 Customização

Para personalizar o site com a sua identidade:

1. Cores e Estilos

As cores principais são definidas no bloco <style> do index.html. Você pode alterar facilmente a paleta corporativa:

/_ Dentro da tag <style> no index.html _/
:root {
--color-primary: #1a73e8; /_ Cor principal (Azul) _/
--color-soft-black: #222222; /_ Cor de textos principais _/
--color-light-gray: #f5f5f5; /_ Cor de fundo de seções _/
}

2. Conteúdo e Textos

Todo o texto, títulos e descrições do site podem ser alterados diretamente no corpo HTML (<body>) do arquivo index.html.

3. Configuração do WhatsApp

Para definir o seu número de telefone e a mensagem padrão, localize a função no bloco <script> do index.html:

whatsappBtn.addEventListener('click', () => {
const phoneNumber = '5511999999999'; // <-- Mude aqui (apenas números)
const defaultMessage = 'Olá! Gostaria de mais informações sobre seus serviços.'; // <-- Mude a mensagem
// ... restante do código
});

🤝 Contato

Para mais informações ou suporte na customização:

Nome: sivaldo vieira de almeida

Email: sivaldovieiradealmeida@gmail.com

Website: github.com/EngSivaldo/siteEmpresa.git
# siteEmpresa
