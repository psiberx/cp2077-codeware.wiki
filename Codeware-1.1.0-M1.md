## Entities

### Components

You can access entity components using new `GetComponents()` method.

```swift
let player = GetPlayer(...);
let components = player.GetComponents();

for component in components {
    LogChannel(n"DEBUG", s"Component: \(component.GetName()) \(component.GetClassName())");
}
```

## Widgets

### Layers and windows

All UI layers and windows can now be accessed, which gives direct access to all existing widgets, game and logic controllers.

```swift
let uiSystem = GameInstance.GetUISystem(...);
let layers = uiSystem.GetLayers();

for layer in layers {
    LogChannel(n"DEBUG", s"UI Layer: \(layer.GetLayerName()) \(layer.GetGameController().GetClassName())");
}
```

You can list all currently spawned game controllers:

```swift
let uiSystem = GameInstance.GetUISystem(...);
let layers = uiSystem.GetLayers();

for layer in layers {
    for controller in layer.GetGameControllers() {
        LogChannel(n"DEBUG", s"Game Controller: \(controller.GetClassName())");
    }
}
```

You can also access a layer directly by its name:

```swift
let uiSystem = GameInstance.GetUISystem(...);
let hudRoot = uiSystem.GetLayer(n"inkHUDLayer").GetVirtualWindow();

let hello = new inkText();
hello.SetText("HELLO HUD");
hello.SetFontFamily("base\\gameplay\\gui\\fonts\\orbitron\\orbitron.inkfontfamily");
hello.SetFontStyle(n"Bold");
hello.SetFontSize(200);
hello.SetTintColor(new HDRColor(1.1761, 0.3809, 0.3476, 1.0));
hello.SetAnchor(inkEAnchor.Centered);
hello.SetAnchorPoint(0.5, 0.5);
hello.Reparent(hudRoot);
```

### Scripted widgets

Widgets and controllers created from scripts are now attached to all internal game systems and fully functional.

TODO: native controllers `inkScrollController`

TODO: widget references

TODO: `inkComponent`

### Backwards compatibility

Existing mods can keep using `inkCustomController`, but it's not recommended for new mods. 

## Resources

Resource references (`rRef` and `raRef`) can now be imported and manipulated from scripts.

```swift
@addField(WeaponObject)
native let effect: ResourceRef;

@addField(inkMask)
native let textureAtlas: ResourceAsyncRef;
```

Reference can be initialized by assigning a resource path using `*=` operator:

```swift
let weapon = new WeaponObject();
weapon.effect *= r"base\\gameplay\\game_effects\\strongmelee.es";

LogChannel(n"DEBUG", s"Hash: \(ResourceRef.GetHash(weapon.effect))");
LogChannel(n"DEBUG", s"Loaded: \(ResourceRef.IsLoaded(weapon.effect))");
```

## Vehicle System

### Garage manipulations

Player vehicles can now be enabled by record ID instead of string, which normally can't be retrieved at runtime.

```swift
let vehicleSystem = GameInstance.GetVehicleSystem(game);
vehicleSystem.EnablePlayerVehicleID(t"Vehicle.v_sport2_quadra_type66_avenger_player", true);
```

## Utilities

### CNames

```swift
let name = n"test";
let hash = NameToHash(name);

LogChannel(n"DEBUG", s"Name: \(name) -> Hash: \(hash)");
```

### NodeRefs

```swift
let nodeRef = CreateNodeRef("$/my/new/#node");

LogChannel(n"DEBUG", s"NodeRef: \(NodeRefToHash(nodeRef))");
```

### Hashing

```swift
let h1: Uint64 = FNV1a64("test");
let h2: Uint32 = FNV1a32("test");
let h3: Uint32 = Murmur3("test");
```

### Bitwise operations

```swift
let b1: Uint64 = BitSet64(0, 4, true);
let b2: Uint16 = BitShiftL16(1, 3);
```
