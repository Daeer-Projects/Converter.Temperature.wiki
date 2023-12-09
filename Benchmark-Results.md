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

### Post improvement

The improvements were made in splitting out the conversions for each type. Apart from `string`, which remains a convert to `double`.

#### Benchie Results

* The `double` results are about the same, as expected.
* The `float` results are dramatically better. The `byte` allocation is down to 24B, the same as the double conversion.
* The `int` conversions are now comparable to the `double` and `float` conversions.
* The new `long` conversion is comparable to the `double` and `float` conversions.
* The `string` conversion is about the same, as expected.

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

## Post split of converters

These are the results of the benchmarks after the converters were split out.

### Computer Information

BenchmarkDotNet=v0.13.1, OS=Windows 10.0.22000
Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT

### Double Benchies

|                                   Method |      Mean |     Error |    StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  5.860 ns | 0.0590 ns | 0.0523 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 24.589 ns | 0.1098 ns | 0.0857 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit |  6.420 ns | 0.0936 ns | 0.0830 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 26.805 ns | 0.3300 ns | 0.3087 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  7.466 ns | 0.0888 ns | 0.0831 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 29.525 ns | 0.3840 ns | 0.3592 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  6.318 ns | 0.0586 ns | 0.0489 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 27.462 ns | 0.2872 ns | 0.2687 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine |  6.842 ns | 0.0906 ns | 0.0803 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 31.644 ns | 0.6630 ns | 0.6201 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius |  6.909 ns | 0.1127 ns | 0.1054 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 29.434 ns | 0.3162 ns | 0.2958 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  4.472 ns | 0.0711 ns | 0.0665 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 26.509 ns | 0.3279 ns | 0.3068 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas |  9.647 ns | 0.1685 ns | 0.1576 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 33.574 ns | 0.6812 ns | 0.7289 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin |  9.198 ns | 0.1821 ns | 0.1703 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 31.364 ns | 0.3538 ns | 0.3309 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  4.681 ns | 0.0845 ns | 0.0791 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 31.046 ns | 0.3597 ns | 0.3364 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  4.692 ns | 0.0841 ns | 0.0787 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 26.396 ns | 0.3574 ns | 0.3343 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit |  6.385 ns | 0.0896 ns | 0.0838 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 29.251 ns | 0.2144 ns | 0.1790 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  8.228 ns | 0.1694 ns | 0.1502 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 31.039 ns | 0.2597 ns | 0.2429 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  4.544 ns | 0.1114 ns | 0.1042 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 26.699 ns | 0.3399 ns | 0.3180 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  5.055 ns | 0.0552 ns | 0.0489 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 30.883 ns | 0.4656 ns | 0.4356 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  7.884 ns | 0.0905 ns | 0.0846 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 30.417 ns | 0.2357 ns | 0.2205 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit |  9.995 ns | 0.2127 ns | 0.2089 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 35.562 ns | 0.2234 ns | 0.2090 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  6.809 ns | 0.1039 ns | 0.0972 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 30.301 ns | 0.3402 ns | 0.3182 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  8.457 ns | 0.1291 ns | 0.1208 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 33.936 ns | 0.2171 ns | 0.1813 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 10.582 ns | 0.0823 ns | 0.0687 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 38.986 ns | 0.4369 ns | 0.4087 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  5.274 ns | 0.0763 ns | 0.0714 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 31.225 ns | 0.5805 ns | 0.5430 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  4.568 ns | 0.0767 ns | 0.0718 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 33.377 ns | 0.4891 ns | 0.4575 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  7.759 ns | 0.0811 ns | 0.0759 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 34.572 ns | 0.5361 ns | 0.5015 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  5.118 ns | 0.0992 ns | 0.0928 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 33.210 ns | 0.2108 ns | 0.1972 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  4.500 ns | 0.0629 ns | 0.0558 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 37.161 ns | 0.5730 ns | 0.5359 ns | 0.0057 |      24 B |

### Float Benchies

|                                   Method |      Mean |     Error |    StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  5.759 ns | 0.0395 ns | 0.0369 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 23.958 ns | 0.3063 ns | 0.2866 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit |  6.363 ns | 0.1064 ns | 0.0995 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 27.184 ns | 0.2735 ns | 0.2558 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  7.372 ns | 0.1436 ns | 0.1343 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 29.201 ns | 0.4670 ns | 0.4368 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  6.311 ns | 0.0495 ns | 0.0463 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 27.069 ns | 0.2165 ns | 0.2025 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine |  6.865 ns | 0.0959 ns | 0.0897 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 31.467 ns | 0.1050 ns | 0.0877 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius |  6.903 ns | 0.0880 ns | 0.0780 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 28.365 ns | 0.3693 ns | 0.3454 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  4.560 ns | 0.0735 ns | 0.0687 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 26.261 ns | 0.2852 ns | 0.2668 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas |  9.633 ns | 0.1538 ns | 0.1438 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 32.809 ns | 0.3518 ns | 0.3119 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin |  8.841 ns | 0.1465 ns | 0.1370 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 31.810 ns | 0.1389 ns | 0.1299 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  4.707 ns | 0.0644 ns | 0.0571 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 31.086 ns | 0.4205 ns | 0.3933 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  4.726 ns | 0.0388 ns | 0.0344 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 26.555 ns | 0.1824 ns | 0.1617 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit |  6.497 ns | 0.0649 ns | 0.0506 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 29.288 ns | 0.2976 ns | 0.2784 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  8.963 ns | 0.1925 ns | 0.1800 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 31.907 ns | 0.4554 ns | 0.3803 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  4.487 ns | 0.0649 ns | 0.0607 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 26.801 ns | 0.4011 ns | 0.3752 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  5.029 ns | 0.1202 ns | 0.1181 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 31.933 ns | 0.3629 ns | 0.3395 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  7.810 ns | 0.0881 ns | 0.0824 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 30.974 ns | 0.3796 ns | 0.3365 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit |  9.658 ns | 0.0806 ns | 0.0754 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 35.889 ns | 0.2852 ns | 0.2528 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  6.224 ns | 0.0860 ns | 0.0805 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 30.431 ns | 0.3848 ns | 0.3599 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  8.837 ns | 0.1612 ns | 0.1508 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 33.251 ns | 0.3436 ns | 0.3046 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 11.121 ns | 0.1270 ns | 0.1188 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 38.584 ns | 0.7124 ns | 0.6664 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  6.871 ns | 0.0947 ns | 0.0886 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 32.838 ns | 0.2540 ns | 0.2252 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  4.715 ns | 0.0899 ns | 0.0797 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 31.748 ns | 0.3822 ns | 0.3575 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  9.614 ns | 0.1643 ns | 0.1537 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 38.112 ns | 0.6771 ns | 0.6334 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  5.011 ns | 0.0683 ns | 0.0639 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 32.004 ns | 0.5296 ns | 0.4694 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  4.499 ns | 0.0951 ns | 0.0889 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 35.197 ns | 0.3691 ns | 0.3272 ns | 0.0057 |      24 B |

### Int Benchies

|                                   Method |      Mean |     Error |    StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  6.076 ns | 0.1119 ns | 0.1289 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 24.597 ns | 0.1547 ns | 0.1371 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit | 36.589 ns | 0.7462 ns | 1.3265 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 60.540 ns | 1.2006 ns | 1.5611 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  6.253 ns | 0.1531 ns | 0.2196 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 27.416 ns | 0.6056 ns | 0.5665 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  5.563 ns | 0.1299 ns | 0.1863 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 27.202 ns | 0.5210 ns | 0.4873 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine | 18.390 ns | 0.3547 ns | 0.3795 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 47.853 ns | 0.9253 ns | 1.0656 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius | 18.093 ns | 0.3801 ns | 0.5572 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 41.912 ns | 0.8464 ns | 1.2925 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  4.802 ns | 0.1207 ns | 0.1651 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 27.984 ns | 0.5798 ns | 0.7936 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas | 17.665 ns | 0.3740 ns | 0.5119 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 42.815 ns | 0.8760 ns | 1.1991 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin | 37.930 ns | 0.7853 ns | 1.3546 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 59.920 ns | 1.2079 ns | 2.3558 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  5.528 ns | 0.0928 ns | 0.0775 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 32.592 ns | 0.6756 ns | 1.5792 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  5.719 ns | 0.1412 ns | 0.2025 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 28.366 ns | 0.5859 ns | 0.8020 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit | 38.906 ns | 0.8071 ns | 1.4346 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 62.412 ns | 1.2748 ns | 2.1647 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  9.257 ns | 0.1957 ns | 0.3215 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 31.331 ns | 0.6287 ns | 0.5881 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  4.757 ns | 0.0999 ns | 0.0834 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 27.226 ns | 0.5606 ns | 0.9819 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  5.370 ns | 0.1337 ns | 0.1185 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 31.709 ns | 0.6399 ns | 1.1701 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  5.833 ns | 0.1462 ns | 0.1502 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 28.288 ns | 0.5743 ns | 0.5091 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit | 39.410 ns | 0.8168 ns | 1.0031 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 63.148 ns | 1.2901 ns | 1.9309 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  5.162 ns | 0.1292 ns | 0.1934 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 28.865 ns | 0.5925 ns | 1.0835 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  8.040 ns | 0.1614 ns | 0.1431 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 32.562 ns | 0.6738 ns | 0.8761 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 19.441 ns | 0.4030 ns | 0.7765 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 49.498 ns | 1.0161 ns | 2.2088 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  5.042 ns | 0.0638 ns | 0.0533 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 32.367 ns | 0.6712 ns | 1.5012 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  4.758 ns | 0.0534 ns | 0.0500 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 33.271 ns | 0.6958 ns | 1.7585 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  6.403 ns | 0.1556 ns | 0.2467 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 34.661 ns | 0.7083 ns | 1.0602 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  5.094 ns | 0.1184 ns | 0.1808 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 33.000 ns | 0.6854 ns | 1.4754 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  4.802 ns | 0.1089 ns | 0.1631 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 36.090 ns | 0.7425 ns | 1.3946 ns | 0.0057 |      24 B |

