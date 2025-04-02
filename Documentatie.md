# Documentatie

## ShipBehaviour
```cs 
namespace Ships
```
```cs
public class ShipBehaviour : MonoBehaviour
```

### Fields
```cs
public GridShape shape
```
_De vorm van het schip._

---

```cs
public UnityEvent onPlace
```
_Een event dat wordt aangeroepen wanneer het schip wordt geplaatst._

---

```cs
public UnityEvent onClick
```
_Een event dat wordt aangeroepen wanneer er op het schip wordt gedrukt._ 

---

```cs
public UnityEvent onStartMove
```
_Een event dat wordt aangeroepen wanneer het schip begint met verplaatst worden._

---

```cs
public Vector2Int position
```
_De positie van het middelpunt (offset 0,0 van de shape) op het raster._

### Properties

```cs
public UnityEvent<ShipBehaviour> OnClear
```
_Een event dat wordt aangeroepen wanneer het raster de oude cellen moet terug zetten._






