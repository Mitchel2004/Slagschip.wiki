# EEffectType
```cs
namespace FX.Enumeration
```
```cs
public enum EEffectType
```

<br>

## Enumerators
```cs
Particle, // Een effect gebaseerd op particles, zoals vonken of rook
Audio     // Een geluidseffect, zoals een explosie of klikgeluid
```

---

# ETiming
```cs
namespace FX.Enumeration
```
```cs
public enum ETiming
```

<br>

## Enumerators
```cs
StartWithPrevious, // Start tegelijkertijd met het vorige effect
StartAfterPrevious // Start nadat het vorige effect is afgelopen
```

---

# Effect
```cs
namespace FX
```
```cs
public class Effect
```

<br>

## Fields
```cs
// Het moment waarop het effect moet starten (tegelijk of na een ander)
public ETiming timing;

// Het type effect (particle of audio)
public EEffectType effectType;

// De ParticleSystem die afgespeeld wordt bij dit effect
public ParticleSystem particleSystem;

// Het audiobestand dat afgespeeld wordt bij een audio-effect
public AudioClip audioClip;

// De AudioSource die het audiobestand afspeelt
public AudioSource audioSource;

// Tijd (in seconden) voordat het effect gestart wordt
[SerializeField] private float delay;

// Wordt aangeroepen wanneer het effect begint
public UnityEvent onEffectStart;

// Wordt aangeroepen wanneer het effect eindigt
public UnityEvent onEffectEnd;

// Timer die de vertraging voor het starten van het effect regelt
private CountdownTimer _delayTimer;

// Timer die de totale duur van het effect bijhoudt
private CountdownTimer _timer;
```

## Properties
```cs
// Geeft de lengte (duur) van het effect terug op basis van het type
public float Length { get; }
```

## Methods
```cs
// Initialiseert de timers en voegt events toe
public void Initialize();

// Start het effect met vertraging
public void Play();

// Stopt het effect direct, afhankelijk van het type
public void Stop();

// Wordt aangeroepen wanneer de delay-timer eindigt, en speelt het effect af
private void PlayEffect();
```

---

# FXSystem
```cs
namespace FX
```
```cs
public class FXSystem : MonoBehaviour
```

<br>

## Fields
```cs
// De lijst van effecten die dit systeem beheert
[SerializeField] private List<Effect> effects;

// Speel automatisch bij het starten van het spelobject
[SerializeField] private bool playOnStart;

// Aantal effecten dat momenteel actief is
private int _effectCount = 0;

// Teller om bij te houden hoeveel effecten zijn beëindigd
private int _effectItteration = 0;

// Wachtlijst met batches van effecten die na elkaar worden afgespeeld
private Queue<UnityAction> _queue = new Queue<UnityAction>();
```

## Methods
```cs
// Wordt aangeroepen tijdens het aanmaken van het object, vult de queue
private void Awake();

// Initialiseert alle effecten en voegt listeners toe
private void Start();

// Speelt het volgende batch van effecten af
public void Play();

// Stopt alle actieve effecten
public void Stop();

// Vult de queue met batches effecten op basis van hun timing
private void FillQueue();

// Initialiseert alle effecten en voegt CheckEnd toe aan hun onEffectEnd event
private void InitializeEffects();

// Wordt aangeroepen telkens wanneer een effect eindigt en controleert of een nieuwe batch gestart moet worden
private void CheckEnd();
```

---

# GameData
```cs
namespace Multiplayer
```
```cs
public class GameData : NetworkBehaviour
```

<br>

## Fields
```cs
// Singleton-instantie van GameData
public static GameData instance;

// De speler-ID van de speler die momenteel aan de beurt is
public NetworkVariable<ulong> currentPlayerTurn = new();
```

## Methods
```cs
// Stelt de singleton in of vernietigt duplicaten
private void Awake();

// Wordt aangeroepen wanneer dit object gespawned wordt via Netcode
public override void OnNetworkSpawn();

// Zet de speler die als eerste aan de beurt is (alleen op de server)
private void InitializePlayerTurn();

// Wisselt naar de volgende speler in de lijst (alleen via server RPC)
[Rpc(SendTo.Server)]
public void SwitchPlayerTurnRpc();
```

---

# PlayerInputHandler
```cs
namespace (global namespace)
```
```cs
public class PlayerInputHandler : NetworkBehaviour
```

<br>

## Methods
```cs
// Wordt aangeroepen wanneer het netwerkobject gespawned wordt, schakelt input tijdelijk uit en registreert OnLoadCompleted
public override void OnNetworkSpawn();

// Wordt aangeroepen bij het voltooien van het laden van een scène (alleen voor de eigenaar)
[Rpc(SendTo.Owner)]
private void OnLoadCompletedRpc(ulong _clientId, string _sceneName, LoadSceneMode _loadSceneMode);

// Coroutine die de input van de speler na één frame inschakelt
private IEnumerator EnablePlayerInput(PlayerInput _playerInput);
```

---

# GridCell
```cs
namespace PlayerGrid
```
```cs
public class GridCell
```

<br>

## Constructors
```cs
// Constructor die de positie en wereldpositie van de cel instelt
public GridCell(Vector2Int _position, Vector3 _worldPosition);
```

<br>

## Fields
```cs
// De cell-positie binnen het grid (in grid-coördinaten)
public Vector2Int position;

// De wereldpositie van deze gridcel
public Vector3 worldPosition;

// Of deze cel al bezet is door een schip
public bool isTaken;
```

