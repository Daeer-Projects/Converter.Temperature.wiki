## Purpose

The purpose of this document is to show the following:

1. The speed differences of the methods.
2. The speed of the conversions.

A benchmark class has been created for the different types the converter covers.

I will also show the difference between a dotnet core 3.1 vs a dotnet 6.0.  This will be for the `double` conversions only.

I'll leave the benchmark results below for reference.

## Conclusion

### Outliers

I'm not 100% sure about this.  From what I got from the docs and GitHub conversations is that `outliers' are statistics that are guessed.  They are generated this way because the OS or another application had priority during the benchmark.

### Speed

The benchmarks are all displayed in nanoseconds.  I believe the methods are performing very fast (on my machine).

When I look at the `double` benchmarks, we can clearly see a difference in the two versions of the method.

The original method:

```csharp
double result = input.FromCelsius().ToFahrenheit();
```

Is substantially faster than the generic version.

```csharp
double result = input.From<Celsius>().To<Fahrenheit>();
```

However, I'm not sure a human would notice the difference as we are talking in nanoseconds.

#### Dotnet Comparison

Looking at the two result sets, we can see the original methods have the same performance.  The generic version is quite a bit slower on dotnet Core 3.1.  I think this might be to the improvements to pattern matching.

### Double is the fastest - Why

There is a reason that the `double` conversion is the fastest.  That reason is, I (probably wrongly) decided to use the 'largest' value type to do the conversion.  So, the `float`, `int`, and `string` types all get parsed to a `double`.  The `double` value is then converted and parsed back into the calling value type.

#### How to improve the conversions

To improve the conversions of other value types, I would need to create specific conversion methods for the value types.  Now that I see the difference in the performance of the conversions, I will create tasks to do this for the different value types.

However, I can't do much with the `string` type, as that will require parsing to a `double`.  If I tried parsing to `int` first, then `float`, I would be wasting time doing the "try" rather than just getting on with the conversion.

## Computer Information

* BenchmarkDotNet = v0.13.1
* OS = Windows 10.0.22000 (Windows 11)
* Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
* .NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT

## Double Benchmark

|                                   Method |      Mean |     Error |    StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  5.856 ns | 0.0350 ns | 0.0327 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 23.646 ns | 0.2936 ns | 0.2746 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit |  5.754 ns | 0.0793 ns | 0.0742 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 26.248 ns | 0.3819 ns | 0.3572 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  7.360 ns | 0.0721 ns | 0.0639 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 27.907 ns | 0.2571 ns | 0.2405 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  5.421 ns | 0.0722 ns | 0.0640 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 26.576 ns | 0.2600 ns | 0.2305 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine |  6.145 ns | 0.0908 ns | 0.0849 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 29.242 ns | 0.1566 ns | 0.1388 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius |  6.079 ns | 0.1279 ns | 0.1197 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 28.078 ns | 0.1078 ns | 0.0900 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  7.416 ns | 0.0771 ns | 0.0721 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 25.930 ns | 0.3110 ns | 0.2909 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas |  8.543 ns | 0.1052 ns | 0.0984 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 32.501 ns | 0.2585 ns | 0.2418 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin |  8.558 ns | 0.0860 ns | 0.0763 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 29.534 ns | 0.2451 ns | 0.2293 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  4.532 ns | 0.0341 ns | 0.0266 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 31.435 ns | 0.1261 ns | 0.1053 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  4.536 ns | 0.1137 ns | 0.1064 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 25.588 ns | 0.2801 ns | 0.2620 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit |  5.631 ns | 0.0547 ns | 0.0457 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 28.396 ns | 0.3696 ns | 0.3457 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  8.069 ns | 0.0452 ns | 0.0353 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 30.805 ns | 0.4740 ns | 0.4433 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  4.515 ns | 0.0735 ns | 0.0688 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 27.158 ns | 0.0993 ns | 0.0829 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  5.003 ns | 0.0648 ns | 0.0575 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 30.518 ns | 0.3555 ns | 0.3325 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  7.070 ns | 0.0741 ns | 0.0693 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 31.072 ns | 0.1752 ns | 0.1368 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit |  9.308 ns | 0.1003 ns | 0.0889 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 33.984 ns | 0.2412 ns | 0.2256 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  6.183 ns | 0.0543 ns | 0.0454 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 28.357 ns | 0.3410 ns | 0.3189 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  7.692 ns | 0.1135 ns | 0.1062 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 31.715 ns | 0.4148 ns | 0.3880 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 10.062 ns | 0.1281 ns | 0.1198 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 37.620 ns | 0.3263 ns | 0.2892 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  5.172 ns | 0.0471 ns | 0.0418 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 31.448 ns | 0.2089 ns | 0.1852 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  4.605 ns | 0.0649 ns | 0.0575 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 31.339 ns | 0.2503 ns | 0.2219 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  7.218 ns | 0.0677 ns | 0.0600 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 34.487 ns | 0.4829 ns | 0.4517 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  4.979 ns | 0.0984 ns | 0.0921 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 32.129 ns | 0.6163 ns | 0.5765 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  4.546 ns | 0.0914 ns | 0.0855 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 34.091 ns | 0.1428 ns | 0.1265 ns | 0.0057 |      24 B |

### Hints - Double

