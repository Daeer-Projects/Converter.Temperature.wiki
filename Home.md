Welcome to the Converter.Temperature wiki!

# Details

For more details about the library and how to use it, see the README associated with the solution.

## Why

I created some temperature conversion apps when I was learning C#.  Now I have developed in my career, I am revisiting those applications.

To make them better, and show how I have improved, I have created this project (library) that I will use in the updated console app, web site and WPF application.

As I am working through the changes, the original code that I am using to convert the temperatures is not totally correct.  I am correcting the base converters as I find errors with my unit tests.

# Contribution

For now, I am planning to be the only contributor, but when I have the library ready for general use, then anyone may contribute.  Just fork the repository, make some changes, and then create a pull request.

# Current Status

This library works as is.  I still think it can be improved on.

# Road Map

1. Investigate a way to split up the main `Temperature` class.  This is a hot spot.
    1. Can we separate the conversions into their own internal classes?
    1. Can we have a specific Celsius class?
1. Add other conversions.
    1. Rankin
    1. Rømer
    1. Newton
    1. Delisle
    1. Réaumur