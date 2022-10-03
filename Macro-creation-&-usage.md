As extra feature of Inputs.NET, it also has dedicated macro recording & playing classes (*keyboard only currently*). 

All macros are recorded using WinApi-hooks and played back using your own event handlers.

The classes are:
- `KeyboardMacroPlayer` (*the player for the keyboard macros*)
- `KeyboardMacroRecorder` (*the recorder for the keyboard macros*)
- `KeyMacro` (*a single key record*)
- `KeyMacroCollection` (*a collection of key records*)

## Recording

```csharp

// create a new recorder object (always allocate this on the heap!)
KeyboardMacroRecorder recorder = new KeyboardMacroRecorder();

// start the recording
recorder.Start();

// stop the recording
recorder.Stop();

// save the record to a file
recorder.SaveToFile(@"my_epic_path\myfile.macro"); // any extension works

// for more functionality, you can also use the functions from the `RecordCollection`-object.
var jsonString = recorder.RecordCollection.ToJson();
```

**Please Note: Always try to allocate the `KeyboardMacroRecorder` object on the heap! As property of your class or such. If you don't do this, the hook associated to the object will freeze your entire system for a few seconds! This happens because when you interrupt the threads "flow", which will also interrupt your mouse or keyboard.**

## Playing

Before we can start playing our recording, we must first load it from a file (*or json-string, whatever fits your needs*):
```csharp
var macro = new KeyMacroCollection();

// load it from a file
macro.FromFile(@"our_epic_macro_path/someMacro.macro");

// load it from a json string
macro.FromString(myMacroJsonObject);
```

Once we have loaded the macro we want to play, we must create our player:
```csharp
// create our player object
KeyboardMacroPlayer player = new KeyboardMacroPlayer(macro);

// the player has a bunch of events. We only care about 2 in this case.
player.OnKeyDown += new KeyboardPlayerHandler((VK key) => {
   // some key down logic, you can just use the Keyboard object for this.
   Keyboard.Press(key);
});

player.OnKeyUp += new KeyboardPlayerHandler((VK key) => {
   // some key release logic, you can just use the Keyboard object for this as well.
   Keyboard.Release(key);
});

// play our recording
player.Play(); // playing is done in a seperate thread!

// pause the playback
player.Pause(); // simply call play again to resume it 

// stop the playback
player.Stop();

```