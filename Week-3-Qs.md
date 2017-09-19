# Unity Basics

* Parent and child objects, and how to differentiate behaviors between them -Alex
    * See [[Transforms, Parents, and Children]]

* Carlos-Michael - cmr624 - Questions
    * What is the "logic" (scripting) of a general scene in Unity?  
     * Why are scripts only components of objects? 
       * A: Read [this](https://en.wikipedia.org/wiki/Entity–component–system)
     * What if you want to write a script that affects multiple objects / instances of an object? 
       * A: Collect all references to those objects in an array or list or something else and iterate over that collection
     * '', but global? Affect the entire game? UI? etc.
        * A: Same answer as above, the only distinction between global and local scope is your ability to access the data
      * How do you access the camera within code? 
         * See [[ProTips]]
    * '', Scene changes? Moving off the current screen / bigger areas?  
    *  How do you encapsulate different types of objects within a class? (Or) How do you create an interface to create different instances of the same object? (So they can have different properties, but have a same "base" / prototype)  
       *  See [Inheritance](https://docs.microsoft.com/en-us/dotnet/csharp/tutorials/inheritance) and [Interfaces](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface). Anything you can do in C# (through .NET 4.5 or 6.0 if you enable it) you can do in Unity. In order to use the script as a `component` the script needs to be a class that inherits from `MonoBehaviour`.
   * If you have two objects that both want different interactions when a collision is triggered, what do you attach the collision detection onto? Both?
      * Any script can respond to the `OnCollision...()` callbacks. You may attach as many behaviors to a GameObject as you want.
      * GameObjects only call their `OnCollision...()` methods for _colliders on the same gameobject_.


# Player Controllers / Game Feel

* What's a logical and scalable way to structure and keep track of player interactions with a variety of items throughout the scene? - jimi
* Whats the proper way to clamp velocity on an object while still allowing it to jump functionally? Can you clamp velocity in a specific direction / on a vector? ----- Mattias Lambert

# Features

 * I'm struggling to make a scrolling background. Namely, I'm trying to make a scrolling background that scrolls at a rate connected to a global variable "speed" that will be changed by another class. -Parker




