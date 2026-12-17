
# VoxelCraft

> Protótipo em desenvolvimento

Um jogo sandbox 3D de blocos que roda direto no navegador, feito com Three.js.

Já deixando claro desde o começo: isso aqui é um protótipo que estou tocando no estilo *vibe coding*. Eu não programo manualmente em JavaScript/Three.js — eu penso nas mecânicas, organizo o que entra no jogo, testo tudo no navegador e vou refinando junto com agentes de IA que escrevem o código.

<!-- Troque o screenshot.png na raiz do repo por uma print sua do jogo -->
!<img width="1920" height="997" alt="VoxelCraft1" src="https://github.com/user-attachments/assets/6e81e963-76c2-4d77-95f4-fb890742aff8" />


## Jogar online

Dá para jogar direto no navegador pelo GitHub Pages:

- https://lszxpro.github.io/VoxelCraft-public/index.html

Só precisa de internet na hora de abrir porque o Three.js (`r128`) é carregado por CDN.

## O que já funciona

- **Sobrevivência e Criativo**, com mundos salvos no próprio navegador (`localStorage`).
- **Três dimensões:** o Mundo Normal (com planícies, desertos, pântanos, montanhas e picos nevados), a Dimensão do Céu e o Manguezal de Âmbar — que você abre ativando 9 selos num Templo da Fenda e onde rola a luta contra o chefe final (Arconte / Hidra).
- **Estruturas espalhadas pelo mapa:** Moinho do Vale, Refúgio dos Caçadores, Observatório Antigo, Caravana Perdida, Santuário das Raízes, pirâmides/templos solares, Altares Celestes e Templos da Fenda.
- **Mecânicas de sobrevivência e criação:** vida, fome, ar debaixo d'água, cama para marcar renascimento, inventário, bancada, fornalha, XP, conquistas e um manual interno (*Como jogar*) com busca.
- **Combate e itens:** ferramentas por material, armaduras, armas corpo a corpo e à distância (Arco de Raiz, Besta de Âmbar e Cajado de Esporos), Asas de Lumenita e bússolas para rastrear o destino ou suas montarias.
- **Mobs, montarias e barcos:** animais passivos e selvagens (vacas, porcos, ovelhas, galinhas, cervos, raposas, javalis, ursos, jabutis e vaga-lumes), aldeões, mobs hostis de superfície e caverna, montarias domesticáveis (cavalos, porcos, Pássaros Arcanos e dragões) e barcos onde dá até para levar um animal junto.
- **Fluidos e visual:** água e lava escorrem diminuindo de altura, tem um shader realista opcional, ajustes gráficos, temas de interface e suporte para jogar no PC ou no celular.

## Controles

### PC (teclado e mouse)

| Tecla / Botão | O que faz |
| --- | --- |
| `W` `A` `S` `D` | Andar |
| `Espaço` | Pular / nadar / subir (voo ou montaria). No Criativo, 2x ativa ou desativa o voo |
| `Shift` | Agachar / descer (voo ou montaria) |
| `Ctrl` | Correr |
| `Botão esquerdo` | Quebrar blocos / atacar |
| `Botão direito` | Colocar blocos / usar item / interagir |
| `1`–`9` ou `Scroll` | Trocar o item na barra rápida |
| `E` | Inventário |
| `Q` | Soltar item |
| `V` | Trocar câmera |
| `C` | Menu de itens (só no Criativo) |
| `G` | Montar/desmontar ou entrar/sair do barco |
| `H` | Colocar ou tirar animal/montaria do barco |
| `Esc` | Pausar / fechar menus |

### Celular (toque)

| Controle | O que faz |
| --- | --- |
| Joystick na esquerda | Andar |
| Arrastar na direita | Girar a câmera |
| Botões laterais | Pular, atacar e usar/interagir |
| Ícone da mochila | Abrir inventário |

## Como rodar localmente

1. Baixe o ZIP ou clone o repositório:
   ```bash
   git clone https://github.com/lszxpro/VoxelCraft-public.git
   cd VoxelCraft-public
   ```
2. Abra o `index.html` no navegador.
3. Se o navegador implicar com abrir direto via `file://`, suba um servidor local simples:
   ```bash
   python -m http.server 8000
   ```
   Depois é só abrir `http://localhost:8000/index.html`.

## Como foi feito

O jogo roda em HTML, CSS e JavaScript com Three.js (`r128`), usando texturas procedurais geradas no próprio `<canvas>` e recursos livres.

Como comentei lá em cima, o código inteiro nasceu no *vibe coding*: eu vou bolando as ideias, testando cada atualização, caçando bugs e pedindo ajustes até ficar do jeito que eu quero.

## Status e próximos passos

Dá para jogar e explorar bastante coisa, mas ainda é um protótipo — então espere bugs e ajustes no meio do caminho. Por enquanto o foco é dar uma organizada nos arquivos do repositório, melhorar o desempenho no celular e ir polindo o que já está pronto.