### Long Benchies

|                                   Method |      Mean |     Error |    StdDev |  Gen 0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  5.728 ns | 0.0749 ns | 0.0701 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 22.355 ns | 0.1141 ns | 0.1012 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit | 15.623 ns | 0.2763 ns | 0.2449 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 38.010 ns | 0.4352 ns | 0.4071 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  5.977 ns | 0.1345 ns | 0.1258 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 25.236 ns | 0.1806 ns | 0.1601 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  4.927 ns | 0.0496 ns | 0.0440 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 24.385 ns | 0.1787 ns | 0.1584 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine | 17.274 ns | 0.2759 ns | 0.2581 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 44.060 ns | 0.5283 ns | 0.4942 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius | 17.295 ns | 0.2108 ns | 0.1869 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 39.057 ns | 0.3244 ns | 0.2709 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  4.490 ns | 0.0465 ns | 0.0412 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 25.836 ns | 0.3146 ns | 0.2627 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas | 17.315 ns | 0.3159 ns | 0.2955 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 40.204 ns | 0.5990 ns | 0.5603 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin | 17.195 ns | 0.2300 ns | 0.2039 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 39.988 ns | 0.5481 ns | 0.5127 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  4.509 ns | 0.0706 ns | 0.0660 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 30.417 ns | 0.2721 ns | 0.2412 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  4.935 ns | 0.1030 ns | 0.0963 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 26.755 ns | 0.2925 ns | 0.2593 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit | 17.366 ns | 0.2561 ns | 0.2396 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 40.904 ns | 0.2385 ns | 0.2114 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  8.258 ns | 0.0921 ns | 0.0861 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 30.492 ns | 0.2067 ns | 0.1934 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  4.452 ns | 0.0511 ns | 0.0478 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 25.374 ns | 0.3088 ns | 0.2889 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  4.740 ns | 0.0643 ns | 0.0602 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 31.030 ns | 0.2393 ns | 0.1868 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  5.541 ns | 0.0643 ns | 0.0537 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 27.551 ns | 0.2849 ns | 0.2665 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit | 17.646 ns | 0.2028 ns | 0.1897 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 40.944 ns | 0.1818 ns | 0.1419 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  5.004 ns | 0.1062 ns | 0.0994 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 26.412 ns | 0.2396 ns | 0.2001 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  7.338 ns | 0.0580 ns | 0.0514 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 29.575 ns | 0.1544 ns | 0.1444 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 17.605 ns | 0.2806 ns | 0.2488 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 45.892 ns | 0.1632 ns | 0.1275 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  4.750 ns | 0.0769 ns | 0.0719 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 29.799 ns | 0.2063 ns | 0.1930 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  4.487 ns | 0.0643 ns | 0.0601 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 29.871 ns | 0.3142 ns | 0.2939 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  5.896 ns | 0.1155 ns | 0.1081 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 33.229 ns | 0.4828 ns | 0.4516 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  4.747 ns | 0.0877 ns | 0.0820 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 31.479 ns | 0.5219 ns | 0.4626 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  4.804 ns | 0.0665 ns | 0.0622 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 33.163 ns | 0.3866 ns | 0.3617 ns | 0.0057 |      24 B |

### String Benchies

|                                   Method |     Mean |   Error |  StdDev |  Gen 0 | Allocated |
|----------------------------------------- |---------:|--------:|--------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius | 231.1 ns | 1.06 ns | 0.89 ns | 0.0324 |     136 B |
|       ConvertFromCelsiusToCelsiusGeneric | 250.2 ns | 3.55 ns | 3.32 ns | 0.0324 |     136 B |
|           ConvertFromCelsiusToFahrenheit | 269.1 ns | 2.95 ns | 2.76 ns | 0.0362 |     152 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 290.8 ns | 3.88 ns | 3.63 ns | 0.0362 |     152 B |
|                  ConvertFromCelsiusToGas | 165.0 ns | 2.67 ns | 2.50 ns | 0.0267 |     112 B |
|           ConvertFromCelsiusToGasGeneric | 189.6 ns | 2.16 ns | 2.02 ns | 0.0267 |     112 B |
|               ConvertFromCelsiusToKelvin | 193.6 ns | 0.91 ns | 0.85 ns | 0.0305 |     128 B |
|        ConvertFromCelsiusToKelvinGeneric | 214.8 ns | 2.85 ns | 2.66 ns | 0.0305 |     128 B |
|              ConvertFromCelsiusToRankine | 254.0 ns | 3.16 ns | 2.95 ns | 0.0343 |     144 B |
|       ConvertFromCelsiusToRankineGeneric | 280.1 ns | 3.80 ns | 3.56 ns | 0.0343 |     144 B |
|           ConvertFromFahrenheitToCelsius | 250.8 ns | 2.07 ns | 1.94 ns | 0.0343 |     144 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 273.6 ns | 3.63 ns | 3.40 ns | 0.0343 |     144 B |
|        ConvertFromFahrenheitToFahrenheit | 225.9 ns | 2.55 ns | 2.39 ns | 0.0324 |     136 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 251.8 ns | 2.88 ns | 2.55 ns | 0.0324 |     136 B |
|               ConvertFromFahrenheitToGas | 169.0 ns | 2.67 ns | 2.50 ns | 0.0267 |     112 B |
|        ConvertFromFahrenheitToGasGeneric | 194.5 ns | 2.57 ns | 2.40 ns | 0.0267 |     112 B |
|            ConvertFromFahrenheitToKelvin | 253.7 ns | 2.83 ns | 2.64 ns | 0.0343 |     144 B |
|     ConvertFromFahrenheitToKelvinGeneric | 275.5 ns | 3.80 ns | 3.56 ns | 0.0343 |     144 B |
|           ConvertFromFahrenheitToRankine | 248.0 ns | 3.04 ns | 2.84 ns | 0.0343 |     144 B |
|    ConvertFromFahrenheitToRankineGeneric | 277.9 ns | 3.23 ns | 3.02 ns | 0.0343 |     144 B |
|               ConvertFromKelvinToCelsius | 271.5 ns | 0.80 ns | 0.67 ns | 0.0362 |     152 B |
|        ConvertFromKelvinToCelsiusGeneric | 296.6 ns | 2.52 ns | 2.35 ns | 0.0362 |     152 B |
|            ConvertFromKelvinToFahrenheit | 279.2 ns | 3.13 ns | 2.93 ns | 0.0362 |     152 B |
|     ConvertFromKelvinToFahrenheitGeneric | 303.0 ns | 2.95 ns | 2.62 ns | 0.0362 |     152 B |
|                   ConvertFromKelvinToGas | 166.9 ns | 1.67 ns | 1.56 ns | 0.0267 |     112 B |
|            ConvertFromKelvinToGasGeneric | 192.2 ns | 1.58 ns | 1.40 ns | 0.0267 |     112 B |
|                ConvertFromKelvinToKelvin | 158.2 ns | 2.21 ns | 2.07 ns | 0.0286 |     120 B |
|         ConvertFromKelvinToKelvinGeneric | 183.4 ns | 1.53 ns | 1.43 ns | 0.0286 |     120 B |
|               ConvertFromKelvinToRankine | 161.6 ns | 2.79 ns | 2.61 ns | 0.0286 |     120 B |
|        ConvertFromKelvinToRankineGeneric | 192.5 ns | 2.86 ns | 2.68 ns | 0.0286 |     120 B |
|                  ConvertFromGasToCelsius | 176.6 ns | 1.69 ns | 1.50 ns | 0.0286 |     120 B |
|           ConvertFromGasToCelsiusGeneric | 202.3 ns | 2.01 ns | 1.88 ns | 0.0286 |     120 B |
|               ConvertFromGasToFahrenheit | 188.3 ns | 1.21 ns | 1.08 ns | 0.0286 |     120 B |
|        ConvertFromGasToFahrenheitGeneric | 214.2 ns | 0.97 ns | 0.91 ns | 0.0286 |     120 B |
|                      ConvertFromGasToGas | 194.0 ns | 1.26 ns | 1.18 ns | 0.0305 |     128 B |
|               ConvertFromGasToGasGeneric | 217.4 ns | 1.67 ns | 1.48 ns | 0.0305 |     128 B |
|                   ConvertFromGasToKelvin | 184.1 ns | 1.86 ns | 1.74 ns | 0.0305 |     128 B |
|            ConvertFromGasToKelvinGeneric | 213.8 ns | 1.98 ns | 1.85 ns | 0.0305 |     128 B |
|                  ConvertFromGasToRankine | 248.5 ns | 3.58 ns | 3.34 ns | 0.0343 |     144 B |
|           ConvertFromGasToRankineGeneric | 281.0 ns | 2.33 ns | 2.18 ns | 0.0343 |     144 B |
|              ConvertFromRankineToCelsius | 263.5 ns | 3.41 ns | 3.19 ns | 0.0362 |     152 B |
|       ConvertFromRankineToCelsiusGeneric | 298.1 ns | 1.22 ns | 1.08 ns | 0.0362 |     152 B |
|           ConvertFromRankineToFahrenheit | 240.2 ns | 1.51 ns | 1.42 ns | 0.0324 |     136 B |
|    ConvertFromRankineToFahrenheitGeneric | 269.9 ns | 4.23 ns | 3.96 ns | 0.0324 |     136 B |
|                  ConvertFromRankineToGas | 180.8 ns | 3.63 ns | 7.73 ns | 0.0267 |     112 B |
|           ConvertFromRankineToGasGeneric | 220.9 ns | 3.46 ns | 3.24 ns | 0.0267 |     112 B |
|               ConvertFromRankineToKelvin | 282.4 ns | 5.71 ns | 7.01 ns | 0.0362 |     152 B |
|        ConvertFromRankineToKelvinGeneric | 313.9 ns | 6.32 ns | 7.77 ns | 0.0362 |     152 B |
|              ConvertFromRankineToRankine | 175.7 ns | 3.51 ns | 4.68 ns | 0.0286 |     120 B |
|       ConvertFromRankineToRankineGeneric | 210.0 ns | 4.03 ns | 4.14 ns | 0.0286 |     120 B |

