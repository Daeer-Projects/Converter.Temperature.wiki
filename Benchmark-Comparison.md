## Computer Information

* OS = Windows 11
* Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores

## Double Benchmark

|                                   Method |.NET Core 3.1|      Mean | Allocated |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |  5.534 ns |      24 B |             |  5.860 ns |      24 B |             |  4.621 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             | 28.065 ns |      24 B |             | 24.589 ns |      24 B |             | 15.618 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             |  5.290 ns |      24 B |             |  6.420 ns |      24 B |             |  4.571 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             | 31.051 ns |      24 B |             | 26.805 ns |      24 B |             | 24.492 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |  7.104 ns |      24 B |             |  7.466 ns |      24 B |             |  5.522 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             | 40.606 ns |      24 B |             | 29.525 ns |      24 B |             | 18.940 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |  5.582 ns |      24 B |             |  6.318 ns |      24 B |             |  3.757 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             | 35.009 ns |      24 B |             | 27.462 ns |      24 B |             | 17.551 ns |      24 B |
|              ConvertFromCelsiusToRankine |             |  5.882 ns |      24 B |             |  6.842 ns |      24 B |             |  4.034 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             | 40.294 ns |      24 B |             | 31.644 ns |      24 B |             | 19.043 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             |  6.767 ns |      24 B |             |  6.909 ns |      24 B |             |  3.973 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             | 35.249 ns |      24 B |             | 29.434 ns |      24 B |             | 17.012 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |  4.268 ns |      24 B |             |  4.472 ns |      24 B |             |  2.207 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             | 33.540 ns |      24 B |             | 26.509 ns |      24 B |             | 16.132 ns |      24 B |
|               ConvertFromFahrenheitToGas |             |  9.020 ns |      24 B |             |  9.647 ns |      24 B |             |  6.870 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             | 44.297 ns |      24 B |             | 33.574 ns |      24 B |             | 20.979 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             |  7.890 ns |      24 B |             |  9.198 ns |      24 B |             |  5.375 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             | 38.415 ns |      24 B |             | 31.364 ns |      24 B |             | 20.603 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |  4.277 ns |      24 B |             |  4.681 ns |      24 B |             |  2.347 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             | 39.551 ns |      24 B |             | 31.046 ns |      24 B |             | 17.498 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |  4.303 ns |      24 B |             |  4.692 ns |      24 B |             |  2.359 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             | 31.999 ns |      24 B |             | 26.396 ns |      24 B |             | 16.565 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             |  6.231 ns |      24 B |             |  6.385 ns |      24 B |             |  4.268 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             | 38.498 ns |      24 B |             | 29.251 ns |      24 B |             | 18.512 ns |      24 B |
|                   ConvertFromKelvinToGas |             |  7.610 ns |      24 B |             |  8.228 ns |      24 B |             |  6.809 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             | 46.135 ns |      24 B |             | 31.039 ns |      24 B |             | 21.855 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |  4.198 ns |      24 B |             |  4.544 ns |      24 B |             |  2.262 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             | 36.809 ns |      24 B |             | 26.699 ns |      24 B |             | 17.841 ns |      24 B |
|               ConvertFromKelvinToRankine |             |  5.012 ns |      24 B |             |  5.055 ns |      24 B |             |  2.289 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             | 44.383 ns |      24 B |             | 30.883 ns |      24 B |             | 17.983 ns |      24 B |
|                  ConvertFromGasToCelsius |             |  7.054 ns |      24 B |             |  7.884 ns |      24 B |             |  5.915 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             | 43.552 ns |      24 B |             | 30.417 ns |      24 B |             | 19.434 ns |      24 B |
|               ConvertFromGasToFahrenheit |             | 10.061 ns |      24 B |             |  9.995 ns |      24 B |             |  7.984 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             | 49.730 ns |      24 B |             | 35.562 ns |      24 B |             | 22.375 ns |      24 B |
|                      ConvertFromGasToGas |             |  5.758 ns |      24 B |             |  6.809 ns |      24 B |             |  3.741 ns |      24 B |
|               ConvertFromGasToGasGeneric |             | 49.564 ns |      24 B |             | 30.301 ns |      24 B |             | 19.088 ns |      24 B |
|                   ConvertFromGasToKelvin |             |  7.976 ns |      24 B |             |  8.457 ns |      24 B |             |  5.797 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             | 47.418 ns |      24 B |             | 33.936 ns |      24 B |             | 21.333 ns |      24 B |
|                  ConvertFromGasToRankine |             |  9.991 ns |      24 B |             | 10.582 ns |      24 B |             |  7.434 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             | 55.962 ns |      24 B |             | 38.986 ns |      24 B |             | 24.098 ns |      24 B |
|              ConvertFromRankineToCelsius |             |  5.149 ns |      24 B |             |  5.274 ns |      24 B |             |  2.381 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             | 41.236 ns |      24 B |             | 31.225 ns |      24 B |             | 19.002 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |  4.417 ns |      24 B |             |  4.568 ns |      24 B |             |  2.394 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             | 41.439 ns |      24 B |             | 33.377 ns |      24 B |             | 18.665 ns |      24 B |
|                  ConvertFromRankineToGas |             |  7.485 ns |      24 B |             |  7.759 ns |      24 B |             |  5.451 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             | 55.278 ns |      24 B |             | 34.572 ns |      24 B |             | 23.520 ns |      24 B |
|               ConvertFromRankineToKelvin |             |  5.028 ns |      24 B |             |  5.118 ns |      24 B |             |  2.275 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             | 45.818 ns |      24 B |             | 33.210 ns |      24 B |             | 19.663 ns |      24 B |
|              ConvertFromRankineToRankine |             |  4.421 ns |      24 B |             |  4.500 ns |      24 B |             |  2.228 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             | 50.602 ns |      24 B |             | 37.161 ns |      24 B |             | 19.998 ns |      24 B |

