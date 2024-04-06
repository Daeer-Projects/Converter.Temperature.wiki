This section will go through the ways to use the extensions for the different types.

### Caveat

When you use a double, and you set a value to convert that is at or just below double.MaxValue, then your conversion will fail.  This is because the `double.MaxValue` is so big, the conversion calculations are too small for the double to notice.

For example, if I want to convert `double.MaxValue` (Celsius) to Kelvin (which adds 273 to it), I would expect the calculation to return `double.Infinity`.  However, it doesn't, so I had to work around that problem.

If your value, times it by 1.01 doesn't hit the infinity, then this library will return a valid value.  Your application may not be able to display it.

### Exceptions

The library will throw the System.ArgumentOutOfRangeException exception if the value can not be converted.

### Methods

As of version 2.0.0, there are two ways of consuming the library to convert your temperature.

#### Existing (implicit)

This method is what the library currently uses.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToRankine();
```

This is a performant way to convert temperatures.

#### Genric

This is how to the same conversion, but using generics instead.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.From<Celsius>().To<Rankine>();
```

This version is not quite as performant but is still very fast.  I have produced a [benchmark](https://github.com/Daeer-Projects/Converter.Temperature/wiki/Benchmark-Comparison) page with the results BenchmarkDotNet produced for me.

I would recommend not mixing the variants because the style would look poor and inconsistent.

#### Fractional Count

From version 2.0.1 you will be able to pass a value that will limit the digits after the decimal point.  Only used for `float`, `double` and `string` types.

``` csharp
    double input = 100d;
    double result = input.FromRankine().ToCelsius();
```

`result` will be "-217.59444444444446d"

To round the value to three decimal places, you would use:

``` csharp
    double input = 100d;
    double result = input.FromRankine().ToCelsius(3);
```

`result` will be "-217.594d"

If you supplied "1" to the above conversion, the result will be:

"-217.6d"

Notice that the ".59" has been rounded up to ".6".

### int extensions

For each of the different temperature types, you can convert to something else.

#### From Celsius

* To Celsius - yes you can do this, but why would you.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToCelsius();
```

* To Fahrenheit.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToFahrenheit();
```

* To Kelvin.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToKelvin();
```

* To Gas.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToGas();
```

* To Rankine.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToRankine();
```

* To Rømer.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToRømer();
```

#### From Fahrenheit

* To Celsius.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromFahrenheit().ToCelsius();
```

* To Fahrenheit - yes you can do this, but why would you.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromFahrenheit().ToFahrenheit();
```

* To Kelvin.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromFahrenheit().ToKelvin();
```

* To Gas.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromFahrenheit().ToGas();
```

* To Rankine.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromFahrenheit().ToRankine();
```

* To Rømer.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToRømer();
```

#### From Kelvin

* To Celsius.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromKelvin().ToCelsius();
```

* To Fahrenheit.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromKelvin().ToFahrenheit();
```

* To Kelvin - yes you can do this, but why would you.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromKelvin().ToKelvin();
```

* To Gas.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromKelvin().ToGas();
```

* To Rankine.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromKelvin().ToRankine();
```

* To Rømer.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToRømer();
```

#### From Gas

* To Celsius.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromGas().ToCelsius();
```

* To Fahrenheit.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromGas().ToFahrenheit();
```

* To Kelvin.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromGas().ToKelvin();
```

* To Gas - yes you can do this, but why would you.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromGas().ToGas();
```

* To Rankine.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromGas().ToRankine();
```

* To Rømer.

``` csharp
    var tempToConvert = 34; // an int.
    var convertedTemp = tempToConvert.FromCelsius().ToRømer();
```

### float extensions

The types all look very similar, so I will only show one conversion. I'm picking on the FromCelsius ToFahrenheit method.

``` csharp
    var tempToConvert = 34.5f; // a float.
    var convertedTemp = tempToConvert.FromCelsius().ToFahrenheit();
```

### double extensions

This time, a FromFahrenheit ToGas method.

``` csharp
    var tempToConvert = 34.5d; // a double.
    var convertedTemp = tempToConvert.FromFahrenheit().ToGas();
```

### string extensions

This time, a FromFahrenheit ToKelvin method.

``` csharp
    var tempToConvert = "34.5"; // a string.
    var convertedTemp = tempToConvert.FromFahrenheit().ToKelvin();
```
