# Sistemas Gráficos Interativos (FEUP, 2021/22)

Três projetos de computação gráfica 3D em **WebGL**, feitos em JavaScript com a WebCGF (a biblioteca da FEUP
sobre WebGL), na unidade curricular de Sistemas Gráficos Interativos da Licenciatura em Engenharia Informática e
Computação. O último é um **jogo de corridas** jogável no browser.

Trabalho de grupo de **José Ferrão** e **Pedro Simões**. Este repositório é um fork do repositório do grupo.

![Jogo de corridas: vista na primeira pessoa do carro na linha de partida, com o velocímetro, o tempo e as voltas](tp3/screenshots/LAIG3_T02_G02_6.png)

## Os projetos

| Projeto | O que é | Técnicas |
|---|---|---|
| [**TP3: jogo de corridas**](tp3/) | Jogo de Fórmula 1 com menu 3D, duas pistas, duas dificuldades, *power-ups*, obstáculos, contagem de voltas e tempo, e um modo demo em que o carro percorre a pista sozinho | Pistas lidas de mapas SVG, animações por *keyframes*, HUD com texto desenhado por *shaders* GLSL, várias câmaras, deteção de colisões |
| [**TP2: grafo de cena em XML**](tp2/) | Um pavilhão da NBA (o All-Star de 2021) descrito num ficheiro XML e desenhado por um *parser* de grafo de cena | Grafo de cena com herança de materiais e texturas, primitivas próprias (cilindros, esferas, triângulos), superfícies NURBS (*patches*), luzes e câmaras definidas no XML |
| [**TP1: sala**](tp1-basecode/) | Uma sala com mesas, cadeiras e um candeeiro | Modelação com primitivas, materiais, texturas e iluminação |

![Pavilhão da NBA desenhado a partir do grafo de cena em XML](tp2/screenshots/overview.png)

## O meu contributo

O histórico de commits mostra quem fez o quê. No jogo de corridas (TP3), fiz:
- o **carro**: a carroçaria e a asa traseira;
- os **efeitos dos power-ups e dos obstáculos**, que mudam com a dificuldade (velocidade, tempo ganho ou perdido,
  direção mais sensível);
- o **modo demo**: as rotas e o carro a percorrer a pista com animação por *keyframes*;
- a **contagem decrescente, as voltas e as condições de vitória e derrota**;
- o **menu 3D, as câmaras** e o aspeto visual das pistas.

No grafo de cena (TP2), fiz as superfícies NURBS (planos e *patches*), os triângulos, os cilindros, as texturas e as
luzes.

## Como correr

Os projetos usam módulos ES, por isso precisam de um servidor web local. Na raiz do repositório:

```bash
python3 -m http.server 8080
```

e abrir http://localhost:8080/tp3/ (ou `/tp2/`). As instruções do jogo estão no
[manual do utilizador](tp3/UsersManual.pdf).

Cada pasta tem um README com mais capturas de ecrã: [TP1](tp1-basecode/README.md), [TP2](tp2/README.md),
[TP3](tp3/README.md).
