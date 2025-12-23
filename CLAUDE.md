# CLAUDE.md - AI Assistant Guide for Volumey

## Project Overview

**Volumey** is a Windows volume mixer application that provides global hotkeys to control your Windows audio system. It is a WPF application built with .NET Core 3.1, targeting Windows 10 (18362.0+) and Windows 11.

### Key Features
- Global hotkeys to control volume of any application
- Global hotkeys for output device volume and mute
- Global hotkeys for foreground application volume
- Hotkeys to change default output device
- On-screen display notifications
- In-app volume mixer (accessible via hotkey or tray icon)
- Dark/light theme based on Windows accent color
- Multi-language support (13 languages)

### License
GPL-3.0

## Architecture

The project follows the **MVVM (Model-View-ViewModel)** pattern with additional layers for data providers and Windows Core Audio API wrappers.

### Solution Structure
```
Volumey.sln
├── Volumey/                 # Main WPF application
├── Volumey.Tests/           # Unit tests (xUnit)
└── Volumey.Package/         # MSIX packaging for Microsoft Store
```

### Build Configurations
- **Debug|x64** - Development builds
- **Release|x64** - Release builds
- **Store|x64** - Microsoft Store builds (includes `STORE` preprocessor directive)

## Directory Structure

### `/Volumey` - Main Application

```
Volumey/
├── App.xaml(.cs)           # Application entry, exception handling
├── Startup.cs              # Main entry point, mutex for single instance
├── CoreAudioWrapper/       # Windows Core Audio API integration
│   ├── CoreAudio/          # COM interfaces and enums
│   │   ├── Enums/          # AudioSessionState, DeviceState, etc.
│   │   └── Interfaces/     # IAudioSessionControl, IMMDevice, etc.
│   └── Wrapper/            # Managed wrappers around COM interfaces
├── DataProvider/           # Data access layer
│   ├── DeviceProvider.cs   # Audio device management (singleton)
│   ├── AppSettings.cs      # Serializable application settings
│   ├── SettingsProvider.cs # Settings persistence
│   └── ScreenInfoProvider.cs
├── Helper/                 # Utility classes
│   ├── HotkeyManager.cs    # Global hotkey registration (Windows API)
│   ├── HotkeyHookManager.cs# Keyboard hook for non-blocking hotkeys
│   ├── NativeMethods.cs    # P/Invoke declarations
│   ├── IconHelper.cs       # Icon conversion utilities
│   └── NotificationManagerHelper.cs
├── Model/                  # Domain models
│   ├── OutputDeviceModel.cs    # Audio output device
│   ├── MasterSessionModel.cs   # Device master volume
│   ├── AudioProcessModel.cs    # Application audio session
│   ├── AudioSessionModel.cs    # Individual audio session
│   └── HotKey.cs, SystemHotkey.cs
├── View/                   # WPF views
│   ├── MainView.xaml       # Main window
│   ├── MixerView.xaml      # Volume mixer UI
│   ├── SettingsView.xaml   # Settings page
│   ├── Controls/           # Custom controls (HotkeyBox, VolumeSlider)
│   ├── Converters/         # Value converters
│   ├── SettingsPage/       # Settings sub-pages
│   └── Styles/             # Theme resources
├── ViewModel/              # ViewModels
│   ├── DeviceProviderViewModel.cs
│   ├── SettingsViewModel.cs
│   ├── ThemeViewModel.cs
│   └── Settings/           # Settings-related ViewModels
└── Resources/              # Localization and assets
    ├── Resources.resx      # Default (English) strings
    ├── Resources.*.resx    # Localized strings (de, es, fr, etc.)
    └── Icons/              # Tray icons, button icons
```

### `/Volumey.Tests` - Unit Tests
```
Volumey.Tests/
├── DeviceProviderTests.cs
├── DeviceProviderViewModelTests.cs
├── OutputDeviceModelTests.cs
├── MasterSessionModelTests.cs
├── AudioProcessModelTests.cs
├── HotkeysValidationTests.cs
└── ScreenInfoModelTests.cs
```

## Build and Development

### Prerequisites
- Visual Studio 2022 (v17.1+)
- .NET Core 3.1 SDK
- Windows 10 SDK (10.0.19041.0)
- Windows x64 environment

### Building
```bash
# Restore NuGet packages
dotnet restore Volumey.sln

# Build Debug
dotnet build Volumey.sln -c Debug

# Build Release
dotnet build Volumey.sln -c Release

# Build for Store
dotnet build Volumey.sln -c Store
```

### Running Tests
```bash
dotnet test Volumey.Tests/Volumey.Tests.csproj
```

### Key NuGet Dependencies
- **ModernWpfUI** (0.9.4) - Modern Windows UI styling
- **Microsoft.Xaml.Behaviors.Wpf** - XAML behaviors
- **Autoupdater.NET.Official** - Auto-update functionality
- **log4net-loggly** - Logging
- **WpfScreenHelper** - Multi-monitor support
- **Moq** (tests) - Mocking framework
- **xUnit** (tests) - Test framework

## Testing Conventions

### Test Structure
- Tests use **xUnit** framework with **Moq** for mocking
- Test classes are named `{ClassName}Tests.cs`
- Test methods follow the pattern: `{Scenario}Should{ExpectedBehavior}` or descriptive names

### Example Test Pattern
```csharp
[Fact]
public void HotkeysValidationShouldReturn_DiffError()
{
    // Arrange
    var upHotkey = new HotKey(Key.A);
    var downHotkey = new HotKey(Key.A);

    // Act
    var errorType = HotkeysControl.HotkeysAreValid(upHotkey, downHotkey);

    // Assert
    Assert.True(errorType == ErrorMessageType.Diff);
}
```

