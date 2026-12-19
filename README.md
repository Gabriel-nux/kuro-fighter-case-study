<p align="center">
  <img src="docs/media/00_readme_header_banner.png" alt="Kuro Fighter 2.0 - Kenji e Kuro-Oni" width="100%">
</p>

<p align="center">
  <img alt="Java 22+" src="https://img.shields.io/badge/Java-22%2B-0B0E14?style=flat-square">
  <img alt="Java2D" src="https://img.shields.io/badge/render-Java2D-0B0E14?style=flat-square">
  <img alt="60 FPS Lockstep" src="https://img.shields.io/badge/60%20FPS-Lockstep%20UDP-0B0E14?style=flat-square">
  <img alt="0,0 B/frame" src="https://img.shields.io/badge/simula%C3%A7%C3%A3o-0%2C0%20B%2Fframe-0B0E14?style=flat-square">
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-0B0E14?style=flat-square">
  <img alt="9 Lutadores - 9 Arenas" src="https://img.shields.io/badge/9%20Lutadores-9%20Arenas-0B0E14?style=flat-square">
</p>

# Kuro Fighter 2.0

Estudo de engenharia em Java puro, sem engine: um jogo de luta 2D completo para Windows com simulação determinística em ponto fixo a 60 Hz, que roda a **0,0 B/frame** durante a luta, render HD 1280 x 720 em Java2D e online por UDP lockstep.
O jogo traz 9 lutadores, 9 arenas vivas com plataformas, Modo História, Treino com hitboxes, online e replays.
Aqui estão a arquitetura, os benchmarks medidos e o executável para teste; o código-fonte permanece privado.

<p align="center">
  <img src="docs/media/01_hero_combat_platforms.gif" alt="Kenji conecta uma sequência aérea e Reika rebate a bandeja de Alice" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Gabriel-nux/kuro-fighter-case-study/releases/download/v2.0.0/Kuro_Fighter_2_Trailer_Oficial_1080p60.mp4"><b>Trailer Oficial (1080p60)</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Gabriel-nux/kuro-fighter-case-study/releases/tag/v2.0.0"><b>Baixar na Release v2.0.0</b></a>
</p>

---

## Arquitetura

```mermaid
graph LR
  IN["Entrada: teclado, XInput, DirectInput, rede"] --> SIM["Simulação 60 Hz<br/>ponto fixo, 640 x 360<br/>0,0 B/frame"]
  NET["Netcode<br/>UDP lockstep<br/>checksum a cada 60 f"] <--> SIM
  SIM --> REP["Replay determinístico<br/>só entradas + semente"]
  SIM -->|"estado somente leitura"| GFX["Render HD<br/>Java2D 1280 x 720"]
  SIM -->|"eventos"| AUD["Mixer de áudio próprio<br/>0 B por bloco"]
  PAK["Empacotamento<br/>pak SHA-256, runtime jlink,<br/>instalador Windows"] --> GFX
  PAK --> AUD
```

- **Simulação.** Passo fixo de 1/60 s com acumulador, coordenadas em ponto fixo (escala 256), RNG `XorShift32` semeado pelo anfitrião. Pools fixos (16 projéteis, 64 partículas, 4 clones/armadilhas): nenhum objeto novo durante a luta. Efeitos cosméticos têm RNG próprio e nunca tocam o estado da luta.
- **Render.** Lógica em 640 x 360; quadro composto num buffer 1280 x 720 e mostrado em escala inteira com letterbox. A arte HD é reduzida uma vez na carga; no laço os frames são copiados 1:1. Mapas vivos rodam só no render.
- **Netcode.** Lockstep sobre UDP com atraso de entrada, checksum de estado a cada 60 quadros, ping ao vivo, aviso de conexão perdida, teto de pacotes e descarte contra flood.
- **Combate.** Buffer de ação de 6 f, Parry de 6 f, Guard Crush, agarrão com Throw Tech, Target Combo, launcher, Special Cancel, escala de dano e gravidade, hit-stop em frames, barra EX e Finalização.
- **Empacotamento.** Recursos num arquivo único cifrado com SHA-256 global e por entrada; bytecode ofuscado; runtime mínimo gerado por `jlink` (`java.base` + `java.desktop`); executável nativo e instalador Windows.

