# Tuna Architecture

## Vision

Tuna is designed to be a **dynamic, real-time, non-linear optimization engine** that automatically tunes parameters in response to changing conditions. The name "Tuna" refers to the function being optimized - you give it a function to "tune" automatically.

## Core Concept

Traditional optimization assumes static objective functions: `f(x)` where you vary `x` to maximize/minimize `f`.

Tuna handles **time-varying objective functions**: `f(x, t)` where:
- `x` = controllable parameter(s)
- `t` = time (implicit)
- The function's behavior changes unpredictably over time

### Real-World Example

Optimizing database insert batch size:
- **Controllable**: Batch size
- **Time-varying factors**: DB load, memory, network conditions, concurrent operations
- **Goal**: Maximize throughput while avoiding timeouts
- **Challenge**: Optimal batch size changes as conditions change

## Architectural Components

### 1. Parameter System

Defines the search space for optimization.

```
Parameter (abstract)
├── NumericParameter<T>
│   └── Intervals: List of valid ranges
└── EnumParameter<T>
    └── Valid enum values
```

**Features Needed:**
- Current value tracking
- Value mutation/variation
- Constraint validation
- Value history

### 2. Task Runner

User-defined task to be optimized.

```csharp
class MyTaskRunner : AbstractTaskRunner
{
    public override void Task()
    {
        var batchSize = GetParameter<int>("batch_size");
        // Execute operation with current parameters
    }
}
```

**Current State:** Basic execution with timeout and exception handling
**Needed:** Parameter access, scoring integration

### 3. Optimization Strategy

The "brain" that decides how to vary parameters.

**Not yet implemented** - will need one of:
- Gradient descent (for smooth functions)
- Simulated annealing (for noisy functions)
- Genetic algorithms (for complex search spaces)
- Bayesian optimization (for expensive evaluations)
- Custom adaptive algorithms

### 4. Scoring/Ranking System

Evaluates whether one result is better than another.

```csharp
// User provides scoring function
Func<Result, double> scorer = result =>
    result.Success ? 1.0 / result.ElapsedTimeSpan.TotalSeconds : 0;
```

**Features:**
- Multi-objective scoring (speed vs. success rate vs. resource usage)
- Custom user-defined scoring functions
- Historical score tracking

### 5. Variation Control

Determines how aggressively to change parameters.

```csharp
// How much to vary parameter per iteration
Func<T, T, TimeSpan, double> variationFunc = (oldValue, newValue, deltaT) =>
    Math.Abs(newValue - oldValue) / deltaT.TotalSeconds;
```

**Features:**
- Adaptive step sizes (large steps when exploring, small when refining)
- Different variation strategies per parameter
- Cooldown periods after finding good values

### 6. Result History

Tracks performance over time to detect trends and regressions.

**Data to track:**
- Parameter values used
- Score achieved
- Timestamp
- Success/failure
- Error types
- Resource usage (if available)

### 7. Real-Time Adaptation Loop

Continuously runs and adapts:

```
1. Run task with current parameters
2. Score the result
3. Update parameter history
4. Decide next parameters (via optimization strategy)
5. Repeat
```

**Features needed:**
- Async/background execution
- Graceful shutdown
- Pause/resume capability
- Real-time reporting/monitoring

## Data Flow

```
User Code
  │
  ├─► Define Parameters (ranges, constraints)
  ├─► Provide Task (AbstractTaskRunner)
  ├─► Provide Scoring Function
  ├─► Set Options (timeout, variation strategy)
  │
  ▼
Runner
  │
  ├─► Initialize Optimization Strategy
  │     │
  │     └─► Choose initial parameter values
  │
  ├─► Optimization Loop (continuous)
  │     │
  │     ├─► Set parameters on TaskRunner
  │     ├─► Execute task (with timeout/error handling)
  │     ├─► Capture Result
  │     ├─► Score Result
  │     ├─► Record in History
  │     ├─► Analyze trends
  │     └─► Strategy decides next parameters
  │           │
  │           ├─► Explore (try new regions)
  │           ├─► Exploit (refine good solutions)
  │           └─► Adapt (respond to changing conditions)
  │
  └─► Return best parameters found (or continue indefinitely)
```

## Key Design Decisions

### 1. Fluent API Design

Immutable builder pattern for configuration:

```csharp
var runner = new Runner(new MyTaskRunner())
    .WithTimeout(TimeSpan.FromSeconds(5))
    .WithParameter<int>("batch_size",
        new Interval<int>("[10,100)"),
        new Interval<int>("[500,10000]"))
    .WithScorer(result => ...)
    .WithOptimizationStrategy(new AdaptiveStrategy());
```

**Benefits:**
- Discoverable API
- Immutable configurations (safe for concurrent use)
- Easy to extend

### 2. Type Safety

Strong typing for parameters using generics:
- `NumericParameter<T>` where T is numeric
- `EnumParameter<T>` where T is enum
- Compile-time safety for parameter access

### 3. Extensibility Points

Users can customize:
- Task implementation (AbstractTaskRunner)
- Scoring functions
- Optimization strategies (when implemented)
- Variation functions
- Constraint functions

### 4. Error Handling Philosophy

Errors are data, not exceptions:
- Timeouts → TunaTimeoutError (part of Result)
- Exceptions → TunaExceptionError (captured and wrapped)
- Failed runs contribute to optimization (negative signal)

### 5. Time-Based vs. Iteration-Based

Focus on real-time optimization (time-based) rather than fixed iterations:
- Variation measured in units per second
- Timeouts in real time
- Adaptive to changing conditions over time

## Constraints vs. Intervals

**Intervals**: Define valid ranges
- Example: `[10,100)` means batch size from 10 (inclusive) to 100 (exclusive)
- Hard boundaries for the search space

**Constraints** (planned): Boolean predicates for complex rules
- Example: `x => x % 10 == 0` (only multiples of 10)
- Example: `(x, y) => x < y` (cross-parameter constraints)
- Validates proposed parameter combinations

## Multi-Parameter Optimization

Support for multiple parameters with interdependencies:

```csharp
.WithParameter<int>("batch_size", intervals)
.WithParameter<int>("thread_count", intervals)
.WithConstraint((batchSize, threadCount) =>
    batchSize * threadCount <= 10000)
```

**Challenges:**
- Higher-dimensional search spaces
- Parameter interactions
- Increased exploration time

## Future Considerations

### Distributed Optimization
- Run multiple parameter combinations in parallel
- Share results across instances
- Faster convergence

### Learned Models
- Build surrogate models of f(x,t)
- Predict performance without running
- Guide exploration more intelligently

### Visualization
- Real-time dashboards
- Parameter evolution over time
- Performance trends
- Anomaly detection

### Persistence
- Save optimization history
- Resume from previous runs
- Transfer learning across similar tasks
