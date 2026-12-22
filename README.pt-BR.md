<div align="center">

<img src="src/tessera_piano/resources/icons/tessera-48.png" width="64" alt="">

# Tessera Piano

**Biblioteca MIDI e interpretação musical para pianos do Roblox.**<br>
Importa a música, cuida do fraseado e do pedal e toca pelo teclado no Visual Pianos.

[![Verificações](https://github.com/Bernardo-vignatti/TesseraPiano/actions/workflows/checks.yml/badge.svg)](https://github.com/Bernardo-vignatti/TesseraPiano/actions/workflows/checks.yml)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-d9a441)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-2b2b2b)
![Python](https://img.shields.io/badge/Python-3.12-3776ab?logo=python&logoColor=white)
![Qt Quick](https://img.shields.io/badge/Qt%20Quick-PySide6-41cd52?logo=qt&logoColor=white)

[**Baixar**](https://github.com/Bernardo-vignatti/TesseraPiano/releases/latest) · [Read in English](README.md) · [Desenvolvimento](docs/development.md) · [Alterações](CHANGELOG.md)

<img src="docs/images/player.png" alt="Reprodução no Tessera Piano" width="100%">

</div>

## Por que existe

Tocar um MIDI apertando teclas costuma soar mecânico e perder o pedal. O Tessera Piano trata o arquivo como música: planeja fraseado, articulação e sustentação antes de enviar a primeira tecla.

## Recursos

| | |
|---|---|
| 🎼 **Biblioteca** | Importe MIDI, `piano.json` ou partitura TXT, ou escolha uma peça da coleção. |
| 🎹 **61 ou 88 teclas** | Adapta as notas ao alcance do instrumento. |
| 🎭 **Interpretação** | *Original*, *Natural* ou *Expressivo*, com intensidade ajustável. |
| 🦶 **Pedal** | Usa o pedal do MIDI ou cria pedalização contextual quando ele não existe. |
| 🖥️ **Aplicativo** | Temas claro e escuro, movimento reduzido, atalhos, arrastar arquivos e bandeja. |
| 🔐 **Atualização assinada** | Cada download é conferido por manifesto assinado e SHA-256. |
| 🛑 **Parada segura** | Mudar de janela interrompe a execução, para as teclas não irem a outro programa. |

## Como funciona

```mermaid
flowchart LR
  A[MIDI, JSON ou TXT] --> B[Modelo musical<br>faixas, andamento, pedal]
  B --> C[Interpretação<br>fraseado e sustentação]
  C --> D[Agenda]
  D --> E[Teclas pelo Windows]
  E --> F[Piano no Roblox]
```

O aplicativo confere se a janela selecionada pertence ao Roblox e envia teclas comuns pelo Windows. Ele não lê nem altera a memória do jogo.

## Como tocar

1. Baixe e execute o instalador da [última versão](https://github.com/Bernardo-vignatti/TesseraPiano/releases/latest). O Python já vem junto.
2. Escolha uma música e o alcance de 61 ou 88 teclas. Para 88, ative também **88key** no jogo.
3. Abra o piano no [Visual Pianos](https://www.roblox.com/games/5593470048/Visual-Pianos) e feche o chat.
4. Pressione **F6** e selecione o jogo durante a contagem.
5. Use **F8** ou **Esc** para interromper.

O instalador não tem certificado de editor do Windows, então o SmartScreen pode mostrar um aviso.

<details>
<summary><b>Pedal, biblioteca e atalhos</b></summary>

- **Pedal:** *Automático* usa o CC64 quando existe e gera pedalização quando não existe. *Apenas MIDI*, *Ligado*, *Desligado* e *Manual* também estão disponíveis. No Visual Pianos, **Espaço solto liga a sustentação e Espaço segurado desliga**.
- **Importações antigas** continuam funcionando. Para recuperar faixas, alturas ou pedal que uma versão antiga não guardou, reimporte o MIDI original.
- **Biblioteca:** dá para renomear e remover músicas, e as exclusões podem ser desfeitas nas configurações. Atualizar ou desinstalar preserva seus dados.
- **Atalhos:** Ctrl+O importa, Ctrl+F busca e Ctrl+, abre as configurações.
</details>

## Desenvolvimento

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements-dev.lock
.venv\Scripts\python -m pip install -e . --no-deps
.venv\Scripts\python -m tessera_piano
.venv\Scripts\python -m pytest -q
```

Cada push roda os testes, o Ruff, uma verificação da interface real com saída de teclado simulada e uma busca de segredos no histórico. O [guia de desenvolvimento](docs/development.md) explica compilação e publicação.

<details>
<summary><b>Estrutura do projeto</b></summary>

```
src/tessera_piano/   modelo musical, importação, interpretação, reprodução, atualização e interface QML
tests/               testes de lógica e compatibilidade
scripts/             build, assinatura e verificações de interface e instalação
packaging/           lançador, instalador e licenças
repertoire/          partituras de origem, com créditos
docs/                guia de desenvolvimento e imagens
```
</details>

## Limitações conhecidas

- Só funciona no Windows.
- O teclado do computador não transmite velocity: o volume das notas depende do jogo.
- Os testes automáticos não verificam o som recebido no jogo.

## Privacidade

Sem telemetria. Músicas e preferências ficam em `%LOCALAPPDATA%\TesseraPiano`. O único acesso à rede é a busca opcional por novas versões no GitHub.

## Licença

Código em [MIT](LICENSE). Músicas e dependências mantêm suas [licenças e atribuições](THIRD_PARTY_NOTICES.md). Projeto independente, sem afiliação com o Roblox ou o Visual Pianos.
