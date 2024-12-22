# Intenções de mudança (22/12/24):

## Classe ModeManager:

[Linha 73] `Array<Node> nodes = GetNode("/root/Game/LevelManager/Level").GetChildren()`

**Mudar para:** `Array<Node> nodes = CurrentLevel.GetChildren()`

***

[Linha 98] `Region = GetNode<NavigationRegion2D>("/root/Game/LevelManager/Level/Navigation")`

**Mudar para:** `Region = CurrentLevel.GetNode<NavigationRegion2D>(Navigation")`