## Float Benchmark

|                                   Method |.NET Core 3.1|      Mean | Allocated |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |           |           |             |  5.759 ns |      24 B |             |  4.476 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             |           |           |             | 23.958 ns |      24 B |             | 15.358 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             |           |           |             |  6.363 ns |      24 B |             |  3.716 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             |           |           |             | 27.184 ns |      24 B |             | 16.957 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |           |           |             |  7.372 ns |      24 B |             |  5.557 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             |           |           |             | 29.201 ns |      24 B |             | 18.720 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |           |           |             |  6.311 ns |      24 B |             |  3.695 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             |           |           |             | 27.069 ns |      24 B |             | 16.160 ns |      24 B |
|              ConvertFromCelsiusToRankine |             |           |           |             |  6.865 ns |      24 B |             |  4.055 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             |           |           |             | 31.467 ns |      24 B |             | 18.614 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             |           |           |             |  6.903 ns |      24 B |             |  3.825 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             |           |           |             | 28.365 ns |      24 B |             | 17.781 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |           |           |             |  4.560 ns |      24 B |             |  2.184 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             |           |           |             | 26.261 ns |      24 B |             | 15.904 ns |      24 B |
|               ConvertFromFahrenheitToGas |             |           |           |             |  9.633 ns |      24 B |             |  6.353 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             |           |           |             | 32.809 ns |      24 B |             | 21.001 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             |           |           |             |  8.841 ns |      24 B |             |  5.536 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             |           |           |             | 31.810 ns |      24 B |             | 20.320 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |           |           |             |  4.707 ns |      24 B |             |  2.300 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             |           |           |             | 31.086 ns |      24 B |             | 16.653 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |           |           |             |  4.726 ns |      24 B |             |  2.299 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             |           |           |             | 26.555 ns |      24 B |             | 16.652 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             |           |           |             |  6.497 ns |      24 B |             |  4.213 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             |           |           |             | 29.288 ns |      24 B |             | 19.881 ns |      24 B |
|                   ConvertFromKelvinToGas |             |           |           |             |  8.963 ns |      24 B |             |  7.421 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             |           |           |             | 31.907 ns |      24 B |             | 21.292 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |           |           |             |  4.487 ns |      24 B |             |  2.332 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             |           |           |             | 26.801 ns |      24 B |             | 16.952 ns |      24 B |
|               ConvertFromKelvinToRankine |             |           |           |             |  5.029 ns |      24 B |             |  2.235 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             |           |           |             | 31.933 ns |      24 B |             | 17.074 ns |      24 B |
|                  ConvertFromGasToCelsius |             |           |           |             |  7.810 ns |      24 B |             |  5.777 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             |           |           |             | 30.974 ns |      24 B |             | 20.690 ns |      24 B |
|               ConvertFromGasToFahrenheit |             |           |           |             |  9.658 ns |      24 B |             |  7.320 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             |           |           |             | 35.889 ns |      24 B |             | 23.157 ns |      24 B |
|                      ConvertFromGasToGas |             |           |           |             |  6.224 ns |      24 B |             |  3.640 ns |      24 B |
|               ConvertFromGasToGasGeneric |             |           |           |             | 30.431 ns |      24 B |             | 18.591 ns |      24 B |
|                   ConvertFromGasToKelvin |             |           |           |             |  8.837 ns |      24 B |             |  6.190 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             |           |           |             | 33.251 ns |      24 B |             | 22.062 ns |      24 B |
|                  ConvertFromGasToRankine |             |           |           |             | 11.121 ns |      24 B |             |  8.089 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             |           |           |             | 38.584 ns |      24 B |             | 23.556 ns |      24 B |
|              ConvertFromRankineToCelsius |             |           |           |             |  6.871 ns |      24 B |             |  3.974 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             |           |           |             | 32.838 ns |      24 B |             | 20.747 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |           |           |             |  4.715 ns |      24 B |             |  2.324 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             |           |           |             | 31.748 ns |      24 B |             | 18.912 ns |      24 B |
|                  ConvertFromRankineToGas |             |           |           |             |  9.614 ns |      24 B |             |  6.303 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             |           |           |             | 38.112 ns |      24 B |             | 23.596 ns |      24 B |
|               ConvertFromRankineToKelvin |             |           |           |             |  5.011 ns |      24 B |             |  2.300 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             |           |           |             | 32.004 ns |      24 B |             | 18.229 ns |      24 B |
|              ConvertFromRankineToRankine |             |           |           |             |  4.499 ns |      24 B |             |  2.190 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             |           |           |             | 35.197 ns |      24 B |             | 20.440 ns |      24 B |