## Dotnet 7.0

### Computer Information

BenchmarkDotNet=v0.13.2, OS=Windows 11 (10.0.22000.1219/21H2)
Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
.NET SDK=7.0.100
  [Host]     : .NET 7.0.0 (7.0.22.51805), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.0 (7.0.22.51805), X64 RyuJIT AVX2

### Double Benchies

|                                   Method |      Mean |     Error |    StdDev |    Median |   Gen0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  4.621 ns | 0.0914 ns | 0.1339 ns |  4.600 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 15.618 ns | 0.3233 ns | 0.6381 ns | 15.574 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit |  4.571 ns | 0.1179 ns | 0.1765 ns |  4.567 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 24.492 ns | 1.7008 ns | 5.0147 ns | 23.287 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  5.522 ns | 0.0212 ns | 0.0166 ns |  5.524 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 18.940 ns | 0.0659 ns | 0.0551 ns | 18.938 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  3.757 ns | 0.0618 ns | 0.0548 ns |  3.756 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 17.551 ns | 0.3737 ns | 0.3999 ns | 17.494 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine |  4.034 ns | 0.0886 ns | 0.0829 ns |  4.015 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 19.043 ns | 0.2610 ns | 0.2793 ns | 18.915 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius |  3.973 ns | 0.0628 ns | 0.0588 ns |  3.974 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 17.012 ns | 0.1371 ns | 0.1070 ns | 17.020 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  2.207 ns | 0.0312 ns | 0.0292 ns |  2.196 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 16.132 ns | 0.1978 ns | 0.1851 ns | 16.168 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas |  6.870 ns | 0.0448 ns | 0.0350 ns |  6.866 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 20.979 ns | 0.3388 ns | 0.3169 ns | 21.000 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin |  5.375 ns | 0.1022 ns | 0.0956 ns |  5.394 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 20.603 ns | 0.3537 ns | 0.3308 ns | 20.584 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  2.347 ns | 0.0551 ns | 0.0515 ns |  2.320 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 17.498 ns | 0.2461 ns | 0.2302 ns | 17.319 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  2.359 ns | 0.0601 ns | 0.0563 ns |  2.334 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 16.565 ns | 0.1665 ns | 0.1558 ns | 16.567 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit |  4.268 ns | 0.1143 ns | 0.1013 ns |  4.262 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 18.512 ns | 0.2569 ns | 0.2403 ns | 18.376 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  6.809 ns | 0.1153 ns | 0.1022 ns |  6.830 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 21.855 ns | 0.0521 ns | 0.0435 ns | 21.846 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  2.262 ns | 0.0445 ns | 0.0929 ns |  2.230 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 17.841 ns | 0.0984 ns | 0.0872 ns | 17.814 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  2.289 ns | 0.0387 ns | 0.0343 ns |  2.276 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 17.983 ns | 0.2555 ns | 0.2390 ns | 17.993 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  5.915 ns | 0.1005 ns | 0.0940 ns |  5.885 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 19.434 ns | 0.2256 ns | 0.2110 ns | 19.488 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit |  7.984 ns | 0.1100 ns | 0.1029 ns |  7.943 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 22.375 ns | 0.2366 ns | 0.2213 ns | 22.316 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  3.741 ns | 0.0494 ns | 0.0438 ns |  3.755 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 19.088 ns | 0.0714 ns | 0.0633 ns | 19.086 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  5.797 ns | 0.0149 ns | 0.0117 ns |  5.799 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 21.333 ns | 0.2259 ns | 0.2003 ns | 21.304 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine |  7.434 ns | 0.0505 ns | 0.0394 ns |  7.432 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 24.098 ns | 0.0933 ns | 0.0827 ns | 24.100 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  2.381 ns | 0.0245 ns | 0.0229 ns |  2.384 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 19.002 ns | 0.1981 ns | 0.1756 ns | 19.032 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  2.394 ns | 0.0260 ns | 0.0217 ns |  2.385 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 18.665 ns | 0.2216 ns | 0.2073 ns | 18.555 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  5.451 ns | 0.0411 ns | 0.0384 ns |  5.432 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 23.520 ns | 0.1408 ns | 0.1317 ns | 23.508 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  2.275 ns | 0.0267 ns | 0.0208 ns |  2.279 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 19.663 ns | 0.2210 ns | 0.2067 ns | 19.662 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  2.228 ns | 0.0336 ns | 0.0314 ns |  2.220 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 19.998 ns | 0.2658 ns | 0.2486 ns | 19.882 ns | 0.0057 |      24 B |

### Float Benchies

|                                   Method |      Mean |     Error |    StdDev |   Gen0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  4.476 ns | 0.0794 ns | 0.0743 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 15.358 ns | 0.1361 ns | 0.1207 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit |  3.716 ns | 0.0449 ns | 0.0398 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 16.957 ns | 0.3527 ns | 0.4828 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  5.557 ns | 0.0992 ns | 0.0928 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 18.720 ns | 0.3985 ns | 0.5181 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  3.695 ns | 0.0785 ns | 0.0734 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 16.160 ns | 0.0949 ns | 0.0841 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine |  4.055 ns | 0.1061 ns | 0.1342 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 18.614 ns | 0.2379 ns | 0.2225 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius |  3.825 ns | 0.1007 ns | 0.0989 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 17.781 ns | 0.3587 ns | 0.4405 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  2.184 ns | 0.0302 ns | 0.0236 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 15.904 ns | 0.1539 ns | 0.1364 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas |  6.353 ns | 0.1148 ns | 0.1074 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 21.001 ns | 0.3633 ns | 0.3398 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin |  5.536 ns | 0.0655 ns | 0.0612 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 20.320 ns | 0.3252 ns | 0.3042 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  2.300 ns | 0.0236 ns | 0.0221 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 16.653 ns | 0.0548 ns | 0.0486 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  2.299 ns | 0.0169 ns | 0.0150 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 16.652 ns | 0.1934 ns | 0.1615 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit |  4.213 ns | 0.1129 ns | 0.1160 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 19.881 ns | 0.4255 ns | 1.1791 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  7.421 ns | 0.1984 ns | 0.5756 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 21.292 ns | 0.4611 ns | 1.0407 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  2.332 ns | 0.0751 ns | 0.0703 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 16.952 ns | 0.1433 ns | 0.1340 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  2.235 ns | 0.0586 ns | 0.0520 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 17.074 ns | 0.2250 ns | 0.2105 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  5.777 ns | 0.0917 ns | 0.0858 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 20.690 ns | 0.3534 ns | 0.3306 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit |  7.320 ns | 0.1611 ns | 0.1507 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 23.157 ns | 0.2500 ns | 0.2216 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  3.640 ns | 0.0605 ns | 0.0536 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 18.591 ns | 0.2047 ns | 0.1915 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  6.190 ns | 0.1447 ns | 0.1354 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 22.062 ns | 0.4187 ns | 0.3917 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine |  8.089 ns | 0.1384 ns | 0.1295 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 23.556 ns | 0.3233 ns | 0.3024 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  3.974 ns | 0.1090 ns | 0.1417 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 20.747 ns | 0.3171 ns | 0.2966 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  2.324 ns | 0.0732 ns | 0.0684 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 18.912 ns | 0.2495 ns | 0.2211 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  6.303 ns | 0.1458 ns | 0.1364 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 23.596 ns | 0.3435 ns | 0.3214 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  2.300 ns | 0.0608 ns | 0.0569 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 18.229 ns | 0.0464 ns | 0.0387 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  2.190 ns | 0.0311 ns | 0.0260 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 20.440 ns | 0.3335 ns | 0.2785 ns | 0.0057 |      24 B |

### Int Benchies