Outliers

  DoubleBenchies.ConvertFromCelsiusToGas: Default               -> 1 outlier  was  removed (8.97 ns)

  DoubleBenchies.ConvertFromCelsiusToKelvin: Default            -> 1 outlier  was  removed (7.03 ns)

  DoubleBenchies.ConvertFromCelsiusToKelvinGeneric: Default     -> 1 outlier  was  removed (28.74 ns)

  DoubleBenchies.ConvertFromCelsiusToRankineGeneric: Default    -> 1 outlier  was  removed (31.19 ns)

  DoubleBenchies.ConvertFromFahrenheitToCelsiusGeneric: Default -> 2 outliers were removed (29.74 ns, 30.31 ns)

  DoubleBenchies.ConvertFromFahrenheitToGasGeneric: Default     -> 1 outlier  was  detected (33.37 ns)

  DoubleBenchies.ConvertFromFahrenheitToKelvin: Default         -> 1 outlier  was  removed (10.30 ns)

  DoubleBenchies.ConvertFromFahrenheitToKelvinGeneric: Default  -> 2 outliers were detected (30.40 ns, 30.53 ns)

  DoubleBenchies.ConvertFromFahrenheitToRankine: Default        -> 3 outliers were removed, 4 outliers were detected (5.87 ns, 6.03 ns..6.06 ns)

  DoubleBenchies.ConvertFromFahrenheitToRankineGeneric: Default -> 2 outliers were removed (33.45 ns, 33.65 ns)

  DoubleBenchies.ConvertFromKelvinToFahrenheit: Default         -> 2 outliers were removed (7.25 ns, 7.33 ns)

  DoubleBenchies.ConvertFromKelvinToGas: Default                -> 3 outliers were removed, 4 outliers were detected (9.39 ns, 9.58 ns..9.62 ns)

  DoubleBenchies.ConvertFromKelvinToKelvinGeneric: Default      -> 2 outliers were removed, 3 outliers were detected (28.39 ns, 28.84 ns, 28.86 ns)

  DoubleBenchies.ConvertFromKelvinToRankine: Default            -> 1 outlier  was  removed (6.64 ns)

  DoubleBenchies.ConvertFromGasToCelsiusGeneric: Default        -> 3 outliers were removed, 4 outliers were detected (32.09 ns, 32.81 ns..33.11 ns)

  DoubleBenchies.ConvertFromGasToFahrenheit: Default            -> 1 outlier  was  removed (11.01 ns)

  DoubleBenchies.ConvertFromGasToGas: Default                   -> 2 outliers were removed, 3 outliers were detected (7.46 ns, 7.71 ns, 7.72 ns)

  DoubleBenchies.ConvertFromGasToRankine: Default               -> 2 outliers were detected (11.23 ns, 11.26 ns)

  DoubleBenchies.ConvertFromGasToRankineGeneric: Default        -> 1 outlier  was  removed, 3 outliers were detected (38.40 ns, 38.41 ns, 39.70 ns)

  DoubleBenchies.ConvertFromRankineToCelsius: Default           -> 1 outlier  was  removed (6.72 ns)

  DoubleBenchies.ConvertFromRankineToCelsiusGeneric: Default    -> 1 outlier  was  removed, 3 outliers were detected (32.42 ns, 32.60 ns, 33.20 ns)

  DoubleBenchies.ConvertFromRankineToFahrenheit: Default        -> 1 outlier  was  removed (6.18 ns)

  DoubleBenchies.ConvertFromRankineToFahrenheitGeneric: Default -> 1 outlier  was  removed, 3 outliers were detected (32.18 ns, 32.36 ns, 33.12 ns)

  DoubleBenchies.ConvertFromRankineToGas: Default               -> 1 outlier  was  removed (8.79 ns)

  DoubleBenchies.ConvertFromRankineToRankineGeneric: Default    -> 1 outlier  was  removed (36.16 ns)

### Legends - Double

  Mean      : Arithmetic mean of all measurements

  Error     : Half of 99.9% confidence interval

  StdDev    : Standard deviation of all measurements

  Gen 0     : GC Generation 0 collects per 1000 operations

  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)

  1 ns      : 1 Nanosecond (0.000000001 sec)

## Float Benchmark