## Int Benchmark

|                                   Method |.NET Core 3.1|      Mean | Allocated |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |           |           |             |  6.076 ns |      24 B |             |  3.837 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             |           |           |             | 24.597 ns |      24 B |             | 14.055 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             |           |           |             | 36.589 ns |      24 B |             | 30.677 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             |           |           |             | 60.540 ns |      24 B |             | 50.682 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |           |           |             |  6.253 ns |      24 B |             |  4.438 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             |           |           |             | 27.416 ns |      24 B |             | 16.336 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |           |           |             |  5.563 ns |      24 B |             |  3.042 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             |           |           |             | 27.202 ns |      24 B |             | 15.294 ns |      24 B |
|              ConvertFromCelsiusToRankine |             |           |           |             | 18.390 ns |      24 B |             | 15.030 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             |           |           |             | 47.853 ns |      24 B |             | 28.487 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             |           |           |             | 18.093 ns |      24 B |             | 14.783 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             |           |           |             | 41.912 ns |      24 B |             | 28.019 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |           |           |             |  4.802 ns |      24 B |             |  2.634 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             |           |           |             | 27.984 ns |      24 B |             | 16.534 ns |      24 B |
|               ConvertFromFahrenheitToGas |             |           |           |             | 17.665 ns |      24 B |             | 15.447 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             |           |           |             | 42.815 ns |      24 B |             | 32.414 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             |           |           |             | 37.930 ns |      24 B |             | 33.773 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             |           |           |             | 59.920 ns |      24 B |             | 44.886 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |           |           |             |  5.528 ns |      24 B |             |  2.969 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             |           |           |             | 32.592 ns |      24 B |             | 18.105 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |           |           |             |  5.719 ns |      24 B |             |  3.154 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             |           |           |             | 28.366 ns |      24 B |             | 16.911 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             |           |           |             | 38.906 ns |      24 B |             | 34.364 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             |           |           |             | 62.412 ns |      24 B |             | 46.996 ns |      24 B |
|                   ConvertFromKelvinToGas |             |           |           |             |  9.257 ns |      24 B |             |  5.569 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             |           |           |             | 31.331 ns |      24 B |             | 19.926 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |           |           |             |  4.757 ns |      24 B |             |  2.320 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             |           |           |             | 27.226 ns |      24 B |             | 14.973 ns |      24 B |
|               ConvertFromKelvinToRankine |             |           |           |             |  5.370 ns |      24 B |             |  2.597 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             |           |           |             | 31.709 ns |      24 B |             | 16.163 ns |      24 B |
|                  ConvertFromGasToCelsius |             |           |           |             |  5.833 ns |      24 B |             |  3.445 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             |           |           |             | 28.288 ns |      24 B |             | 17.617 ns |      24 B |
|               ConvertFromGasToFahrenheit |             |           |           |             | 39.410 ns |      24 B |             | 32.314 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             |           |           |             | 63.148 ns |      24 B |             | 48.372 ns |      24 B |
|                      ConvertFromGasToGas |             |           |           |             |  5.162 ns |      24 B |             |  2.916 ns |      24 B |
|               ConvertFromGasToGasGeneric |             |           |           |             | 28.865 ns |      24 B |             | 17.851 ns |      24 B |
|                   ConvertFromGasToKelvin |             |           |           |             |  8.040 ns |      24 B |             |  4.442 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             |           |           |             | 32.562 ns |      24 B |             | 20.943 ns |      24 B |
|                  ConvertFromGasToRankine |             |           |           |             | 19.441 ns |      24 B |             | 15.989 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             |           |           |             | 49.498 ns |      24 B |             | 32.107 ns |      24 B |
|              ConvertFromRankineToCelsius |             |           |           |             |  5.042 ns |      24 B |             |  2.565 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             |           |           |             | 32.367 ns |      24 B |             | 17.156 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |           |           |             |  4.758 ns |      24 B |             |  2.679 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             |           |           |             | 33.271 ns |      24 B |             | 18.438 ns |      24 B |
|                  ConvertFromRankineToGas |             |           |           |             |  6.403 ns |      24 B |             |  4.060 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             |           |           |             | 34.661 ns |      24 B |             | 19.147 ns |      24 B |
|               ConvertFromRankineToKelvin |             |           |           |             |  5.094 ns |      24 B |             |  2.587 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             |           |           |             | 33.000 ns |      24 B |             | 17.730 ns |      24 B |
|              ConvertFromRankineToRankine |             |           |           |             |  4.802 ns |      24 B |             |  2.324 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             |           |           |             | 36.090 ns |      24 B |             | 18.727 ns |      24 B |

