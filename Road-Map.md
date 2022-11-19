1. Investigate a way to split up the main `Temperature` class.  This is a hot spot.
    1. Can we separate the conversions into their own internal classes? - Done
    1. Can we have a specific Celsius class? - Done
1. Add other conversions.
    1. Rankine - Done
    1. Rømer
    1. Newton
    1. Delisle
    1. Réaumur
1. Improve performance based on benchmark results.
    1. Improve speed by creating a specific conversion for each type - Done
    1. Improve performance by limiting the memory allocation by using `span<T>`