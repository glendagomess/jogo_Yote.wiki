# Yoté Digital — Organização do Repositório

## 1. Sobre o projeto

O **Yoté Digital** é um aplicativo do jogo de tabuleiro africano Yoté, desenvolvido utilizando **Flutter e Dart**.

O projeto será desenvolvido de forma colaborativa por quatro integrantes em um único repositório GitHub. Para evitar conflitos e manter o código organizado, o projeto será dividido em camadas, onde cada integrante possui uma responsabilidade principal.

A arquitetura utilizada segue uma divisão baseada em **DDD (Domain-Driven Design)** e separação de responsabilidades.

---

# 2. Estrutura do projeto

A estrutura principal do projeto será:

```text
lib/
├── app/
│   │
│   ├── presentation/
│   │   ├── controllers/
│   │   ├── views/
│   │   └── widgets/
│   │
│   ├── application/
│   │   ├── usecases/
│   │   └── dtos/
│   │
│   ├── domain/
│   │   ├── entities/
│   │   ├── value_objects/
│   │   ├── rules/
│   │   └── repositories/
│   │
│   └── infrastructure/
│       ├── datasources/
│       ├── repositories_impl/
│       └── services/
│
└── main.dart
```

Além da pasta `lib`, o projeto terá:

```text
test/
├── domain/
├── application/
├── infrastructure/
└── presentation/

docs/
├── arquitetura.md
├── contratos.md
└── integrantes.md
```

---

# 3. Divisão entre os integrantes

## Integrante 1 — Regras do jogo

### Responsável por:

```text
lib/app/domain/
```

O Integrante 1 será responsável pela lógica e pelas regras do jogo Yoté.

### Principais responsabilidades

- Tabuleiro 5x6;
- Peças;
- Jogadores;
- Movimentação das peças;
- Validação dos movimentos;
- Captura de peças;
- Troca de turno;
- Verificação de vitória ou derrota;
- Regras gerais do jogo.

### Organização sugerida

```text
domain/
├── entities/
│   ├── partida.dart
│   ├── jogador.dart
│   └── peca.dart
│
├── value_objects/
│   ├── posicao.dart
│   └── cor_peca.dart
│
├── rules/
│   ├── regra_movimento.dart
│   ├── regra_captura.dart
│   └── regra_vitoria.dart
│
└── repositories/
    └── partida_repository.dart
```

### Regra importante

O código do `domain` deve ser independente do Flutter e do banco de dados.

Não deve utilizar:

```dart
import 'package:flutter/material.dart';
```

nem acessar diretamente o SQLite.

---

# 4. Integrante 2 — Banco de dados

### Responsável por:

```text
lib/app/infrastructure/
```

O Integrante 2 será responsável pela persistência dos dados do jogo utilizando SQLite.

### Principais responsabilidades

- Configuração do banco;
- Criação das tabelas;
- Salvar partidas;
- Carregar partidas;
- Atualizar partidas;
- Excluir partidas;
- Conversão dos dados para armazenamento;
- Implementação dos repositórios.

### Organização sugerida

```text
infrastructure/
├── datasources/
│   └── sqlite_datasource.dart
│
├── repositories_impl/
│   └── partida_repository_impl.dart
│
└── services/
    └── database_service.dart
```

### Persistência do tabuleiro

O estado do tabuleiro 5x6 será armazenado em formato JSON na coluna:

```text
estado_tabuleiro
```

Dessa forma, não será necessário criar uma coluna para cada casa do tabuleiro.

### Contratos

As funções utilizadas na comunicação com a aplicação devem possuir nomes definidos previamente.

Exemplo:

```dart
salvarPartida()
carregarPartida()
deletarPartida()
```

---

# 5. Integrante 3 — Interface e interação

### Responsável por:

```text
lib/app/presentation/
```

O Integrante 3 será responsável por tudo que o jogador visualiza e utiliza no aplicativo.

### Principais responsabilidades

