# O que é:
Esta classe representa uma espécie de [máquina de estado](https://pt.wikipedia.org/wiki/M%C3%A1quina_de_estados_finita), capaz de discernir contexto e definir se o jogador está no momento de simulação (ou seja, dar ordens a unidades, atacar, etc.) ou de construção.

Pode-se dizer também que é um gerenciador de contexto.

Foi inspirado em The Sims, onde existe o modo simulação, modo construção e modo compra, onde cada modo de jogo tem suas especificações, UI, interações, etc.

Assim sendo, o [Controller](https://github.com/Jaete/Clawtopia/wiki/Controller) emite sinais mas cada estado faz uma coisa diferente com o mesmo sinal recebido.

# Propriedades:

`bool CurrentlyBaking` Detecta se o jogo está atualmente realizando bake da NavigationRegion do nível atual. ([Sobre Baking](https://docs.godotengine.org/en/stable/classes/class_navigationregion2d.html#class-navigationregion2d-method-bake-navigation-polygon))

`Array<Building> BuildingsToBake` Lista de controle para detectar se existem ainda construções para serem integradas ao NavigationRegion no momento que uma chamada de bake termina.

`NavigationRegion2D Region` Referência ao node de navegação do nível atual. 

`Dictionary GameModes` Lista de modos de jogo (GameModes) para o gerenciador lidar. É composto por chave string e valor Variant, para ser adicionado o node no valor.

`GameMode CurrentMode` Referência ao modo de jogo atual, como numa [Node-based state machine](https://www.youtube.com/watch?v=i0Y6anqiJ-g).

`int BuildingCount` Contador de construções atuais no nível.

`string TowerType` Armazena o tipo de torre atualmente sendo construída quando o método de iniciar a visualização da construção é chamado.

`int FightersTowerCount` Contador de torres construídas do tipo Lutadores

`int GreatCommuneCount` Contador de torres construídas do tipo Purrlamento (provavelmente sempre será 1)

`int SalmonCottageCount` Contador de torres construídas do tipo Cabana do Pescador

`string ResourceBuildType` Armazena o tipo de construção de recurso atualmente sendo construída quando o método de iniciar a visualização da construção é chamado.

`int ResourceBuildCount` Contador de construções de recursos

`int HouseCount` Contador de casas.

`Director Director` Referência à classe Diretor, que não está implementada ainda. 

`Node2D CurrentLevel` Referência ao node do nível atual.

# Métodos

### Initialize()
Método que realiza as configurações iniciais da classe, guarda referências a outros nodes e coloca o modo inicial como SimulationMode.
Faz uso do `SetGameModes()` e `SetInitialBuildings()`

### ChangeMode(String mode, String building, String type)
Realiza a mudança de modo de jogo, ativado pelo sinal emitido pelo próprio modo de jogo.

### SetGameModes()
Checa todos os nodes filhos para adicioná-los como GameMode no Dictionary, se forem desta classe.

### SetInitialBuildings()
Percorre todos os nodes do nível atual para detectar se são construções, fazer as contagens e checar os tipos que já estiverem dispostos no mapa na hora da inicialização do node. Além disso, também utiliza os métodos em cada construção para adicioná-las a lista e realizar o bake do NavigationRegion, considerando as construções atuais. (Ver como funciona em Construções)

### _Process(double delta)
Sobrescreve a função _Process da Godot para chamar o método Update do GameMode atual.

### _Ready()
Realiza as configurações iniciais do node usando o método `Initialize()`

# Estrutura:

Abaixo a estrutura atual da classe no momento em que se encontra a build mais atualizada do jogo.

```cs
using Godot;
using Godot.Collections;
using System;

public partial class ModeManager : Node2D
{
    public bool CurrentlyBaking = false;
    public Array<Building> BuildingsToBake = new();
    public NavigationRegion2D Region;

    public Dictionary GameModes = (Dictionary) new Dictionary<string, Variant>();
    public GameMode CurrentMode;
    public int BuildingCount;

    public string TowerType;
    
    public int FightersTowerCount;
    public int GreatCommuneCount;
    public int SalmonCottageCount;

    public String ResourceBuildType;
    public int ResourceBuildCount;

    public int HouseCount;

    public Director Director;
    public Node2D CurrentLevel;

    public override void _Ready() {
        Initialize();
    }

    public void Initialize() {
        //Director = GetNode<Director>("/root/Game/Director");
        CurrentLevel = GetNode<Node2D>("/root/Game/LevelManager/Level");
        SetGameModes();
        SetInitialBuildings();
        CurrentMode = (GameMode) GameModes["SimulationMode"];
    }

    public void ChangeMode(String mode, String building, String type) {
        CurrentMode.Exit();
        CurrentMode = (GameMode)GameModes[mode];
        if (CurrentMode is BuildMode buildMode) {
            buildMode.BuildingType = building;
            switch (buildMode.BuildingType) {
                case Constants.TOWER:
                    TowerType = type;
                    break;
                case Constants.RESOURCE:
                    ResourceBuildType = type;
                    break;
            }
        }
        CurrentMode.Enter();
    }

    public override void _Process(double delta) {
        CurrentMode.Update();
    }

    public void SetGameModes(){
        Array<Node> modes = GetChildren();
        foreach (var mode in modes) {
            if (mode is GameMode gameMode) {
                gameMode.ModeTransition += ChangeMode;
                GameModes[gameMode.Name] = gameMode;
            }
        }
    }

    public void SetInitialBuildings(){
        Array<Node> nodes = GetNode("/root/Game/LevelManager/Level").GetChildren();
        foreach (var node in nodes) {
            if (node is Building build){
                BuildingCount++;
                Building building = build;
                if (building.Data.Type == Constants.TOWER) {
                    if (building.Name.ToString().Contains(Constants.FIGHTERS)){
                        building.SelfIndex = FightersTowerCount;
                        FightersTowerCount++;
                    }
                }
                if (building.Data.Type == Constants.RESOURCE) { 
                    if (building.Name.ToString().Contains(Constants.COMMUNIST)){
                        building.SelfIndex = SalmonCottageCount;
                        SalmonCottageCount++;
                    }
                }
                if (building.Data.Type == Constants.COMMUNE) { 
                    building.SelfIndex = GreatCommuneCount;
                    GreatCommuneCount++;
                }
                BuildingsToBake.Add(building);
                building.RebakeAddBuilding(true);
            }
        }
        Region = GetNode<NavigationRegion2D>("/root/Game/LevelManager/Level/Navigation");
        Region.BakeNavigationPolygon();
        BuildingsToBake.Clear();
    }

}
```