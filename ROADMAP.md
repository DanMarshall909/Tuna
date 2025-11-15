# Tuna Development Roadmap

This document provides a phased implementation plan to transform Tuna from its current state (task execution framework) into a fully functional dynamic optimization engine.

---

## Phase 0: Foundation Fixes (Current → MVP-Ready)

**Goal**: Make the existing code actually work

**Duration**: 1-2 days

### Tasks

#### 1. Implement Parameter Value Storage

**File**: `Tuna.Core/Parameters/Parameter.cs`

**Changes needed:**
```csharp
public abstract class Parameter
{
    public string Name { get; protected set; }
    protected object _currentValue;

    public abstract object CurrentValue { get; }
    public abstract void SetValue(object value);
    public abstract bool IsValidValue(object value);
}
```

#### 2. Implement NumericParameter.CurrentValue

**File**: `Tuna.Core/Parameters/NumericParameter.cs`

**Changes needed:**
```csharp
public class NumericParameter<T> : Parameter
    where T : struct, IComparable, IComparable<T>, IConvertible, IEquatable<T>
{
    private T _currentValue;

    public override object CurrentValue => _currentValue;

    public override void SetValue(object value)
    {
        if (value is not T typedValue)
            throw new ArgumentException($"Value must be of type {typeof(T).Name}");

        if (!IsValueInIntervals(typedValue))
            throw new ArgumentOutOfRangeException(nameof(value),
                $"Value {typedValue} is not within any defined interval");

        _currentValue = typedValue;
    }

    public override bool IsValidValue(object value)
    {
        return value is T typedValue && IsValueInIntervals(typedValue);
    }

    private bool IsValueInIntervals(T value)
    {
        foreach (var interval in Intervals)
        {
            if (IsInInterval(value, interval))
                return true;
        }
        return false;
    }

    private bool IsInInterval(T value, Interval<T> interval)
    {
        var startComparison = value.CompareTo(interval.Start.Value);
        var endComparison = value.CompareTo(interval.End.Value);

        var satisfiesStart = interval.Start.IsInclusive
            ? startComparison >= 0
            : startComparison > 0;

        var satisfiesEnd = interval.End.IsInclusive
            ? endComparison <= 0
            : endComparison < 0;

        return satisfiesStart && satisfiesEnd;
    }

    public T GetRandomValueInIntervals(Random random)
    {
        // Pick a random interval
        var interval = Intervals[random.Next(Intervals.Count)];

        // Generate random value within that interval
        // Implementation depends on type T
        // For now, simplified for int/decimal
        return GenerateRandomInInterval(interval, random);
    }

    private T GenerateRandomInInterval(Interval<T> interval, Random random)
    {
        // This needs type-specific implementations
        // Placeholder - will need to be expanded
        if (typeof(T) == typeof(int))
        {
            var start = Convert.ToInt32(interval.Start.Value);
            var end = Convert.ToInt32(interval.End.Value);
            if (!interval.Start.IsInclusive) start++;
            if (!interval.End.IsInclusive) end--;
            var result = random.Next(start, end + 1);
            return (T)(object)result;
        }
        else if (typeof(T) == typeof(decimal))
        {
            var start = Convert.ToDecimal(interval.Start.Value);
            var end = Convert.ToDecimal(interval.End.Value);
            var range = end - start;
            var result = start + (decimal)random.NextDouble() * range;
            return (T)(object)result;
        }
        throw new NotImplementedException($"Random generation not implemented for type {typeof(T).Name}");
    }
}
```

#### 3. Implement EnumParameter.CurrentValue

**File**: `Tuna.Core/Parameters/EnumParameter.cs`

