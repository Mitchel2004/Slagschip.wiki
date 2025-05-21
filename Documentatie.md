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