## Long Benchmark

|                                   Method |.NET Core 3.1|      Mean | Allocated |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |           |           |             |  5.728 ns |      24 B |             |  4.240 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             |           |           |             | 22.355 ns |      24 B |             | 14.025 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             |           |           |             | 15.623 ns |      24 B |             | 30.832 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             |           |           |             | 38.010 ns |      24 B |             | 47.137 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |           |           |             |  5.977 ns |      24 B |             |  3.917 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             |           |           |             | 25.236 ns |      24 B |             | 16.670 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |           |           |             |  4.927 ns |      24 B |             |  2.964 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             |           |           |             | 24.385 ns |      24 B |             | 15.771 ns |      24 B |
|              ConvertFromCelsiusToRankine |             |           |           |             | 17.274 ns |      24 B |             | 15.012 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             |           |           |             | 44.060 ns |      24 B |             | 28.333 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             |           |           |             | 17.295 ns |      24 B |             | 14.604 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             |           |           |             | 39.057 ns |      24 B |             | 28.043 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |           |           |             |  4.490 ns |      24 B |             |  2.353 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             |           |           |             | 25.836 ns |      24 B |             | 15.493 ns |      24 B |
|               ConvertFromFahrenheitToGas |             |           |           |             | 17.315 ns |      24 B |             | 14.941 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             |           |           |             | 40.204 ns |      24 B |             | 31.282 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             |           |           |             | 17.195 ns |      24 B |             | 34.950 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             |           |           |             | 39.988 ns |      24 B |             | 44.888 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |           |           |             |  4.509 ns |      24 B |             |  2.941 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             |           |           |             | 30.417 ns |      24 B |             | 18.782 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |           |           |             |  4.935 ns |      24 B |             |  4.559 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             |           |           |             | 26.755 ns |      24 B |             | 18.175 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             |           |           |             | 17.366 ns |      24 B |             | 32.247 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             |           |           |             | 40.904 ns |      24 B |             | 47.090 ns |      24 B |
|                   ConvertFromKelvinToGas |             |           |           |             |  8.258 ns |      24 B |             |  6.206 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             |           |           |             | 30.492 ns |      24 B |             | 18.938 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |           |           |             |  4.452 ns |      24 B |             |  2.398 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             |           |           |             | 25.374 ns |      24 B |             | 15.485 ns |      24 B |
|               ConvertFromKelvinToRankine |             |           |           |             |  4.740 ns |      24 B |             |  2.652 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             |           |           |             | 31.030 ns |      24 B |             | 18.067 ns |      24 B |
|                  ConvertFromGasToCelsius |             |           |           |             |  5.541 ns |      24 B |             |  3.449 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             |           |           |             | 27.551 ns |      24 B |             | 17.830 ns |      24 B |
|               ConvertFromGasToFahrenheit |             |           |           |             | 17.646 ns |      24 B |             | 32.687 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             |           |           |             | 40.944 ns |      24 B |             | 49.362 ns |      24 B |
|                      ConvertFromGasToGas |             |           |           |             |  5.004 ns |      24 B |             |  2.944 ns |      24 B |
|               ConvertFromGasToGasGeneric |             |           |           |             | 26.412 ns |      24 B |             | 17.299 ns |      24 B |
|                   ConvertFromGasToKelvin |             |           |           |             |  7.338 ns |      24 B |             |  4.863 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             |           |           |             | 29.575 ns |      24 B |             | 20.255 ns |      24 B |
|                  ConvertFromGasToRankine |             |           |           |             | 17.605 ns |      24 B |             | 15.486 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             |           |           |             | 45.892 ns |      24 B |             | 31.118 ns |      24 B |
|              ConvertFromRankineToCelsius |             |           |           |             |  4.750 ns |      24 B |             |  2.720 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             |           |           |             | 29.799 ns |      24 B |             | 18.288 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |           |           |             |  4.487 ns |      24 B |             |  2.381 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             |           |           |             | 29.871 ns |      24 B |             | 18.401 ns |      24 B |
|                  ConvertFromRankineToGas |             |           |           |             |  5.896 ns |      24 B |             |  4.005 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             |           |           |             | 33.229 ns |      24 B |             | 21.068 ns |      24 B |
|               ConvertFromRankineToKelvin |             |           |           |             |  4.747 ns |      24 B |             |  2.474 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             |           |           |             | 31.479 ns |      24 B |             | 17.957 ns |      24 B |
|              ConvertFromRankineToRankine |             |           |           |             |  4.804 ns |      24 B |             |  2.145 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             |           |           |             | 33.163 ns |      24 B |             | 19.863 ns |      24 B |

