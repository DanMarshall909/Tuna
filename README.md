# 🐟 Tuna

**A dynamic, real-time parameter optimization engine for .NET**

Tuna automatically finds optimal parameter values for functions that change over time. Give it a task to "tune" and let it find the best settings automatically.

## Status: Early Development

⚠️ **Current state**: Foundation built, core optimization logic in progress

See [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) for detailed progress tracking.

## The Problem

Many real-world systems have:
- **Controllable parameters** you can adjust (batch sizes, thread counts, timeouts)
- **Time-varying behavior** that changes unpredictably (server load, network conditions, resource availability)
- **Complex relationships** where the optimal parameter value changes as conditions change

Traditional optimization assumes static objective functions. Tuna handles functions that change over time.

## Example Use Case

**Optimizing database batch inserts:**

```csharp
// Your task that you want to optimize
class DatabaseInsertTask : AbstractTaskRunner
{
    public override void Task()
    {
        var batchSize = GetParameter<int>("batch_size");
        var method = GetParameter<InsertMethod>("method");

        // Your actual work
        InsertDataInBatches(batchSize, method);
    }
}

// Setup and run optimization
var runner = new Runner(new DatabaseInsertTask())
    .WithParameter<int>("batch_size",
        new Interval<int>("[10,100)"),      // Small batches
        new Interval<int>("[500,10000]"))   // Large batches
    .WithParameter<InsertMethod>("method")
    .WithTimeout(TimeSpan.FromSeconds(5))
    .WithScorer(result =>
        result.Success ? 1.0 / result.ElapsedTimeSpan.TotalSeconds : 0);

// Find optimal parameters through iterative optimization
runner.RunIterations(100);

// Get the best parameters found
Console.WriteLine($"Best batch size: {runner.BestParameters["batch_size"]}");
Console.WriteLine($"Best method: {runner.BestParameters["method"]}");
```

As database conditions change (load, memory, concurrent operations), Tuna continuously explores and adapts to find the best parameters.

## Core Concept

**Traditional optimization**: `f(x)` - find `x` to maximize/minimize `f`

**Tuna optimization**: `f(x, t)` - find `x` over time as `f` changes
- `x` = parameters you control
- `t` = time (implicit, handled automatically)
- `f` varies unpredictably as external conditions change

## Features

### Currently Implemented ✅

- **Parameter Definition**: Numeric parameters with interval ranges, enum parameters
- **Task Execution**: Run user-defined tasks with timeout and exception handling
- **Fluent API**: Immutable builder pattern for configuration
- **Type Safety**: Generic parameter types with compile-time safety
- **Error Handling**: Structured error types (timeouts, exceptions)
- **Result Tracking**: Performance metrics for each run

### In Development 🚧

- **Scoring System**: Rank results to determine which parameters are better
- **Optimization Strategies**: Random search, hill climbing, simulated annealing
- **Iterative Execution**: Automatically try different parameters and learn
- **Best Parameter Tracking**: Remember and return optimal values found

### Planned 📋

- **Constraints**: Boolean predicates for valid parameter combinations
- **Continuous Optimization**: Run indefinitely and adapt in real-time
- **Async Support**: Asynchronous task execution
- **Advanced Strategies**: Bayesian optimization, genetic algorithms
- **Multi-objective Optimization**: Optimize for multiple goals simultaneously
- **Real-time Monitoring**: Events and callbacks for observability

See [ROADMAP.md](ROADMAP.md) for the full development plan.

## Documentation

- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Design philosophy and component overview
- **[IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md)**: What's implemented vs. what's planned
- **[ROADMAP.md](ROADMAP.md)**: Detailed development phases and timelines
- **[Example.cs](Example.cs)**: API design examples (aspirational)

## API Design

Tuna uses a fluent, immutable API for configuration:

```csharp
var runner = new Runner(new MyTaskRunner())
    // Define parameters to optimize
    .WithParameter<int>("batch_size",
        new Interval<int>("[1,100)"),
        new Interval<int>("(200,500]"))
    .WithParameter<MyEnum>("strategy")

    // Set options
    .WithTimeout(TimeSpan.FromSeconds(10))
    .WithScorer(result => /* custom scoring logic */)

    // Optional: constraints (planned)
    .WithConstraint<int>("batch_size", x => x % 10 == 0)

    // Run optimization
    .RunIterations(100);
```

### Parameter Types

**Numeric Parameters**: `int`, `decimal`, `double`, `float`, etc.
```csharp
.WithParameter<int>("threads", new Interval<int>("[1,16]"))
```

**Enum Parameters**: Any enum type
```csharp
.WithParameter<CompressionLevel>("compression")
```

**Intervals**: Mathematical notation for ranges
- `[a,b]` - closed interval (inclusive on both ends)
- `(a,b)` - open interval (exclusive on both ends)
- `[a,b)` - half-open interval (inclusive start, exclusive end)
- `(a,b]` - half-open interval (exclusive start, inclusive end)

## Project Structure

```
Tuna/
├── Tuna.Core/              # Main library
│   ├── Runner.cs           # Orchestrates optimization
│   ├── AbstractTaskRunner.cs  # Base class for user tasks
│   ├── Options.cs          # Configuration options
│   ├── Result.cs           # Execution results
│   ├── Parameters/         # Parameter type definitions
│   │   ├── Parameter.cs
│   │   ├── NumericParameter.cs
│   │   ├── EnumParameter.cs
│   │   └── Interval.cs
│   └── Errors/            # Error types
│       ├── ITunaError.cs
│       ├── TunaTimeoutError.cs
│       └── TunaExceptionError.cs
├── Tuna.Tests/            # Unit and integration tests
└── Example.cs             # Usage examples
```

## Contributing

This is currently a personal learning project, but ideas and feedback are welcome!

### Development Phases

1. **Phase 0**: Foundation fixes (parameter values, GetParameter support)
2. **Phase 1**: Basic optimization (scoring, random search, iterations)
3. **Phase 2**: Smarter strategies (hill climbing, simulated annealing)
4. **Phase 3**: Advanced features (constraints, async, monitoring)
5. **Phase 4**: Production-ready (documentation, performance, polish)

See [ROADMAP.md](ROADMAP.md) for detailed tasks in each phase.

## Why "Tuna"?

You give it a function to **tuna** (tune). Also, fish are cool. 🐟

## License

[Not yet specified - personal learning project] 
