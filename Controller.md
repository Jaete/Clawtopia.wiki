# O que é:
Esta classe é um centralizador de recebimento de inputs do jogador e processamento. Verifica-se o input e emite o sinal correspondente.

# Sinais:

### MouseDoubleClickedEventHandler()
Emitido quando recebe o input do tipo DoubleClick, que já é nativo da Godot. (Ainda a testar se funciona)

### MousePressedEventHandler(Vector2 coords)
Emitido quando recebe o input do tipo Pressed, que já é nativo da Godot, com o botão ESQUERDO do mouse.

### MouseReleasedEventHandler(Vector2 coords)
Emitido quando recebe o input do tipo !Pressed (not pressed), nativo da Godot, com o botão ESQUERDO. Não existe um tipo Released, apenas checa-se se o input é o contrário de Pressed.

### MouseRightPressedEventHandler(Vector2 coords)
Emitido quando o recebe o input do tipo Pressed, nativo, com o botão DIREITO do mouse.

# Propriedades:
`ModeManager ModeManager` Referência ao node ModeManager. Possivelmente mudará para uma referência ao LevelManager.

# Métodos
### _Ready()
Sobrescreve o método nativo da Godot para inicializar a variável do ModeManager com o GetNode.

### _Input(InputEvent @event)
Sobrescreve o método nativo da Godot para receber o @event e checar se foi _Pressed_ ou _not Pressed_ e também qual botão foi pressionado, então emitindo o sinal correspondente.

# Estrutura:

Abaixo a estrutura atual da classe no momento em que se encontra a build mais atualizada do jogo.

```cs
public partial class Controller : Node
{
	[Signal]
	public delegate void MouseDoubleClickedEventHandler();
	[Signal]
	public delegate void MousePressedEventHandler(Vector2 coords);
	[Signal]
	public delegate void MouseReleasedEventHandler(Vector2 coords);
	[Signal]
	public delegate void MouseRightPressedEventHandler(Vector2 coords);

	public ModeManager ModeManager;
	public override void _Ready(){
		ModeManager = GetNode<ModeManager>("/root/Game/ModeManager");
	}

	public override void _Input(InputEvent @event){
		var eventButton = @event as InputEventMouseButton;
		if (eventButton is { Pressed: true, ButtonIndex: MouseButton.Left }){
			EmitSignal(SignalName.MousePressed, ModeManager.CurrentLevel.GetLocalMousePosition());
		}
		if (eventButton is { Pressed: false, ButtonIndex: MouseButton.Left }){
			EmitSignal(SignalName.MouseReleased, ModeManager.CurrentLevel.GetLocalMousePosition());
		}
		if (eventButton is { DoubleClick: true, ButtonIndex: MouseButton.Left }){
			EmitSignal(SignalName.MouseDoubleClicked, ModeManager.CurrentLevel.GetLocalMousePosition());
		}
		if (eventButton is { Pressed: true, ButtonIndex: MouseButton.Right }){
			EmitSignal(SignalName.MouseRightPressed, ModeManager.CurrentLevel.GetLocalMousePosition());
		}
	}
}
```