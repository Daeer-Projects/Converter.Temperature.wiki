## Computer Information

* OS = Windows 11
* Intel Core i7-7700K CPU 4.20GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores

## Double Benchmark

|                                   Method |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |.NET 8       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |  5.860 ns |      24 B |             |  4.621 ns |      24 B |             |  2.491 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             | 24.589 ns |      24 B |             | 15.618 ns |      24 B |             | 19.898 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             |  6.420 ns |      24 B |             |  4.571 ns |      24 B |             |  3.843 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             | 26.805 ns |      24 B |             | 24.492 ns |      24 B |             | 22.262 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |  7.466 ns |      24 B |             |  5.522 ns |      24 B |             |  4.428 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             | 29.525 ns |      24 B |             | 18.940 ns |      24 B |             | 22.589 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |  6.318 ns |      24 B |             |  3.757 ns |      24 B |             |  4.155 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             | 27.462 ns |      24 B |             | 17.551 ns |      24 B |             | 20.560 ns |      24 B |
|              ConvertFromCelsiusToRankine |             |  6.842 ns |      24 B |             |  4.034 ns |      24 B |             |  3.895 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             | 31.644 ns |      24 B |             | 19.043 ns |      24 B |             | 21.234 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             |  6.909 ns |      24 B |             |  3.973 ns |      24 B |             |  3.890 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             | 29.434 ns |      24 B |             | 17.012 ns |      24 B |             | 21.559 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |  4.472 ns |      24 B |             |  2.207 ns |      24 B |             |  2.412 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             | 26.509 ns |      24 B |             | 16.132 ns |      24 B |             | 20.001 ns |      24 B |
|               ConvertFromFahrenheitToGas |             |  9.647 ns |      24 B |             |  6.870 ns |      24 B |             |  6.167 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             | 33.574 ns |      24 B |             | 20.979 ns |      24 B |             | 24.202 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             |  9.198 ns |      24 B |             |  5.375 ns |      24 B |             |  5.661 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             | 31.364 ns |      24 B |             | 20.603 ns |      24 B |             | 22.797 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |  4.681 ns |      24 B |             |  2.347 ns |      24 B |             |  2.318 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             | 31.046 ns |      24 B |             | 17.498 ns |      24 B |             | 20.523 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |  4.692 ns |      24 B |             |  2.359 ns |      24 B |             |  2.282 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             | 26.396 ns |      24 B |             | 16.565 ns |      24 B |             | 20.937 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             |  6.385 ns |      24 B |             |  4.268 ns |      24 B |             |  3.777 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             | 29.251 ns |      24 B |             | 18.512 ns |      24 B |             | 21.269 ns |      24 B |
|                   ConvertFromKelvinToGas |             |  8.228 ns |      24 B |             |  6.809 ns |      24 B |             |  5.092 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             | 31.039 ns |      24 B |             | 21.855 ns |      24 B |             | 24.906 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |  4.544 ns |      24 B |             |  2.262 ns |      24 B |             |  2.446 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             | 26.699 ns |      24 B |             | 17.841 ns |      24 B |             | 21.544 ns |      24 B |
|               ConvertFromKelvinToRankine |             |  5.055 ns |      24 B |             |  2.289 ns |      24 B |             |  2.435 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             | 30.883 ns |      24 B |             | 17.983 ns |      24 B |             | 21.170 ns |      24 B |
|                  ConvertFromGasToCelsius |             |  7.884 ns |      24 B |             |  5.915 ns |      24 B |             |  4.442 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             | 30.417 ns |      24 B |             | 19.434 ns |      24 B |             | 24.834 ns |      24 B |
|               ConvertFromGasToFahrenheit |             |  9.995 ns |      24 B |             |  7.984 ns |      24 B |             |  6.480 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             | 35.562 ns |      24 B |             | 22.375 ns |      24 B |             | 24.990 ns |      24 B |
|                      ConvertFromGasToGas |             |  6.809 ns |      24 B |             |  3.741 ns |      24 B |             |  3.859 ns |      24 B |
|               ConvertFromGasToGasGeneric |             | 30.301 ns |      24 B |             | 19.088 ns |      24 B |             | 21.952 ns |      24 B |
|                   ConvertFromGasToKelvin |             |  8.457 ns |      24 B |             |  5.797 ns |      24 B |             |  5.750 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             | 33.936 ns |      24 B |             | 21.333 ns |      24 B |             | 24.653 ns |      24 B |
|                  ConvertFromGasToRankine |             | 10.582 ns |      24 B |             |  7.434 ns |      24 B |             |  6.487 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             | 38.986 ns |      24 B |             | 24.098 ns |      24 B |             | 25.646 ns |      24 B |
|              ConvertFromRankineToCelsius |             |  5.274 ns |      24 B |             |  2.381 ns |      24 B |             |  2.476 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             | 31.225 ns |      24 B |             | 19.002 ns |      24 B |             | 23.158 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |  4.568 ns |      24 B |             |  2.394 ns |      24 B |             |  2.307 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             | 33.377 ns |      24 B |             | 18.665 ns |      24 B |             | 22.573 ns |      24 B |
|                  ConvertFromRankineToGas |             |  7.759 ns |      24 B |             |  5.451 ns |      24 B |             |  5.103 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             | 34.572 ns |      24 B |             | 23.520 ns |      24 B |             | 25.599 ns |      24 B |
|               ConvertFromRankineToKelvin |             |  5.118 ns |      24 B |             |  2.275 ns |      24 B |             |  2.638 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             | 33.210 ns |      24 B |             | 19.663 ns |      24 B |             | 22.338 ns |      24 B |
|              ConvertFromRankineToRankine |             |  4.500 ns |      24 B |             |  2.228 ns |      24 B |             |  2.439 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             | 37.161 ns |      24 B |             | 19.998 ns |      24 B |             | 23.130 ns |      24 B |

