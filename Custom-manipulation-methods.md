Creating your own manipulation-method is easier than it sounds. Every manipulation method implements the same basic interface `IMouseInput` or `IKeyboardInput`.

## Mouse 
To create your own mouse-manipulation-method you simply have to create a new public class and inherit the `IMouseInput`-interface.

Then simply implement the few functions. **For reference you can look at [mouse_event](https://github.com/AVISIX/Inputs.NET/blob/main/src/Inputs/InputMethods/Mouse/MouseEvent.cs), as its a very basic and small implementation!**

Basic template:
```csharp
public class MyMouseMethod : IKeyboardInput
{
    public string Name => "My Mouse Method";

    public bool Press(MouseKey key)
    {
        // add press logic
        return true; // true = succeeded, false = failed 
    }

    public bool Release(MouseKey key)
    {
        // add release logic
        return true; // true = succeeded, false = failed 
    }

    public bool MoveBy(int x, int y)
    {
        // add relative-mouse-moving logic
        return true; // true = succeeded, false = failed 
    }

    public void Dispose()
    {
      // add dispose logic
      // you can add stuff like releasing the held keys, as the library doesn't take care of it
    }

    ~MyMouseMethod() => Dispose();
}
```

## Keyboard
Just like with mouse-manipulation-methods, creating one for the keyboard is just as easy.

You simply have to implement the `IKeyboardInput`-interface. **For reference you can look at [keybd_event](https://github.com/AVISIX/Inputs.NET/blob/main/src/Inputs/InputMethods/Keyboard/KeyboardEvent.cs), as its a very basic and small implementation!**

Basic template:
```csharp
public class MyKeyboardMethod : IKeyboardInput
{
    public string Name => "My Keyboard Method";

    public bool Press(VK key)
    {
        // add press logic
        return true; // true = succeeded, false = failed 
    }

    public bool Release(VK key)
    {
        // add release logic
        return true; // true = succeeded, false = failed 
    }

    public void Dispose()
    {
      // add dispose logic
      // you can add stuff like releasing the held keys, as the library doesn't take care of it
    }

    ~MyMouseMethod() => Dispose();
}
```

## Using your input-method

Thanks to reflection being a thing, using your own manipulation-method is just as easy as creating them!

```csharp
// for mouse
Mouse.SetMethodFrom<MyMouseMethod>();

// for keyboard
Keyboard.SetMethodFrom<MyKeyboardMethod>();
```