|                                   Method |      Mean |     Error |    StdDev |    Median |   Gen0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  3.837 ns | 0.0209 ns | 0.0164 ns |  3.835 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 14.055 ns | 0.1425 ns | 0.1190 ns | 14.012 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit | 30.677 ns | 0.6060 ns | 0.5952 ns | 30.531 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 50.682 ns | 1.3084 ns | 3.8166 ns | 50.160 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  4.438 ns | 0.3071 ns | 0.9056 ns |  4.258 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 16.336 ns | 0.1253 ns | 0.1172 ns | 16.301 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  3.042 ns | 0.0788 ns | 0.0699 ns |  3.049 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 15.294 ns | 0.1295 ns | 0.1081 ns | 15.297 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine | 15.030 ns | 0.3290 ns | 0.3657 ns | 15.016 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 28.487 ns | 0.2941 ns | 0.2751 ns | 28.549 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius | 14.783 ns | 0.1841 ns | 0.1722 ns | 14.769 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 28.019 ns | 0.4283 ns | 0.3344 ns | 27.927 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  2.634 ns | 0.0842 ns | 0.2218 ns |  2.623 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 16.534 ns | 0.4546 ns | 1.2970 ns | 16.259 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas | 15.447 ns | 0.3682 ns | 1.0385 ns | 15.294 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 32.414 ns | 0.5705 ns | 0.5336 ns | 32.225 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin | 33.773 ns | 0.3336 ns | 0.2958 ns | 33.654 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 44.886 ns | 0.2941 ns | 0.2607 ns | 44.770 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  2.969 ns | 0.0607 ns | 0.0538 ns |  2.962 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 18.105 ns | 0.2506 ns | 0.2222 ns | 18.019 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  3.154 ns | 0.0910 ns | 0.0974 ns |  3.129 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 16.911 ns | 0.3628 ns | 0.4844 ns | 16.661 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit | 34.364 ns | 0.6686 ns | 0.6254 ns | 33.988 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 46.996 ns | 0.4380 ns | 0.3882 ns | 46.806 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  5.569 ns | 0.1381 ns | 0.1418 ns |  5.536 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 19.926 ns | 0.2354 ns | 0.2202 ns | 19.813 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  2.320 ns | 0.0540 ns | 0.0505 ns |  2.303 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 14.973 ns | 0.1299 ns | 0.1085 ns | 14.953 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  2.597 ns | 0.0586 ns | 0.0548 ns |  2.579 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 16.163 ns | 0.1310 ns | 0.1226 ns | 16.119 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  3.445 ns | 0.0629 ns | 0.0588 ns |  3.420 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 17.617 ns | 0.3023 ns | 0.4035 ns | 17.390 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit | 32.314 ns | 0.2684 ns | 0.2511 ns | 32.239 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 48.372 ns | 0.6603 ns | 0.5853 ns | 48.215 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  2.916 ns | 0.0857 ns | 0.0987 ns |  2.870 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 17.851 ns | 0.2536 ns | 0.2372 ns | 17.757 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  4.442 ns | 0.0328 ns | 0.0290 ns |  4.431 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 20.943 ns | 0.4370 ns | 0.4676 ns | 20.757 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 15.989 ns | 0.1889 ns | 0.1577 ns | 15.931 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 32.107 ns | 0.2345 ns | 0.2079 ns | 32.033 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  2.565 ns | 0.0174 ns | 0.0163 ns |  2.568 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 17.156 ns | 0.1171 ns | 0.1095 ns | 17.132 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  2.679 ns | 0.0360 ns | 0.0319 ns |  2.672 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 18.438 ns | 0.1589 ns | 0.1327 ns | 18.409 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  4.060 ns | 0.0688 ns | 0.0574 ns |  4.059 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 19.147 ns | 0.1930 ns | 0.1711 ns | 19.078 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  2.587 ns | 0.0602 ns | 0.0563 ns |  2.563 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 17.730 ns | 0.3316 ns | 0.2589 ns | 17.618 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  2.324 ns | 0.0572 ns | 0.0535 ns |  2.297 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 18.727 ns | 0.1374 ns | 0.1147 ns | 18.710 ns | 0.0057 |      24 B |

### Long Benchies

|                                   Method |      Mean |     Error |    StdDev |    Median |   Gen0 | Allocated |
|----------------------------------------- |----------:|----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  4.240 ns | 0.0645 ns | 0.0572 ns |  4.232 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 14.025 ns | 0.1678 ns | 0.1570 ns | 14.012 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToFahrenheit | 30.832 ns | 0.6269 ns | 0.8789 ns | 30.304 ns | 0.0057 |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 47.137 ns | 0.6539 ns | 0.5796 ns | 47.013 ns | 0.0057 |      24 B |
|                  ConvertFromCelsiusToGas |  3.917 ns | 0.0680 ns | 0.0636 ns |  3.918 ns | 0.0057 |      24 B |
|           ConvertFromCelsiusToGasGeneric | 16.670 ns | 0.2781 ns | 0.2601 ns | 16.566 ns | 0.0057 |      24 B |
|               ConvertFromCelsiusToKelvin |  2.964 ns | 0.0727 ns | 0.0681 ns |  2.962 ns | 0.0057 |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 15.771 ns | 0.2470 ns | 0.2310 ns | 15.720 ns | 0.0057 |      24 B |
|              ConvertFromCelsiusToRankine | 15.012 ns | 0.1796 ns | 0.1592 ns | 14.954 ns | 0.0057 |      24 B |
|       ConvertFromCelsiusToRankineGeneric | 28.333 ns | 0.1313 ns | 0.1097 ns | 28.334 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToCelsius | 14.604 ns | 0.2048 ns | 0.1916 ns | 14.572 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 28.043 ns | 0.2337 ns | 0.2072 ns | 28.082 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToFahrenheit |  2.353 ns | 0.0736 ns | 0.0652 ns |  2.328 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 15.493 ns | 0.1609 ns | 0.1505 ns | 15.422 ns | 0.0057 |      24 B |
|               ConvertFromFahrenheitToGas | 14.941 ns | 0.1807 ns | 0.1602 ns | 14.900 ns | 0.0057 |      24 B |
|        ConvertFromFahrenheitToGasGeneric | 31.282 ns | 0.4153 ns | 0.3468 ns | 31.357 ns | 0.0057 |      24 B |
|            ConvertFromFahrenheitToKelvin | 34.950 ns | 0.7164 ns | 0.7666 ns | 34.796 ns | 0.0057 |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric | 44.888 ns | 0.3157 ns | 0.2799 ns | 44.868 ns | 0.0057 |      24 B |
|           ConvertFromFahrenheitToRankine |  2.941 ns | 0.0427 ns | 0.0357 ns |  2.935 ns | 0.0057 |      24 B |
|    ConvertFromFahrenheitToRankineGeneric | 18.782 ns | 0.3676 ns | 0.5153 ns | 18.688 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToCelsius |  4.559 ns | 0.0614 ns | 0.0574 ns |  4.558 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToCelsiusGeneric | 18.175 ns | 0.1231 ns | 0.1091 ns | 18.155 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToFahrenheit | 32.247 ns | 0.4048 ns | 0.3786 ns | 32.252 ns | 0.0057 |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric | 47.090 ns | 0.4657 ns | 0.4128 ns | 47.013 ns | 0.0057 |      24 B |
|                   ConvertFromKelvinToGas |  6.206 ns | 0.1500 ns | 0.1540 ns |  6.188 ns | 0.0057 |      24 B |
|            ConvertFromKelvinToGasGeneric | 18.938 ns | 0.1227 ns | 0.1148 ns | 18.918 ns | 0.0057 |      24 B |
|                ConvertFromKelvinToKelvin |  2.398 ns | 0.0531 ns | 0.0545 ns |  2.391 ns | 0.0057 |      24 B |
|         ConvertFromKelvinToKelvinGeneric | 15.485 ns | 0.2368 ns | 0.2215 ns | 15.508 ns | 0.0057 |      24 B |
|               ConvertFromKelvinToRankine |  2.652 ns | 0.0468 ns | 0.0391 ns |  2.641 ns | 0.0057 |      24 B |
|        ConvertFromKelvinToRankineGeneric | 18.067 ns | 0.2427 ns | 0.2152 ns | 18.063 ns | 0.0057 |      24 B |
|                  ConvertFromGasToCelsius |  3.449 ns | 0.0617 ns | 0.0577 ns |  3.453 ns | 0.0057 |      24 B |
|           ConvertFromGasToCelsiusGeneric | 17.830 ns | 0.3051 ns | 0.2854 ns | 17.709 ns | 0.0057 |      24 B |
|               ConvertFromGasToFahrenheit | 32.687 ns | 0.3886 ns | 0.3635 ns | 32.565 ns | 0.0057 |      24 B |
|        ConvertFromGasToFahrenheitGeneric | 49.362 ns | 0.9663 ns | 0.9923 ns | 49.012 ns | 0.0057 |      24 B |
|                      ConvertFromGasToGas |  2.944 ns | 0.0697 ns | 0.0652 ns |  2.935 ns | 0.0057 |      24 B |
|               ConvertFromGasToGasGeneric | 17.299 ns | 0.1349 ns | 0.1196 ns | 17.271 ns | 0.0057 |      24 B |
|                   ConvertFromGasToKelvin |  4.863 ns | 0.0458 ns | 0.0428 ns |  4.843 ns | 0.0057 |      24 B |
|            ConvertFromGasToKelvinGeneric | 20.255 ns | 0.2330 ns | 0.1946 ns | 20.308 ns | 0.0057 |      24 B |
|                  ConvertFromGasToRankine | 15.486 ns | 0.0790 ns | 0.0659 ns | 15.485 ns | 0.0057 |      24 B |
|           ConvertFromGasToRankineGeneric | 31.118 ns | 0.4781 ns | 0.4909 ns | 30.861 ns | 0.0057 |      24 B |
|              ConvertFromRankineToCelsius |  2.720 ns | 0.0528 ns | 0.0468 ns |  2.710 ns | 0.0057 |      24 B |
|       ConvertFromRankineToCelsiusGeneric | 18.288 ns | 0.1864 ns | 0.1556 ns | 18.250 ns | 0.0057 |      24 B |
|           ConvertFromRankineToFahrenheit |  2.381 ns | 0.0375 ns | 0.0350 ns |  2.374 ns | 0.0057 |      24 B |
|    ConvertFromRankineToFahrenheitGeneric | 18.401 ns | 0.2638 ns | 0.2468 ns | 18.375 ns | 0.0057 |      24 B |
|                  ConvertFromRankineToGas |  4.005 ns | 0.0540 ns | 0.0478 ns |  4.011 ns | 0.0057 |      24 B |
|           ConvertFromRankineToGasGeneric | 21.068 ns | 0.2293 ns | 0.2145 ns | 20.972 ns | 0.0057 |      24 B |
|               ConvertFromRankineToKelvin |  2.474 ns | 0.0781 ns | 0.0731 ns |  2.454 ns | 0.0057 |      24 B |
|        ConvertFromRankineToKelvinGeneric | 17.957 ns | 0.1442 ns | 0.1278 ns | 17.932 ns | 0.0057 |      24 B |
|              ConvertFromRankineToRankine |  2.145 ns | 0.0600 ns | 0.0501 ns |  2.152 ns | 0.0057 |      24 B |
|       ConvertFromRankineToRankineGeneric | 19.863 ns | 0.4216 ns | 0.5019 ns | 19.673 ns | 0.0057 |      24 B |

