# Color Experiment System

The Color Experiment System provides a flexible framework for implementing different types of color perception experiments. The system is designed to allow dynamic generation of colors based on user selections, though the current implementation generates colors up front.

## Core Concepts

### Color Formats
The system supports multiple color space formats:
```csharp
public enum ColorFormat
{
    DisplayP3ZeroToOne,   // Display P3 color space, values [0-1]
    DisplayP3ZeroTo255,   // Display P3 color space, values [0-255]
    SrgbZeroToOne,       // sRGB color space, values [0-1]
    SrgbZeroTo255,       // sRGB color space, values [0-255]
    XYZ,                 // CIE XYZ color space
    Xyy                  // CIE xyY color space
}
```

### Color Objects
`ColorObject` is the fundamental unit for color manipulation:
```csharp
public class ColorObject
{
    public Vector3 Vector { get; }        // Color components
    public ColorFormat Format { get; }     // Color space format
    public int DirectionIndex { get; }     // For directional experiments
    
    // Converts between color formats
    public ColorObject ToColorFormat(ColorFormat targetFormat)
    // Converts to display color based on project configuration
    public Color ToDisplayColor()
}
```

## Creating New Experiments

### Architecture
The experiment system is built around the concept of batches. Each batch presents a set of colors to the user, and their selections can influence the colors shown in subsequent batches. This architecture allows for:

- Dynamic color generation based on previous user selections
- Adaptive experiments that evolve based on user choices
- Up to 12 colors per batch (can vary between batches)
- Validation samples for consistency checking

The game handles all UI, animation, and user interaction - your experiment only needs to focus on color generation and selection processing.

### Basic Structure
All experiments inherit from the abstract `ColorExperiment` class:
```csharp
public abstract class ColorExperiment
{
    protected readonly ColorObject BaseColor;
    protected int CurrentIndex;

    // Required methods to implement
    public abstract (List<ColorObject> nextColorBatch, bool hasMore) GetNextColorBatch(
        List<ColorObject> selectedColors, 
        List<ColorObject> unselectedColors
    );
    public abstract int GetTotalBatches();
    public abstract ColorMatrixResult GetResultingColors();
}
```

### Implementation Steps

1. **Create a New Experiment Class**
   ```csharp
   public class MyNewExperiment : ColorExperiment
   {
       public MyNewExperiment(ColorObject baseColor) : base(baseColor)
       {
           // Initialize experiment-specific variables
       }
   }
   ```

2. **Implement Required Methods**
   - `GetNextColorBatch`: Returns the next set of colors (1-12) based on previous selections
   - `GetTotalBatches`: Returns total number of selection rounds
   - `GetResultingColors`: Processes final results after all selections

3. **Configure the Experiment**
   - Set `colorExperimentName` in ProjectConfiguration to your experiment class name
   - The game will automatically instantiate and run your experiment

### Example: Static Color Matrix Experiment

The included `ColorExperiment9X8Stage1Polynomic` demonstrates a static implementation where all colors are generated up front:

```csharp
public class ColorExperiment9X8Stage1Polynomic : ColorExperiment
{
    private const int BatchSize = 12;
    private const int NCircles = 9;
    private const int NDirections = 8;
    private readonly List<ColorObject> _xyYCoordinates;
    
    public ColorExperiment9X8Stage1Polynomic(ColorObject baseColor) : base(baseColor)
    {
        // Generate all colors in a circular pattern at initialization
        _xyYCoordinates = CreateCoordinates(baseColor);
    }

    public override (List<ColorObject> nextColorBatch, bool hasMore) GetNextColorBatch(
        List<ColorObject> selectedColors, 
        List<ColorObject> unselectedColors)
    {
        // Simply return the next pre-generated batch
        var nextBatch = _xyYCoordinates
            .Skip(CurrentIndex)
            .Take(BatchSize)
            .ToList();
            
        CurrentIndex += nextBatch.Count;
        return (nextBatch, CurrentIndex < _xyYCoordinates.Count);
    }
}
```

### Example: Dynamic Color Generation

Here's how you could implement an experiment that generates colors based on user selections:

```csharp
public class DynamicColorExperiment : ColorExperiment
{
    private readonly List<ColorObject> _selectedHistory = new();
    private readonly List<ColorObject> _unselectedHistory = new();
    private int _totalBatches = 5; // Or calculate based on your needs

    public override (List<ColorObject> nextColorBatch, bool hasMore) GetNextColorBatch(
        List<ColorObject> selectedColors, 
        List<ColorObject> unselectedColors)
    {
        // Track history
        if (selectedColors != null) _selectedHistory.AddRange(selectedColors);
        if (unselectedColors != null) _unselectedHistory.AddRange(unselectedColors);

        // Generate new colors based on previous selections
        var newColors = GenerateColorsBasedOnHistory();
        CurrentIndex++;
        
        return (newColors, CurrentIndex < _totalBatches);
    }

    private List<ColorObject> GenerateColorsBasedOnHistory()
    {
        // Example: Generate colors based on previous selections
        // You could implement various strategies here:
        // - Narrow down color range based on selections
        // - Generate colors in directions of previous selections
        // - Adapt color spacing based on user accuracy
        // etc.
    }
}
```

