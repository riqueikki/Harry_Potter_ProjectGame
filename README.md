# Provas Arcanas — um duelo por Hogwarts

Um mini-RPG por turnos, feito em **HTML, CSS e JavaScript puros**, inspirado no universo das quatro casas de Hogwarts.

🔗 Jogue direto no navegador: basta abrir `index.html`. Nenhuma instalação, servidor ou dependência externa é necessária (as fontes vêm do Google Fonts via CDN).

## Sobre o projeto

O jogador cria um personagem, escolhe uma das quatro casas — cada uma com brasão, paleta de cores e lema próprios, desenhados em SVG original — e então enfrenta, em duelos mágicos por turnos:

1. **Três alunos icônicos**, um representando cada uma das outras casas (ex.: Harry Potter, Draco Malfoy, Luna Lovegood, Cedrico Diggory, conforme a casa escolhida);
2. **Quatro diretores(as) de casa**, com o nome e a matéria que lecionam (Minerva McGonagall — Transfiguração, Filio Flitwick — Feitiços, Severo Snape — Poções e Defesa Contra as Artes das Trevas, Pomona Sprout — Herbologia), sendo o(a) diretor(a) da própria casa escolhida o desafio final.

O combate usa feitiços **canônicos do universo Harry Potter**, sem ícones genéricos (emojis) — apenas ícones vetoriais desenhados à mão. Você começa com o arsenal básico e destrava feitiços mais fortes ao entrar na fase dos diretores, ficando mais preparado(a) para os duelos finais:

| Feitiço | Tipo | Efeito | Disponível a partir de |
|---|---|---|---|
| Expelliarmus | Ataque | Dano leve, com chance de acerto certeiro | Início |
| Confringo | Ataque | Dano alto, custo elevado de mana | Fase dos diretores |
| Episkey | Cura | Recupera pontos de vida (única opção de cura) | Início |
| Protego | Defesa | Reduz o próximo dano recebido pela metade | Início |
| Fianto Duri | Defesa | Escudo reforçado, reduz o próximo dano em até 75% | Fase dos diretores |
| Petrificus Totalus | Paralisia | Chance de imobilizar o oponente por um turno inteiro | Início |
| Impedimenta | Paralisia | Custo menor, reduz a força do próximo ataque do oponente | Fase dos diretores |

A interface é dinâmica: partículas ambiente flutuantes, brasões que reagem ao passar do mouse, barras de vida/mana animadas, tremores e flashes de tela conforme o resultado de cada ação, e uma trilha visual mostrando o progresso na jornada.

## Estrutura

```
provas-arcanas/
└── index.html   → HTML, CSS e JavaScript em um único arquivo autocontido
```

Todo o código (estilo, ícones em SVG e lógica do jogo) está embutido em `index.html` para evitar qualquer problema de caminho de arquivo — basta baixar e abrir.

## Dedicatória

O projeto inclui uma tela de dedicatória, acessível pelo menu principal, dedicada à Maelle Nash.

## Autoria

Desenvolvido por **Henrique Brandão**
GitHub: [@riqueikki](https://github.com/riqueikki)

Os brasões apresentados são ilustrações originais, inspiradas visualmente nas casas de Hogwarts. Os nomes de personagens (alunos, diretores) e de feitiços são canônicos da obra de J.K. Rowling, usados aqui em um projeto de fã, não-comercial e sem fins lucrativos; nenhum texto ou arte protegidos por direitos autorais foi reproduzido.