### String Benchies

|                                   Method |     Mean |   Error |  StdDev |   Median |   Gen0 | Allocated |
|----------------------------------------- |---------:|--------:|--------:|---------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius | 207.8 ns | 2.03 ns | 1.80 ns | 207.9 ns | 0.0172 |      72 B |
|       ConvertFromCelsiusToCelsiusGeneric | 219.8 ns | 2.46 ns | 2.06 ns | 219.1 ns | 0.0172 |      72 B |
|           ConvertFromCelsiusToFahrenheit | 246.1 ns | 2.39 ns | 2.00 ns | 246.3 ns | 0.0210 |      88 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 259.2 ns | 4.24 ns | 3.97 ns | 258.7 ns | 0.0210 |      88 B |
|                  ConvertFromCelsiusToGas | 143.1 ns | 1.23 ns | 1.03 ns | 142.9 ns | 0.0114 |      48 B |
|           ConvertFromCelsiusToGasGeneric | 160.6 ns | 1.78 ns | 1.58 ns | 160.0 ns | 0.0114 |      48 B |
|               ConvertFromCelsiusToKelvin | 170.2 ns | 1.31 ns | 1.10 ns | 169.9 ns | 0.0153 |      64 B |
|        ConvertFromCelsiusToKelvinGeneric | 189.3 ns | 1.87 ns | 1.75 ns | 189.7 ns | 0.0153 |      64 B |
|              ConvertFromCelsiusToRankine | 228.6 ns | 3.67 ns | 3.43 ns | 228.0 ns | 0.0191 |      80 B |
|       ConvertFromCelsiusToRankineGeneric | 246.3 ns | 2.35 ns | 2.09 ns | 246.2 ns | 0.0191 |      80 B |
|           ConvertFromFahrenheitToCelsius | 224.4 ns | 1.82 ns | 1.52 ns | 224.5 ns | 0.0191 |      80 B |
|    ConvertFromFahrenheitToCelsiusGeneric | 241.7 ns | 4.78 ns | 6.55 ns | 239.9 ns | 0.0191 |      80 B |
|        ConvertFromFahrenheitToFahrenheit | 204.7 ns | 2.04 ns | 1.70 ns | 204.7 ns | 0.0172 |      72 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 220.0 ns | 2.71 ns | 2.53 ns | 219.5 ns | 0.0172 |      72 B |
|               ConvertFromFahrenheitToGas | 149.3 ns | 2.62 ns | 2.57 ns | 149.5 ns | 0.0114 |      48 B |
|        ConvertFromFahrenheitToGasGeneric | 164.1 ns | 2.05 ns | 1.92 ns | 163.3 ns | 0.0114 |      48 B |
|            ConvertFromFahrenheitToKelvin | 227.5 ns | 2.25 ns | 1.88 ns | 226.9 ns | 0.0191 |      80 B |
|     ConvertFromFahrenheitToKelvinGeneric | 248.9 ns | 4.67 ns | 8.30 ns | 243.7 ns | 0.0191 |      80 B |
|           ConvertFromFahrenheitToRankine | 227.1 ns | 4.50 ns | 3.99 ns | 227.4 ns | 0.0191 |      80 B |
|    ConvertFromFahrenheitToRankineGeneric | 249.6 ns | 3.12 ns | 2.77 ns | 250.0 ns | 0.0191 |      80 B |
|               ConvertFromKelvinToCelsius | 252.6 ns | 4.51 ns | 5.54 ns | 252.6 ns | 0.0210 |      88 B |
|        ConvertFromKelvinToCelsiusGeneric | 265.3 ns | 3.83 ns | 3.58 ns | 264.8 ns | 0.0210 |      88 B |
|            ConvertFromKelvinToFahrenheit | 250.7 ns | 1.52 ns | 1.35 ns | 250.2 ns | 0.0210 |      88 B |
|     ConvertFromKelvinToFahrenheitGeneric | 270.5 ns | 5.15 ns | 5.93 ns | 268.7 ns | 0.0210 |      88 B |
|                   ConvertFromKelvinToGas | 146.6 ns | 2.90 ns | 3.87 ns | 145.9 ns | 0.0114 |      48 B |
|            ConvertFromKelvinToGasGeneric | 161.8 ns | 2.61 ns | 2.31 ns | 160.8 ns | 0.0114 |      48 B |
|                ConvertFromKelvinToKelvin | 133.4 ns | 1.00 ns | 0.78 ns | 133.1 ns | 0.0134 |      56 B |
|         ConvertFromKelvinToKelvinGeneric | 152.2 ns | 0.99 ns | 0.92 ns | 152.5 ns | 0.0134 |      56 B |
|               ConvertFromKelvinToRankine | 139.3 ns | 1.69 ns | 1.58 ns | 139.4 ns | 0.0134 |      56 B |
|        ConvertFromKelvinToRankineGeneric | 157.9 ns | 2.74 ns | 2.43 ns | 157.1 ns | 0.0134 |      56 B |
|                  ConvertFromGasToCelsius | 159.3 ns | 3.14 ns | 3.97 ns | 157.3 ns | 0.0134 |      56 B |
|           ConvertFromGasToCelsiusGeneric | 173.4 ns | 3.48 ns | 3.86 ns | 171.9 ns | 0.0134 |      56 B |
|               ConvertFromGasToFahrenheit | 163.9 ns | 1.01 ns | 0.95 ns | 163.5 ns | 0.0134 |      56 B |
|        ConvertFromGasToFahrenheitGeneric | 184.6 ns | 1.57 ns | 1.31 ns | 184.2 ns | 0.0134 |      56 B |
|                      ConvertFromGasToGas | 173.3 ns | 3.18 ns | 4.02 ns | 172.1 ns | 0.0153 |      64 B |
|               ConvertFromGasToGasGeneric | 190.0 ns | 2.42 ns | 2.26 ns | 189.4 ns | 0.0153 |      64 B |
|                   ConvertFromGasToKelvin | 167.7 ns | 2.39 ns | 2.12 ns | 166.8 ns | 0.0153 |      64 B |
|            ConvertFromGasToKelvinGeneric | 185.2 ns | 3.68 ns | 4.52 ns | 184.0 ns | 0.0153 |      64 B |
|                  ConvertFromGasToRankine | 226.3 ns | 3.24 ns | 3.03 ns | 224.4 ns | 0.0191 |      80 B |
|           ConvertFromGasToRankineGeneric | 244.2 ns | 3.21 ns | 2.85 ns | 244.1 ns | 0.0191 |      80 B |
|              ConvertFromRankineToCelsius | 242.9 ns | 2.79 ns | 2.18 ns | 243.1 ns | 0.0210 |      88 B |
|       ConvertFromRankineToCelsiusGeneric | 257.6 ns | 3.63 ns | 3.03 ns | 256.6 ns | 0.0210 |      88 B |
|           ConvertFromRankineToFahrenheit | 220.8 ns | 1.82 ns | 1.62 ns | 220.3 ns | 0.0172 |      72 B |
|    ConvertFromRankineToFahrenheitGeneric | 233.8 ns | 2.58 ns | 2.29 ns | 233.0 ns | 0.0172 |      72 B |
|                  ConvertFromRankineToGas | 146.2 ns | 0.92 ns | 0.82 ns | 145.9 ns | 0.0114 |      48 B |
|           ConvertFromRankineToGasGeneric | 164.7 ns | 1.33 ns | 1.25 ns | 164.0 ns | 0.0114 |      48 B |
|               ConvertFromRankineToKelvin | 234.1 ns | 4.41 ns | 4.12 ns | 234.0 ns | 0.0210 |      88 B |
|        ConvertFromRankineToKelvinGeneric | 253.1 ns | 4.96 ns | 5.90 ns | 250.3 ns | 0.0210 |      88 B |
|              ConvertFromRankineToRankine | 134.6 ns | 1.80 ns | 1.59 ns | 133.9 ns | 0.0134 |      56 B |
|       ConvertFromRankineToRankineGeneric | 154.3 ns | 2.54 ns | 2.12 ns | 153.0 ns | 0.0134 |      56 B |