**Changes needed:**
```csharp
public class EnumParameter<T> : Parameter where T : Enum
{
    private T _currentValue;
    private readonly T[] _allowedValues;

    public EnumParameter(string name)
    {
        Name = name;
        _allowedValues = Enum.GetValues(typeof(T)).Cast<T>().ToArray();
        _currentValue = _allowedValues.First(); // Default to first value
    }

    public EnumParameter(string name, params T[] allowedValues)
    {
        Name = name;
        _allowedValues = allowedValues;
        _currentValue = allowedValues.First();
    }

    public T[] AllowedValues => _allowedValues;

    public override object CurrentValue => _currentValue;

    public override void SetValue(object value)
    {
        if (value is not T typedValue)
            throw new ArgumentException($"Value must be of type {typeof(T).Name}");

        if (!_allowedValues.Contains(typedValue))
            throw new ArgumentException($"Value {typedValue} is not in allowed values");

        _currentValue = typedValue;
    }

    public override bool IsValidValue(object value)
    {
        return value is T typedValue && _allowedValues.Contains(typedValue);
    }

    public T GetRandomValue(Random random)
    {
        return _allowedValues[random.Next(_allowedValues.Length)];
    }
}
```

#### 4. Add GetParameter to AbstractTaskRunner

**File**: `Tuna.Core/AbstractTaskRunner.cs`

**Changes needed:**
```csharp
public abstract class AbstractTaskRunner
{
    internal Dictionary<string, Parameter> Parameters { get; set; }
    public Result Result { get; private set; }
    public List<ITunaError> Errors { get; private set; } = new List<ITunaError>();
    public bool IsSuccessful => !Errors.Any();

    public abstract void Task();

    protected T GetParameter<T>(string name)
    {
        if (Parameters == null || !Parameters.ContainsKey(name))
            throw new InvalidOperationException($"Parameter '{name}' not found");

        var parameter = Parameters[name];
        var value = parameter.CurrentValue;

        if (value is not T typedValue)
            throw new InvalidOperationException(
                $"Parameter '{name}' is of type {value?.GetType().Name}, not {typeof(T).Name}");

        return typedValue;
    }

    public void RunTask(Runner runner)
    {
        // Set parameters before running
        Parameters = runner.ParametersByName;

        var sw = Stopwatch.StartNew();

        try
        {
            Task();

            if (runner.Options.IsTimeoutExceeded(sw.Elapsed))
                Errors.Add(new TunaTimeoutError(sw.Elapsed, runner.Options.Timeout));
        }
        catch (Exception exception)
        {
            Errors.Add(new TunaExceptionError(exception));
        }
        finally
        {
            sw.Stop();
            Result = new Result(IsSuccessful, new TimeSpan(sw.ElapsedTicks), Errors);
        }
    }
}
```

#### 5. Update RunnerExtensionMethods for EnumParameter

**File**: `Tuna.Core/Runner.cs`

**Add overload for enum with allowed values:**
```csharp
public static Runner WithParameter<T>(this Runner runner, string name, params T[] allowedValues)
    where T : Enum
{
    var newRunner = runner.DeepClone();
    newRunner.Parameters.Add(new EnumParameter<T>(name, allowedValues));
    return newRunner;
}
```

#### 6. Write Tests

**File**: `Tuna.Tests/ParameterTests.cs` (new)

Test:
- Setting and getting numeric parameter values
- Setting and getting enum parameter values
- Interval validation
- GetParameter<T>() in task runner
- Type safety errors

**Tests to add:**
```csharp
[Fact]
public void Can_set_and_get_numeric_parameter_value()

[Fact]
public void Setting_value_outside_intervals_throws()

[Fact]
public void Can_get_parameter_from_task_runner()

[Fact]
public void Getting_nonexistent_parameter_throws()

[Fact]
public void Getting_parameter_with_wrong_type_throws()
```

---

## Phase 1: Basic Optimization (MVP)

**Goal**: Actually optimize something, even if simple

**Duration**: 3-5 days

### 1. Add Scoring System

#### 1.1 Update Result Class

**File**: `Tuna.Core/Result.cs`

```csharp
public class Result
{
    public Result(bool success, TimeSpan elapsedTimeSpan, double score, List<ITunaError> errors = null)
    {
        Success = success;
        ElapsedTimeSpan = elapsedTimeSpan;
        Score = score;
        Errors = errors ?? new List<ITunaError>();
    }

    public bool Success { get; }
    public TimeSpan ElapsedTimeSpan { get; }
    public double Score { get; }
    public List<ITunaError> Errors { get; }
}
```

#### 1.2 Add Scorer to Options

**File**: `Tuna.Core/Options.cs`

