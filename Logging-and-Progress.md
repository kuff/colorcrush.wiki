# Logging and Progress Management

The logging and progress management systems work together to track user interactions, experiment results, and game progression. The logging system provides raw data collection, while the progress manager interprets this data to maintain game state. In this way, the logs saved by the game serve two purposes; both as experiment data and telemetry, and as state management between levels and app reloads.

## Logging System

### Overview
The `LoggingManager` provides:
- Timestamped event logging
- Automatic file management
- Configurable logging levels
- Console output integration
- Automatic saving at configurable intervals

### Configuration
The logging system comes with sensible defaults that work well for most use cases. The following settings can be adjusted in Project Configuration if needed:
```csharp
// Commonly adjusted settings
deleteAllLogFilesOnEditorStartup // Useful during development
useAdditiveTimestamps           // Important for multi-session experiments

// Usually left at defaults
logFilePrefix = "game_log_"     // Default prefix for log files
logFileExtension = ".txt"       // Default extension
logSaveInterval = 5f            // Save every 5 seconds
logFileBufferSize = 65536       // 64KB buffer
suppressConsoleLoggingInEditor = false
minimumLogSeverity = LogType.Warning  // Controls Unity Debug.Log output only
```

#### Log Severity Levels
The `minimumLogSeverity` setting only affects which Unity Debug.Log messages are captured in the log file. It does not affect experiment data, which is always recorded. The severity levels are:
```csharp
LogType.Log       = 0  // Development debug messages
LogType.Warning   = 1  // Default - captures warnings and above
LogType.Assert    = 2  // Assertion failures
LogType.Error     = 3  // Error conditions
LogType.Exception = 4  // Exceptions
```

⚠️ **Note**: Setting `minimumLogSeverity` to `LogType.Log` will include all Unity debug messages in the log file, which can make the file much larger and harder to parse. The default `LogType.Warning` is recommended unless you need to debug specific issues.

### Key Events
The system tracks various events including:
```csharp
GameLevelBeginEvent      // Start of a color experiment
GameLevelEndEvent        // Completion of an experiment
ColorGeneratedEvent      // New color presented to user
ColorSelectedEvent       // User selected a color
ColorDeselectedEvent     // User deselected a color
ColorsSubmittedEvent     // Batch of selections submitted
EmojiRewardedEvent      // Emoji unlocked
FinalColorsEvent        // Final experiment results
```