## Dotnet 8.0

### Computer Information

BenchmarkDotNet v0.13.10, Windows 11 (10.0.22621.2715/22H2/2022Update/SunValley2)
Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
.NET SDK 8.0.100
  [Host]     : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2

### Double Benchies

| Method                                   | Mean      | Error     | StdDev    | Gen0   | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
| ConvertFromCelsiusToCelsius              |  2.491 ns | 0.0230 ns | 0.0192 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToCelsiusGeneric       | 19.898 ns | 0.2389 ns | 0.2118 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheit           |  3.843 ns | 0.1052 ns | 0.1125 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheitGeneric    | 22.262 ns | 0.2285 ns | 0.2138 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGas                  |  4.428 ns | 0.0158 ns | 0.0132 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGasGeneric           | 22.589 ns | 0.2648 ns | 0.2347 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvin               |  4.155 ns | 0.0651 ns | 0.0578 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvinGeneric        | 20.560 ns | 0.0919 ns | 0.0768 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankine              |  3.895 ns | 0.0228 ns | 0.0202 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankineGeneric       | 21.234 ns | 0.1517 ns | 0.1184 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsius           |  3.890 ns | 0.0535 ns | 0.0500 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsiusGeneric    | 21.559 ns | 0.1496 ns | 0.1249 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheit        |  2.412 ns | 0.0572 ns | 0.0507 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 20.001 ns | 0.1776 ns | 0.1661 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGas               |  6.167 ns | 0.1487 ns | 0.2035 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGasGeneric        | 24.202 ns | 0.1925 ns | 0.1608 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvin            |  5.661 ns | 0.0121 ns | 0.0094 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvinGeneric     | 22.797 ns | 0.1893 ns | 0.1581 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankine           |  2.318 ns | 0.0391 ns | 0.0366 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankineGeneric    | 20.523 ns | 0.1339 ns | 0.1187 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsius               |  2.282 ns | 0.0447 ns | 0.0349 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsiusGeneric        | 20.937 ns | 0.1355 ns | 0.1201 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheit            |  3.777 ns | 0.0757 ns | 0.0632 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheitGeneric     | 21.269 ns | 0.4515 ns | 0.4831 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGas                   |  5.092 ns | 0.0491 ns | 0.0436 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGasGeneric            | 24.906 ns | 0.1565 ns | 0.1307 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvin                |  2.446 ns | 0.0312 ns | 0.0276 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvinGeneric         | 21.544 ns | 0.0938 ns | 0.0783 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankine               |  2.435 ns | 0.0761 ns | 0.0636 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankineGeneric        | 21.170 ns | 0.1813 ns | 0.1607 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsius                  |  4.442 ns | 0.0384 ns | 0.0360 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsiusGeneric           | 24.834 ns | 0.4550 ns | 0.5239 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheit               |  6.480 ns | 0.1082 ns | 0.1012 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheitGeneric        | 24.990 ns | 0.2307 ns | 0.2045 ns | 0.0057 |      24 B |
| ConvertFromGasToGas                      |  3.859 ns | 0.1063 ns | 0.1383 ns | 0.0057 |      24 B |
| ConvertFromGasToGasGeneric               | 21.952 ns | 0.0559 ns | 0.0437 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvin                   |  5.750 ns | 0.0531 ns | 0.0471 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvinGeneric            | 24.653 ns | 0.1649 ns | 0.1462 ns | 0.0057 |      24 B |
| ConvertFromGasToRankine                  |  6.487 ns | 0.1534 ns | 0.1575 ns | 0.0057 |      24 B |
| ConvertFromGasToRankineGeneric           | 25.646 ns | 0.2134 ns | 0.1996 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsius              |  2.476 ns | 0.0290 ns | 0.0242 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsiusGeneric       | 23.158 ns | 0.3829 ns | 0.3582 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheit           |  2.307 ns | 0.0129 ns | 0.0108 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheitGeneric    | 22.573 ns | 0.2816 ns | 0.2634 ns | 0.0057 |      24 B |
| ConvertFromRankineToGas                  |  5.103 ns | 0.0796 ns | 0.0744 ns | 0.0057 |      24 B |
| ConvertFromRankineToGasGeneric           | 25.599 ns | 0.5273 ns | 0.6277 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvin               |  2.638 ns | 0.0259 ns | 0.0229 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvinGeneric        | 22.338 ns | 0.1310 ns | 0.1226 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankine              |  2.439 ns | 0.0765 ns | 0.0881 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankineGeneric       | 23.130 ns | 0.0862 ns | 0.0720 ns | 0.0057 |      24 B |

### Float Benchies

| Method                                   | Mean      | Error     | StdDev    | Gen0   | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
| ConvertFromCelsiusToCelsius              |  2.867 ns | 0.0773 ns | 0.0827 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToCelsiusGeneric       | 20.031 ns | 0.1019 ns | 0.0903 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheit           |  4.130 ns | 0.0094 ns | 0.0078 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheitGeneric    | 20.670 ns | 0.1856 ns | 0.1645 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGas                  |  4.571 ns | 0.1090 ns | 0.0966 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGasGeneric           | 21.534 ns | 0.1233 ns | 0.1030 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvin               |  3.611 ns | 0.0165 ns | 0.0147 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvinGeneric        | 20.120 ns | 0.1846 ns | 0.1727 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankine              |  5.199 ns | 0.1328 ns | 0.1242 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankineGeneric       | 20.975 ns | 0.2908 ns | 0.2428 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsius           |  3.817 ns | 0.0387 ns | 0.0362 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsiusGeneric    | 21.448 ns | 0.4445 ns | 0.6084 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheit        |  2.508 ns | 0.0793 ns | 0.0914 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 20.813 ns | 0.1197 ns | 0.1062 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGas               |  6.648 ns | 0.1582 ns | 0.1822 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGasGeneric        | 23.704 ns | 0.0691 ns | 0.0577 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvin            |  5.953 ns | 0.0270 ns | 0.0226 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvinGeneric     | 22.454 ns | 0.4393 ns | 0.5059 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankine           |  2.371 ns | 0.0120 ns | 0.0107 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankineGeneric    | 21.506 ns | 0.0754 ns | 0.0668 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsius               |  2.416 ns | 0.0626 ns | 0.0523 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsiusGeneric        | 21.938 ns | 0.2077 ns | 0.1943 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheit            |  4.168 ns | 0.0652 ns | 0.0578 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheitGeneric     | 21.607 ns | 0.2507 ns | 0.2094 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGas                   |  4.539 ns | 0.0559 ns | 0.0523 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGasGeneric            | 25.209 ns | 0.1216 ns | 0.0949 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvin                |  2.403 ns | 0.0308 ns | 0.0273 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvinGeneric         | 22.065 ns | 0.1950 ns | 0.1824 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankine               |  2.422 ns | 0.0522 ns | 0.0463 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankineGeneric        | 21.654 ns | 0.4455 ns | 0.4575 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsius                  |  4.630 ns | 0.0418 ns | 0.0370 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsiusGeneric           | 24.272 ns | 0.2115 ns | 0.1875 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheit               |  7.096 ns | 0.0828 ns | 0.0734 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheitGeneric        | 23.860 ns | 0.1933 ns | 0.1714 ns | 0.0057 |      24 B |
| ConvertFromGasToGas                      |  3.709 ns | 0.0162 ns | 0.0135 ns | 0.0057 |      24 B |
| ConvertFromGasToGasGeneric               | 22.652 ns | 0.1968 ns | 0.1840 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvin                   |  6.089 ns | 0.1053 ns | 0.0933 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvinGeneric            | 24.718 ns | 0.0731 ns | 0.0610 ns | 0.0057 |      24 B |
| ConvertFromGasToRankine                  |  7.670 ns | 0.0884 ns | 0.0738 ns | 0.0057 |      24 B |
| ConvertFromGasToRankineGeneric           | 25.395 ns | 0.2885 ns | 0.2557 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsius              |  3.780 ns | 0.0891 ns | 0.0833 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsiusGeneric       | 23.367 ns | 0.1885 ns | 0.1671 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheit           |  2.378 ns | 0.0299 ns | 0.0280 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheitGeneric    | 21.859 ns | 0.0683 ns | 0.0533 ns | 0.0057 |      24 B |
| ConvertFromRankineToGas                  |  6.620 ns | 0.1150 ns | 0.1412 ns | 0.0057 |      24 B |
| ConvertFromRankineToGasGeneric           | 25.783 ns | 0.1053 ns | 0.0879 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvin               |  2.405 ns | 0.0140 ns | 0.0124 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvinGeneric        | 23.015 ns | 0.0638 ns | 0.0566 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankine              |  2.304 ns | 0.0393 ns | 0.0348 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankineGeneric       | 22.061 ns | 0.1350 ns | 0.1127 ns | 0.0057 |      24 B |

### Int Benchies