|                                   Method |     Mean |   Error |  StdDev |  Gen 0 | Allocated |
|----------------------------------------- |---------:|--------:|--------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius | 397.8 ns | 2.81 ns | 2.49 ns | 0.0210 |      88 B |
|       ConvertFromCelsiusToCelsiusGeneric | 418.8 ns | 4.63 ns | 4.33 ns | 0.0210 |      88 B |
|           ConvertFromCelsiusToFahrenheit | 390.9 ns | 4.02 ns | 3.76 ns | 0.0210 |      88 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 405.0 ns | 1.50 ns | 1.25 ns | 0.0210 |      88 B |
|                  ConvertFromCelsiusToGas | 135.7 ns | 1.01 ns | 0.79 ns | 0.0114 |      48 B |
|           ConvertFromCelsiusToGasGeneric | 159.6 ns | 1.12 ns | 0.93 ns | 0.0114 |      48 B |
|               ConvertFromCelsiusToKelvin | 178.3 ns | 0.42 ns | 0.35 ns | 0.0153 |      64 B |
|        ConvertFromCelsiusToKelvinGeneric | 204.5 ns | 1.34 ns | 1.25 ns | 0.0153 |      64 B |
|              ConvertFromCelsiusToRankine | 382.2 ns | 1.16 ns | 1.09 ns | 0.0191 |      80 B |
|       ConvertFromCelsiusToRankineGeneric | 407.7 ns | 2.13 ns | 1.99 ns | 0.0191 |      80 B |
|           ConvertFromFahrenheitToCelsius | 375.9 ns | 3.60 ns | 3.37 ns | 0.0191 |      80 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 399.4 ns | 3.18 ns | 2.65 ns | 0.0191 |      80 B |
|        ConvertFromFahrenheitToFahrenheit | 397.2 ns | 3.81 ns | 3.56 ns | 0.0210 |      88 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 424.2 ns | 4.29 ns | 4.01 ns | 0.0210 |      88 B |
|               ConvertFromFahrenheitToGas | 136.7 ns | 0.59 ns | 0.49 ns | 0.0114 |      48 B |
|        ConvertFromFahrenheitToGasGeneric | 161.2 ns | 1.37 ns | 1.28 ns | 0.0114 |      48 B |
|            ConvertFromFahrenheitToKelvin | 377.5 ns | 4.11 ns | 3.85 ns | 0.0191 |      80 B |
|     ConvertFromFahrenheitToKelvinGeneric | 408.9 ns | 2.74 ns | 2.29 ns | 0.0191 |      80 B |
|           ConvertFromFahrenheitToRankine | 399.9 ns | 3.07 ns | 2.56 ns | 0.0191 |      80 B |
|    ConvertFromFahrenheitToRankineGeneric | 430.1 ns | 4.92 ns | 4.60 ns | 0.0191 |      80 B |
|               ConvertFromKelvinToCelsius | 398.7 ns | 1.61 ns | 1.26 ns | 0.0210 |      88 B |
|        ConvertFromKelvinToCelsiusGeneric | 425.3 ns | 1.95 ns | 1.82 ns | 0.0210 |      88 B |
|            ConvertFromKelvinToFahrenheit | 405.2 ns | 4.28 ns | 4.00 ns | 0.0210 |      88 B |
|     ConvertFromKelvinToFahrenheitGeneric | 428.8 ns | 2.26 ns | 1.89 ns | 0.0210 |      88 B |
|                   ConvertFromKelvinToGas | 138.1 ns | 0.82 ns | 0.77 ns | 0.0114 |      48 B |
|            ConvertFromKelvinToGasGeneric | 165.2 ns | 1.94 ns | 1.82 ns | 0.0114 |      48 B |
|                ConvertFromKelvinToKelvin | 145.8 ns | 1.73 ns | 1.62 ns | 0.0134 |      56 B |
|         ConvertFromKelvinToKelvinGeneric | 172.0 ns | 2.57 ns | 2.28 ns | 0.0134 |      56 B |
|               ConvertFromKelvinToRankine | 148.1 ns | 1.03 ns | 0.86 ns | 0.0134 |      56 B |
|        ConvertFromKelvinToRankineGeneric | 178.7 ns | 1.05 ns | 0.88 ns | 0.0134 |      56 B |
|                  ConvertFromGasToCelsius | 153.4 ns | 1.83 ns | 1.71 ns | 0.0134 |      56 B |
|           ConvertFromGasToCelsiusGeneric | 177.9 ns | 1.43 ns | 1.26 ns | 0.0134 |      56 B |
|               ConvertFromGasToFahrenheit | 161.1 ns | 1.71 ns | 1.51 ns | 0.0134 |      56 B |
|        ConvertFromGasToFahrenheitGeneric | 189.1 ns | 2.61 ns | 2.18 ns | 0.0134 |      56 B |
|                      ConvertFromGasToGas | 382.2 ns | 3.37 ns | 2.99 ns | 0.0191 |      80 B |
|               ConvertFromGasToGasGeneric | 411.5 ns | 5.62 ns | 4.39 ns | 0.0191 |      80 B |
|                   ConvertFromGasToKelvin | 182.1 ns | 2.10 ns | 1.96 ns | 0.0153 |      64 B |
|            ConvertFromGasToKelvinGeneric | 208.7 ns | 1.56 ns | 1.30 ns | 0.0153 |      64 B |
|                  ConvertFromGasToRankine | 383.1 ns | 6.38 ns | 5.97 ns | 0.0191 |      80 B |
|           ConvertFromGasToRankineGeneric | 411.1 ns | 3.67 ns | 3.43 ns | 0.0191 |      80 B |
|              ConvertFromRankineToCelsius | 383.7 ns | 3.53 ns | 3.30 ns | 0.0210 |      88 B |
|       ConvertFromRankineToCelsiusGeneric | 414.7 ns | 2.41 ns | 2.01 ns | 0.0210 |      88 B |
|           ConvertFromRankineToFahrenheit | 379.1 ns | 4.17 ns | 3.90 ns | 0.0210 |      88 B |
|    ConvertFromRankineToFahrenheitGeneric | 415.3 ns | 2.47 ns | 2.06 ns | 0.0210 |      88 B |
|                  ConvertFromRankineToGas | 136.5 ns | 0.91 ns | 0.81 ns | 0.0114 |      48 B |
|           ConvertFromRankineToGasGeneric | 165.2 ns | 0.50 ns | 0.44 ns | 0.0114 |      48 B |
|               ConvertFromRankineToKelvin | 383.9 ns | 4.19 ns | 3.92 ns | 0.0210 |      88 B |
|        ConvertFromRankineToKelvinGeneric | 414.1 ns | 4.33 ns | 4.05 ns | 0.0210 |      88 B |
|              ConvertFromRankineToRankine | 142.8 ns | 1.73 ns | 1.62 ns | 0.0134 |      56 B |
|       ConvertFromRankineToRankineGeneric | 178.4 ns | 0.46 ns | 0.43 ns | 0.0134 |      56 B |

### Hints - Float