## Números medidos

Números da versão 2.0, medidos pelos testes do repositório privado nesta máquina de desenvolvimento.

| Área | Medição |
|---|---|
| Simulação determinística 60 Hz | **0,0 B/frame** em todos os cenários (8.000 quadros cada, com bots, Treino, kits e comandos 2.0) |
| Determinismo | checksum idêntico bit a bit em 2 execuções com a mesma semente |
| Mixer de áudio | **0 B** em 4.000 blocos; BGM em laço na RAM 0 B em 10 s; streaming 0 B em 4 s |
| Replay | luta de 3.374 quadros em **3.581 bytes** (~3,5 KB), checksum conferido a cada 60 quadros |
| Soak test headless | **1.000 lutas** 9 x 9: 0 exceção, 0 travamento, 0,0 B/frame em 3,93 M quadros, 28 sementes sem divergência, 3,2 s |
| Render completo (update + render) | 2.121 B/frame, teto de 2.500 (custo interno do Java2D) |
| Boot do menu | 1,09 s (limite do teste: 1,5 s) |
| Arquivo de recursos | 2.093 arquivos, 269,3 MB, AES-256-CTR + SHA-256; build determinístico (hash idêntico em 3 builds) |
| Bytecode de release | 216 classes ofuscadas, sem tabelas de linha ou variáveis locais |
| Distribuição | `KuroFighter-Setup.exe` 300,6 MB, `KuroFighter-Portatil.zip` 302,2 MB |
| Suíte de testes | **Java 1.323 PASS, 0 FAIL, 0 SKIP** (23 suítes) + **Python 103**, 0 pulados; 20 contratos JSON validados |

### Limites conhecidos

- O online foi provado em loopback (127.0.0.1); partidas entre dois PCs não fazem parte da medição acima.
- O balanceamento foi medido CPU contra CPU (soak); a faixa de 35 a 65% de vitórias ainda não vale para todos os lutadores e depende de playtest humano.
- O build ofuscado é exercitado por um teste de fumaça; as suítes rodam sobre as classes não ofuscadas.
- O boot com o arquivo de recursos a frio, em disco lento, não foi medido.

## Vitrine

| Combate e precisão | Elenco e 9 arenas vivas |
|:---:|:---:|
| <img width="100%" alt="Tetsu apara o corte de Kenji e quebra a guarda" src="docs/media/02_parry_guard_crush.gif"> | <img width="100%" alt="Os nove lutadores em ação nas suas arenas" src="docs/media/03_roster_9_showcase.gif"> |
| **Finalizações assinatura** | **Interface Kuro Arcade 2.0 e 36 visuais** |
| <img width="100%" alt="Finalizações de Kenji, Kage e Kuro-Oni" src="docs/media/04_finisher_climax.gif"> | <img width="100%" alt="Seleção, confronto e armário de visuais" src="docs/media/05_ui_kuro_arcade_skins.gif"> |
| **Modo História "A Fenda de Kuro"** | **Treino F1, online e replays** |
| <img width="100%" alt="Capítulos, diálogos na arena viva e desbloqueio" src="docs/media/06_story_living_arena.gif"> | <img width="100%" alt="Hitboxes do Treino, sala online, controle e replays" src="docs/media/07_training_hitboxes_online.gif"> |

## Elenco e arenas

<details>
<summary>Ver elenco (9 lutadores) e matriz 3×3 de arenas</summary>