| Method                                   | Mean      | Error     | StdDev    | Median    | Gen0   | Allocated |
|----------------------------------------- |----------:|----------:|----------:|----------:|-------:|----------:|
| ConvertFromCelsiusToCelsius              |  2.692 ns | 0.0816 ns | 0.1294 ns |  2.628 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToCelsiusGeneric       | 19.800 ns | 0.1854 ns | 0.1735 ns | 19.860 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheit           |  5.235 ns | 0.0871 ns | 0.0815 ns |  5.188 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheitGeneric    | 23.683 ns | 0.1962 ns | 0.1739 ns | 23.610 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGas                  |  3.245 ns | 0.0632 ns | 0.0560 ns |  3.220 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGasGeneric           | 22.017 ns | 0.1950 ns | 0.1824 ns | 21.938 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvin               |  3.011 ns | 0.0129 ns | 0.0107 ns |  3.008 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvinGeneric        | 19.461 ns | 0.1158 ns | 0.0967 ns | 19.444 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankine              |  5.567 ns | 0.1186 ns | 0.1109 ns |  5.565 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankineGeneric       | 25.523 ns | 0.2083 ns | 0.1847 ns | 25.470 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsius           |  7.394 ns | 0.0692 ns | 0.0648 ns |  7.353 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsiusGeneric    | 28.639 ns | 0.2915 ns | 0.2726 ns | 28.502 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheit        |  2.461 ns | 0.0112 ns | 0.0087 ns |  2.459 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 20.668 ns | 0.1593 ns | 0.1330 ns | 20.628 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGas               |  8.738 ns | 0.1286 ns | 0.1140 ns |  8.692 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGasGeneric        | 30.449 ns | 0.6434 ns | 0.7410 ns | 30.306 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvin            | 10.859 ns | 0.0469 ns | 0.0366 ns | 10.875 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvinGeneric     | 28.807 ns | 0.0732 ns | 0.0685 ns | 28.814 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankine           |  3.141 ns | 0.0921 ns | 0.1321 ns |  3.078 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankineGeneric    | 21.553 ns | 0.1878 ns | 0.1757 ns | 21.453 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsius               |  3.029 ns | 0.0200 ns | 0.0156 ns |  3.026 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsiusGeneric        | 20.009 ns | 0.2106 ns | 0.1644 ns | 19.937 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheit            |  6.077 ns | 0.0802 ns | 0.0751 ns |  6.047 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheitGeneric     | 25.388 ns | 0.2182 ns | 0.1935 ns | 25.315 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGas                   |  4.689 ns | 0.1086 ns | 0.0963 ns |  4.656 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGasGeneric            | 22.847 ns | 0.1209 ns | 0.1131 ns | 22.818 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvin                |  2.513 ns | 0.0374 ns | 0.0350 ns |  2.499 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvinGeneric         | 20.326 ns | 0.4232 ns | 0.5038 ns | 20.062 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankine               |  2.921 ns | 0.0342 ns | 0.0286 ns |  2.914 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankineGeneric        | 22.212 ns | 0.3675 ns | 0.3258 ns | 22.139 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsius                  |  3.074 ns | 0.0902 ns | 0.1141 ns |  3.043 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsiusGeneric           | 22.424 ns | 0.2312 ns | 0.2162 ns | 22.335 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheit               |  6.376 ns | 0.0615 ns | 0.0545 ns |  6.354 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheitGeneric        | 25.612 ns | 0.2256 ns | 0.2000 ns | 25.519 ns | 0.0057 |      24 B |
| ConvertFromGasToGas                      |  2.937 ns | 0.0309 ns | 0.0289 ns |  2.930 ns | 0.0057 |      24 B |
| ConvertFromGasToGasGeneric               | 21.801 ns | 0.0729 ns | 0.0609 ns | 21.801 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvin                   |  4.061 ns | 0.0451 ns | 0.0376 ns |  4.054 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvinGeneric            | 21.434 ns | 0.1528 ns | 0.1193 ns | 21.448 ns | 0.0057 |      24 B |
| ConvertFromGasToRankine                  |  5.590 ns | 0.1024 ns | 0.1179 ns |  5.544 ns | 0.0057 |      24 B |
| ConvertFromGasToRankineGeneric           | 28.272 ns | 0.1741 ns | 0.1544 ns | 28.205 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsius              |  2.931 ns | 0.0376 ns | 0.0352 ns |  2.924 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsiusGeneric       | 23.346 ns | 0.4821 ns | 0.5551 ns | 23.064 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheit           |  2.539 ns | 0.0472 ns | 0.0441 ns |  2.531 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheitGeneric    | 20.364 ns | 0.0618 ns | 0.0516 ns | 20.369 ns | 0.0057 |      24 B |
| ConvertFromRankineToGas                  |  4.406 ns | 0.0876 ns | 0.0732 ns |  4.388 ns | 0.0057 |      24 B |
| ConvertFromRankineToGasGeneric           | 24.550 ns | 0.2073 ns | 0.1838 ns | 24.534 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvin               |  2.901 ns | 0.0097 ns | 0.0086 ns |  2.901 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvinGeneric        | 23.624 ns | 0.4931 ns | 0.4613 ns | 23.593 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankine              |  2.541 ns | 0.0575 ns | 0.0510 ns |  2.533 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankineGeneric       | 22.097 ns | 0.1771 ns | 0.1656 ns | 22.013 ns | 0.0057 |      24 B |

### Long Benchies

| Method                                   | Mean      | Error     | StdDev    | Median    | Gen0   | Allocated |
|----------------------------------------- |----------:|----------:|----------:|----------:|-------:|----------:|
| ConvertFromCelsiusToCelsius              |  2.620 ns | 0.0822 ns | 0.1417 ns |  2.541 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToCelsiusGeneric       | 19.012 ns | 0.3100 ns | 0.2748 ns | 18.941 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheit           |  5.287 ns | 0.0662 ns | 0.0553 ns |  5.271 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToFahrenheitGeneric    | 23.203 ns | 0.0331 ns | 0.0259 ns | 23.198 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGas                  |  3.342 ns | 0.0201 ns | 0.0168 ns |  3.337 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToGasGeneric           | 21.228 ns | 0.4494 ns | 0.5350 ns | 21.039 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvin               |  3.033 ns | 0.0298 ns | 0.0249 ns |  3.034 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToKelvinGeneric        | 19.989 ns | 0.1217 ns | 0.1079 ns | 19.950 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankine              |  5.769 ns | 0.1432 ns | 0.1759 ns |  5.692 ns | 0.0057 |      24 B |
| ConvertFromCelsiusToRankineGeneric       | 25.678 ns | 0.2188 ns | 0.2047 ns | 25.699 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsius           | 12.207 ns | 0.0548 ns | 0.0428 ns | 12.195 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToCelsiusGeneric    | 28.249 ns | 0.1140 ns | 0.0890 ns | 28.243 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheit        |  2.507 ns | 0.0787 ns | 0.1178 ns |  2.451 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 20.366 ns | 0.4263 ns | 0.5392 ns | 20.143 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGas               |  9.509 ns | 0.0589 ns | 0.0492 ns |  9.491 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToGasGeneric        | 29.861 ns | 0.1826 ns | 0.1524 ns | 29.856 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvin            | 11.034 ns | 0.1424 ns | 0.1749 ns | 10.974 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToKelvinGeneric     | 28.791 ns | 0.0543 ns | 0.0453 ns | 28.803 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankine           |  3.061 ns | 0.0107 ns | 0.0089 ns |  3.062 ns | 0.0057 |      24 B |
| ConvertFromFahrenheitToRankineGeneric    | 21.820 ns | 0.4079 ns | 0.3406 ns | 21.763 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsius               |  3.050 ns | 0.0132 ns | 0.0111 ns |  3.053 ns | 0.0057 |      24 B |
| ConvertFromKelvinToCelsiusGeneric        | 20.667 ns | 0.1056 ns | 0.0988 ns | 20.694 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheit            |  6.163 ns | 0.1427 ns | 0.1401 ns |  6.111 ns | 0.0057 |      24 B |
| ConvertFromKelvinToFahrenheitGeneric     | 25.671 ns | 0.2120 ns | 0.1879 ns | 25.602 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGas                   |  4.874 ns | 0.0802 ns | 0.0751 ns |  4.874 ns | 0.0057 |      24 B |
| ConvertFromKelvinToGasGeneric            | 22.712 ns | 0.3088 ns | 0.2579 ns | 22.589 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvin                |  2.400 ns | 0.0256 ns | 0.0227 ns |  2.394 ns | 0.0057 |      24 B |
| ConvertFromKelvinToKelvinGeneric         | 20.460 ns | 0.1893 ns | 0.1678 ns | 20.368 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankine               |  2.891 ns | 0.0221 ns | 0.0196 ns |  2.886 ns | 0.0057 |      24 B |
| ConvertFromKelvinToRankineGeneric        | 21.671 ns | 0.0765 ns | 0.0597 ns | 21.673 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsius                  |  3.174 ns | 0.0614 ns | 0.0544 ns |  3.146 ns | 0.0057 |      24 B |
| ConvertFromGasToCelsiusGeneric           | 23.068 ns | 0.0713 ns | 0.0557 ns | 23.085 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheit               |  7.007 ns | 0.1092 ns | 0.0911 ns |  6.965 ns | 0.0057 |      24 B |
| ConvertFromGasToFahrenheitGeneric        | 25.398 ns | 0.2223 ns | 0.2080 ns | 25.371 ns | 0.0057 |      24 B |
| ConvertFromGasToGas                      |  3.031 ns | 0.0186 ns | 0.0155 ns |  3.029 ns | 0.0057 |      24 B |
| ConvertFromGasToGasGeneric               | 21.629 ns | 0.3500 ns | 0.2922 ns | 21.539 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvin                   |  4.691 ns | 0.0725 ns | 0.0643 ns |  4.682 ns | 0.0057 |      24 B |
| ConvertFromGasToKelvinGeneric            | 21.165 ns | 0.0422 ns | 0.0329 ns | 21.165 ns | 0.0057 |      24 B |
| ConvertFromGasToRankine                  |  5.528 ns | 0.0532 ns | 0.0471 ns |  5.504 ns | 0.0057 |      24 B |
| ConvertFromGasToRankineGeneric           | 27.755 ns | 0.1928 ns | 0.1709 ns | 27.734 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsius              |  2.924 ns | 0.0710 ns | 0.0898 ns |  2.885 ns | 0.0057 |      24 B |
| ConvertFromRankineToCelsiusGeneric       | 22.165 ns | 0.1415 ns | 0.1255 ns | 22.094 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheit           |  2.457 ns | 0.0398 ns | 0.0353 ns |  2.439 ns | 0.0057 |      24 B |
| ConvertFromRankineToFahrenheitGeneric    | 21.659 ns | 0.1659 ns | 0.1385 ns | 21.600 ns | 0.0057 |      24 B |
| ConvertFromRankineToGas                  |  3.823 ns | 0.0377 ns | 0.0353 ns |  3.808 ns | 0.0057 |      24 B |
| ConvertFromRankineToGasGeneric           | 23.328 ns | 0.1932 ns | 0.1713 ns | 23.267 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvin               |  2.961 ns | 0.0891 ns | 0.1190 ns |  2.954 ns | 0.0057 |      24 B |
| ConvertFromRankineToKelvinGeneric        | 21.250 ns | 0.1207 ns | 0.1070 ns | 21.224 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankine              |  2.412 ns | 0.0303 ns | 0.0268 ns |  2.402 ns | 0.0057 |      24 B |
| ConvertFromRankineToRankineGeneric       | 22.643 ns | 0.4781 ns | 0.5116 ns | 22.426 ns | 0.0057 |      24 B |

