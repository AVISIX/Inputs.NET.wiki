Every (*built-in*) keyboard-manipulation related function is called through the static class "Keyboard".

# Basic usage

```csharp
// Set the keyboard method to use the undocumented "NtUserInjectKeyboardInput"-function
Keyboard.SetMethodFrom<NtUserInjectKeyboardInput>(); 

// Click the "W"-key with a 1 second delay between pressing & releasing
Keyboard.Click(VK.KEY_W, 1); 
```

# Manipulation methods

## keybd_event
`keybd_event` is probably the most basic usermode keyboard-manipulation call in existance. In case you are intending of calling it directly, or simply don't need the syscalls to be called directly, you can switch to this method.

```csharp
Keyboard.SetMethodFrom<keybd_event>(); 
```

## NtUserSendInput (*default*)
`NtUserSendInput` is what every usermode based mouse-manipulation call ultimately comes down to, all the *documented* calls will eventually go through this function.

The class which holds the exact same name (`NtUserSendInput`) is responsible for implementing a fully managed version of calling this function's machinecode.

**Note: `NtUserSendInput` has 2 seperate classes for Mouse & Keyboard! So the namespaces are different but the functions are called the same!**

Usage:
```csharp
Keyboard.SetMethodFrom<NtUserSendInput >(); 
```

## NtUserInjectKeyboardInput
A more undocumented version of `NtUserSendInput`, unlike keybd_event it **does not** go through `NtUserSendInput` but instead has its own syscall.

You can switch to it like so:
```csharp
Keyboard.SetMethodFrom<NtUserInjectKeyboardInput>(); 
```

## KeyboardDD
`KeyboardDD` is the class which implements a kernel based mouse-manipulation-method, which utilizes a public (*signed*) kernel driver to manipulate the keyboard *and mouse.*

You can switch to KeyboardDDlike so:
```csharp 
Keyboard.SetMethodFrom<KeyboardDD>(); 
```