```csharp
public class Options
{
    private static readonly TimeSpan UnsetTimeout = new(0);

    public TimeSpan Timeout { get; internal set; } = UnsetTimeout;
    public Func<Result, double> Scorer { get; internal set; } = DefaultScorer;

    private static double DefaultScorer(Result result)
    {
        // Simple default: success = 1.0 / elapsed seconds, failure = 0
        return result.Success
            ? 1.0 / result.ElapsedTimeSpan.TotalSeconds
            : 0.0;
    }

    public Options WithScorer(Func<Result, double> scorer)
    {
        var newOptions = this.DeepClone();
        newOptions.Scorer = scorer;
        return newOptions;
    }

    // ... existing methods
}
```

#### 1.3 Add WithScorer extension method

**File**: `Tuna.Core/Runner.cs`

```csharp
public static Runner WithScorer(this Runner runner, Func<Result, double> scorer)
{
    var newRunner = runner.DeepClone();
    newRunner.Options = newRunner.Options.WithScorer(scorer);
    return newRunner;
}
```

#### 1.4 Update RunTask to compute score

**File**: `Tuna.Core/AbstractTaskRunner.cs`

```csharp
public void RunTask(Runner runner)
{
    Parameters = runner.ParametersByName;
    var sw = Stopwatch.StartNew();

    try
    {
        Task();
        if (runner.Options.IsTimeoutExceeded(sw.Elapsed))
            Errors.Add(new TunaTimeoutError(sw.Elapsed, runner.Options.Timeout));
    }
    catch (Exception exception)
    {
        Errors.Add(new TunaExceptionError(exception));
    }
    finally
    {
        sw.Stop();

        // Create result without score first
        var result = new Result(IsSuccessful, new TimeSpan(sw.ElapsedTicks), 0.0, Errors);

        // Compute score using the result
        var score = runner.Options.Scorer(result);

        // Create final result with score
        Result = new Result(IsSuccessful, new TimeSpan(sw.ElapsedTicks), score, Errors);
    }
}
```

### 2. Implement Random Search Strategy

**File**: `Tuna.Core/Strategies/IOptimizationStrategy.cs` (new)

```csharp
public interface IOptimizationStrategy
{
    void Initialize(IList<Parameter> parameters, Random random);
    void UpdateFromResult(Result result);
    bool ShouldContinue();
}
```

**File**: `Tuna.Core/Strategies/RandomSearchStrategy.cs` (new)

```csharp
public class RandomSearchStrategy : IOptimizationStrategy
{
    private IList<Parameter> _parameters;
    private Random _random;
    private int _iterationsRun = 0;
    private readonly int _maxIterations;

    public RandomSearchStrategy(int maxIterations = 100)
    {
        _maxIterations = maxIterations;
    }

    public void Initialize(IList<Parameter> parameters, Random random)
    {
        _parameters = parameters;
        _random = random;
        RandomizeParameters();
    }

    public void UpdateFromResult(Result result)
    {
        _iterationsRun++;
        // For random search, we just try random parameters each time
        RandomizeParameters();
    }

    public bool ShouldContinue() => _iterationsRun < _maxIterations;

    private void RandomizeParameters()
    {
        foreach (var param in _parameters)
        {
            if (param is NumericParameter<int> intParam)
                intParam.SetValue(intParam.GetRandomValueInIntervals(_random));
            else if (param is NumericParameter<decimal> decParam)
                decParam.SetValue(decParam.GetRandomValueInIntervals(_random));
            else if (param is NumericParameter<double> dblParam)
                dblParam.SetValue(dblParam.GetRandomValueInIntervals(_random));
            // ... other numeric types
            else if (param is EnumParameter enumParam)
            {
                // Use reflection to call GetRandomValue
                var method = param.GetType().GetMethod("GetRandomValue");
                var value = method.Invoke(param, new object[] { _random });
                param.SetValue(value);
            }
        }
    }
}
```

### 3. Implement Iterative Execution

**File**: `Tuna.Core/Runner.cs`