## Code Conventions

### General
- **Namespace**: `Volumey`, `Volumey.Model`, `Volumey.ViewModel`, etc.
- **File encoding**: UTF-8 with BOM for C# files
- **Indentation**: Tabs
- **Braces**: Allman style (braces on new lines)

### Naming Conventions
- **Classes/Interfaces**: PascalCase (`OutputDeviceModel`, `IDeviceProvider`)
- **Methods**: PascalCase (`GetDefaultDevice`, `OnPropertyChanged`)
- **Private fields**: camelCase with no prefix (`private bool noOutputDevices`)
- **Properties**: PascalCase (`public bool NoOutputDevices`)
- **Events**: PascalCase with descriptive names (`DeviceDisabled`, `VolumeChanged`)

### MVVM Pattern
- **Models** implement `INotifyPropertyChanged` where UI binding is needed
- **ViewModels** are in the `/ViewModel` directory
- **Views** (XAML) bind to ViewModels via `DataContext`
- Use `ICommand` for button actions (`ActionCommand` from Behaviors)

### Dispatcher Usage
UI updates from background threads must use the Dispatcher:
```csharp
private static Dispatcher dispatcher => App.Current?.Dispatcher ?? Dispatcher.CurrentDispatcher;

dispatcher.Invoke(() => {
    // UI updates here
});
```

### Resource Disposal
- Implement `IDisposable` for classes holding unmanaged resources
- Unsubscribe from events in `Dispose()`
- Use `using` statements or explicit disposal

## Key Components

### DeviceProvider (Singleton)
Central manager for audio output devices. Access via:
```csharp
IDeviceProvider provider = DeviceProvider.GetInstance();
```

### HotkeyManager
Registers global Windows hotkeys using Windows API:
```csharp
hotkeyManager.RegisterHotkey(new HotKey(Key.F1, ModifierKeys.Control));
hotkeyManager.HotkeyPressed += (hotkey) => { /* handle */ };
```

### AppSettings
Serializable settings class persisted via `SettingsProvider`. Contains:
- Hotkey configurations
- Theme settings
- Notification settings
- Volume step preferences

### Core Audio Wrapper
Wraps Windows Core Audio API (COM interfaces):
- `IMMDeviceEnumerator` - Enumerate audio devices
- `IAudioSessionManager2` - Manage audio sessions
- `IAudioEndpointVolume` - Control device volume
- Implements notification callbacks for device/session changes

## Localization

Supported languages (in `Resources/`):
- English (default), German (de), Spanish (es), French (fr)
- Hindi (hi), Italian (it), Japanese (ja), Portuguese (pt)
- Russian (ru), Turkish (tr), Chinese (zh), Ukrainian (uk-ua)

### Adding Translations
1. Copy `Resources.resx` to `Resources.{culture-code}.resx`
2. Translate string values
3. Add `<EmbeddedResource>` entry in `Volumey.csproj` if needed

### Using Localized Strings
```csharp
string text = Volumey.Resources.Resources.SomeKey;
```

## Common Tasks

### Adding a New Hotkey Feature
1. Add hotkey properties to `AppSettings.HotkeysAppSettings`
2. Create ViewModel in `/ViewModel/Settings/`
3. Create settings page XAML in `/View/SettingsPage/`
4. Register hotkey in relevant manager class
5. Handle `HotkeyPressed` event

### Adding a New Audio Session Feature
1. Extend `AudioProcessModel` or `AudioSessionModel`
2. Update `OutputDeviceModel` if device-level
3. Add UI bindings in `MixerView.xaml` or relevant view

### Modifying Device Detection
Core logic is in:
- `CoreAudioWrapper/Wrapper/DeviceEnumerator.cs`
- `DataProvider/DeviceProvider.cs`

## Tips for AI Assistants

### Before Making Changes
1. Read related files first to understand patterns
2. Check if similar functionality exists elsewhere
3. Consider thread safety (UI dispatcher, semaphores)
4. Review test coverage for the area

### Windows-Specific Considerations
- This is a Windows-only WPF application
- Many features use P/Invoke and COM interop
- Test hotkey changes carefully (system-wide impact)
- Handle device disconnection gracefully

### Common Pitfalls
- Forgetting to unsubscribe from events in `Dispose()`
- Not using Dispatcher for UI updates from callbacks
- Not checking for null references in device/session handlers
- Hotkey registration can fail if already registered by another app

### Build Environment
- Requires Windows x64 for building and testing
- Store builds use `STORE` preprocessor directive for Store-specific code
- Debug builds include additional logging

### Preprocessor Directives
```csharp
#if STORE
// Microsoft Store-specific code
#endif

#if DEBUG
// Debug-only code
#endif
```

## File Reference Quick Guide

| Task | Key Files |
|------|-----------|
| Volume control logic | `Model/MasterSessionModel.cs`, `Model/AudioProcessModel.cs` |
| Hotkey registration | `Helper/HotkeyManager.cs`, `Helper/HotkeyHookManager.cs` |
| Device management | `DataProvider/DeviceProvider.cs`, `Model/OutputDeviceModel.cs` |
| Settings persistence | `DataProvider/SettingsProvider.cs`, `DataProvider/AppSettings.cs` |
| Main UI | `View/MixerView.xaml`, `View/MainView.xaml` |
| Tray icon | `App.xaml`, tray icon resources in `/Resources/Icons/` |
| Theme handling | `ViewModel/ThemeViewModel.cs`, `View/Styles/` |
| Tests | `Volumey.Tests/*.cs` |
