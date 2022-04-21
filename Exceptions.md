The library will throw exceptions for the following reasons:

1. Invalid Type - The wrong class type passed to generic `From<T>()` method.
1. Fractional Count - The decimal point limiter is higher than 15.
1. Beyond Limits - If the converted value is out of range of the supplied type.
1. Gas Limitation - If the temperature supplied does not fall on the Gas scale.

## Invalid Type

An `ArgumentException` will be raised with the message, "The TInput type is not a valid type for this method.".

## Fractional Count

An `ArgumentOutOfRangeException` will be raised from `Math.Round()` if the fractional count is higher than 15.  Rounding is accepted with values from 0 to 15.

The default value is set to -1, which tells the flow not to execute the `Math.Round()` method.

## Beyond Limits

An `ArgumentOutOfRangeException` will be raised if the converted value is out of range for the type requested.

E.g. If converting from Fahrenheit (`int`) to Celsius (`int`) and the parsing of that value does not fit in the `int` range, the exception will be raised.

## Gas Limitation

An `ArgumentOutOfRangeException` will be raised with one of the following messages:

* "Temp too low or too high for gas mark!"
* "Temp too high for gas mark!"
* "Temp too low for gas mark!"