---

# GridHandler
```cs
namespace PlayerGrid
```
```cs
public class GridHandler : NetworkBehaviour
```

<br>

## Fields
```cs
// De singleton-instantie van GridHandler
public static GridHandler instance

// De DashboardHandler voor het beheren van UI
[SerializeField] private DashboardHandler _dashboardHandler;

// GameData voor het regelen van game events
[SerializeField] private GameData gameData;

// De grootte van het grid object
private float _gridScale => transform.localScale.x;

// De grote van het grid (breedte en hoogte)
public const byte gridSize; // const waarde: 10

// Het maximaal aantal schepen die geplaatst mogen worden
private const byte _maxShips; // const waarde: 5

// Het maximaal aantal mijnen die geplaatst mogen worden
private const byte _maxMines; // const waarde: 2

// Teller voor de hoeveelheid mijnen
private int _mineCount;

// Teller voor de hoeveelheid gezonken schepen
private int _sunkenShipsCount;

// Het grid van cellen
private GridCell[,] _grid;

// De cell waar de muis op staat
private GridCell _current;

// De acties voor het draaien van schepen
private InputAction _rotateLeft, _rotateRight;

// Het schip dat nu geplaatst wordt
private ShipBehaviour _ship;

// Een lijst van alle schepen op het grid
private UniqueList<ShipBehaviour> _ships = new UniqueList<ShipBehaviour>();

// Of er nu een schip geplaatst wordt
private bool _placing = false;

// De lagen waar het grid zich op bevindt
[SerializeField] private LayerMask interactionLayers;
```

<br>

## Properties
```cs
// Een event dat wordt aangeroepen wanneer het schip moet controlleren of de positie correct is
public UnityEvent<bool> OnValidate { get; private set; }

// Een event dat wordt aangeroepen wanneer de muis naar een nieuwe cell beweegt
public UnityEvent<Vector3> OnMove { get; private set; }

// Een event dat wordt aangeroepen wanneer de muis boven het grid hangt
public UnityEvent<bool> OnHover { get; private set; }

// Een event dat wordt aangeroepen om aan te geven of het grid af is
public UnityEvent<bool> OnIsReady { get; private set; }

// Een event dat wordt aangeroepen wanneer er wordt aangevallen door een raket
public UnityEvent<GridCell> OnAttacked { get; private set; }

// Een event dat wordt aangeroepen wanneer er een mijn wordt geplaatst
public UnityEvent<GridCell> OnMineSet { get; private set; }

// Het schip dat de juiste events aangeroepen krijgt wanneer hij geplaatst moet worden
public ShipBehaviour Ship { private get; set;}
```

<br>

## Methods
```cs
// Initializeer de singleton en het grid
private void Awake();

// Initializeer de input
private void Start();

// Zorg ervoor dat alle rotatie input wordt gebonden
private void InitializeInput();

// Creëer het grid met alle cellen
private void InitializeGrid();

// Beweeg over het grid met de muis
private void FixedUpdate();

// Gebruik de muis om op het grid de cell te vinden waar de muis over hangt
private void MoveOnGrid();

// Controleer of alle schepen en mijnen geplaatst zijn
private void CheckReadiness();

// Is de positie waar het schip nu staat mogelijk
private bool IsValidPosition();

// Plaats het huidige schip op het grid
public void Place();

// Heeft de speler verloren of gewonnen
private void WinLoseCheck();

// Haal het gevraagde schip van het grid af
public void Clear(ShipBehaviour _requestedShip);

// Controlleer of de target cell een treffer of misser is
[Rpc(SendTo.NotMe)]
public void CheckTargetCellRpc(byte _targetCell);

// Is de cel op de positie geraakt
public bool Hit(Vector2Int _position);

// Mijn treffer of misser
public void MineCallback(Vector2Int _target, bool _hit);

// Plaats een mijn op de gegeven target op de andere speler
[Rpc(SendTo.NotMe)]
public void PlaceMineRpc(byte _targetCell);

// Tel de mijnen omhoog voor de andere speler
[Rpc(SendTo.NotMe)]
private void IncrementMineCountRpc();

// Zorg ervoor dat schepen niet meer verplaatst kunnen worden
public void LockGrid();

// Krijg het schip op de gegeven cel
public ShipBehaviour ShipFromCell(GridCell _cell);

// Krijg het schip op de gegeven positie op het grid
public ShipBehaviour ShipFromPosition(Vector2Int _position);

// Krijg de wereld positie van een grid positie
public Vector3 CellWorldPosition(Vector2Int _cellPosition);

// Mag er nog een mijn geplaatst worden
public bool MineAllowed();
```

---

# GridShape
```cs
namespace PlayerGrid
```
```cs
[System.Serializable]
public class GridShape
```

<br>

## Fields
```cs
// Alle cellen die samen deze vorm maken
public Vector2Int[] offsets;
```

<br>

## Properties
```cs
// Krijg de index van de gegeven waarde
public int this[Vector2Int offset] { get; }
```

<br>

## Methods
```cs
// Draai de vorm rechtsom
public void RotateClockwise();

// Draai de vorm linksom
public void RotateCounterClockwise();

// bevat de vorm deze cell
public bool ContainsOffset(Vector2Int _offset);
```

---

```cs

```