Outliers

  FloatBenchies.ConvertFromCelsiusToCelsius: Default           -> 1 outlier  was  removed (407.01 ns)

  FloatBenchies.ConvertFromCelsiusToFahrenheitGeneric: Default -> 2 outliers were removed (414.78 ns, 416.00 ns)

  FloatBenchies.ConvertFromCelsiusToGas: Default               -> 3 outliers were removed, 6 outliers were detected (135.78 ns..136.35 ns, 138.80 ns..139.01 ns)

  FloatBenchies.ConvertFromCelsiusToGasGeneric: Default        -> 2 outliers were removed, 4 outliers were detected (159.11 ns, 159.82 ns, 163.39 ns, 164.78 ns)

  FloatBenchies.ConvertFromCelsiusToKelvin: Default            -> 2 outliers were removed (182.90 ns, 183.50 ns)

  FloatBenchies.ConvertFromCelsiusToKelvinGeneric: Default     -> 2 outliers were detected (203.29 ns, 204.25 ns)

  FloatBenchies.ConvertFromCelsiusToRankineGeneric: Default    -> 1 outlier  was  detected (403.18 ns)

  FloatBenchies.ConvertFromFahrenheitToCelsiusGeneric: Default -> 2 outliers were removed (412.57 ns, 412.60 ns)

  FloatBenchies.ConvertFromFahrenheitToGas: Default            -> 2 outliers were removed (140.09 ns, 140.23 ns)

  FloatBenchies.ConvertFromFahrenheitToKelvinGeneric: Default  -> 2 outliers were removed, 5 outliers were detected (405.96 ns..407.83 ns, 416.31 ns, 418.76 ns)

  FloatBenchies.ConvertFromFahrenheitToRankine: Default        -> 2 outliers were removed, 5 outliers were detected (396.34 ns..398.08 ns, 405.12 ns, 407.96 ns)

  FloatBenchies.ConvertFromKelvinToCelsius: Default            -> 3 outliers were removed (409.23 ns..421.18 ns)

  FloatBenchies.ConvertFromKelvinToFahrenheitGeneric: Default  -> 2 outliers were removed (441.02 ns, 441.66 ns)

  FloatBenchies.ConvertFromKelvinToKelvinGeneric: Default      -> 1 outlier  was  removed (180.81 ns)

  FloatBenchies.ConvertFromKelvinToRankine: Default            -> 2 outliers were removed (154.19 ns, 157.48 ns)

  FloatBenchies.ConvertFromKelvinToRankineGeneric: Default     -> 2 outliers were removed (182.58 ns, 182.77 ns)

  FloatBenchies.ConvertFromGasToCelsiusGeneric: Default        -> 1 outlier  was  removed (184.18 ns)

  FloatBenchies.ConvertFromGasToFahrenheit: Default            -> 1 outlier  was  removed (167.31 ns)

  FloatBenchies.ConvertFromGasToFahrenheitGeneric: Default     -> 4 outliers were removed (212.95 ns..233.51 ns)

  FloatBenchies.ConvertFromGasToGas: Default                   -> 1 outlier  was  removed (406.77 ns)

  FloatBenchies.ConvertFromGasToGasGeneric: Default            -> 3 outliers were removed (439.10 ns..608.10 ns)

  FloatBenchies.ConvertFromGasToKelvinGeneric: Default         -> 2 outliers were removed (214.37 ns, 214.64 ns)

  FloatBenchies.ConvertFromRankineToCelsiusGeneric: Default    -> 2 outliers were removed, 5 outliers were detected (412.07 ns..414.59 ns, 419.82 ns, 422.16 ns)

  FloatBenchies.ConvertFromRankineToFahrenheitGeneric: Default -> 2 outliers were removed, 3 outliers were detected (411.46 ns, 426.05 ns, 430.98 ns)

  FloatBenchies.ConvertFromRankineToGas: Default               -> 1 outlier  was  removed, 4 outliers were detected (136.52 ns..137.43 ns, 139.66 ns)

  FloatBenchies.ConvertFromRankineToGasGeneric: Default        -> 1 outlier  was  removed, 3 outliers were detected (165.97 ns, 166.00 ns, 167.66 ns)

### Legends - Float

  Mean      : Arithmetic mean of all measurements

  Error     : Half of 99.9% confidence interval

  StdDev    : Standard deviation of all measurements

  Gen 0     : GC Generation 0 collects per 1000 operations

  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)

  1 ns      : 1 Nanosecond (0.000000001 sec)

## Int Benchmark