## Float Benchmark

|                                   Method |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |.NET 78      |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |  5.759 ns |      24 B |             |  4.476 ns |      24 B |             |  2.867 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             | 23.958 ns |      24 B |             | 15.358 ns |      24 B |             | 20.031 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             |  6.363 ns |      24 B |             |  3.716 ns |      24 B |             |  4.130 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             | 27.184 ns |      24 B |             | 16.957 ns |      24 B |             | 20.670 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |  7.372 ns |      24 B |             |  5.557 ns |      24 B |             |  4.571 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             | 29.201 ns |      24 B |             | 18.720 ns |      24 B |             | 21.534 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |  6.311 ns |      24 B |             |  3.695 ns |      24 B |             |  3.611 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             | 27.069 ns |      24 B |             | 16.160 ns |      24 B |             | 20.120 ns |      24 B |
|              ConvertFromCelsiusToRankine |             |  6.865 ns |      24 B |             |  4.055 ns |      24 B |             |  5.199 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             | 31.467 ns |      24 B |             | 18.614 ns |      24 B |             | 20.975 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             |  6.903 ns |      24 B |             |  3.825 ns |      24 B |             |  3.817 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             | 28.365 ns |      24 B |             | 17.781 ns |      24 B |             | 21.448 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |  4.560 ns |      24 B |             |  2.184 ns |      24 B |             |  2.508 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             | 26.261 ns |      24 B |             | 15.904 ns |      24 B |             | 20.813 ns |      24 B |
|               ConvertFromFahrenheitToGas |             |  9.633 ns |      24 B |             |  6.353 ns |      24 B |             |  6.648 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             | 32.809 ns |      24 B |             | 21.001 ns |      24 B |             | 23.704 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             |  8.841 ns |      24 B |             |  5.536 ns |      24 B |             |  5.953 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             | 31.810 ns |      24 B |             | 20.320 ns |      24 B |             | 22.454 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |  4.707 ns |      24 B |             |  2.300 ns |      24 B |             |  2.371 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             | 31.086 ns |      24 B |             | 16.653 ns |      24 B |             | 21.506 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |  4.726 ns |      24 B |             |  2.299 ns |      24 B |             |  2.416 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             | 26.555 ns |      24 B |             | 16.652 ns |      24 B |             | 21.938 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             |  6.497 ns |      24 B |             |  4.213 ns |      24 B |             |  4.168 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             | 29.288 ns |      24 B |             | 19.881 ns |      24 B |             | 21.607 ns |      24 B |
|                   ConvertFromKelvinToGas |             |  8.963 ns |      24 B |             |  7.421 ns |      24 B |             |  4.539 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             | 31.907 ns |      24 B |             | 21.292 ns |      24 B |             | 25.209 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |  4.487 ns |      24 B |             |  2.332 ns |      24 B |             |  2.403 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             | 26.801 ns |      24 B |             | 16.952 ns |      24 B |             | 22.065 ns |      24 B |
|               ConvertFromKelvinToRankine |             |  5.029 ns |      24 B |             |  2.235 ns |      24 B |             |  2.422 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             | 31.933 ns |      24 B |             | 17.074 ns |      24 B |             | 21.654 ns |      24 B |
|                  ConvertFromGasToCelsius |             |  7.810 ns |      24 B |             |  5.777 ns |      24 B |             |  4.630 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             | 30.974 ns |      24 B |             | 20.690 ns |      24 B |             | 24.272 ns |      24 B |
|               ConvertFromGasToFahrenheit |             |  9.658 ns |      24 B |             |  7.320 ns |      24 B |             |  7.096 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             | 35.889 ns |      24 B |             | 23.157 ns |      24 B |             | 23.860 ns |      24 B |
|                      ConvertFromGasToGas |             |  6.224 ns |      24 B |             |  3.640 ns |      24 B |             |  3.709 ns |      24 B |
|               ConvertFromGasToGasGeneric |             | 30.431 ns |      24 B |             | 18.591 ns |      24 B |             | 22.652 ns |      24 B |
|                   ConvertFromGasToKelvin |             |  8.837 ns |      24 B |             |  6.190 ns |      24 B |             |  6.089 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             | 33.251 ns |      24 B |             | 22.062 ns |      24 B |             | 24.718 ns |      24 B |
|                  ConvertFromGasToRankine |             | 11.121 ns |      24 B |             |  8.089 ns |      24 B |             |  7.670 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             | 38.584 ns |      24 B |             | 23.556 ns |      24 B |             | 25.395 ns |      24 B |
|              ConvertFromRankineToCelsius |             |  6.871 ns |      24 B |             |  3.974 ns |      24 B |             |  3.780 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             | 32.838 ns |      24 B |             | 20.747 ns |      24 B |             | 23.367 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |  4.715 ns |      24 B |             |  2.324 ns |      24 B |             |  2.378 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             | 31.748 ns |      24 B |             | 18.912 ns |      24 B |             | 21.859 ns |      24 B |
|                  ConvertFromRankineToGas |             |  9.614 ns |      24 B |             |  6.303 ns |      24 B |             |  6.620 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             | 38.112 ns |      24 B |             | 23.596 ns |      24 B |             | 25.783 ns |      24 B |
|               ConvertFromRankineToKelvin |             |  5.011 ns |      24 B |             |  2.300 ns |      24 B |             |  2.405 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             | 32.004 ns |      24 B |             | 18.229 ns |      24 B |             | 23.015 ns |      24 B |
|              ConvertFromRankineToRankine |             |  4.499 ns |      24 B |             |  2.190 ns |      24 B |             |  2.304 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             | 35.197 ns |      24 B |             | 20.440 ns |      24 B |             | 22.061 ns |      24 B |

