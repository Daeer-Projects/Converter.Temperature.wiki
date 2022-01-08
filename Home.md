Welcome to the Converter.Temperature wiki!

# Details

For more details about the library and how to use it, see the README associated with the solution.

## Why

I created some temperature conversion apps when I was learning C#.  Now I have developed in my career, I am revisiting those applications.

To make them better, and show how I have improved, I have created this project (library) that I will use in the updated console app, web site and WPF application.

As I am working through the changes, the original code that I am using to convert the temperatures is not totally correct.  I am correcting the base converters as I find errors with my unit tests.

## The Gas conversion values

I'm writing these in here to specifically state what temperatures (Celsius) can be converted into what Gas mark.  This is based on the UK Gas mark.  If it is different in your area, then please raise an issue with expected values.

| Celsius | Gas |
|---------|-----|
| < 80    | Exception - too low |
| < 115   | 0.25 |
| < 135   | 0.5  |
| < 145   | 1    |
| < 155   | 2    |
| < 175   | 3    |
| < 185   | 4    |
| < 195   | 5    |
| < 210   | 6    |
| < 225   | 7    |
| < 235   | 8    |
| < 245   | 9    |
| < 270   | 10   |
| > 270   | Exception - too high |

# Contribution

Anyone may contribute.  Just create a branch, make some changes, and then create a pull request.