|                                   Method |      Mean |    Error |   StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|---------:|---------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius | 102.84 ns | 0.968 ns | 0.905 ns | 0.0134 |      56 B |
|       ConvertFromCelsiusToCelsiusGeneric | 123.60 ns | 1.257 ns | 1.176 ns | 0.0134 |      56 B |
|           ConvertFromCelsiusToFahrenheit | 113.02 ns | 1.159 ns | 1.085 ns | 0.0134 |      56 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 133.39 ns | 1.381 ns | 1.224 ns | 0.0134 |      56 B |
|                  ConvertFromCelsiusToGas |  97.53 ns | 0.397 ns | 0.331 ns | 0.0114 |      48 B |
|           ConvertFromCelsiusToGasGeneric | 124.05 ns | 0.743 ns | 0.621 ns | 0.0114 |      48 B |
|               ConvertFromCelsiusToKelvin | 112.94 ns | 0.735 ns | 0.688 ns | 0.0134 |      56 B |
|        ConvertFromCelsiusToKelvinGeneric | 137.49 ns | 0.928 ns | 0.868 ns | 0.0134 |      56 B |
|              ConvertFromCelsiusToRankine | 113.81 ns | 1.077 ns | 1.007 ns | 0.0134 |      56 B |
|       ConvertFromCelsiusToRankineGeneric | 141.88 ns | 1.659 ns | 1.552 ns | 0.0134 |      56 B |
|           ConvertFromFahrenheitToCelsius |  96.03 ns | 1.131 ns | 1.058 ns | 0.0114 |      48 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 118.00 ns | 1.511 ns | 1.413 ns | 0.0114 |      48 B |
|        ConvertFromFahrenheitToFahrenheit | 102.86 ns | 0.795 ns | 0.743 ns | 0.0134 |      56 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 126.70 ns | 1.611 ns | 1.428 ns | 0.0134 |      56 B |
|               ConvertFromFahrenheitToGas |  99.76 ns | 1.140 ns | 1.066 ns | 0.0114 |      48 B |
|        ConvertFromFahrenheitToGasGeneric | 122.85 ns | 0.801 ns | 0.749 ns | 0.0114 |      48 B |
|            ConvertFromFahrenheitToKelvin | 116.95 ns | 1.234 ns | 1.154 ns | 0.0134 |      56 B |
|     ConvertFromFahrenheitToKelvinGeneric | 140.33 ns | 1.715 ns | 1.604 ns | 0.0134 |      56 B |
|           ConvertFromFahrenheitToRankine | 103.27 ns | 0.595 ns | 0.497 ns | 0.0134 |      56 B |
|    ConvertFromFahrenheitToRankineGeneric | 135.21 ns | 1.114 ns | 0.988 ns | 0.0134 |      56 B |
|               ConvertFromKelvinToCelsius | 113.69 ns | 1.029 ns | 0.859 ns | 0.0134 |      56 B |
|        ConvertFromKelvinToCelsiusGeneric | 138.49 ns | 0.177 ns | 0.147 ns | 0.0134 |      56 B |
|            ConvertFromKelvinToFahrenheit | 118.05 ns | 0.488 ns | 0.456 ns | 0.0134 |      56 B |
|     ConvertFromKelvinToFahrenheitGeneric | 141.18 ns | 1.644 ns | 1.538 ns | 0.0134 |      56 B |
|                   ConvertFromKelvinToGas |  99.54 ns | 0.331 ns | 0.293 ns | 0.0114 |      48 B |
|            ConvertFromKelvinToGasGeneric | 123.76 ns | 1.203 ns | 1.125 ns | 0.0114 |      48 B |
|                ConvertFromKelvinToKelvin |  99.85 ns | 0.692 ns | 0.647 ns | 0.0134 |      56 B |
|         ConvertFromKelvinToKelvinGeneric | 122.43 ns | 1.348 ns | 1.261 ns | 0.0134 |      56 B |
|               ConvertFromKelvinToRankine | 105.68 ns | 0.892 ns | 0.834 ns | 0.0134 |      56 B |
|        ConvertFromKelvinToRankineGeneric | 135.41 ns | 1.169 ns | 1.093 ns | 0.0134 |      56 B |
|                  ConvertFromGasToCelsius | 107.12 ns | 1.172 ns | 1.097 ns | 0.0134 |      56 B |
|           ConvertFromGasToCelsiusGeneric | 133.50 ns | 1.546 ns | 1.446 ns | 0.0134 |      56 B |
|               ConvertFromGasToFahrenheit | 117.80 ns | 1.386 ns | 1.297 ns | 0.0134 |      56 B |
|        ConvertFromGasToFahrenheitGeneric | 142.70 ns | 1.424 ns | 1.332 ns | 0.0134 |      56 B |
|                      ConvertFromGasToGas |  95.28 ns | 0.449 ns | 0.420 ns | 0.0114 |      48 B |
|               ConvertFromGasToGasGeneric | 121.15 ns | 0.736 ns | 0.652 ns | 0.0114 |      48 B |
|                   ConvertFromGasToKelvin | 119.23 ns | 1.094 ns | 1.023 ns | 0.0134 |      56 B |
|            ConvertFromGasToKelvinGeneric | 141.87 ns | 1.310 ns | 1.226 ns | 0.0134 |      56 B |
|                  ConvertFromGasToRankine | 119.68 ns | 0.714 ns | 0.668 ns | 0.0134 |      56 B |
|           ConvertFromGasToRankineGeneric | 145.90 ns | 0.476 ns | 0.446 ns | 0.0134 |      56 B |
|              ConvertFromRankineToCelsius | 107.23 ns | 1.150 ns | 1.076 ns | 0.0134 |      56 B |
|       ConvertFromRankineToCelsiusGeneric | 136.48 ns | 1.024 ns | 0.958 ns | 0.0134 |      56 B |
|           ConvertFromRankineToFahrenheit | 113.14 ns | 0.623 ns | 0.520 ns | 0.0134 |      56 B |
|    ConvertFromRankineToFahrenheitGeneric | 143.05 ns | 1.498 ns | 1.402 ns | 0.0134 |      56 B |
|                  ConvertFromRankineToGas |  97.96 ns | 1.140 ns | 1.066 ns | 0.0114 |      48 B |
|           ConvertFromRankineToGasGeneric | 129.50 ns | 1.240 ns | 1.160 ns | 0.0114 |      48 B |
|               ConvertFromRankineToKelvin | 111.00 ns | 0.939 ns | 0.832 ns | 0.0134 |      56 B |
|        ConvertFromRankineToKelvinGeneric | 141.05 ns | 1.628 ns | 1.523 ns | 0.0134 |      56 B |
|              ConvertFromRankineToRankine | 101.03 ns | 0.896 ns | 0.795 ns | 0.0134 |      56 B |
|       ConvertFromRankineToRankineGeneric | 132.13 ns | 1.849 ns | 1.729 ns | 0.0134 |      56 B |

### Hints - Int

Outliers

  IntBenchies.ConvertFromCelsiusToFahrenheitGeneric: Default    -> 1 outlier  was  removed (141.93 ns)

  IntBenchies.ConvertFromCelsiusToGas: Default                  -> 2 outliers were removed (100.69 ns, 101.29 ns)

  IntBenchies.ConvertFromCelsiusToGasGeneric: Default           -> 2 outliers were removed, 4 outliers were detected (124.38 ns, 124.62 ns, 126.76 ns, 126.86 ns)

  IntBenchies.ConvertFromCelsiusToKelvin: Default               -> 1 outlier  was  detected (112.49 ns)

  IntBenchies.ConvertFromCelsiusToKelvinGeneric: Default        -> 2 outliers were detected (136.97 ns, 137.98 ns)

  IntBenchies.ConvertFromFahrenheitToFahrenheitGeneric: Default -> 1 outlier  was  removed (135.34 ns)

  IntBenchies.ConvertFromFahrenheitToRankine: Default           -> 2 outliers were removed (106.65 ns, 107.17 ns)

  IntBenchies.ConvertFromFahrenheitToRankineGeneric: Default    -> 1 outlier  was  removed (140.98 ns)

  IntBenchies.ConvertFromKelvinToCelsius: Default               -> 2 outliers were removed (118.71 ns, 119.82 ns)

  IntBenchies.ConvertFromKelvinToCelsiusGeneric: Default        -> 2 outliers were removed (141.11 ns, 141.16 ns)

  IntBenchies.ConvertFromKelvinToGas: Default                   -> 1 outlier  was  removed (102.27 ns)

  IntBenchies.ConvertFromKelvinToRankine: Default               -> 2 outliers were detected (105.71 ns, 105.85 ns)

  IntBenchies.ConvertFromGasToGasGeneric: Default               -> 1 outlier  was  removed, 2 outliers were detected (121.12 ns, 124.46 ns)

  IntBenchies.ConvertFromGasToRankine: Default                  -> 1 outlier  was  detected (119.51 ns)

  IntBenchies.ConvertFromRankineToFahrenheit: Default           -> 2 outliers were removed, 4 outliers were detected (113.68 ns, 113.93 ns, 115.89 ns, 116.68 ns)

  IntBenchies.ConvertFromRankineToKelvin: Default               -> 1 outlier  was  removed (115.09 ns)

  IntBenchies.ConvertFromRankineToRankine: Default              -> 1 outlier  was  removed (105.22 ns)