## Int Benchmark

|                                   Method |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |.NET 8       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |  6.076 ns |      24 B |             |  3.837 ns |      24 B |             |  2.692 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             | 24.597 ns |      24 B |             | 14.055 ns |      24 B |             | 19.800 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             | 36.589 ns |      24 B |             | 30.677 ns |      24 B |             |  5.235 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             | 60.540 ns |      24 B |             | 50.682 ns |      24 B |             | 23.683 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |  6.253 ns |      24 B |             |  4.438 ns |      24 B |             |  3.245 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             | 27.416 ns |      24 B |             | 16.336 ns |      24 B |             | 22.017 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |  5.563 ns |      24 B |             |  3.042 ns |      24 B |             |  3.011 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             | 27.202 ns |      24 B |             | 15.294 ns |      24 B |             | 19.461 ns |      24 B |
|              ConvertFromCelsiusToRankine |             | 18.390 ns |      24 B |             | 15.030 ns |      24 B |             |  5.567 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             | 47.853 ns |      24 B |             | 28.487 ns |      24 B |             | 25.523 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             | 18.093 ns |      24 B |             | 14.783 ns |      24 B |             |  7.394 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             | 41.912 ns |      24 B |             | 28.019 ns |      24 B |             | 28.639 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |  4.802 ns |      24 B |             |  2.634 ns |      24 B |             |  2.461 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             | 27.984 ns |      24 B |             | 16.534 ns |      24 B |             | 20.668 ns |      24 B |
|               ConvertFromFahrenheitToGas |             | 17.665 ns |      24 B |             | 15.447 ns |      24 B |             |  8.738 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             | 42.815 ns |      24 B |             | 32.414 ns |      24 B |             | 30.449 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             | 37.930 ns |      24 B |             | 33.773 ns |      24 B |             | 10.859 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             | 59.920 ns |      24 B |             | 44.886 ns |      24 B |             | 28.807 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |  5.528 ns |      24 B |             |  2.969 ns |      24 B |             |  3.141 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             | 32.592 ns |      24 B |             | 18.105 ns |      24 B |             | 21.553 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |  5.719 ns |      24 B |             |  3.154 ns |      24 B |             |  3.029 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             | 28.366 ns |      24 B |             | 16.911 ns |      24 B |             | 20.009 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             | 38.906 ns |      24 B |             | 34.364 ns |      24 B |             |  6.077 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             | 62.412 ns |      24 B |             | 46.996 ns |      24 B |             | 25.388 ns |      24 B |
|                   ConvertFromKelvinToGas |             |  9.257 ns |      24 B |             |  5.569 ns |      24 B |             |  4.689 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             | 31.331 ns |      24 B |             | 19.926 ns |      24 B |             | 22.847 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |  4.757 ns |      24 B |             |  2.320 ns |      24 B |             |  2.513 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             | 27.226 ns |      24 B |             | 14.973 ns |      24 B |             | 20.326 ns |      24 B |
|               ConvertFromKelvinToRankine |             |  5.370 ns |      24 B |             |  2.597 ns |      24 B |             |  2.921 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             | 31.709 ns |      24 B |             | 16.163 ns |      24 B |             | 22.212 ns |      24 B |
|                  ConvertFromGasToCelsius |             |  5.833 ns |      24 B |             |  3.445 ns |      24 B |             |  3.074 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             | 28.288 ns |      24 B |             | 17.617 ns |      24 B |             | 22.424 ns |      24 B |
|               ConvertFromGasToFahrenheit |             | 39.410 ns |      24 B |             | 32.314 ns |      24 B |             |  6.376 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             | 63.148 ns |      24 B |             | 48.372 ns |      24 B |             | 25.612 ns |      24 B |
|                      ConvertFromGasToGas |             |  5.162 ns |      24 B |             |  2.916 ns |      24 B |             |  2.937 ns |      24 B |
|               ConvertFromGasToGasGeneric |             | 28.865 ns |      24 B |             | 17.851 ns |      24 B |             | 21.801 ns |      24 B |
|                   ConvertFromGasToKelvin |             |  8.040 ns |      24 B |             |  4.442 ns |      24 B |             |  4.061 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             | 32.562 ns |      24 B |             | 20.943 ns |      24 B |             | 21.434 ns |      24 B |
|                  ConvertFromGasToRankine |             | 19.441 ns |      24 B |             | 15.989 ns |      24 B |             |  5.590 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             | 49.498 ns |      24 B |             | 32.107 ns |      24 B |             | 28.272 ns |      24 B |
|              ConvertFromRankineToCelsius |             |  5.042 ns |      24 B |             |  2.565 ns |      24 B |             |  2.931 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             | 32.367 ns |      24 B |             | 17.156 ns |      24 B |             | 23.346 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |  4.758 ns |      24 B |             |  2.679 ns |      24 B |             |  2.539 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             | 33.271 ns |      24 B |             | 18.438 ns |      24 B |             | 20.364 ns |      24 B |
|                  ConvertFromRankineToGas |             |  6.403 ns |      24 B |             |  4.060 ns |      24 B |             |  4.406 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             | 34.661 ns |      24 B |             | 19.147 ns |      24 B |             | 24.550 ns |      24 B |
|               ConvertFromRankineToKelvin |             |  5.094 ns |      24 B |             |  2.587 ns |      24 B |             |  2.901 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             | 33.000 ns |      24 B |             | 17.730 ns |      24 B |             | 23.624 ns |      24 B |
|              ConvertFromRankineToRankine |             |  4.802 ns |      24 B |             |  2.324 ns |      24 B |             |  2.541 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             | 36.090 ns |      24 B |             | 18.727 ns |      24 B |             | 22.097 ns |      24 B |

