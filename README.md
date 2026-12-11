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
 
```mermaid
flowchart TD
    A[Tela inicial] --> B[Jogar]
    A --> C[Configurações]
    A --> D[Sair]
 
    B --> E[Fase atual]
    B --> F[Fases]
    F --> G[Fase escolhida]
 
    C --> H[Vídeo]
    C --> I[Áudio]
    C --> J[Controles]
    C --> K[Acessibilidade]
 
    D --> L[Fecha o jogo]
```

### Tela inicial
 
| Botão | Ação |
| --- | --- |
| **Jogar** | Abre a tela Jogar |
| **Configurações** | Abre a tela de Configurações |
| **Sair** | Fecha o jogo |

### Jogar
 
| Botão | Ação |
| --- | --- |
| **Fase atual** | Leva o jogador para a fase em que ele parou |
| **Fases** | Abre o mapa de fases, onde o jogador escolhe qual fase jogar |

### Configurações
 
Abas: **Vídeo**, **Áudio**, **Controles** e **Acessibilidade**. A aba selecionada fica destacada, e o conteúdo dela aparece ao lado.
