### Step 1 
Add this repository as a submodule:

`git submodule add https://github.com/janfokke/MonoSync.git`

`git submodule update --init`

### Step 2
add a reference to `MonoSync.csproj`

### Step 4 (Optional but recommended)
Install  [Fody/PropertyChanged](https://github.com/Fody/PropertyChanged) 

MonoSync tracks changed, using the `INotifyPropertyChanged.PropertyChanged` event.
And [Fody/PropertyChanged](https://github.com/Fody/PropertyChanged) automatically injects code which raises the PropertyChanged event, into property setters of classes which implement INotifyPropertyChanged.

### Step 5
```csharp
[AddINotifyPropertyChangedInterface]
internal class TestGameWorld
{
    [Sync]
    public ObservableDictionary<string, TestPlayer> Players { get; set; } =
        new ObservableDictionary<string, TestPlayer>();

    [Sync] 
    public int RandomIntProperty { get; set; }
}
```
