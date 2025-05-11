# 11/05/2025:
- Bugs corrigidos:
  - [PR 64](https://github.com/Jaete/Clawtopia/pull/65)
  - [PR 62](https://github.com/Jaete/Clawtopia/pull/63)

- Automatização do projeto em relação aos cards quando fazemos ações no projeto: [PR Link](https://github.com/Jaete/Clawtopia/pull/68)

# 01/01/2025:
Adiciona a coleta de recursos para os que estavam faltando, Catnip e Areia. Implementa o novo modelo de recursos para o aliado usar.

Maiores explicações na [Pull Request #20](https://github.com/Jaete/Clawtopia/pull/49)

# 23/12/2024:
Mudança estrutural nos recursos do jogo. Agora são um Dictionary com chave e valor, string e int.

Maiores explicações na [Pull Request #31](https://github.com/Jaete/Clawtopia/pull/47)


# 22/12/2024:

## Classe ModeManager:

[Linha 73] `Array<Node> nodes = GetNode("/root/Game/LevelManager/Level").GetChildren()`

**Mudar para:** `Array<Node> nodes = CurrentLevel.GetChildren()`

***

[Linha 98] `Region = GetNode<NavigationRegion2D>("/root/Game/LevelManager/Level/Navigation")`

**Mudar para:** `Region = CurrentLevel.GetNode<NavigationRegion2D>(Navigation")`

***

#### Mudança estrutural: 
Fazer com que a classe seja realmente como uma máquina de estado e o ModeManager que responderá aos sinais, então chamando o método correspondente em cada GameMode, para que não haja sobreposição e evite a verificação que atualmente ocorre:

`if (ModeManager.CurrentMode is not SimulationMode) { return ; }`

Maiores detalhes na [Pull Request #45](https://github.com/Jaete/Clawtopia/pull/46)

## Classe Building:
Mudar o BuildTickTimer da classe SceneTreeTimer para Timer (que permanece instanciado mesmo quando o tempo acaba), pois está ocorrendo alguns problemas de tentar encontrar o node quando ainda não existe ou algo do tipo.