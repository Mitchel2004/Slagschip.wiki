# GridCell
```cs
namespace PlayerGrid
```
```cs
public class GridCell
```

## Fields
```cs
public Vector2Int position
```
_De positie van de cel op een raster_

---

```cs
public bool isTaken
```
_Geeft aan of de cel een schip bevat_

## Constructors
```cs
public GridCell(Vector2Int position)
```
_Maakt een nieuwe GridCell met de gegeven positie_

---

# GridHandler
```cs
namespace PlayerGrid
```
```cs
public class GridHandler : MonoBehaviour
```

## Fields
```cs
public static GridHandler instance
```
_De singleton instance van de GridHandler_

---

```cs
public UnityEvent<bool> onValidate
```
_Een event voor het doorgeven wanneer er een validation check wordt gedaan_

---

```cs
public UnityEvent<Vector2> onMove;
```
_Een event dat doorgeeft waar het schip naartoe wordt verplaatst_

---

```cs
public UnityEvent<bool> onHit
```
_Een event dat wordt aangeroepen wanneer de raycast het raster raakt_

---

```cs
private const byte _gridSize
```
Constante waarde: 10
_Een integer dat aangeeft hoe hoog en breed het raster is_

---

```cs
private GridCell[,] _grid
```
_Het raster van cellen waarop de schepen worden berekent_

---

```cs
private GridCell _current
```
_De huidige cell waar het schip op wordt berekent_

---

```cs
private InputAction _rotateLeft
```
_De InputAction voor het naar links draaien van het schip_

---

```cs
private InputAction _rotateRight
```
_De InputAction voor het naar rechts draaien van het schip_

---

```cs
private ShipBehaviour _ship
```
_Het schip wat nu wordt geplaatst_

---

```cs
[SerializeField] private LayerMask interactionLayers
```
_De layers die de raycast kan raken_

## Properties

---

# GridShape
```cs
namespace PlayerGrid
```
```cs
public class GridShape
```

## Fields
```cs
public Vector2Int[] offsets
```
_De vorm van de GridShape gebaseerd op 1 middelpunt_

## Methods
```cs
public void RotateClockwise()
```
_Draait de offsets met de klom mee_

---

```cs
public void RotateClockwise()
```
_Draait de offsets tegen de klok in_

---

# ShipBehaviour
```cs 
namespace Ships
```
```cs
public class ShipBehaviour : MonoBehaviour
```

## Fields
```cs
public GridShape shape
```
_De vorm van het schip_

---

```cs
public UnityEvent onPlace
```
_Een event dat wordt aangeroepen wanneer het schip wordt geplaatst_

---

```cs
public UnityEvent onClick
```
_Een event dat wordt aangeroepen wanneer er op het schip wordt gedrukt_ 

---

```cs
public UnityEvent onStartMove
```
_Een event dat wordt aangeroepen wanneer het schip begint met verplaatst worden_

---

```cs
public Vector2Int position
```
_De positie van het middelpunt (offset 0,0 van de shape) op het raster_

---

```cs
private MeshRenderer _renderer
```
_De MeshRenderer van het child object_

---

```cs
private Material _material
```
_De Material van het child object_

---

```cs
private InputAction _rotateLeft
```
_De InputAction voor het naar links draaien van het schip_

---

```cs
private InputAction _rotateRight
```
_De InputAction voor het naar rechts draaien van het schip_

---

```cs
private System.Action<InputAction.CallbackContext> _rotateLeftAction
```
_De actie die uitgevoerd wordt wanneer het schip naar links moet draaien_

---

```cs
private System.Action<InputAction.CallbackContext> _rotateRightAction
```
_De actie die uitgevoerd wordt wanneer het schip naar rechts moet draaien_

## Properties

```cs
public UnityEvent<ShipBehaviour> OnClear
```
_Een event dat wordt aangeroepen wanneer het raster de oude cellen moet terug zetten_

## Methods

```cs
private void Start()
```
_Start wordt aangeroepen voordat een van de update methods voor de eerste keer is aangeroepen_

---

```cs
private void InitializeEvents()
```
_Zet alle input events op de juiste action_

---

```cs
private void SetEnabled(bool enabled)
```
_Zet de \_renderer op de juiste enabled state_

---

```cs
private void MoveTo(Vector2 position)
```
_Zet de positie van het schip op het raster_

---

```cs
private void Rotate(Vector3 rotation)
```
_Zet de rotatie van het schip_

---

```cs
private void ResetRotation()
```
_Zet de rotatie van het schip terug naar 0,0,0_

---

```cs
private void Validate(bool _isOnGrid)
```
_Controleert of het schip op een legale plek staat_

---

```cs
private void OnMouseDown()
```
_Wordt aangeroepen wanneer er met de muis op het object wordt gedrukt_

---

```cs
private void Selectable()
```
_Wordt aangeroepen wanneer het schip selecteerbaar is aan het begin van het spel_

---

```cs
private void Moveable()
```
_Wordt aangeroepen wanneer het schip rond kan bewegen_

---

```cs
private void Placed()
```
_Wordt aangeroepen wanneer het schip neergezet wordt_