- Tela inicial;
- Tela do jogo;
- Tabuleiro 5x6;
- Casas do tabuleiro;
- Peças brancas e pretas;
- Seleção de peças;
- Animações;
- Placar;
- Indicação do jogador atual;
- Botões;
- Feedback visual;
- Responsividade;
- Interação através do toque.

### Organização sugerida

```text
presentation/
├── controllers/
│   └── game_controller.dart
│
├── views/
│   ├── home_view.dart
│   └── game_view.dart
│
└── widgets/
    ├── board/
    │   ├── yote_board.dart
    │   ├── board_cell.dart
    │   └── yote_piece.dart
    │
    ├── score/
    │   ├── score_board.dart
    │   └── player_indicator.dart
    │
    └── buttons/
        └── game_button.dart
```

### Regra importante

A interface não deve conter as regras do jogo.

Por exemplo, a tela pode informar:

```dart
onCellTapped(row, column);
```

Mas não deve decidir:

```dart
if (movimentoValido) {
    // ...
}
```

A interface apenas informa a ação do usuário e apresenta o resultado recebido das outras camadas.

---

# 6. Integrante 4 — Integração e orquestração

### Responsável por:

```text
lib/app/application/
```

O Integrante 4 será responsável por fazer a ligação entre a interface, as regras do jogo e o banco de dados.

Essa função é responsável pela **orquestração do fluxo da aplicação**.

### Principais responsabilidades

- Gerenciar o fluxo do jogo;
- Receber ações da interface;
- Chamar as regras do domínio;
- Atualizar o estado da aplicação;
- Solicitar o salvamento dos dados;
- Carregar partidas salvas;
- Comunicar os resultados para a interface;
- Coordenar os casos de uso;
- Manter os contratos entre os integrantes.

### Organização sugerida

```text
application/
├── usecases/
│   ├── iniciar_nova_partida.dart
│   ├── tentar_mover_peca.dart
│   ├── carregar_jogo_salvo.dart
│   └── salvar_estado_atual.dart
│
└── dtos/
    ├── partida_dto.dart
    └── movimento_dto.dart
```

---

# 7. Fluxo de uma jogada

O fluxo esperado para uma jogada será:

```text
USUÁRIO
   ↓
INTERFACE
Integrante 3
   ↓
APPLICATION
Integrante 4
   ↓
DOMAIN
Integrante 1
   ↓
Resultado da regra
   ↓
APPLICATION
Integrante 4
   ↓
INFRASTRUCTURE
Integrante 2
   ↓
SQLite
```

Depois disso, o resultado retorna para a interface:

```text
SQLite / Domain
       ↓
Application
       ↓
Presentation
       ↓
Interface atualizada
```

---

# 8. Exemplo de uma jogada

O jogador toca em uma peça do tabuleiro.

A interface informa:

```text
Origem: [2,3]
Destino: [2,5]
```

O Integrante 4 recebe essa solicitação.

Ele não calcula diretamente se o movimento é válido.

Ele chama o domínio:

```text
Application
     ↓
Domain
     ↓
"Movimento permitido"
```

O domínio retorna o resultado da jogada.

O Integrante 4 atualiza o estado da aplicação e solicita ao Integrante 2 que salve a nova situação da partida.

Por fim, o resultado é enviado para a interface, que atualiza:

- posição da peça;
- peça capturada;
- placar;
- jogador atual;
- animações;
- estado visual do tabuleiro.

---

# 9. Contratos entre os integrantes

Para evitar problemas durante a integração, os nomes das funções utilizadas entre as camadas devem ser definidos previamente.

## Integrante 1 — Domain

```text
validarMovimento()
executarMovimento()
verificarVencedor()
```

## Integrante 2 — Infrastructure

```text
salvarPartida()
carregarPartida()
deletarPartida()
```

## Integrante 3 — Presentation

```text
onCellTapped()
onNewGame()
mostrarErro()
atualizarTabuleiro()
```

## Integrante 4 — Application

```text
iniciarNovaPartida()
tentarMoverPeca()
carregarJogoSalvo()
salvarEstadoAtual()
```