### String Benchies

| Method                                   | Mean     | Error   | StdDev  | Gen0   | Allocated |
|----------------------------------------- |---------:|--------:|--------:|-------:|----------:|
| ConvertFromCelsiusToCelsius              | 211.3 ns | 3.70 ns | 3.46 ns | 0.0172 |      72 B |
| ConvertFromCelsiusToCelsiusGeneric       | 219.9 ns | 1.39 ns | 1.16 ns | 0.0172 |      72 B |
| ConvertFromCelsiusToFahrenheit           | 230.7 ns | 2.78 ns | 2.73 ns | 0.0210 |      88 B |
| ConvertFromCelsiusToFahrenheitGeneric    | 262.2 ns | 3.51 ns | 3.12 ns | 0.0210 |      88 B |
| ConvertFromCelsiusToGas                  | 146.7 ns | 2.35 ns | 2.20 ns | 0.0114 |      48 B |
| ConvertFromCelsiusToGasGeneric           | 169.3 ns | 0.82 ns | 0.68 ns | 0.0114 |      48 B |
| ConvertFromCelsiusToKelvin               | 165.6 ns | 0.79 ns | 0.73 ns | 0.0153 |      64 B |
| ConvertFromCelsiusToKelvinGeneric        | 190.0 ns | 1.13 ns | 0.95 ns | 0.0153 |      64 B |
| ConvertFromCelsiusToRankine              | 220.7 ns | 1.37 ns | 1.28 ns | 0.0191 |      80 B |
| ConvertFromCelsiusToRankineGeneric       | 249.1 ns | 4.44 ns | 5.78 ns | 0.0191 |      80 B |
| ConvertFromFahrenheitToCelsius           | 219.6 ns | 2.75 ns | 2.58 ns | 0.0191 |      80 B |
| ConvertFromFahrenheitToCelsiusGeneric    | 241.1 ns | 2.06 ns | 1.92 ns | 0.0191 |      80 B |
| ConvertFromFahrenheitToFahrenheit        | 201.7 ns | 2.99 ns | 2.79 ns | 0.0172 |      72 B |
| ConvertFromFahrenheitToFahrenheitGeneric | 216.3 ns | 1.79 ns | 1.50 ns | 0.0172 |      72 B |
| ConvertFromFahrenheitToGas               | 151.4 ns | 1.33 ns | 1.18 ns | 0.0114 |      48 B |
| ConvertFromFahrenheitToGasGeneric        | 178.8 ns | 3.40 ns | 3.18 ns | 0.0114 |      48 B |
| ConvertFromFahrenheitToKelvin            | 218.5 ns | 0.73 ns | 0.65 ns | 0.0191 |      80 B |
| ConvertFromFahrenheitToKelvinGeneric     | 250.6 ns | 2.31 ns | 2.16 ns | 0.0191 |      80 B |
| ConvertFromFahrenheitToRankine           | 212.2 ns | 4.27 ns | 4.57 ns | 0.0191 |      80 B |
| ConvertFromFahrenheitToRankineGeneric    | 237.0 ns | 1.95 ns | 1.82 ns | 0.0191 |      80 B |
| ConvertFromKelvinToCelsius               | 240.8 ns | 1.85 ns | 1.64 ns | 0.0210 |      88 B |
| ConvertFromKelvinToCelsiusGeneric        | 256.4 ns | 0.85 ns | 0.66 ns | 0.0210 |      88 B |
| ConvertFromKelvinToFahrenheit            | 248.0 ns | 3.20 ns | 2.67 ns | 0.0210 |      88 B |
| ConvertFromKelvinToFahrenheitGeneric     | 262.0 ns | 1.96 ns | 1.74 ns | 0.0210 |      88 B |
| ConvertFromKelvinToGas                   | 147.0 ns | 0.69 ns | 0.61 ns | 0.0114 |      48 B |
| ConvertFromKelvinToGasGeneric            | 174.0 ns | 1.81 ns | 1.69 ns | 0.0114 |      48 B |
| ConvertFromKelvinToKelvin                | 133.3 ns | 2.70 ns | 3.00 ns | 0.0134 |      56 B |
| ConvertFromKelvinToKelvinGeneric         | 162.3 ns | 1.39 ns | 1.30 ns | 0.0134 |      56 B |
| ConvertFromKelvinToRankine               | 140.1 ns | 1.82 ns | 1.61 ns | 0.0134 |      56 B |
| ConvertFromKelvinToRankineGeneric        | 169.0 ns | 3.41 ns | 3.19 ns | 0.0134 |      56 B |
| ConvertFromGasToCelsius                  | 149.6 ns | 0.29 ns | 0.23 ns | 0.0134 |      56 B |
| ConvertFromGasToCelsiusGeneric           | 173.4 ns | 0.38 ns | 0.30 ns | 0.0134 |      56 B |
| ConvertFromGasToFahrenheit               | 160.1 ns | 1.56 ns | 1.39 ns | 0.0134 |      56 B |
| ConvertFromGasToFahrenheitGeneric        | 186.0 ns | 0.86 ns | 0.72 ns | 0.0134 |      56 B |
| ConvertFromGasToGas                      | 170.1 ns | 0.48 ns | 0.43 ns | 0.0153 |      64 B |
| ConvertFromGasToGasGeneric               | 197.7 ns | 1.42 ns | 1.33 ns | 0.0153 |      64 B |
| ConvertFromGasToKelvin                   | 159.2 ns | 0.70 ns | 0.62 ns | 0.0153 |      64 B |
| ConvertFromGasToKelvinGeneric            | 188.5 ns | 0.32 ns | 0.25 ns | 0.0153 |      64 B |
| ConvertFromGasToRankine                  | 210.3 ns | 1.03 ns | 0.96 ns | 0.0191 |      80 B |
| ConvertFromGasToRankineGeneric           | 242.7 ns | 4.85 ns | 4.99 ns | 0.0191 |      80 B |
| ConvertFromRankineToCelsius              | 237.1 ns | 1.43 ns | 1.27 ns | 0.0210 |      88 B |
| ConvertFromRankineToCelsiusGeneric       | 255.7 ns | 3.86 ns | 3.61 ns | 0.0210 |      88 B |
| ConvertFromRankineToFahrenheit           | 205.2 ns | 0.78 ns | 0.69 ns | 0.0172 |      72 B |
| ConvertFromRankineToFahrenheitGeneric    | 236.0 ns | 1.09 ns | 0.97 ns | 0.0172 |      72 B |
| ConvertFromRankineToGas                  | 151.6 ns | 0.99 ns | 0.93 ns | 0.0114 |      48 B |
| ConvertFromRankineToGasGeneric           | 176.5 ns | 2.12 ns | 1.98 ns | 0.0114 |      48 B |
| ConvertFromRankineToKelvin               | 221.4 ns | 1.29 ns | 1.20 ns | 0.0210 |      88 B |
| ConvertFromRankineToKelvinGeneric        | 241.9 ns | 1.38 ns | 1.22 ns | 0.0210 |      88 B |
| ConvertFromRankineToRankine              | 136.9 ns | 1.39 ns | 1.30 ns | 0.0134 |      56 B |
| ConvertFromRankineToRankineGeneric       | 158.7 ns | 0.35 ns | 0.27 ns | 0.0134 |      56 B |
