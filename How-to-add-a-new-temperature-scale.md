## Purpose

The purpose of this document is to make it easier to add a new scale to the library.  The library has several different scales, each with a conversion to the other.  However, when I added the Rankine feature I struggled with figuring out what was required.

To that end, I am writing this so it will be easier for me the next time as I still have more scales to add.

## Scales to Add

* Rømer - in progress
* Newton
* Delisle
* Réaumur

## Steps

1. Get the equations for the different conversions.
2. Add the scale to a new `TemperatureTypes` folder.
3. Add a new folder to the `Types` directory.
4. Add the new temperature types based on the base `type`.
5. Add a new folder to the `Converters` folder.
6. A classes for the types of conversions.
7. Add an additional conversion to the existing scales.
8. Add the `from` extensions for the different types.
9. Add the `to` extensions for the different types.  
  a. Add a new folder to the `To` directory.  
  b. Add all of the `To` extensions in different classes in the folder.  
  c. Add the generic clauses.  
10. Add the `from` extension tests for the different types.
11. Add the `to` extension tests for the different types.
12. Add integration tests for the conversion scales for each of the different types.
13. Update the ReadMe.
14. Update the wiki.

Take note of the style of the code I have written.

### Equations

Use your favourite search engine to find the equations.

* NewScale to NewScale
* NewScale to Celsius
* NewScale to Fahrenheit
* NewScale to Kelvin
* NewScale to Gas
* NewScale to Rankine

This list will get bigger as the other scales are added to the library.

### Add NewScale Types

There is a `Types` folder for each of the scales.  These are to identify the scale and type that the user can access.  They need to be `public` because the generic conversion needs to use these types.

### Add a new Class for the NewScale

The class will need to be `internal` as I don't want the user to access these directly.  The extension methods are the only way the user can use the conversions.

The conversions in this class are done using the `double` type.  This is the largest value type we can use.  The other types get converted to the `double` type.

### Add the NewScale Equation to Existing Scales

The existing scales will need a way to convert to the new scale.  This must not be missed as all of the scales must be converted to each other.  It wouldn't be a very good library if they didn't.

### Add `From` Extension Methods

For the different types of conversion, you will need to add the extension method to define what type is being converted.  There is nothing special about these extensions except they identify what the temperature is being converted from.

### Add `To` Extension Methods

For the different types of conversion, you will need to add the extension method to access the `internal` conversion class.  For the small types, you will need to check the value returned is not too big for the type.  The value returned in this case will not be expected.  The types wrap around, so if you go over the largest value, it will wrap to the negative value.  So, be careful.

### Add the `From` Extension Test Methods

These are simple unit tests to assert the scale being converted from is what is expected.

### Add the `To` Extension Test Methods

These tests are to confirm the equation works as expected.  Find an expected value from your favourite search engine or ChatGPT, then set up the from scale and value and after that, assert the value returned matches the expected.

### Add the Integration Tests

The integration tests are there for expecting a value using the chained method calls that we expect the user to use.  Hence they are integration tests.

The tests need to define the following:

* The expected value
* The input value
* The scale we are converting from
* The scale we are converting to

### Update the ReadMe

The readme that is displayed directly from the GitHub repo will need updating for the new scale.

### Update the Wiki

The wiki contains more information about the repo and library.  Any new scale added will need to be shown with an example in the usages section.  The road map section will need to be tweaked to state the scale has been added.

In the release notes section, add the issue to the un-released version.  This will be shown with a value like `3.0.#`.

## Benchmark Tests

The benchmark tests are there to see how the performance of the library has improved over the years.  The new scale will need to be added to them but can be left till a later issue (the issue must be raised and shown in the PR).

## Conversion Calculations

I asked ChatGPT to give me all of the calculations for each scale.  This is what it gave me.

> To convert from Celsius to Fahrenheit: °F = (9/5) * °C + 32  
> To convert from Fahrenheit to Celsius: °C = (5/9) * (°F - 32)  
> To convert from Celsius to Kelvin: K = °C + 273.15  
> To convert from Kelvin to Celsius: °C = K - 273.15  
> To convert from Fahrenheit to Rankine: °R = °F + 459.67  
> To convert from Rankine to Fahrenheit: °F = °R - 459.67  
> To convert from Celsius to Delisle: °De = (100 - °C) * 3/2  
> To convert from Delisle to Celsius: °C = 100 - (2/3) * °De  
> To convert from Celsius to Newton: °N = °C * 33/100  
> To convert from Newton to Celsius: °C = °N * 100/33  
> To convert from Celsius to Réaumur: °Re = °C * 4/5  
> To convert from Réaumur to Celsius: °C = °Re * 5/4  
> To convert from Celsius to Rømer: °Rø = (°C * 21/40) + 7.5  
> To convert from Rømer to Celsius: °C = (°Rø - 7.5) * 40/21

I'm not 100% sure about these calculations, so will need to check with other sources first to confirm them.  I know some of them are correct as they are the calculations I am already using.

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

* Converter.Benchmark.Tests
* Converter.Temperature.Integration.Tests
* Converter.Temperature.Tests

![image](https://github.com/Daeer-Projects/Converter.Temperature/assets/18017147/ae672f89-9ef2-4e79-84b4-ae292a1fd100)

##### Benchmarks

The benchmark tests are there to show how the library has improved over time. In this wiki, there are details about how the performance has improved over time and the changes in .NET.

##### Integration Tests

These tests are for end-to-end testing. We start off with an input, select the `From` scale and then the `To` scale. The results should be what is expected based on manual calculations. I took the calculations from different sources on the internet. Doing the manual calculation shows me that the calculation done by the library matches what I expected.

##### Unit Tests

These are the simple, specific tests for the extensions. Checking that what I have selected as the `From` is correct. And what I have selected as the `To` is also correct.