## Best Practices

1. **Color Space Handling**
   - Always use `ColorObject.ToColorFormat()` for color space conversions
   - Use `ToDisplayColor()` to handle display color space configuration
   - Be aware of gamma correction in different color spaces

2. **Experiment Design**
   - Consider including validation samples to check user consistency
   - Think about how previous selections could inform next color choices
   - Document the experiment's color generation strategy

3. **Result Processing**
   - Store both selected and unselected colors if needed for analysis
   - Use `ColorMatrixResult` to structure final results
   - Include relevant metadata for experiment analysis

## Result Representation

### ColorMatrixResult Structure
The `ColorMatrixResult` class represents the final outcome of a color experiment, specifically designed to generate a radar chart visualization of the user's color perception:

```csharp
public class ColorMatrixResult
{
    public List<Vector3> AxisEncodings { get; }
    public List<ColorObject> FinalColors { get; }
}
```

#### Understanding the Results

1. **Final Colors**
   - Each color in `FinalColors` represents a point where the user can reliably distinguish between that color and the target color
   - These colors are typically arranged in a radial pattern around the target color (8 directions in the current implementation)
   - Each color marks the boundary of the user's color perception in that direction

2. **Axis Encodings**
   - Each vector in `AxisEncodings` corresponds to a color in `FinalColors` (parallel arrays)
   - The vector encodes two pieces of information:
     - Direction: Which axis/spoke of the radar chart this color represents
     - Magnitude: Normalized distance from the target color (0.0 to 1.0)
       - 0.0 = Target color (center of radar chart)
       - 1.0 = Maximum tested distance in that direction

Example of processing results:
```csharp
public override ColorMatrixResult GetResultingColors()
{
    var finalColors = new List<ColorObject>();
    var axisEncodings = new List<Vector3>();

    for (int direction = 0; direction < NDirections; direction++)
    {
        // Find the boundary color for this direction
        var boundaryColor = DetermineBoundaryColor(direction);
        
        // Calculate the normalized distance
        var maxDistance = CalculateMaxDistance(direction);
        var actualDistance = Vector3.Distance(
            boundaryColor.ToColorFormat(ColorFormat.Xyy).Vector,
            BaseColor.ToColorFormat(ColorFormat.Xyy).Vector
        );
        
        // Create the axis encoding vector
        var directionVector = (boundaryColor.ToColorFormat(ColorFormat.Xyy).Vector - 
                             BaseColor.ToColorFormat(ColorFormat.Xyy).Vector).normalized;
        var axisVector = directionVector * (actualDistance / maxDistance);
        
        finalColors.Add(boundaryColor);
        axisEncodings.Add(axisVector);
    }

    return new ColorMatrixResult(axisEncodings, finalColors);
}
```

The radar chart visualization will:
1. Use `AxisEncodings` to determine the shape/size of each axis
2. Use `FinalColors` to display the actual colors at each point
3. Create a visual representation of the user's color perception boundaries

## Game Integration

### Starting an Experiment
```csharp
// Initialize with base color
var baseColor = new ColorObject(targetColor);
var experiment = ColorManager.BeginColorExperiment(baseColor);
```

### Processing User Selections
```csharp
// Get next batch of colors
var (nextBatch, hasMore) = experiment.GetNextColorBatch(selectedColors, unselectedColors);

// When experiment completes
if (!hasMore)
{
    var results = experiment.GetResultingColors();
    // Process results
}
```

## Example: Creating a Simple Experiment

```csharp
public class SimpleColorMatchExperiment : ColorExperiment
{
    private const int ColorsPerBatch = 8;
    private readonly List<ColorObject> _allColors;
    private readonly List<ColorObject> _selectedColors = new();
    private readonly List<ColorObject> _unselectedColors = new();

    public SimpleColorMatchExperiment(ColorObject baseColor) : base(baseColor)
    {
        // Generate colors around base color
        _allColors = GenerateColorVariations(baseColor);
    }

    public override (List<ColorObject> nextColorBatch, bool hasMore) GetNextColorBatch(
        List<ColorObject> selectedColors,
        List<ColorObject> unselectedColors)
    {
        // Track selections
        if (selectedColors != null) _selectedColors.AddRange(selectedColors);
        if (unselectedColors != null) _unselectedColors.AddRange(unselectedColors);

        // Get next batch
        var remainingColors = _allColors.Count - CurrentIndex;
        var batchSize = Math.Min(ColorsPerBatch, remainingColors);
        
        if (batchSize <= 0) return (new List<ColorObject>(), false);

        var batch = _allColors
            .Skip(CurrentIndex)
            .Take(batchSize)
            .ToList();
            
        CurrentIndex += batchSize;
        return (batch, CurrentIndex < _allColors.Count);
    }

    public override int GetTotalBatches()
    {
        return Mathf.CeilToInt((float)_allColors.Count / ColorsPerBatch);
    }

    public override ColorMatrixResult GetResultingColors()
    {
        // Process and return results
        return new ColorMatrixResult(
            _selectedColors.Select(c => c.Vector).ToList(),
            _selectedColors
        );
    }
}
``` 