## Long Benchmark

|                                   Method |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |.NET 8       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |  5.728 ns |      24 B |             |  4.240 ns |      24 B |             |  2.620 ns |      24 B |
|       ConvertFromCelsiusToCelsiusGeneric |             | 22.355 ns |      24 B |             | 14.025 ns |      24 B |             | 19.012 ns |      24 B |
|           ConvertFromCelsiusToFahrenheit |             | 15.623 ns |      24 B |             | 30.832 ns |      24 B |             |  5.287 ns |      24 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             | 38.010 ns |      24 B |             | 47.137 ns |      24 B |             | 23.203 ns |      24 B |
|                  ConvertFromCelsiusToGas |             |  5.977 ns |      24 B |             |  3.917 ns |      24 B |             |  3.342 ns |      24 B |
|           ConvertFromCelsiusToGasGeneric |             | 25.236 ns |      24 B |             | 16.670 ns |      24 B |             | 21.228 ns |      24 B |
|               ConvertFromCelsiusToKelvin |             |  4.927 ns |      24 B |             |  2.964 ns |      24 B |             |  3.033 ns |      24 B |
|        ConvertFromCelsiusToKelvinGeneric |             | 24.385 ns |      24 B |             | 15.771 ns |      24 B |             | 19.989 ns |      24 B |
|              ConvertFromCelsiusToRankine |             | 17.274 ns |      24 B |             | 15.012 ns |      24 B |             |  5.769 ns |      24 B |
|       ConvertFromCelsiusToRankineGeneric |             | 44.060 ns |      24 B |             | 28.333 ns |      24 B |             | 25.678 ns |      24 B |
|           ConvertFromFahrenheitToCelsius |             | 17.295 ns |      24 B |             | 14.604 ns |      24 B |             | 12.207 ns |      24 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             | 39.057 ns |      24 B |             | 28.043 ns |      24 B |             | 28.249 ns |      24 B |
|        ConvertFromFahrenheitToFahrenheit |             |  4.490 ns |      24 B |             |  2.353 ns |      24 B |             |  2.507 ns |      24 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             | 25.836 ns |      24 B |             | 15.493 ns |      24 B |             | 20.366 ns |      24 B |
|               ConvertFromFahrenheitToGas |             | 17.315 ns |      24 B |             | 14.941 ns |      24 B |             |  9.509 ns |      24 B |
|        ConvertFromFahrenheitToGasGeneric |             | 40.204 ns |      24 B |             | 31.282 ns |      24 B |             | 29.861 ns |      24 B |
|            ConvertFromFahrenheitToKelvin |             | 17.195 ns |      24 B |             | 34.950 ns |      24 B |             | 11.034 ns |      24 B |
|     ConvertFromFahrenheitToKelvinGeneric |             | 39.988 ns |      24 B |             | 44.888 ns |      24 B |             | 28.791 ns |      24 B |
|           ConvertFromFahrenheitToRankine |             |  4.509 ns |      24 B |             |  2.941 ns |      24 B |             |  3.061 ns |      24 B |
|    ConvertFromFahrenheitToRankineGeneric |             | 30.417 ns |      24 B |             | 18.782 ns |      24 B |             | 21.820 ns |      24 B |
|               ConvertFromKelvinToCelsius |             |  4.935 ns |      24 B |             |  4.559 ns |      24 B |             |  3.050 ns |      24 B |
|        ConvertFromKelvinToCelsiusGeneric |             | 26.755 ns |      24 B |             | 18.175 ns |      24 B |             | 20.667 ns |      24 B |
|            ConvertFromKelvinToFahrenheit |             | 17.366 ns |      24 B |             | 32.247 ns |      24 B |             |  6.163 ns |      24 B |
|     ConvertFromKelvinToFahrenheitGeneric |             | 40.904 ns |      24 B |             | 47.090 ns |      24 B |             | 25.671 ns |      24 B |
|                   ConvertFromKelvinToGas |             |  8.258 ns |      24 B |             |  6.206 ns |      24 B |             |  4.874 ns |      24 B |
|            ConvertFromKelvinToGasGeneric |             | 30.492 ns |      24 B |             | 18.938 ns |      24 B |             | 22.712 ns |      24 B |
|                ConvertFromKelvinToKelvin |             |  4.452 ns |      24 B |             |  2.398 ns |      24 B |             |  2.400 ns |      24 B |
|         ConvertFromKelvinToKelvinGeneric |             | 25.374 ns |      24 B |             | 15.485 ns |      24 B |             | 20.460 ns |      24 B |
|               ConvertFromKelvinToRankine |             |  4.740 ns |      24 B |             |  2.652 ns |      24 B |             |  2.891 ns |      24 B |
|        ConvertFromKelvinToRankineGeneric |             | 31.030 ns |      24 B |             | 18.067 ns |      24 B |             | 21.671 ns |      24 B |
|                  ConvertFromGasToCelsius |             |  5.541 ns |      24 B |             |  3.449 ns |      24 B |             |  3.174 ns |      24 B |
|           ConvertFromGasToCelsiusGeneric |             | 27.551 ns |      24 B |             | 17.830 ns |      24 B |             | 23.068 ns |      24 B |
|               ConvertFromGasToFahrenheit |             | 17.646 ns |      24 B |             | 32.687 ns |      24 B |             |  7.007 ns |      24 B |
|        ConvertFromGasToFahrenheitGeneric |             | 40.944 ns |      24 B |             | 49.362 ns |      24 B |             | 25.398 ns |      24 B |
|                      ConvertFromGasToGas |             |  5.004 ns |      24 B |             |  2.944 ns |      24 B |             |  3.031 ns |      24 B |
|               ConvertFromGasToGasGeneric |             | 26.412 ns |      24 B |             | 17.299 ns |      24 B |             | 21.629 ns |      24 B |
|                   ConvertFromGasToKelvin |             |  7.338 ns |      24 B |             |  4.863 ns |      24 B |             |  4.691 ns |      24 B |
|            ConvertFromGasToKelvinGeneric |             | 29.575 ns |      24 B |             | 20.255 ns |      24 B |             | 21.165 ns |      24 B |
|                  ConvertFromGasToRankine |             | 17.605 ns |      24 B |             | 15.486 ns |      24 B |             |  5.528 ns |      24 B |
|           ConvertFromGasToRankineGeneric |             | 45.892 ns |      24 B |             | 31.118 ns |      24 B |             | 27.755 ns |      24 B |
|              ConvertFromRankineToCelsius |             |  4.750 ns |      24 B |             |  2.720 ns |      24 B |             |  2.924 ns |      24 B |
|       ConvertFromRankineToCelsiusGeneric |             | 29.799 ns |      24 B |             | 18.288 ns |      24 B |             | 22.165 ns |      24 B |
|           ConvertFromRankineToFahrenheit |             |  4.487 ns |      24 B |             |  2.381 ns |      24 B |             |  2.457 ns |      24 B |
|    ConvertFromRankineToFahrenheitGeneric |             | 29.871 ns |      24 B |             | 18.401 ns |      24 B |             | 21.659 ns |      24 B |
|                  ConvertFromRankineToGas |             |  5.896 ns |      24 B |             |  4.005 ns |      24 B |             |  3.823 ns |      24 B |
|           ConvertFromRankineToGasGeneric |             | 33.229 ns |      24 B |             | 21.068 ns |      24 B |             | 23.328 ns |      24 B |
|               ConvertFromRankineToKelvin |             |  4.747 ns |      24 B |             |  2.474 ns |      24 B |             |  2.961 ns |      24 B |
|        ConvertFromRankineToKelvinGeneric |             | 31.479 ns |      24 B |             | 17.957 ns |      24 B |             | 21.250 ns |      24 B |
|              ConvertFromRankineToRankine |             |  4.804 ns |      24 B |             |  2.145 ns |      24 B |             |  2.412 ns |      24 B |
|       ConvertFromRankineToRankineGeneric |             | 33.163 ns |      24 B |             | 19.863 ns |      24 B |             | 22.643 ns |      24 B |