### Legends - Int

  Mean      : Arithmetic mean of all measurements

  Error     : Half of 99.9% confidence interval

  StdDev    : Standard deviation of all measurements

  Gen 0     : GC Generation 0 collects per 1000 operations

  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)

  1 ns      : 1 Nanosecond (0.000000001 sec)

## String Benchmark

|                                   Method |     Mean |   Error |  StdDev |  Gen 0 | Allocated |
|----------------------------------------- |---------:|--------:|--------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius | 232.3 ns | 0.92 ns | 0.77 ns | 0.0324 |     136 B |
|       ConvertFromCelsiusToCelsiusGeneric | 246.9 ns | 2.71 ns | 2.54 ns | 0.0324 |     136 B |
|           ConvertFromCelsiusToFahrenheit | 265.0 ns | 2.81 ns | 2.63 ns | 0.0362 |     152 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 294.1 ns | 1.48 ns | 1.31 ns | 0.0362 |     152 B |
|                  ConvertFromCelsiusToGas | 163.1 ns | 1.45 ns | 1.36 ns | 0.0267 |     112 B |
|           ConvertFromCelsiusToGasGeneric | 185.4 ns | 0.52 ns | 0.40 ns | 0.0267 |     112 B |
|               ConvertFromCelsiusToKelvin | 189.7 ns | 2.44 ns | 2.28 ns | 0.0305 |     128 B |
|        ConvertFromCelsiusToKelvinGeneric | 215.6 ns | 0.58 ns | 0.51 ns | 0.0305 |     128 B |
|              ConvertFromCelsiusToRankine | 249.3 ns | 2.81 ns | 2.63 ns | 0.0343 |     144 B |
|       ConvertFromCelsiusToRankineGeneric | 279.2 ns | 3.07 ns | 2.87 ns | 0.0343 |     144 B |
|           ConvertFromFahrenheitToCelsius | 250.8 ns | 3.74 ns | 3.31 ns | 0.0343 |     144 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 273.1 ns | 2.77 ns | 2.59 ns | 0.0343 |     144 B |
|        ConvertFromFahrenheitToFahrenheit | 224.0 ns | 1.86 ns | 1.74 ns | 0.0324 |     136 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 249.0 ns | 1.04 ns | 0.82 ns | 0.0324 |     136 B |
|               ConvertFromFahrenheitToGas | 166.5 ns | 2.38 ns | 2.22 ns | 0.0267 |     112 B |
|        ConvertFromFahrenheitToGasGeneric | 190.4 ns | 0.83 ns | 0.69 ns | 0.0267 |     112 B |
|            ConvertFromFahrenheitToKelvin | 252.4 ns | 3.09 ns | 2.89 ns | 0.0343 |     144 B |
|     ConvertFromFahrenheitToKelvinGeneric | 279.9 ns | 2.90 ns | 2.71 ns | 0.0343 |     144 B |
|           ConvertFromFahrenheitToRankine | 247.4 ns | 0.94 ns | 0.88 ns | 0.0343 |     144 B |
|    ConvertFromFahrenheitToRankineGeneric | 276.9 ns | 2.45 ns | 2.17 ns | 0.0343 |     144 B |
|               ConvertFromKelvinToCelsius | 272.8 ns | 1.65 ns | 1.46 ns | 0.0362 |     152 B |
|        ConvertFromKelvinToCelsiusGeneric | 295.1 ns | 3.03 ns | 2.53 ns | 0.0362 |     152 B |
|            ConvertFromKelvinToFahrenheit | 283.7 ns | 1.70 ns | 1.59 ns | 0.0362 |     152 B |
|     ConvertFromKelvinToFahrenheitGeneric | 304.5 ns | 2.07 ns | 1.93 ns | 0.0362 |     152 B |
|                   ConvertFromKelvinToGas | 162.0 ns | 1.58 ns | 1.48 ns | 0.0267 |     112 B |
|            ConvertFromKelvinToGasGeneric | 190.4 ns | 2.08 ns | 1.94 ns | 0.0267 |     112 B |
|                ConvertFromKelvinToKelvin | 158.8 ns | 1.99 ns | 1.87 ns | 0.0286 |     120 B |
|         ConvertFromKelvinToKelvinGeneric | 181.9 ns | 0.48 ns | 0.40 ns | 0.0286 |     120 B |
|               ConvertFromKelvinToRankine | 163.6 ns | 2.19 ns | 2.04 ns | 0.0286 |     120 B |
|        ConvertFromKelvinToRankineGeneric | 191.1 ns | 1.77 ns | 1.65 ns | 0.0286 |     120 B |
|                  ConvertFromGasToCelsius | 175.0 ns | 0.76 ns | 0.59 ns | 0.0286 |     120 B |
|           ConvertFromGasToCelsiusGeneric | 202.6 ns | 0.69 ns | 0.58 ns | 0.0286 |     120 B |
|               ConvertFromGasToFahrenheit | 185.0 ns | 0.95 ns | 0.79 ns | 0.0286 |     120 B |
|        ConvertFromGasToFahrenheitGeneric | 209.3 ns | 1.42 ns | 1.33 ns | 0.0286 |     120 B |
|                      ConvertFromGasToGas | 190.8 ns | 3.09 ns | 2.89 ns | 0.0305 |     128 B |
|               ConvertFromGasToGasGeneric | 215.8 ns | 2.24 ns | 2.09 ns | 0.0305 |     128 B |
|                   ConvertFromGasToKelvin | 184.8 ns | 1.99 ns | 1.86 ns | 0.0305 |     128 B |
|            ConvertFromGasToKelvinGeneric | 212.9 ns | 1.77 ns | 1.66 ns | 0.0305 |     128 B |
|                  ConvertFromGasToRankine | 248.5 ns | 2.86 ns | 2.67 ns | 0.0343 |     144 B |
|           ConvertFromGasToRankineGeneric | 277.3 ns | 3.20 ns | 2.99 ns | 0.0343 |     144 B |
|              ConvertFromRankineToCelsius | 263.9 ns | 2.18 ns | 1.94 ns | 0.0362 |     152 B |
|       ConvertFromRankineToCelsiusGeneric | 295.4 ns | 3.47 ns | 3.25 ns | 0.0362 |     152 B |
|           ConvertFromRankineToFahrenheit | 236.4 ns | 2.19 ns | 2.05 ns | 0.0324 |     136 B |
|    ConvertFromRankineToFahrenheitGeneric | 265.2 ns | 2.51 ns | 2.34 ns | 0.0324 |     136 B |
|                  ConvertFromRankineToGas | 165.7 ns | 2.04 ns | 1.91 ns | 0.0267 |     112 B |
|           ConvertFromRankineToGasGeneric | 200.0 ns | 1.12 ns | 1.05 ns | 0.0267 |     112 B |
|               ConvertFromRankineToKelvin | 256.4 ns | 1.10 ns | 0.97 ns | 0.0362 |     152 B |
|        ConvertFromRankineToKelvinGeneric | 286.0 ns | 2.62 ns | 2.32 ns | 0.0362 |     152 B |
|              ConvertFromRankineToRankine | 159.9 ns | 0.45 ns | 0.42 ns | 0.0286 |     120 B |
|       ConvertFromRankineToRankineGeneric | 191.6 ns | 0.96 ns | 0.90 ns | 0.0286 |     120 B |

