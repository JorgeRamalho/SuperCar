# Super Car

Vitrine de seminovos premium em São Paulo, para quem quer escolher o próximo carro com curadoria e contato direto com a loja.

🌐 **Site:** [https://supercar-speed.vercel.app/](https://supercar-speed.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/SuperCar](https://github.com/JorgeRamalho/SuperCar)

## Sobre

A Super Car apresenta o estoque de uma loja de seminovos premium. O visitante filtra os veículos, abre a ficha de cada unidade e fala com a equipe pelo WhatsApp. O que diferencia a vitrine é a curadoria explícita: histórico verificado, inspeção em 120 pontos e negociação sem etapas escondidas. Telefone, endereço e horário ficam em um único arquivo, prontos para a operação real.

## Funcionalidades

- Catálogo com foto, preço em reais, ano, quilometragem e combustível de cada veículo
- Busca por marca ou modelo, filtro por marca e por categoria (sedan, SUV, hatch e pickup) e limite de preço
- Ficha do veículo com especificações, descrição e atalho para o contato
- Faixa com as marcas presentes no estoque e link para o site oficial de cada uma
- Menu adaptado ao celular, perguntas frequentes e seções de diferenciais, depoimentos e privacidade
- Formulário de contato que abre o WhatsApp com nome, e-mail e mensagem já preenchidos

## Tecnologias

- HTML, CSS e JavaScript, sem biblioteca de interface e sem etapa de build
- Fontes Barlow Condensed e Plus Jakarta Sans (Google Fonts)
- Ícones de marca do simple-icons, servidos pelo jsDelivr, e logo local da Lexus
- Fotos do estoque em WebP, com alternativa em PNG quando o formato não carrega

## Como executar

O projeto é um site estático. Não há `package.json` nem comando de instalação.

```bash
git clone https://github.com/JorgeRamalho/SuperCar.git
cd SuperCar
python3 -m http.server 8000
```

O site abre em `http://localhost:8000`.

Também é possível abrir o arquivo `index.html` direto no navegador. O servidor local carrega juntos os estilos, os scripts e as imagens.

## Estrutura do projeto

O mapa completo das pastas está em [docs/estrutura.md](docs/estrutura.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página única do site |
| `css/` | Tokens de design e estilos |
| `js/site.js` | Telefone, endereço, horário e canais da loja |
| `js/data.js` | Catálogo de veículos |
| `js/app.js` | Filtros, ficha do veículo, menu e formulário |
| `assets/` | Fotos do estoque, favicon e logos |
| `docs/` | Documentação de estrutura, conteúdo e SEO |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