| Lutador | Título | Arquétipo | Vida | Arena | Liberação |
|---|---|---|---:|---|---|
| KENJI | Samurai | Equilibrado | 1000 | Costa do Torii | Inicial |
| TETSU | Ronin | Rushdown | 920 | Bosque de Outono | Inicial |
| REN | Shinobi | Técnico / Armadilhas | 950 | Telhados de Neo-Kuro | Inicial |
| ALICE | Maid Anime | Rushdown ágil | 900 | Mercado Neon | Capítulo 1 |
| REIKA | Piloto Plugsuit | Zoner / Pressão | 960 | Jaula 02 | Capítulo 2 |
| ROXY | Demônia Punk | Brawler / Grappler | 1080 | Beco do Submundo | Capítulo 3 |
| KAGE | Ceifador Sombrio | Bruiser / Sombras | 1150 | Ruínas Carmesim | Capítulo 4 |
| VARKEN | Executor Pesado | Heavy / Juggernaut | 1200 | Ponte de Ferro | Capítulo 5 |
| KURO-ONI | Chefe Final | Boss técnico | 1100 | Trono da Fenda | Capítulo final |

Seleção de arena em matriz 3 x 3:

| Coluna 1 | Coluna 2 | Coluna 3 |
|:---:|:---:|:---:|
| Costa do Torii | Bosque de Outono | Telhados de Neo-Kuro |
| Mercado Neon | Jaula 02 | Beco do Submundo |
| Ruínas Carmesim | Ponte de Ferro | Trono da Fenda |

- Cada arena tem 3 camadas em parallax, plataformas semissólidas, partículas e luzes próprias e tema musical autoral.
- **36 visuais** (4 por lutador): o padrão de cada um mais **27 desbloqueáveis por maestria**, 3 missões por lutador, avaliadas no fim da partida.
- Modo História em 6 capítulos: diálogo na arena, luta contra a CPU do capítulo, cerimônia de desbloqueio e epílogo.

</details>

## Controles

| Ação | Controle 8BitDo (modo X) / Xbox | Teclado P1 | Teclado P2 |
|---|---|---|---|
| Mover / pular / agachar | direcional ou analógico esquerdo | W A S D | setas |
| Soco fraco / forte | X / Y | J / K | Num1 / Num2 |
| Chute fraco / forte | A / B | U / I | Num4 / Num5 |
| Defesa | LB + RB | L | Num0 |
| Poder 1 / Poder 2 | LT / RT | O / P | Num7 / Num8 |
| Finalização | LT + RT juntos | O + P juntos | Num7 + Num8 juntos |
| Pausa | START | ENTER | BACKSPACE |

Controle universal: Xbox/XInput tem prioridade; DualShock 4, DualSense, controles Nintendo e USB genérico (DirectInput) são lidos pela `winmm.dll` com perfil automático por fabricante, sem ler o mesmo controle duas vezes, e P1 e P2 podem usar tipos diferentes. Nos menus, A confirma e B volta. Qualquer tecla pode ser remapeada em Opções e Controles, que também tem um teste simultâneo de teclado para dois jogadores.

## Download

Os binários ficam na **[Release v2.0.0](https://github.com/Gabriel-nux/kuro-fighter-case-study/releases/tag/v2.0.0)**, nunca no histórico do Git:

| Arquivo | Uso |
|---|---|
| `KuroFighter-Setup.exe` | instalador Windows x64 (não precisa de Java instalado) |
| `KuroFighter-Portatil.zip` | versão portátil: extrair e abrir `KuroFighter.exe` |
| `LEIA-ME.txt` | instalação e controles |
| `SHA256SUMS.txt` | hashes SHA-256 dos dois arquivos |
| `Kuro_Fighter_2_Trailer_Oficial_1080p60.mp4` | trailer oficial |

SHA-256 do build atual:

```text
ebc5040d047bdc557a77185a7c9bbf6e69c666931d574e892c0f0c1f1cc28528  KuroFighter-Setup.exe
21f72d588e722bff25e49ee562ae1b4e2672e9542192c4f53f801c01bd453a7f  KuroFighter-Portatil.zip
```

Conferência no PowerShell:

```powershell
Get-FileHash .\KuroFighter-Setup.exe -Algorithm SHA256
```

## Licença e contato

O código do motor é fechado; as mídias deste repositório são publicadas apenas para visualização e avaliação (veja [LICENSE](LICENSE)). Para avaliar o trabalho em mais detalhe: berlofaspike@gmail.com.
