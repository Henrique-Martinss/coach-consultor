# Coach & Consultor

Landing page de estudo para um coach e consultor de alta performance fictício ("Marcos Ribeiro"), com as seções típicas de um site de apresentação de serviços.

## O que foi praticado

- Landing page completa com várias seções: início, sobre, galeria, serviços, diferenciais, benefícios, depoimentos, FAQ e contato
- Contadores animados nas estatísticas do herói (clientes atendidos, anos de experiência, satisfação)
- Carrossel de depoimentos e FAQ em formato de acordeão (abre/fecha)
- Menu mobile, rolagem suave e destaque do link ativo conforme a seção visível
- Lazy loading de imagens e animações ao rolar a página
- Uso de ícones (Font Awesome) e imagens externas (Unsplash)

## Tecnologias

- HTML
- CSS
- JavaScript
- Font Awesome (ícones)

## Estrutura

- `index.html` — página completa com todas as seções
- `style.css` — estilos
- `script.js` — menu mobile, contadores, depoimentos, FAQ, animações e lazy loading

## Observações

- Os dados de contato exibidos na página (telefone, e-mail e endereço) são fictícios, assim como a pessoa apresentada — é um projeto de estudo, não o site de um profissional real.
- A seção de contato não tem formulário: exibe apenas as informações de contato e links de redes sociais.

## Como rodar localmente

Basta abrir o arquivo `index.html` no navegador. Como a página carrega ícones e imagens de CDNs externas (Font Awesome e Unsplash), é ideal estar conectado à internet.

Também é possível servir a pasta com um servidor simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Demonstração

Acesse a demo no GitHub Pages: https://henrique-martinss.github.io/coach-consultor/