Os nomes podem ser alterados pela equipe durante o planejamento, mas, depois de definidos, devem ser utilizados de forma consistente em todo o projeto.

---

# 10. Uso de Mocks

Durante o desenvolvimento, os integrantes não precisam esperar que os outros terminem suas partes.

Serão utilizados **Mocks**, ou seja, implementações temporárias que simulam as funcionalidades reais.

Por exemplo, enquanto o banco ainda não estiver pronto:

```text
salvarPartida()
       ↓
"Fingi que salvei!"
```

Isso permite que a aplicação seja testada antes da implementação definitiva.

Os Mocks devem utilizar os mesmos nomes e contratos das implementações reais.

Antes da entrega final, os Mocks deverão ser removidos e substituídos pelas implementações reais.

---

# 11. Regras de arquitetura

As quatro camadas principais devem ser mantidas:

```text
domain
application
presentation
infrastructure
```

### Domain

Contém as regras e conceitos principais do jogo.

### Application

Coordena os casos de uso e faz a comunicação entre as camadas.

### Presentation

Responsável pela interface e interação com o usuário.

### Infrastructure

Responsável pela persistência e implementações concretas, como SQLite.

---

# 12. Regra de dependências

As camadas não devem criar atalhos.

A interface não deve acessar diretamente o banco.

Errado:

```text
Presentation
     ↓
SQLite
```

Correto:

```text
Presentation
     ↓
Application
     ↓
Infrastructure
```

Da mesma forma, as regras do jogo devem permanecer no `domain`.

A separação das camadas é uma das principais regras do projeto.

---

# 13. Organização do Git

O projeto será mantido em um único repositório.

As branches principais de desenvolvimento serão:

```text
main

integrante-1-regras
integrante-2-banco
integrante-3-interface
integrante-4-integracao
```

### Integrante 1

```text
integrante-1-regras
```

Trabalha principalmente em:

```text
domain/
```

### Integrante 2

```text
integrante-2-banco
```

Trabalha principalmente em:

```text
infrastructure/
```

### Integrante 3

```text
integrante-3-interface
```

Trabalha principalmente em:

```text
presentation/
```

### Integrante 4

```text
integrante-4-integracao
```

Trabalha principalmente em:

```text
application/
```

---

# 14. Regras para commits

Os commits devem possuir mensagens claras.

Exemplos:

```text
feat: cria entidade partida
feat: implementa regra de movimento
feat: cria banco SQLite
feat: cria tabuleiro 5x6
feat: adiciona caso de uso iniciar partida
fix: corrige carregamento da partida
fix: corrige seleção de peça
docs: atualiza documentação
```

Evitar mensagens muito genéricas como:

```text
teste
mudanças
alterações
coisas
asdf
```

---

# 15. Regra de convivência do repositório

Cada integrante deve trabalhar principalmente dentro da sua área de responsabilidade.

Antes de alterar arquivos de outra área, a alteração deve ser combinada com o integrante responsável.

Nenhuma camada deve ignorar a arquitetura para facilitar uma implementação.

O objetivo é manter o projeto organizado e permitir que os quatro integrantes possam trabalhar simultaneamente sem misturar responsabilidades.

---

# 16. Objetivo da integração

Ao final do desenvolvimento, as partes deverão funcionar juntas:

```text
┌───────────────────────┐
│     PRESENTATION      │
│     Integrante 3      │
│                       │
│  Telas + Tabuleiro    │
└───────────┬───────────┘
            │
            ↓
┌───────────────────────┐
│      APPLICATION      │
│     Integrante 4      │
│                       │
│      Orquestração     │
└───────┬───────┬───────┘
        │       │
        ↓       ↓
┌───────────┐ ┌───────────────┐
│  DOMAIN   │ │INFRASTRUCTURE │
│ Int. 1    │ │    Int. 2     │
│           │ │               │
│ Regras    │ │    SQLite     │
└───────────┘ └───────────────┘
```

O resultado esperado é um único aplicativo Flutter, desenvolvido pelos quatro integrantes, com cada parte isolada e posteriormente integrada através da camada `application`.