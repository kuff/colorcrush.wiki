# Editor Tools and Project Configuration

## Quick Reference

### Editor Shortcuts
- `Ctrl+Shift+E`: Edit Configuration
- `Ctrl+Shift+Y`: Open Resources Path
- `Ctrl+Shift+U`: Open Scenes Path
- `Ctrl+Shift+I`: Open Scripts Path
- `Ctrl+Shift+T`: Toggle Initiating Scene
- `Ctrl+Shift+O`: Open Persistent Data Path

## Project Configuration

The configuration system consists of three main components:
- `ProjectConfigurationObject`: ScriptableObject containing all configuration values
- `ProjectConfig`: Static accessor for the configuration
- `ProjectMenu`: Editor menu items and shortcuts

### Setting Up Configuration

1. Use `Colorcrush > Create Configuration` to create a new configuration file
2. The file will be created at `Assets/Resources/Colorcrush/ProjectConfigurationObject.asset`
3. Access configuration at runtime via `ProjectConfig.InstanceConfig`

### Configuration Categories

#### Editor Configuration
```csharp
initiatingScenePath      // Initial scene path when useInitiatingScene is true
useInitiatingScene       // Whether to use custom scene loading sequence
mainResourcesPath       // Path to Colorcrush resources
mainScenesPath         // Path to game scenes
mainScriptsPath        // Path to scripts
deleteAllLogFilesOnEditorStartup
```

#### Game Configuration
```csharp
randomSeed              // For reproducible experiments
colorDataFilePath       // Path to color data file
colorSplitRegex        // Regex for parsing color data
colorDataFormat        // Format of color values
useSkinColorMode       // Shader behavior for skin colors
unlockAllLevelsFromStart
colorExperimentName    // Current experiment identifier
enableTripleTapToggleSkinColorMode
enableResetButton
useDisplayP3ColorSpace
```

#### Logging Configuration
```csharp
logFilePrefix
useAdditiveTimestamps  // If true, timestamps continue between restarts
logFileExtension
logSaveInterval        // Seconds between auto-saves
minimumLogSeverity     // Minimum level to record
alwaysCreateNewLogFileOnStartup
logFileBufferSize
suppressConsoleLoggingInEditor
```

#### Audio Configuration
```csharp
globalGain             // Volume multiplier
maxAudioSources       // Max simultaneous audio sources
targetRms             // For audio normalization
audioPath             // Resources subfolder for audio
mixerGainDB           // Audio mixer gain in dB
minVolumeAdjustment   // Min volume factor
maxVolumeAdjustment   // Max volume factor
```

## Editor Menu

The `Colorcrush` menu provides quick access to common tasks:

### File Management
- **Edit Configuration**: Opens the configuration asset
- **Create Configuration**: Creates new configuration if none exists
- **Open Main Resources Path**: Opens resources folder
- **Open Main Scenes Path**: Opens scenes folder
- **Open Main Scripts Path**: Opens scripts folder
- **Open Persistent Data Path**: Opens Unity's persistent data path

### Development Tools
- **Toggle Use Initiating Scene**: Switches between custom and default scene loading

## Runtime Access

Access configuration values in code:
```csharp
// Get configuration instance
var config = ProjectConfig.InstanceConfig;

// Access values
string resourcePath = config.mainResourcesPath;
bool useP3 = config.useDisplayP3ColorSpace;
```

The configuration is automatically loaded from Resources when first accessed. 