### Log File Format
Each log entry follows the format:
```
timestamp,eventName,eventData
```
The `timestamp` should be an integer and the `eventName` should be a contiguous string (no spaces), but the `eventData` may be in any format decided for that specific event. That is, it is still parsed to a string when it is being written to a file, but each event may format that string according to the data being saved. Typically, this data is either blank, one value, or multiple values separated by spaces. Example of a simplified game level:
```
1234567,gamelevelbegun,#FF5733           // Level starts with target color
1234789,colorgenerated,2 #FF8C1A         // Color shown to user
1235012,colorselected,2                  // User selects color
1235345,colorssubmitted,happy_emoji_1    // Batch submitted
1235567,finalcolors,658F41 619140 5A9243 569348 56934C 5C914D 61904B 668F46 (1.000; 0.000; 0.000) (0.707; 0.707; 0.000) (0.000; 1.000; 0.000) (-0.707; 0.707; 0.000) (-1.000; 0.000; 0.000) (-0.615; -0.615; 0.000) (0.000; -0.869; 0.000) (0.707; -0.707; 0.000)
// Final results ^^
1235789,gamelevelend                     // Level complete
```
Notice how some events save a color hex code, some an integer, and others a long list of values of different types. Adding to the fun is that some color hex codes are saved with "#" and some are not. Also worthy of note is that there is no log event that specifies the colors that were submitted, since this can be infered by tracking the selected/deselected colors up until the `colorsubmitted` event. A level of course typically shows colors in multiple stages, also separated by the `colorsubmitted` events. All the events in the game and how they are formatted can be viewed in the code [here](https://github.com/kuff/colorcrush/blob/main/Assets/Scripts/Colorcrush/Logging/ILogEvent.cs).

### Separating Game Levels
Game levels are clearly delimited by `gamelevelbegun` and `gamelevelend` events. All events between these markers belong to that level:

```python
def get_level_events(df, target_color):
    # Find the start of the level for this target color
    level_start = df[
        (df['event'] == 'gamelevelbegun') & 
        (df['data'] == target_color)
    ].index[0]
    
    # Find the next gamelevelend event
    level_end = df[
        (df.index > level_start) & 
        (df['event'] == 'gamelevelend')
    ].index[0]
    
    # All events between start and end belong to this level
    level_events = df[df.index.between(level_start, level_end)]
    
    return level_events

def analyze_level(level_events):
    selections = level_events[level_events['event'] == 'colorselected']
    deselections = level_events[level_events['event'] == 'colordeselected']
    submissions = level_events[level_events['event'] == 'colorssubmitted']
    final_results = level_events[level_events['event'] == 'finalcolors']
    
    return {
        'n_selections': len(selections),
        'n_deselections': len(deselections),
        'n_submissions': len(submissions),
        'final_results': final_results.iloc[0]['data'] if len(final_results) > 0 else None
    }
```

## Progress Management

### Overview
The `ProgressManager` maintains the game state by:
- Processing log events in real-time
- Tracking completed experiments
- Managing unlocked emojis
- Storing color selection history
- Maintaining final experiment results

### Key Properties
```csharp
CompletedTargetColors           // List of completed experiment colors
RewardedEmojis                 // List of unlocked emoji names
SelectedColors                 // History of color selections per experiment
FinalColors                    // List of ColorMatrixResults from experiments
MostRecentCompletedTargetColor // Last completed experiment color
```

### State Management
The progress manager provides methods for:
```csharp
// Refresh state from logs
RefreshProgressionState()

// Start fresh with new log file
ResetProgressionState()

// Clear all progress
ResetAllProgress()
```

### Event Processing
The progress manager automatically processes events:
1. Game level events track experiment progress
2. Color selection events maintain selection history
3. Final color events store experiment results
4. Emoji reward events track unlocked content

## Data Analysis

### Parsing Log Files
Example of processing log data for analysis:
```python
import pandas as pd

def parse_log_file(file_path):
    data = []
    with open(file_path, 'r') as f:
        for line in f:
            timestamp, event, *rest = line.strip().split(',')
            data.append({
                'timestamp': int(timestamp),
                'event': event,
                'data': ','.join(rest) if rest else None
            })
    return pd.DataFrame(data)

# Example analysis
df = parse_log_file('game_log_20250101.txt')

# Get all color selections for a target color
def get_experiment_selections(df, target_color):
    experiment_start = df[
        (df['event'] == 'gamelevelbegun') & 
        (df['data'] == target_color)
    ].index[0]
    
    experiment_end = df[
        df.index > experiment_start & 
        (df['event'] == 'gamelevelend')
    ].index[0]
    
    selections = df[
        (df.index.between(experiment_start, experiment_end)) & 
        (df['event'] == 'colorselected')
    ]
    
    return selections
```

### Analyzing Results
[This section](https://github.com/kuff/colorcrush/wiki/Color-Experiment-System#result-representation) details how experiment results are represented. Example of processing ColorMatrixResults:
```python
import numpy as np

def analyze_color_perception(final_colors_event):
    # Parse the final colors event data
    colors, encodings = parse_final_colors(final_colors_event)
    
    # Calculate average distance per direction
    distances = [np.linalg.norm(enc) for enc in encodings]
    avg_distance = np.mean(distances)
    
    # Find strongest/weakest directions
    max_idx = np.argmax(distances)
    min_idx = np.argmin(distances)
    
    return {
        'average_distance': avg_distance,
        'best_direction': {
            'angle': min_idx * 45,  # 8 directions = 45 degrees each
            'color': colors[min_idx],
            'distance': distances[min_idx]  # Because a small distance to the base color is good
        },
        'worst_direction': {
            'angle': max_idx * 45,
            'color': colors[max_idx],
            'distance': distances[max_idx]
        }
    }
```

## Best Practices

1. **Log File Management**
   - Use `deleteAllLogFilesOnEditorStartup` during development
   - Keep `logSaveInterval` low for critical data
   - Consider `useAdditiveTimestamps` for long experiments. This setting doesn't reset timestamp values between app loads, meaning that all events across sessions can be easily arranged chronologically.

2. **Progress Tracking**
   - Call `RefreshProgressionState()` after loading saved data
   - Use `ResetProgressionState()` for new experiments
   - Monitor `MostRecentCompletedTargetColor` for continuity

3. **Data Analysis**
   - Process logs chronologically
   - Account for validation samples in analysis
   - Consider both selected and unselected colors
   - Normalize timestamps for multi-session analysis 