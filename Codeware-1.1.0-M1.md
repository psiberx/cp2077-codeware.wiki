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

### Spawning widgets

When spawning widgets you can attach any custom game or logic controller on the fly.
If a library item defines controller, it will be overridden by your controller.
All controller properties set by the library item are inherited.

To override the controller you have to specify the controller class name next to the library item name:

```swift
let btn = this.SpawnFromLocal(parent, n"HyperlinkButton:MyButtonController");
```

When widget is spawning the controller will be overriden.

```swift
public class MyButtonController extends MenuItemController {
    protected cb func OnInitialize() -> Bool {
        super.OnInitialize();

        let data: MenuData;
        data.label = "My Button";
        data.icon = n"ico_deck_hub";

        this.Init(data);
    }
}
```

Controller overrides also work inside `.inkwidget` library.
When a widget requires a library item, for example, `inkVirtualGridController`, 
you can also insert the controller into the library item name: `itemDisplay` → `itemDisplay:MyMod.MyController`.

### Scripted widgets

Widgets and controllers created from scripts are now attached to all game systems and fully functional.
You can initialize any native controller, e.g. `inkScrollController`, or create your own.

The new `inkComponent` class allows you to define the widget and logic as one unit:

```swift
public class MyComponent extends inkComponent {
    // Called when component is created
    // Must return the root widget of the component
    protected cb func OnCreate() -> ref<inkWidget> {
        let root = new inkRectangle();
        root.SetAnchor(inkEAnchor.Fill);
        root.SetOpacity(1.0);

        return root;
    }

    // Called when component is attached to the widget tree
    protected cb func OnInitialize() {}

    // Called when component is no longer used anywhere
    protected cb func OnUninitialize() {}
    
    public func SetColor(color: HDRColor) {
        this.GetRootWidget().SetTintColor(color);
    }
}
```

Then it can be added to an existing widget tree:

```swift
let comp = new MyComponent();
comp.SetColor(new HDRColor(1.1761, 0.3809, 0.3476, 1.0));
comp.Reparent(parent);
```

### Backwards compatibility

Existing mods can keep using `inkCustomController` without changes. 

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

### Unlocking vehicles

Player vehicles can now be enabled by record ID instead of string, which normally can't be retrieved at runtime:

```swift
let vehicleSystem = GameInstance.GetVehicleSystem(...);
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

### Hash functions

```swift
let hash1: Uint64 = FNV1a64("data");
let hash2: Uint32 = FNV1a32("data");
let hash3: Uint32 = Murmur3("data");
```

### Bitwise operations

```swift
let mask1: Uint64 = BitSet64(0, 4, true);
let mask2: Uint16 = BitShiftL16(1, 3);

LogChannel(n"DEBUG", s"BitTest: \(BitTest32(6, 1))");
```