```csharp
public class Runner
{
    // ... existing properties

    public Run BestRun { get; private set; }
    public Dictionary<string, object> BestParameters { get; private set; }

    // ... existing constructor

    public void Run()
    {
        TaskRunner.RunTask(this);
        var run = new Run(TaskRunner.Result, CaptureCurrentParameterValues());
        Runs.Add(run);
        UpdateBestRun(run);
    }

    public void RunIterations(int iterations, IOptimizationStrategy strategy = null)
    {
        strategy ??= new RandomSearchStrategy(iterations);
        var random = new Random();

        strategy.Initialize(Parameters, random);

        while (strategy.ShouldContinue())
        {
            Run();
            strategy.UpdateFromResult(Runs.Last().Result);
        }
    }

    private Dictionary<string, object> CaptureCurrentParameterValues()
    {
        return Parameters.ToDictionary(p => p.Name, p => p.CurrentValue);
    }

    private void UpdateBestRun(Run run)
    {
        if (BestRun == null || run.Result.Score > BestRun.Result.Score)
        {
            BestRun = run;
            BestParameters = run.ParameterValues;
        }
    }
}

public class Run
{
    public Run(Result result, Dictionary<string, object> parameterValues)
    {
        Result = result;
        ParameterValues = parameterValues;
    }

    public Result Result { get; }
    public Dictionary<string, object> ParameterValues { get; }
}
```

### 4. Add Integration Test

**File**: `Tuna.Tests/OptimizationTests.cs` (new)

```csharp
public class OptimizationTests
{
    [Fact]
    public void Random_search_finds_better_parameters()
    {
        // Task that performs better with larger batch sizes
        var runner = new Runner(new BatchSizeTestTask())
            .WithParameter<int>("batch_size",
                new Interval<int>("[1,100]"))
            .WithScorer(result => result.Success ? result.ElapsedTimeSpan.TotalMilliseconds : 0);

        runner.RunIterations(50);

        // Should find larger batch sizes perform better
        Assert.True((int)runner.BestParameters["batch_size"] > 50);
    }

    class BatchSizeTestTask : AbstractTaskRunner
    {
        public override void Task()
        {
            var batchSize = GetParameter<int>("batch_size");
            // Simulate: larger batches are faster
            Thread.Sleep(Math.Max(1, 100 - batchSize));
        }
    }
}
```

---

## Phase 2: Smarter Optimization

**Goal**: Better-than-random search strategies

**Duration**: 5-7 days

### 1. Hill Climbing Strategy

For continuous numeric parameters where we can improve iteratively.

**File**: `Tuna.Core/Strategies/HillClimbingStrategy.cs` (new)

```csharp
public class HillClimbingStrategy : IOptimizationStrategy
{
    private IList<Parameter> _parameters;
    private Random _random;
    private double _bestScore = double.MinValue;
    private Dictionary<string, object> _bestValues;
    private int _iterationsWithoutImprovement = 0;
    private readonly int _maxIterationsWithoutImprovement;
    private readonly double _stepSize;

    public HillClimbingStrategy(
        double stepSize = 0.1,
        int maxIterationsWithoutImprovement = 20)
    {
        _stepSize = stepSize;
        _maxIterationsWithoutImprovement = maxIterationsWithoutImprovement;
    }

    public void Initialize(IList<Parameter> parameters, Random random)
    {
        _parameters = parameters;
        _random = random;
        // Start with random initial values
        RandomizeParameters();
        _bestValues = CaptureCurrentValues();
    }

    public void UpdateFromResult(Result result)
    {
        if (result.Score > _bestScore)
        {
            _bestScore = result.Score;
            _bestValues = CaptureCurrentValues();
            _iterationsWithoutImprovement = 0;
        }
        else
        {
            _iterationsWithoutImprovement++;
            // Restore best values and try a different direction
            RestoreBestValues();
        }

        // Take a step in a random direction
        TakeStep();
    }

    public bool ShouldContinue() =>
        _iterationsWithoutImprovement < _maxIterationsWithoutImprovement;

    private void TakeStep()
    {
        foreach (var param in _parameters)
        {
            if (param is NumericParameter<int> intParam)
            {
                var current = (int)intParam.CurrentValue;
                var step = (int)Math.Max(1, _random.NextDouble() * _stepSize * 100);
                var newValue = _random.NextDouble() > 0.5 ? current + step : current - step;
                if (intParam.IsValidValue(newValue))
                    intParam.SetValue(newValue);
            }
            // Similar for other numeric types
        }
    }

    // ... helper methods
}
```