### Hints - String

Outliers

  StringBenchies.ConvertFromCelsiusToCelsius: Default              -> 2 outliers were removed, 3 outliers were detected (230.03 ns, 234.22 ns, 235.78 ns)

  StringBenchies.ConvertFromCelsiusToFahrenheitGeneric: Default    -> 1 outlier  was  removed (301.14 ns)

  StringBenchies.ConvertFromCelsiusToGasGeneric: Default           -> 3 outliers were removed (191.71 ns..193.21 ns)

  StringBenchies.ConvertFromCelsiusToKelvinGeneric: Default        -> 1 outlier  was  removed (220.97 ns)

  StringBenchies.ConvertFromFahrenheitToCelsius: Default           -> 1 outlier  was  removed (265.89 ns)

  StringBenchies.ConvertFromFahrenheitToFahrenheitGeneric: Default -> 3 outliers were removed (255.03 ns..256.34 ns)

  StringBenchies.ConvertFromFahrenheitToGasGeneric: Default        -> 2 outliers were removed (196.34 ns, 198.88 ns)

  StringBenchies.ConvertFromFahrenheitToRankineGeneric: Default    -> 1 outlier  was  removed, 3 outliers were detected (275.79 ns, 276.10 ns, 288.81 ns)

  StringBenchies.ConvertFromKelvinToCelsius: Default               -> 1 outlier  was  removed (280.05 ns)

  StringBenchies.ConvertFromKelvinToCelsiusGeneric: Default        -> 2 outliers were removed (306.73 ns, 308.40 ns)

  StringBenchies.ConvertFromKelvinToFahrenheit: Default            -> 2 outliers were detected (283.27 ns, 284.02 ns)

  StringBenchies.ConvertFromKelvinToFahrenheitGeneric: Default     -> 2 outliers were detected (303.25 ns, 304.43 ns)

  StringBenchies.ConvertFromKelvinToKelvinGeneric: Default         -> 2 outliers were removed (186.97 ns, 188.92 ns)

  StringBenchies.ConvertFromGasToCelsius: Default                  -> 3 outliers were removed, 4 outliers were detected (176.73 ns, 180.10 ns..181.88 ns)

  StringBenchies.ConvertFromGasToCelsiusGeneric: Default           -> 2 outliers were removed (209.07 ns, 209.24 ns)

  StringBenchies.ConvertFromGasToFahrenheit: Default               -> 2 outliers were removed, 4 outliers were detected (186.71 ns, 187.05 ns, 190.17 ns, 191.28 ns)

  StringBenchies.ConvertFromGasToFahrenheitGeneric: Default        -> 2 outliers were detected (209.29 ns, 210.22 ns)

  StringBenchies.ConvertFromRankineToCelsius: Default              -> 1 outlier  was  removed, 4 outliers were detected (263.82 ns..264.54 ns, 271.30 ns)

  StringBenchies.ConvertFromRankineToGasGeneric: Default           -> 2 outliers were detected (200.74 ns, 201.58 ns)

  StringBenchies.ConvertFromRankineToKelvin: Default               -> 1 outlier  was  removed (265.12 ns)

  StringBenchies.ConvertFromRankineToKelvinGeneric: Default        -> 1 outlier  was  removed (295.39 ns)

  StringBenchies.ConvertFromRankineToRankineGeneric: Default       -> 2 outliers were detected (193.11 ns, 193.22 ns)


### Legends - String

  Mean      : Arithmetic mean of all measurements

  Error     : Half of 99.9% confidence interval

  StdDev    : Standard deviation of all measurements

  Gen 0     : GC Generation 0 collects per 1000 operations

  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)

  1 ns      : 1 Nanosecond (0.000000001 sec)

## Double - .Net Core 3.1

  [Host]     : .NET Core 3.1.22 (CoreCLR 4.700.21.56803, CoreFX 4.700.21.57101), X64 RyuJIT
  DefaultJob : .NET Core 3.1.22 (CoreCLR 4.700.21.56803, CoreFX 4.700.21.57101), X64 RyuJIT

