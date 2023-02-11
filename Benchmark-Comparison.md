## Computer Information

* OS = Windows 11
* Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores

## Double Benchmark

|                                          |     .NET Core 3.1     |       
|                                   Method |      Mean | Allocated |
|----------------------------------------- |----------:|----------:|----------:|-------:|----------:|
|              ConvertFromCelsiusToCelsius |  5.856 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric | 23.646 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |  5.754 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric | 26.248 ns |      24 B |
|                  ConvertFromCelsiusToGas |  7.360 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric | 27.907 ns |      24 B |
|               ConvertFromCelsiusToKelvin |  5.421 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric | 26.576 ns |      24 B |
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