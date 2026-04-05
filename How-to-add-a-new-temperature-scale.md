# Add a new scale

<details open>
<summary>The table of contents</summary>

- [Add a new scale](#add-a-new-scale)
  - [Purpose](#purpose)
  - [Scales to Add](#scales-to-add)
  - [Steps](#steps)
    - [Equations](#equations)
    - [Add New Scale Type](#add-new-scale-type)
    - [Add a new folder to the Types directory](#add-a-new-folder-to-the-types-directory)
      - [Populate the folder with classes](#populate-the-folder-with-classes)
    - [Add a new folder to the Converters directory](#add-a-new-folder-to-the-converters-directory)
    - [Add classes for the types of conversions](#add-classes-for-the-types-of-conversions)
    - [Add an additional conversion to the existing scales](#add-an-additional-conversion-to-the-existing-scales)
    - [Add `From` Extension Methods](#add-from-extension-methods)
    - [Add `To` Extension Methods](#add-to-extension-methods)
      - [Add new folder](#add-new-folder)
      - [Add the extension classes](#add-the-extension-classes)
      - [Add the Temperature Scale to the generic `To` extensions](#add-the-temperature-scale-to-the-generic-to-extensions)
    - [Add the `From` Extension Test Methods](#add-the-from-extension-test-methods)
    - [Add the `To` Extension Test Methods](#add-the-to-extension-test-methods)
    - [Add the Integration Tests](#add-the-integration-tests)
    - [Update the ReadMe](#update-the-readme)
    - [Update the Wiki](#update-the-wiki)
  - [Benchmark Tests](#benchmark-tests)
  - [Solution Structure](#solution-structure)
    - [Solution](#solution)
      - [Converter.Temperature](#convertertemperature)
      - [Tests](#tests)
        - [Benchmarks](#benchmarks)
        - [Integration Tests](#integration-tests)
        - [Unit Tests](#unit-tests)

</details>

## Purpose

The purpose of this document is to make it easier to add a new scale to the library.  The library has several different scales, each with a conversion to the other.  However, when I added the Rankine feature I struggled with figuring out what was required.

To that end, I am writing this so it will be easier for me the next time as I still have more scales to add.

## Scales to Add

- Newton - in progress
- Delisle - in progress
- Réaumur - in progress

## Steps

1. Get the equations for the different conversions.
2. Add the scale to a new `TemperatureTypes` folder.
3. Add a new folder to the `Types` directory.
   1. Populate the folder with classes.
4. Add a new folder to the `Converters` directory.
5. Add classes for the types of conversions.
6. Add an additional conversion to the existing scales.
7. Add the `from` extensions for the different types.
8. Add the `to` extensions for the different types.  
   1. Add a new folder to the `To` directory.  
   2. Add all of the `To` extensions in different classes in the folder.  
   3. Add the generic clauses.  
9. Add the `from` extension tests for the different types.
10. Add the `to` extension tests for the different types.
11. Add integration tests for the conversion scales for each of the different types.
12. Update the ReadMe.
13. Update the wiki.

Take note of the style of the code I have written.

The following sections explain the step in more detail.  They are not perfect yet, but they will give you a good idea.

<details>
<summary>Equations</summary>

### Equations

Use your favourite search engine to find the equations.

- NewScale to NewScale
- NewScale to Celsius
- NewScale to Fahrenheit
- NewScale to Kelvin
- NewScale to Gas
- NewScale to Rankine

This list will get bigger as the other scales are added to the library.  I have added a page to the wiki with all of the conversions.  However, a good fact check to confirm the formulas I have will not be rejected.

[Conversion Formulas](https://github.com/Daeer-Projects/Converter.Temperature/wiki/Conversion-Formula)

</details>

<details>
<summary>Add New Scale Type</summary>

### Add New Scale Type

There is a `TermperatureTypes` folder for each of the scales.  The class created in this folder is an `abstract` class using the `TemperatureBase`.

The Rankine class looks like this:

```csharp
namespace Converter.Temperature.TemperatureTypes;

using BaseTypes;

public abstract class Rankine : TemperatureBase { }
```

The new class will look very similar.  This class is used to identify the "from" temperature type and the "to" temperature type.

</details>

<details>
<summary>Add a new folder to the Types directory</summary>

### Add a new folder to the Types directory

For the new temperature scale you are creating, you will need to create a directory for it.  The directory will contain all of your classes that take in the temperature and add the value to a class that the extension methods can use.

- RankinDouble
- RankineFloat
- RankineInt
- RankineLong
- RankineString

#### Populate the folder with classes

You will need to create a class for each of the supported types as shown above.

- `double`
- `float`
- `int`
- `long`
- `string`

Here is the Rankine Double class.

```csharp
namespace Converter.Temperature.Types.Rankine;

using BaseTypes;

public sealed class RankineDouble : DoubleBase
{
    public RankineDouble(
        double temp)
    {
        Temperature = temp;
    }

    public override double Temperature { get; }
}
```

</details>

<details>
<summary>Add a new folder to the Converters directory</summary>

### Add a new folder to the Converters directory

The folder will be named for the temperature scale.

Currently, there are five types:

- Celsius
- Fahrenheit
- Gas
- Kelvin
- Rankine

</details>

<details>
<summary>Add classes for the types of conversions</summary>

### Add classes for the types of conversions

The class will need to be `internal` and `static` as I don't want the user to access these directly.  The extension methods are the only way the user can use the conversions.

The conversions in this class are done using the `double` type.  This is the largest value type we can use.  The other types get converted to the `double` type.

You will need to add conversion methods from your new scale to all of the other types.

E.g.:

- `RankineToRankine()`
- `RankineToCelsius()`
- `RankineToFahrenheit()`
- etc

These classes hold the actual conversion methods for your temperature scale.

</details>

<details>
<summary>Add an additional conversion to the existing scales</summary>

### Add an additional conversion to the existing scales

The existing scales will need a way to convert to the new scale.  This must not be missed as all of the scales must be converted to each other.  It wouldn't be a very good library if they didn't.  Go through the other directories in the `Converters` folder and add a method to each of them, so that those scales can convert to the new scale being added.

</details>

<details>
<summary>Add From Extension Methods</summary>

### Add `From` Extension Methods

For the different types of conversion, you will need to add the extension method to define what type is being converted.  There is nothing special about these extensions except they identify what the temperature is being converted from.  As they are part of the interface for the library, they must be `public`.  As the library is a collection of extension methods, the class and methods must be made `static`.

There are extension classes for the types that we are using for conversion.

- `FromDoubleExtensions`
- `FromFloatExtensions`
- `FromIntExtensions`
- `FromLongExtensions`
- `FromStringExtensions`

You will not need to add a new class here.  You will only have to add a new method, like the following example for the Rankine temperature scale.

```csharp
    /// <summary>
    ///     Sets the conversion to be from Rankine.
    /// </summary>
    /// <param name="input"> The value that is to be converted. </param>
    /// <returns>
    ///     The Rankine Double class for the 'To' extension to use.
    /// </returns>
    public static RankineDouble FromRankine(
        this double input)
    {
        return new RankineDouble(input);
    }
```

You will also need to add a new temperature scale to the generic method.  For the example, I am adding a new temperature scale of "Banana".

```csharp
    /// <summary>
    ///     Sets the conversion to be from the TInput type.
    /// </summary>
    /// <typeparam name="TInput"> The temperature type to be converted from. </typeparam>
    /// <param name="input"> The value that is to be converted. </param>
    /// <exception cref="ArgumentException"> The TInput type is not a valid type for this method. </exception>
    /// <returns>
    ///     The DoubleBase specific class for the 'To' extension to use.
    /// </returns>
    public static DoubleBase From<TInput>(
        this double input)
        where TInput : TemperatureBase
    {
        return typeof(TInput).Name switch
        {
            nameof(Celsius) => new CelsiusDouble(input),
            nameof(Fahrenheit) => new FahrenheitDouble(input),
            nameof(Kelvin) => new KelvinDouble(input),
            nameof(Gas) => new GasDouble(input),
            nameof(Rankine) => new RankineDouble(input),
            // New temperature scale start.
            nameof({new scale called Banana}) => new BananaDouble(input),
            // End of new temperature scale.
            _ => throw new ArgumentException($"Invalid type: {typeof(TInput).Name}")
        };
    }
```

</details>

<details>
<summary>Add To Extension Methods</summary>

### Add `To` Extension Methods

For the different types of conversion, you will need to add the extension method to access the `internal` conversion class.  For the small types, you will need to check the value returned is not too big for the type.  The value returned in this case will not be expected.  The types wrap around, so if you go over the largest value, it will wrap to the negative value.  So, be careful.

#### Add new folder

The `To` directory contains folders for the different temperature scales.  You will need to add a new folder for the scale you are adding.

#### Add the extension classes

The new temperature folder will require the extension classes added.  All of the temperature scales contain the same classes.

- `ToDoubleExtensions`
- `ToFloatExtensions`
- `ToIntExtensions`
- `ToLongExtensions`

These classes will contain the public interface that calls the internal converters.  These extension classes will take in a `type` created from the `To()` extensions.

#### Add the Temperature Scale to the generic `To` extensions

In the `To` directory, outside of the temperature scale folders, there are the generic extension classes.  You will have to add your temperature scale to the switch expression.

The following code sample shows the Rankine generic checks.  You will need to create the same five branches for your new scale.  Otherwise, execution will hit the default and throw an exception.

```csharp
    nameof(Rankine) when input is CelsiusDouble castInput => ToExtensionHelpers.Rounder(
        CelsiusDoubleConversions.CelsiusToRankine(castInput.Temperature),
        fractionalCount),
    nameof(Rankine) when input is FahrenheitDouble castInput => ToExtensionHelpers.Rounder(
        FahrenheitDoubleConversions.FahrenheitToRankine(castInput.Temperature),
        fractionalCount),
    nameof(Rankine) when input is KelvinDouble castInput => ToExtensionHelpers.Rounder(
        KelvinDoubleConversions.KelvinToRankine(castInput.Temperature),
        fractionalCount),
    nameof(Rankine) when input is GasDouble castInput => ToExtensionHelpers.Rounder(
        GasDoubleConversion.GasToRankine(castInput.Temperature),
        fractionalCount),
    nameof(Rankine) when input is RankineDouble castInput => ToExtensionHelpers.Rounder(
        RankineDoubleConversions.RankineToRankine(castInput.Temperature),
        fractionalCount),
    _ => throw new ArgumentException($"Invalid type: {typeof(TInput).Name}")
```

Once again, you will need to add the branches to all of the generic classes.

</details>

<details>
<summary>Add the From Extension Test Methods</summary>

### Add the `From` Extension Test Methods

These are simple unit tests to assert the scale being converted from is what is expected.  There's a lot to do when adding the tests.

</details>

<details>
<summary>Add the To Extension Test Methods</summary>

### Add the `To` Extension Test Methods

These tests are to confirm the equation works as expected.  Find an expected value from your favourite search engine or ChatGPT, then set up the from scale and value and after that, assert the value returned matches the expected.

</details>

<details>
<summary>Add the Integration Tests</summary>

### Add the Integration Tests

The integration tests are there for expecting a value using the chained method calls that we expect the user to use.  Hence they are integration tests.

The tests need to define the following:

- The expected value
- The input value
- The scale we are converting from
- The scale we are converting to

</details>

<details>
<summary>Update the ReadMe</summary>

### Update the ReadMe

The readme that is displayed directly from the GitHub repo will need updating for the new scale.

</details>

<details>
<summary>Update the Wiki</summary>

### Update the Wiki

The wiki contains more information about the repo and library.  Any new scale added will need to be shown with an example in the usages section.  The road map section will need to be tweaked to state the scale has been added.

In the release notes section, add the issue to the un-released version.  This will be shown with a value like `3.0.#`.

</details>

<details>
<summary>Benchmark Tests</summary>

## Benchmark Tests

The benchmark tests are there to see how the performance of the library has improved over the years.  The new scale will need to be added to them but can be left till a later issue (the issue must be raised and shown in the PR).

</details>

<details>
<summary>Solution Structure</summary>

## Solution Structure

The solution directory contains the miscellaneous files used for editing the projects and for the ADO build as shown below.

![image](https://github.com/Daeer-Projects/Converter.Temperature/assets/18017147/1e4d7e93-fb5e-4f00-bad5-0dac14224ad3)

### Solution

The solution contains four projects split between two folders.

![image](https://github.com/Daeer-Projects/Converter.Temperature/assets/18017147/4c9ae2b0-f190-4f9d-a774-dbaf8140abf3)

#### Converter.Temperature

This is the main project that consumers of the library will use.

![image](https://github.com/Daeer-Projects/Converter.Temperature/assets/18017147/09997068-7e44-47d8-9291-8f0f9ae6f214)

The two files at the bottom, `PackageReadMe.md` and `Temp-icon.png` are for the NuGet package. These files are used when the package is built in ADO.

#### Tests

There are three test projects.

- Converter.Benchmark.Tests
- Converter.Temperature.Integration.Tests
- Converter.Temperature.Tests

![image](https://github.com/Daeer-Projects/Converter.Temperature/assets/18017147/ae672f89-9ef2-4e79-84b4-ae292a1fd100)

##### Benchmarks

The benchmark tests are there to show how the library has improved over time. In this wiki, there are details about how the performance has improved over time and the changes in .NET.

##### Integration Tests

These tests are for end-to-end testing. We start off with an input, select the `From` scale and then the `To` scale. The results should be what is expected based on manual calculations. I took the calculations from different sources on the internet. Doing the manual calculation shows me that the calculation done by the library matches what I expected.

##### Unit Tests

These are the simple, specific tests for the extensions. Checking that what I have selected as the `From` is correct. And what I have selected as the `To` is also correct.

</details>