|                                   Method |      Mean |     Error |    StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  5.534 ns | 0.0376 ns | 0.0314 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 28.065 ns | 0.1571 ns | 0.1312 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit |  5.290 ns | 0.0902 ns | 0.0844 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 31.051 ns | 0.2929 ns | 0.2740 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  7.104 ns | 0.0837 ns | 0.0783 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 40.606 ns | 0.2386 ns | 0.1992 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  5.582 ns | 0.1308 ns | 0.1223 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 35.009 ns | 0.2718 ns | 0.2542 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine |  5.882 ns | 0.0902 ns | 0.0800 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 40.294 ns | 0.3622 ns | 0.3210 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius |  6.767 ns | 0.0647 ns | 0.0605 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 35.249 ns | 0.7090 ns | 0.8708 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  4.268 ns | 0.0901 ns | 0.0799 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 33.540 ns | 0.3556 ns | 0.3152 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas |  9.020 ns | 0.2043 ns | 0.2270 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 44.297 ns | 0.1307 ns | 0.1091 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin |  7.890 ns | 0.0984 ns | 0.0920 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 38.415 ns | 0.2264 ns | 0.2007 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  4.277 ns | 0.0493 ns | 0.0461 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 39.551 ns | 0.3697 ns | 0.3458 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  4.303 ns | 0.0587 ns | 0.0549 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 31.999 ns | 0.3150 ns | 0.2947 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit |  6.231 ns | 0.0938 ns | 0.0877 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 38.498 ns | 0.3713 ns | 0.3473 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  7.610 ns | 0.0500 ns | 0.0468 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 46.135 ns | 0.4288 ns | 0.4011 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  4.198 ns | 0.0492 ns | 0.0436 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 36.809 ns | 0.3115 ns | 0.2914 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  5.012 ns | 0.1022 ns | 0.0956 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 44.383 ns | 0.3846 ns | 0.3212 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  7.054 ns | 0.1001 ns | 0.0937 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 43.552 ns | 0.4025 ns | 0.3765 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit | 10.061 ns | 0.1539 ns | 0.1440 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 49.730 ns | 0.8116 ns | 0.7591 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  5.758 ns | 0.1357 ns | 0.1270 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 49.564 ns | 0.4878 ns | 0.4563 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  7.976 ns | 0.1039 ns | 0.0972 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 47.418 ns | 0.5944 ns | 0.5560 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine |  9.991 ns | 0.1152 ns | 0.1022 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 55.962 ns | 0.4115 ns | 0.3436 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  5.149 ns | 0.0757 ns | 0.0671 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 41.236 ns | 0.4339 ns | 0.3388 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  4.417 ns | 0.0525 ns | 0.0491 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 41.439 ns | 0.2205 ns | 0.1842 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  7.485 ns | 0.0681 ns | 0.0603 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 55.278 ns | 0.2413 ns | 0.2139 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  5.028 ns | 0.1279 ns | 0.1256 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 45.818 ns | 0.6641 ns | 0.5887 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  4.421 ns | 0.0620 ns | 0.0550 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 50.602 ns | 0.5078 ns | 0.4240 ns | 0.0057 |      24 B |

### Hints - Double -> Core

Outliers

  DoubleBenchies.ConvertFromCelsiusToCelsius: Default              -> 2 outliers were removed (5.66 ns, 5.71 ns)

  DoubleBenchies.ConvertFromCelsiusToCelsiusGeneric: Default       -> 2 outliers were removed, 3 outliers were detected (29.13 ns, 29.84 ns, 29.94 ns)

  DoubleBenchies.ConvertFromCelsiusToGasGeneric: Default           -> 2 outliers were removed (42.95 ns, 43.07 ns)

  DoubleBenchies.ConvertFromCelsiusToKelvinGeneric: Default        -> 1 outlier  was  detected (35.93 ns)

  DoubleBenchies.ConvertFromCelsiusToRankine: Default              -> 1 outlier  was  removed (7.57 ns)

  DoubleBenchies.ConvertFromCelsiusToRankineGeneric: Default       -> 1 outlier  was  removed (42.75 ns)

  DoubleBenchies.ConvertFromFahrenheitToFahrenheit: Default        -> 1 outlier  was  removed (6.02 ns)

  DoubleBenchies.ConvertFromFahrenheitToFahrenheitGeneric: Default -> 1 outlier  was  removed (36.46 ns)

  DoubleBenchies.ConvertFromFahrenheitToGasGeneric: Default        -> 2 outliers were removed (46.02 ns, 46.29 ns)

  DoubleBenchies.ConvertFromFahrenheitToKelvinGeneric: Default     -> 1 outlier  was  removed, 2 outliers were detected (39.51 ns, 40.47 ns)

  DoubleBenchies.ConvertFromKelvinToKelvin: Default                -> 1 outlier  was  removed, 2 outliers were detected (5.55 ns, 6.15 ns)

  DoubleBenchies.ConvertFromKelvinToRankineGeneric: Default        -> 2 outliers were removed (47.17 ns, 48.07 ns)

  DoubleBenchies.ConvertFromGasToRankine: Default                  -> 1 outlier  was  removed (11.70 ns)

  DoubleBenchies.ConvertFromGasToRankineGeneric: Default           -> 2 outliers were removed (58.38 ns, 58.49 ns)

  DoubleBenchies.ConvertFromRankineToCelsius: Default              -> 1 outlier  was  removed (6.76 ns)

  DoubleBenchies.ConvertFromRankineToCelsiusGeneric: Default       -> 3 outliers were removed (44.49 ns..45.78 ns)

  DoubleBenchies.ConvertFromRankineToFahrenheitGeneric: Default    -> 2 outliers were removed (43.37 ns, 43.45 ns)

  DoubleBenchies.ConvertFromRankineToGas: Default                  -> 1 outlier  was  removed (9.31 ns)

  DoubleBenchies.ConvertFromRankineToGasGeneric: Default           -> 1 outlier  was  removed (57.47 ns)

  DoubleBenchies.ConvertFromRankineToKelvinGeneric: Default        -> 1 outlier  was  removed (49.24 ns)

  DoubleBenchies.ConvertFromRankineToRankineGeneric: Default       -> 2 outliers were removed (53.69 ns, 55.09 ns)


### Legends - Double -> Core

  Mean      : Arithmetic mean of all measurements

  Error     : Half of 99.9% confidence interval

  StdDev    : Standard deviation of all measurements

  Gen 0     : GC Generation 0 collects per 1000 operations

  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)

  1 ns      : 1 Nanosecond (0.000000001 sec)
