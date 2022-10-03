Every mouse-manipulation related function is called through the static class "Mouse".

# Basic usage

```csharp
// Set the mouse method to use the ddxoft virtual mouse & keyboard driver
Mouse.SetMethodFrom<MouseDD>(); 

// Sets the current position of the cursor
Mouse.SetCursorPos(50, 150); 

// Moves the mouse by 50 pixels relative to its current position
Mouse.Move(50, 50); 

// Will set the cursor position to the center of the given UIElement.
Mouse.SetCursorPos(myButton);

// Will click the left mouse-button with a 1 second delay between pressing & releasing
Mouse.Click(MouseKey.Left, 1); 
```

# Manipulation methods

## mouse_event
`mouse_event` is probably the most basic usermode mouse-manipulation call in existance. In case you are intending of calling it directly, or simply don't need the syscalls to be called directly, you can switch to this method.

```csharp
Mouse.SetMethodFrom<mouse_event>(); 
```


## NtUserSendInput (*default*)
`NtUserSendInput` is what every usermode based mouse-manipulation call ultimately comes down to, all the *documented* calls will eventually go through this function.

The class which holds the exact same name (`NtUserSendInput`) is responsible for implementing a fully managed version of calling this function's machinecode.

**Note: `NtUserSendInput` has 2 seperate classes for Mouse & Keyboard! So the namespaces are different but the functions are called the same!**

Usage:
```csharp
Mouse.SetMethodFrom<NtUserSendInput>(); 
```

## NtUserInjectMouseInput
A more undocumented version of `NtUserSendInput`, unlike mouse_event it **does not** go through `NtUserSendInput` but instead has its own syscall.

You can switch to it like so:
```csharp
Mouse.SetMethodFrom<NtUserInjectMouseInput>(); 
```

## MouseDD
`MouseDD` is the class which implements a kernel based mouse-manipulation-method, which utilizes a public (*signed*) kernel driver to manipulate the mouse *and keyboard*.

You can switch to MouseDD like so:
```csharp 
Mouse.SetMethodFrom<MouseDD>(); 
```