## String Benchmark

|                                   Method |.NET Core 3.1|      Mean | Allocated |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |           |           |             |  231.1 ns |     136 B |             |  207.8 ns |      72 B |
|       ConvertFromCelsiusToCelsiusGeneric |             |           |           |             |  250.2 ns |     136 B |             |  219.8 ns |      72 B |
|           ConvertFromCelsiusToFahrenheit |             |           |           |             |  269.1 ns |     152 B |             |  246.1 ns |      88 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             |           |           |             |  290.8 ns |     152 B |             |  259.2 ns |      88 B |
|                  ConvertFromCelsiusToGas |             |           |           |             |  165.0 ns |     112 B |             |  143.1 ns |      48 B |
|           ConvertFromCelsiusToGasGeneric |             |           |           |             |  189.6 ns |     112 B |             |  160.6 ns |      48 B |
|               ConvertFromCelsiusToKelvin |             |           |           |             |  193.6 ns |     128 B |             |  170.2 ns |      64 B |
|        ConvertFromCelsiusToKelvinGeneric |             |           |           |             |  214.8 ns |     128 B |             |  189.3 ns |      64 B |
|              ConvertFromCelsiusToRankine |             |           |           |             |  254.0 ns |     144 B |             |  228.6 ns |      80 B |
|       ConvertFromCelsiusToRankineGeneric |             |           |           |             |  280.1 ns |     144 B |             |  246.3 ns |      80 B |
|           ConvertFromFahrenheitToCelsius |             |           |           |             |  250.8 ns |     144 B |             |  224.4 ns |      80 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             |           |           |             |  273.6 ns |     144 B |             |  241.7 ns |      80 B |
|        ConvertFromFahrenheitToFahrenheit |             |           |           |             |  225.9 ns |     136 B |             |  204.7 ns |      72 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             |           |           |             |  251.8 ns |     136 B |             |  220.0 ns |      72 B |
|               ConvertFromFahrenheitToGas |             |           |           |             |  169.0 ns |     112 B |             |  149.3 ns |      48 B |
|        ConvertFromFahrenheitToGasGeneric |             |           |           |             |  194.5 ns |     112 B |             |  164.1 ns |      48 B |
|            ConvertFromFahrenheitToKelvin |             |           |           |             |  253.7 ns |     144 B |             |  227.5 ns |      80 B |
|     ConvertFromFahrenheitToKelvinGeneric |             |           |           |             |  275.5 ns |     144 B |             |  248.9 ns |      80 B |
|           ConvertFromFahrenheitToRankine |             |           |           |             |  248.0 ns |     144 B |             |  227.1 ns |      80 B |
|    ConvertFromFahrenheitToRankineGeneric |             |           |           |             |  277.9 ns |     144 B |             |  249.6 ns |      80 B |
|               ConvertFromKelvinToCelsius |             |           |           |             |  271.5 ns |     152 B |             |  252.6 ns |      88 B |
|        ConvertFromKelvinToCelsiusGeneric |             |           |           |             |  296.6 ns |     152 B |             |  265.3 ns |      88 B |
|            ConvertFromKelvinToFahrenheit |             |           |           |             |  279.2 ns |     152 B |             |  250.7 ns |      88 B |
|     ConvertFromKelvinToFahrenheitGeneric |             |           |           |             |  303.0 ns |     152 B |             |  270.5 ns |      88 B |
|                   ConvertFromKelvinToGas |             |           |           |             |  166.9 ns |     112 B |             |  146.6 ns |      48 B |
|            ConvertFromKelvinToGasGeneric |             |           |           |             |  192.2 ns |     112 B |             |  161.8 ns |      48 B |
|                ConvertFromKelvinToKelvin |             |           |           |             |  158.2 ns |     120 B |             |  133.4 ns |      56 B |
|         ConvertFromKelvinToKelvinGeneric |             |           |           |             |  183.4 ns |     120 B |             |  152.2 ns |      56 B |
|               ConvertFromKelvinToRankine |             |           |           |             |  161.6 ns |     120 B |             |  139.3 ns |      56 B |
|        ConvertFromKelvinToRankineGeneric |             |           |           |             |  192.5 ns |     120 B |             |  157.9 ns |      56 B |
|                  ConvertFromGasToCelsius |             |           |           |             |  176.6 ns |     120 B |             |  159.3 ns |      56 B |
|           ConvertFromGasToCelsiusGeneric |             |           |           |             |  202.3 ns |     120 B |             |  173.4 ns |      56 B |
|               ConvertFromGasToFahrenheit |             |           |           |             |  188.3 ns |     120 B |             |  163.9 ns |      56 B |
|        ConvertFromGasToFahrenheitGeneric |             |           |           |             |  214.2 ns |     120 B |             |  184.6 ns |      56 B |
|                      ConvertFromGasToGas |             |           |           |             |  194.0 ns |     128 B |             |  173.3 ns |      64 B |
|               ConvertFromGasToGasGeneric |             |           |           |             |  217.4 ns |     128 B |             |  190.0 ns |      64 B |
|                   ConvertFromGasToKelvin |             |           |           |             |  184.1 ns |     128 B |             |  167.7 ns |      64 B |
|            ConvertFromGasToKelvinGeneric |             |           |           |             |  213.8 ns |     128 B |             |  185.2 ns |      64 B |
|                  ConvertFromGasToRankine |             |           |           |             |  248.5 ns |     144 B |             |  226.3 ns |      80 B |
|           ConvertFromGasToRankineGeneric |             |           |           |             |  281.0 ns |     144 B |             |  244.2 ns |      80 B |
|              ConvertFromRankineToCelsius |             |           |           |             |  263.5 ns |     152 B |             |  242.9 ns |      88 B |
|       ConvertFromRankineToCelsiusGeneric |             |           |           |             |  298.1 ns |     152 B |             |  257.6 ns |      88 B |
|           ConvertFromRankineToFahrenheit |             |           |           |             |  240.2 ns |     136 B |             |  220.8 ns |      72 B |
|    ConvertFromRankineToFahrenheitGeneric |             |           |           |             |  269.9 ns |     136 B |             |  233.8 ns |      72 B |
|                  ConvertFromRankineToGas |             |           |           |             |  180.8 ns |     112 B |             |  146.2 ns |      48 B |
|           ConvertFromRankineToGasGeneric |             |           |           |             |  220.9 ns |     112 B |             |  164.7 ns |      48 B |
|               ConvertFromRankineToKelvin |             |           |           |             |  282.4 ns |     152 B |             |  234.1 ns |      88 B |
|        ConvertFromRankineToKelvinGeneric |             |           |           |             |  313.9 ns |     152 B |             |  253.1 ns |      88 B |
|              ConvertFromRankineToRankine |             |           |           |             |  175.7 ns |     120 B |             |  134.6 ns |      56 B |
|       ConvertFromRankineToRankineGeneric |             |           |           |             |  210.0 ns |     120 B |             |  154.3 ns |      56 B |