### 2. Simulated Annealing

For noisy or non-convex optimization landscapes.

**File**: `Tuna.Core/Strategies/SimulatedAnnealingStrategy.cs` (new)

### 3. Grid Search

For exhaustive search of discrete spaces.

**File**: `Tuna.Core/Strategies/GridSearchStrategy.cs` (new)

### 4. Strategy Selection API

**File**: `Tuna.Core/Runner.cs`

```csharp
public static Runner WithOptimizationStrategy(
    this Runner runner,
    IOptimizationStrategy strategy)
{
    var newRunner = runner.DeepClone();
    newRunner.OptimizationStrategy = strategy;
    return newRunner;
}

public void RunIterations(int iterations)
{
    var strategy = OptimizationStrategy ?? new RandomSearchStrategy(iterations);
    // ... run with strategy
}
```

---

## Phase 3: Advanced Features

**Goal**: Constraints, continuous execution, async support

**Duration**: 7-10 days

### 1. Constraint System

**File**: `Tuna.Core/Constraints/IConstraint.cs` (new)

```csharp
public interface IConstraint
{
    bool IsSatisfied(Dictionary<string, object> parameterValues);
    string Description { get; }
}

public class ParameterConstraint<T> : IConstraint
{
    private readonly string _parameterName;
    private readonly Func<T, bool> _predicate;

    public ParameterConstraint(string parameterName, Func<T, bool> predicate, string description)
    {
        _parameterName = parameterName;
        _predicate = predicate;
        Description = description;
    }

    public bool IsSatisfied(Dictionary<string, object> parameterValues)
    {
        if (!parameterValues.ContainsKey(_parameterName))
            return false;

        var value = (T)parameterValues[_parameterName];
        return _predicate(value);
    }

    public string Description { get; }
}
```

Add to Runner:
```csharp
public IList<IConstraint> Constraints { get; internal set; } = new List<IConstraint>();

public static Runner WithConstraint<T>(
    this Runner runner,
    string parameterName,
    Func<T, bool> predicate,
    string description = null)
{
    var newRunner = runner.DeepClone();
    newRunner.Constraints.Add(
        new ParameterConstraint<T>(parameterName, predicate, description));
    return newRunner;
}
```

### 2. Async Support

**File**: `Tuna.Core/Runner.cs`

```csharp
public async Task RunAsync()
{
    await Task.Run(() => Run());
}

public async Task RunIterationsAsync(int iterations, IOptimizationStrategy strategy = null)
{
    await Task.Run(() => RunIterations(iterations, strategy));
}

public async Task RunContinuouslyAsync(CancellationToken cancellationToken)
{
    var strategy = OptimizationStrategy ?? new RandomSearchStrategy(int.MaxValue);
    var random = new Random();

    strategy.Initialize(Parameters, random);

    while (!cancellationToken.IsCancellationRequested && strategy.ShouldContinue())
    {
        await RunAsync();
        strategy.UpdateFromResult(Runs.Last().Result);
    }
}
```

### 3. Events and Monitoring

**File**: `Tuna.Core/Runner.cs`

```csharp
public class Runner
{
    public event EventHandler<RunCompletedEventArgs> RunCompleted;
    public event EventHandler<BestRunUpdatedEventArgs> BestRunUpdated;
    public event EventHandler<ParametersChangedEventArgs> ParametersChanged;

    // Fire events in appropriate methods
}

public class RunCompletedEventArgs : EventArgs
{
    public Run Run { get; }
    public int TotalRuns { get; }
}

public class BestRunUpdatedEventArgs : EventArgs
{
    public Run NewBest { get; }
    public Run PreviousBest { get; }
}
```

---

## Phase 4: Polish and Production-Ready

**Goal**: Make it robust and user-friendly

**Duration**: 5-7 days

### 1. Better Documentation

- XML documentation comments on all public APIs
- Usage examples in code comments
- More comprehensive README
- Tutorials and guides

