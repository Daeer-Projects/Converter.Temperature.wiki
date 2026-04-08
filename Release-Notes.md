3.4.## -


3.3.56 -

-> Issue 94: Improve the min and max conversion checks.
* Improved how we check if the input value, with the calculation applied will be larger or smaller than the type can provide.
* Updated and added tests for these boundaries.

-> Issue 93: Split the integration tests up into different classes.
* Removed the regions in the test classes by moving those sections out into their own test classes.
* Added lots of 'ToDo's during the process.

-> Issue 96: Add missing tests.

-> Issue 90: Fix calculations in the wiki.
There are some conflicting information about the calculations on the internet. I've picked one and that is what the library is using.

If the user thinks that the temperature returned is incorrect, they can verify the calculation used in the wiki and check the result manually, or from another source. If they feel there is a mistake, they can raise an issue.

-> Issue 54: Add Réaumur temperature scale.

-> Issue 53: Add Delisle temperature scale.

-> Issue 52: Add Newton temperature scale.

-> Issue 91: Update to dotnet 10
* Target framework to dotnet 10.
* Update NuGet packages.
* Convert solution to `.snlx` file type.

3.2.55 - 

-> Issue 88: Update to dotnet 9
* dotsettings change
* Target framework to dotnet nine and remove support for dotnet six and seven.
* Update NuGet packages.
* Updated the build script.

3.2.50 -

-> Issue 15: Add Rømer temperature scale. 

-> Issue 81: Change `public` methods in `internal` classes to `internal`.

3.1.39 -

I've left it too long to release this version of the library. No new features were added, only changes to do with building and making it easier to add new temperature types.

-> Issue 76: Add support for dotnet 8.

-> Issue 73: Two test folders in the solution.  
&nbsp;&nbsp;&nbsp;&nbsp; (Non-functional change)

-> Issue 66: Add base test classes to aid in adding new temperature scales more easily.

-> Issue 60: Split up the `To()` extension classes.  
&nbsp;&nbsp;&nbsp;&nbsp; _**The `using` statements will need updating when updating to this version of the library.**_  
&nbsp;&nbsp;&nbsp;&nbsp; _**Will require the temperature type adding.**_  
&nbsp;&nbsp;&nbsp;&nbsp; _**E.g.: for Celsius, it would need to be like this: `using Extensions.To.Celsius;` rather than `using Extensions.To;`.**_  

-> Issue 63: Add solution-based code style settings.

-> Issue 56: Update ReadMe and contribution guide.

-> Issue 49: Use later C# features.

-> Issue 47: Correct build status badge link.

-> Issue 45: Update package release notes section.

-> Issue 34: Use Nerdbank GitVersioning.

-> Update CI build to use `yaml` pipeline.

3.0.0 -

-> Issue 39: Add dotnet 7 support.

-> Remove dotnet core 3.1 and dotnet 5 versions.

2.1.1 -

-> Issue 35: Improve package generation.

-> Fixed issue 33: Improve `int` performance.

-> Fixed issue 25: Add `long` conversions.

-> Fixed issue 25: Split `long` conversions.

-> Fixed issue 17: Split `int` conversions.

-> Fixed issue 18: Split `float` conversions.

-> Issue 32: Run benchmarks to show performance improvements.

2.0.1.14 -

-> Fixed issue 9: Correct `float` fractional limitation.

-> Fixed issue 22: Added icon for NuGet package.

2.0.0.2 -

-> Fixed issue 10: Setup benchmark.

-> Added generic version of methods.

1.1.0.3 -

-> Fixed issue 8: Added Rankine scale.

-> Changed version number to be simpler.

1.0.3.1 -

-> Fixed issue 12: Added dotnet 6.0 support.

1.0.2.1 -

-> Fixed issue 6: Added dotnet 5.0 support.

1.0.1.9 -

-> Fixed issue 1: Moved hot spot.
