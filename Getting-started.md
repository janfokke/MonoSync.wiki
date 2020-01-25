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
Add synchronization Attributes to your Entities/GameWorld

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

[AddINotifyPropertyChangedInterface]
internal class TestPlayer
{
    [Sync] 
    public int Level { get; set; }

    [Sync] 
    public int Health { get; set; }
}
```

### Step 6
Register the Type id's that should be used for Synchronization

```csharp
var typeEncoder = new TypeEncoder();
typeEncoder.RegisterType<TestGameWorld>(StartingIndexNonReservedTypes);
typeEncoder.RegisterType<TestPlayer>(StartingIndexNonReservedTypes + 1);

// Server-side
_sourceSettings = SyncSourceSettings.Default;
_sourceSettings.TypeEncoder = typeEncoder;

// Client-side
_targetSettings = SyncTargetSettings.Default;
_targetSettings.TypeEncoder = typeEncoder;
```
(`StartingIndexNonReservedTypes` is located at `MonoSync.TypeEncoder.ReservedIdentifiers`)

### Step 7
Create a SyncSourceRoot Server-side
```csharp
var sourceGameWorld = new TestGameWorld();
var syncSourceRoot = new SyncSourceRoot(sourceGameWorld, _sourceSettings);
```
### Step 8
Initial Synchronization to new Clients
```csharp
using (var writeSession = syncSourceRoot.BeginWrite())
{
    byte[] fullSynchronization = writeSession.WriteFull();

    foreach(Client client in _newClients)
    {
        client.SendWorldData(fullSynchronization);
    }

    // Sync existing clients here (See step 10)
    // ...
    // ...
}
```

### Step 9
Receive initial world data Client-Side and create a new `SyncTargetRoot`
```csharp
var syncTargetRoot =  new SyncTargetRoot<TestGameWorld>(fullSynchronization, _targetSettings);
```

### Step 10
Write changes Server-Side
```csharp
using (var writeSession = syncSourceRoot.BeginWrite())
{
    // Sync new clients here (See step 8)
    // ...
    // ...

    SynchronizationPacket changesWithoutTick = writeSession.WriteChanges();
    foreach (var client in clients)
    {
         byte[] changesSynchronization = changesWithoutTick.SetTick(client.Tick);
         client.SendWorldData(changesSynchronization);
    }
}
```

### Step 11
Write changes client-side
```csharp
syncTargetRoot.Read(changesSynchronization);
```