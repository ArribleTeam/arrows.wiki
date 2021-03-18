## What is arrows?
Arrows is a set of various tools oriented to help developers solve everyday mundane problems that are repeated on most of the projects on Unity and C#.

## Project structure and functionality
Arrows is divided into following blocks:
* `Components` contains following scripts:
> 1. CircularCache.cs - 
> 2. Mapping.cs - 
> 3. MonoSingular.cs -
> 4. Pool.cs - [Object pooling pattern](https://en.wikipedia.org/wiki/Object_pool_pattern) script. Will come in handy when you have lots of objects to use throughout the game.
> 5. Range.cs - struct designed to contain a Range of numbers containing max and min value of a range.
> 6. Timer.cs - script for activating a timer.
* `Extensions` - scripts for extending existing functionality of classes and data types.
> 1. Extensions.cs - 
> 2. GeometricExtensions.cs - contains set of useful geometric methods that make it easier to work with: Planes, Poses and Bounds
> 3. ListExtensions.cs - 
> 4. MathExtensions.cs - 
> 5. StringExtensions.cs - 
> 6. VectorExtensions.cs - 
* `General` - Other scripts.
> * `Editor scripts` (Modifies editor functionality):
> 1. ConditionalProperty.cs - 
> 2. TransformInspector.cs - 
> * `Rest of the scripts:`
> 1. ConditionalHide.cs - 
> 2. Draw.cs - 
> 3. Palette.cs - 
> 4. randomNameGenerator.cs - 
> 5. RNG.cs - 
> 6. WatchDog.cs - the script that helps you measure the time that part of the code takes to execute.
* `Utils` - only contains coroutine manager for now
> 1. CoroutineHolder.cs - empty script used by _CoroutineManager_
> 2. CoroutineManager.cs - script to manage starting and stopping coroutines from static classes
> 3. TestStaticClass.cs - script to test static call to coroutine manager (showcase of how to work with it)


## How to use arrows?
Just import any script or a folder from this git repository into your Unity project and you are good to go.

