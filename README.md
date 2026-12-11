# Projeto Interface II

> **Bigodes** é um gato de rua magrinho e faminto. Para sobreviver no bairro, ele atravessa ruas, rios e telhados recolhendo ração e enfrentando gatos territoriais.

---

## Ficha técnica

| Item | Definição |
| --- | --- |
| **Nome** | Não definido |
| **Gênero** | Arcade casual de travessia (*lane-crossing*) |
| **Plataforma** | PC (Steam) |
| **Público-alvo** | Jogadores casuais a partir de 10 anos, que gostam de partidas curtas |
| **Idiomas** | Português e inglês |

---

## Estilo de arte

2D *flat*.

## Paleta de cores

Cenário em tons calmos e elementos importantes em tons mais fortes.

## Acessibilidade

- Avisos visuais.
- Perigos identificados pela forma e pela animação.

---

## Fluxo de telas

### Tela inicial

```mermaid
flowchart TD
    A[Tela inicial] --> B[Jogar]
    A --> C[Configurações]
    A --> D[Sair]

    B --> E[Fase atual do jogador]

    C --> F[Vídeo]
    C --> G[Áudio]
    C --> H[Controles]
    C --> I[Acessibilidade]

    D --> J[Fecha o jogo]
```

| Botão | Ação |
| --- | --- |
| **Jogar** | Leva o jogador para a fase em que ele parou |
| **Configurações** | Abre as abas de Vídeo, Áudio, Controles e Acessibilidade |
| **Sair** | Fecha o jogo |