## String Benchmark

|                                   Method |.NET 6       |      Mean | Allocated |.NET 7       |      Mean | Allocated |.NET 8       |      Mean | Allocated |
|----------------------------------------- |-------------|----------:|----------:|-------------|----------:|----------:|-------------|----------:|----------:|
|              ConvertFromCelsiusToCelsius |             |  231.1 ns |     136 B |             |  207.8 ns |      72 B |             |  211.3 ns |      72 B |
|       ConvertFromCelsiusToCelsiusGeneric |             |  250.2 ns |     136 B |             |  219.8 ns |      72 B |             |  219.9 ns |      72 B |
|           ConvertFromCelsiusToFahrenheit |             |  269.1 ns |     152 B |             |  246.1 ns |      88 B |             |  230.7 ns |      88 B |
|    ConvertFromCelsiusToFahrenheitGeneric |             |  290.8 ns |     152 B |             |  259.2 ns |      88 B |             |  262.2 ns |      88 B |
|                  ConvertFromCelsiusToGas |             |  165.0 ns |     112 B |             |  143.1 ns |      48 B |             |  146.7 ns |      48 B |
|           ConvertFromCelsiusToGasGeneric |             |  189.6 ns |     112 B |             |  160.6 ns |      48 B |             |  169.3 ns |      48 B |
|               ConvertFromCelsiusToKelvin |             |  193.6 ns |     128 B |             |  170.2 ns |      64 B |             |  165.6 ns |      64 B |
|        ConvertFromCelsiusToKelvinGeneric |             |  214.8 ns |     128 B |             |  189.3 ns |      64 B |             |  190.0 ns |      64 B |
|              ConvertFromCelsiusToRankine |             |  254.0 ns |     144 B |             |  228.6 ns |      80 B |             |  220.7 ns |      80 B |
|       ConvertFromCelsiusToRankineGeneric |             |  280.1 ns |     144 B |             |  246.3 ns |      80 B |             |  249.1 ns |      80 B |
|           ConvertFromFahrenheitToCelsius |             |  250.8 ns |     144 B |             |  224.4 ns |      80 B |             |  219.6 ns |      80 B |
|    ConvertFromFahrenheitToCelsiusGeneric |             |  273.6 ns |     144 B |             |  241.7 ns |      80 B |             |  241.1 ns |      80 B |
|        ConvertFromFahrenheitToFahrenheit |             |  225.9 ns |     136 B |             |  204.7 ns |      72 B |             |  201.7 ns |      72 B |
| ConvertFromFahrenheitToFahrenheitGeneric |             |  251.8 ns |     136 B |             |  220.0 ns |      72 B |             |  216.3 ns |      72 B |
|               ConvertFromFahrenheitToGas |             |  169.0 ns |     112 B |             |  149.3 ns |      48 B |             |  151.4 ns |      48 B |
|        ConvertFromFahrenheitToGasGeneric |             |  194.5 ns |     112 B |             |  164.1 ns |      48 B |             |  178.8 ns |      48 B |
|            ConvertFromFahrenheitToKelvin |             |  253.7 ns |     144 B |             |  227.5 ns |      80 B |             |  218.5 ns |      80 B |
|     ConvertFromFahrenheitToKelvinGeneric |             |  275.5 ns |     144 B |             |  248.9 ns |      80 B |             |  250.6 ns |      80 B |
|           ConvertFromFahrenheitToRankine |             |  248.0 ns |     144 B |             |  227.1 ns |      80 B |             |  212.2 ns |      80 B |
|    ConvertFromFahrenheitToRankineGeneric |             |  277.9 ns |     144 B |             |  249.6 ns |      80 B |             |  237.0 ns |      80 B |
|               ConvertFromKelvinToCelsius |             |  271.5 ns |     152 B |             |  252.6 ns |      88 B |             |  240.8 ns |      88 B |
|        ConvertFromKelvinToCelsiusGeneric |             |  296.6 ns |     152 B |             |  265.3 ns |      88 B |             |  256.4 ns |      88 B |
|            ConvertFromKelvinToFahrenheit |             |  279.2 ns |     152 B |             |  250.7 ns |      88 B |             |  248.0 ns |      88 B |
|     ConvertFromKelvinToFahrenheitGeneric |             |  303.0 ns |     152 B |             |  270.5 ns |      88 B |             |  262.0 ns |      88 B |
|                   ConvertFromKelvinToGas |             |  166.9 ns |     112 B |             |  146.6 ns |      48 B |             |  147.0 ns |      48 B |
|            ConvertFromKelvinToGasGeneric |             |  192.2 ns |     112 B |             |  161.8 ns |      48 B |             |  174.0 ns |      48 B |
|                ConvertFromKelvinToKelvin |             |  158.2 ns |     120 B |             |  133.4 ns |      56 B |             |  133.3 ns |      56 B |
|         ConvertFromKelvinToKelvinGeneric |             |  183.4 ns |     120 B |             |  152.2 ns |      56 B |             |  162.3 ns |      56 B |
|               ConvertFromKelvinToRankine |             |  161.6 ns |     120 B |             |  139.3 ns |      56 B |             |  140.1 ns |      56 B |
|        ConvertFromKelvinToRankineGeneric |             |  192.5 ns |     120 B |             |  157.9 ns |      56 B |             |  169.0 ns |      56 B |
|                  ConvertFromGasToCelsius |             |  176.6 ns |     120 B |             |  159.3 ns |      56 B |             |  149.6 ns |      56 B |
|           ConvertFromGasToCelsiusGeneric |             |  202.3 ns |     120 B |             |  173.4 ns |      56 B |             |  173.4 ns |      56 B |
|               ConvertFromGasToFahrenheit |             |  188.3 ns |     120 B |             |  163.9 ns |      56 B |             |  160.1 ns |      56 B |
|        ConvertFromGasToFahrenheitGeneric |             |  214.2 ns |     120 B |             |  184.6 ns |      56 B |             |  186.0 ns |      56 B |
|                      ConvertFromGasToGas |             |  194.0 ns |     128 B |             |  173.3 ns |      64 B |             |  170.1 ns |      64 B |
|               ConvertFromGasToGasGeneric |             |  217.4 ns |     128 B |             |  190.0 ns |      64 B |             |  197.7 ns |      64 B |
|                   ConvertFromGasToKelvin |             |  184.1 ns |     128 B |             |  167.7 ns |      64 B |             |  159.2 ns |      64 B |
|            ConvertFromGasToKelvinGeneric |             |  213.8 ns |     128 B |             |  185.2 ns |      64 B |             |  188.5 ns |      64 B |
|                  ConvertFromGasToRankine |             |  248.5 ns |     144 B |             |  226.3 ns |      80 B |             |  210.3 ns |      80 B |
|           ConvertFromGasToRankineGeneric |             |  281.0 ns |     144 B |             |  244.2 ns |      80 B |             |  242.7 ns |      80 B |
|              ConvertFromRankineToCelsius |             |  263.5 ns |     152 B |             |  242.9 ns |      88 B |             |  237.1 ns |      88 B |
|       ConvertFromRankineToCelsiusGeneric |             |  298.1 ns |     152 B |             |  257.6 ns |      88 B |             |  255.7 ns |      88 B |
|           ConvertFromRankineToFahrenheit |             |  240.2 ns |     136 B |             |  220.8 ns |      72 B |             |  205.2 ns |      72 B |
|    ConvertFromRankineToFahrenheitGeneric |             |  269.9 ns |     136 B |             |  233.8 ns |      72 B |             |  236.0 ns |      72 B |
|                  ConvertFromRankineToGas |             |  180.8 ns |     112 B |             |  146.2 ns |      48 B |             |  151.6 ns |      48 B |
|           ConvertFromRankineToGasGeneric |             |  220.9 ns |     112 B |             |  164.7 ns |      48 B |             |  176.5 ns |      48 B |
|               ConvertFromRankineToKelvin |             |  282.4 ns |     152 B |             |  234.1 ns |      88 B |             |  221.4 ns |      88 B |
|        ConvertFromRankineToKelvinGeneric |             |  313.9 ns |     152 B |             |  253.1 ns |      88 B |             |  241.9 ns |      88 B |
|              ConvertFromRankineToRankine |             |  175.7 ns |     120 B |             |  134.6 ns |      56 B |             |  136.9 ns |      56 B |
|       ConvertFromRankineToRankineGeneric |             |  210.0 ns |     120 B |             |  154.3 ns |      56 B |             |  158.7 ns |      56 B |
