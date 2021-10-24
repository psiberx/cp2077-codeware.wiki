Localization System allows you to:

- Translate the mod based on the game language settings
- Use different language packages for the interface and subtitles 
- Vary translations based on player gender

You can have translations for all languages supported by the game:

| Code    | Language | Code    | Language |
| :---    | :---     | :---    | :---     |
| `pl-pl` | Polish | `ru-ru` | Russian |
| `en-us` | English | `pt-br` | Brazilian Portuguese |
| `es-es` | Spanish | `jp-jp` | Japanese |
| `fr-fr` | French | `zh-tw` | Traditional Chinese |
| `it-it` | Italian | `ar-ar` | Arabic |
| `de-de` | German | `cz-cz` | Czech |
| `es-mx` | Latin American Spanish | `hu-hu` | Hungarian |
| `kr-kr` | Korean | `tr-tr` | Turkish |
| `zh-cn` | Simplified Chinese | `th-th` | Thai |

## How To Use

### Localization Provider

First, you need to define a localization provider. 
The main purpose of the provider is to resolve packages by language code and define fallback language:

```
module MyMod.Localization
import BaseLib.Localization.*

public class LocalizationProvider extends ModLocalizationProvider {
  public func GetPackage(language: CName) -> ref<ModLocalizationPackage> {
    switch language {
      case n"en-us": return new English();
      case n"de-de": return new German();
      case n"it-it": return new Italian();
      default: return null;
    }
  }

  public func GetFallback() -> CName {
    return n"en-us";
  }
}
```

The provider can also track locale changes and notify other components of the mod:

```
public class LocalizationProvider extends ModLocalizationProvider {
  public func OnLocaleChange() -> Void {
    // Notify other components, clear cache, ...
  }
}
```

### Localization Packages

Second, you define localization packages that contain translations for a specific language: 

```
module MyMod.Localization
import BaseLib.Localization.*

public class English extends ModLocalizationPackage {
  protected func DefineTexts() -> Void {
    this.Text("MyMod-Title", "Best Mod");
    this.Text("MyMod-Action-Use", "Do It");

    // To define gender specific translations:
    this.TextM("MyMod-Greeting", "Hey Boy");
    this.TextF("MyMod-Greeting", "Hey Girl");
        
    // Alternatively it can be one statement:
    this.Text("MyMod-Greeting", "Hey Girl", "Hey Boy");
  }

  protected func DefineSubtitles() -> Void {
    // this.Subtitle(...);
    // this.SubtitleM(...);
    // this.SubtitleF(...);
  }
}
```

### Localization System

To access translations you need the instance of the Localization System:

```
module MyMod.UI
import BaseLib.UI.*
import BaseLib.Localization.*

public class MyModWidget extends inkCustomController {
  protected let m_title: ref<inkText>;

  protected let m_action: ref<inkText>;

  protected let m_translator: ref<LocalizationSystem>;

  protected cb func OnInitialize() -> Void {
    this.m_title.SetText(this.GetLocalizedText("MyMod-Title"));
    this.m_action.SetText(this.GetLocalizedText("MyMod-Action-Use"));
  }

  protected func GetLocalizedText(key: String) -> String {
    if !IsDefined(this.m_translator) {
      this.m_translator = LocalizationSystem.GetInstance(this.GetGame());
    }
    return this.m_translator.GetText(key);
  }
}
```

All public methods of the Localization System:

```
public class LocalizationSystem extends ScriptableSystem {
  public func GetInterfaceLanguage() -> CName
  public func GetSubtitleLanguage() -> CName
  public func GetVoiceLanguage() -> CName
  public func GetPlayerGender() -> PlayerGender

  public func GetText(key: String) -> String
  public func GetSubtitle(key: String) -> String

  public static func GetInstance(game: GameInstance) -> ref<LocalizationSystem>
}
```

## Third-Party Translations

Translations can also be provided by mod users in the form of another mod:

```
module MyMod_Chinese
import BaseLib.Localization.*

public class LocalizationProvider extends ModLocalizationProvider {
  public func GetPackage(language: CName) -> ref<ModLocalizationPackage> {
    return Equals(language, n"zh-cn") ? new LocalizationPackage() : null;
  }
}

public class LocalizationPackage extends ModLocalizationPackage {
  protected func DefineTexts() -> Void {
    this.Text("MyMod-Title", "最佳模组");
    this.Text("MyMod-Action-Use", "做吧");
  }
}
```

## Migration

One of the goals was to create a solution very close to native localization.
If you want to switch to native localization, there is a Cyber Engine Tweaks mod which 
can export all translations from a specified provider in json format suitable 
for converting with WolvenKit.