### 2. Error Messages

- Clear, actionable error messages
- Suggestions for fixing common mistakes
- Validation at configuration time (not just runtime)

### 3. Logging and Diagnostics

**File**: `Tuna.Core/Diagnostics/ITunaLogger.cs` (new)

```csharp
public interface ITunaLogger
{
    void LogRunCompleted(Run run);
    void LogBestUpdated(Run newBest);
    void LogParametersChanged(Dictionary<string, object> newValues);
}
```

### 4. Performance Optimizations

- Avoid unnecessary deep clones
- Pool objects where possible
- Optimize hot paths

### 5. More Parameter Types

- StringParameter
- FloatParameter
- LongParameter
- Support for custom parameter types

### 6. Advanced Strategies

- Bayesian Optimization
- Genetic Algorithms
- Particle Swarm Optimization

### 7. Visualization

- Export results to CSV
- JSON output for dashboards
- Integration with visualization libraries

---

## Phase 5: Advanced Capabilities (Future)

**Goal**: Research-grade features

### 1. Multi-Objective Optimization

Support optimizing multiple conflicting objectives (speed vs. accuracy, cost vs. quality).

### 2. Distributed Optimization

Run multiple workers in parallel, sharing results.

### 3. Learned Surrogate Models

Build ML models to predict performance, guide search more efficiently.

### 4. Transfer Learning

Use results from previous optimizations to bootstrap new ones.

### 5. Adaptive Strategies

Strategies that switch between exploration and exploitation based on observed function smoothness, noise, etc.

---

## Testing Strategy

### Unit Tests (Throughout)

- Parameter value handling
- Interval validation
- Constraint evaluation
- Strategy behavior
- Scoring functions

### Integration Tests

- End-to-end optimization runs
- Multi-parameter optimization
- Constraint satisfaction during optimization
- Async execution

### Performance Tests

- Large parameter spaces
- Long-running optimizations
- Memory usage
- Convergence speed

### Stress Tests

- Thousands of iterations
- Many parameters (10+)
- Complex constraints
- Concurrent runners

---

## Success Criteria

### Phase 0 Complete When:
- ✅ All parameters can store and retrieve values
- ✅ Task runners can access parameters via GetParameter<T>()
- ✅ All existing tests pass
- ✅ New parameter value tests pass

### Phase 1 Complete When:
- ✅ Scoring system works
- ✅ Random search strategy implemented
- ✅ RunIterations() finds better parameters than initial random
- ✅ BestParameters correctly tracked
- ✅ Can optimize a simple real-world task (e.g., find optimal batch size)

### Phase 2 Complete When:
- ✅ At least 3 different strategies implemented
- ✅ Hill climbing beats random search on smooth functions
- ✅ Strategies converge on known optimal solutions
- ✅ User can easily switch between strategies

### Phase 3 Complete When:
- ✅ Constraints prevent invalid parameter combinations
- ✅ Async execution works
- ✅ RunContinuouslyAsync() can run indefinitely
- ✅ Events allow real-time monitoring

### Phase 4 Complete When:
- ✅ Comprehensive documentation exists
- ✅ 90%+ test coverage
- ✅ No NotImplementedException in production code
- ✅ Performance acceptable for real-world use
- ✅ NuGet package published

---

## Open Questions / Decisions Needed

1. **Strategy API**: Should strategies be mutable or immutable?
2. **Parameter mutation**: Should parameters be mutable or should we clone for each run?
3. **Result storage**: Keep all results in memory, or provide callback/streaming?
4. **Convergence detection**: Automatic stopping when optimizer has converged?
5. **Reproducibility**: Seed support for random number generation?
6. **Versioning**: What version number for first release? 0.1.0? 0.5.0?

---

## Non-Goals (Out of Scope)

These are things explicitly NOT planned:

- ❌ Graphical UI (command-line/API only)
- ❌ Cloud deployment infrastructure
- ❌ Built-in database integration
- ❌ Support for .NET Framework (only .NET Core/5+)
- ❌ Python/JavaScript bindings
- ❌ Reinforcement learning integration

Users can build these on top of Tuna, but they're not part of the core library.
