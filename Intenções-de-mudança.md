# 22/12/2024:

## Classe ModeManager:

[Linha 73] `Array<Node> nodes = GetNode("/root/Game/LevelManager/Level").GetChildren()`

**Mudar para:** `Array<Node> nodes = CurrentLevel.GetChildren()`

***

[Linha 98] `Region = GetNode<NavigationRegion2D>("/root/Game/LevelManager/Level/Navigation")`

**Mudar para:** `Region = CurrentLevel.GetNode<NavigationRegion2D>(Navigation")`

***

### Mudança estrutural: 
Fazer com que a classe seja realmente como uma máquina de estado e o ModeManager que responderá aos sinais, então chamando o método correspondente em cada GameMode, para que não haja sobreposição e evite a verificação que atualmente ocorre:

`if (ModeManager.CurrentMode is not SimulationMode) { return ; }`