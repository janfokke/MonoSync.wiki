### Step 1

Create a FieldSerializer for the Type that you want to Synchronize

```csharp
public class Vector2Serializer : FieldSerializer<Vector2>
{
    public override bool CanInterpolate => true;

    public override void Serialize(Vector2 value, ExtendedBinaryWriter writer)
    {
        writer.Write(value.X);
        writer.Write(value.Y);
    }

    public override void Deserialize(ExtendedBinaryReader reader, Action<Vector2> valueFixup)
    {
        float x = reader.ReadSingle();
        float y = reader.ReadSingle();
        valueFixup(new Vector2(x, y));
    }

    
    //When implementing Interpolate, make sure to also override CanInterpolate to return true.
    public override Vector2 Interpolate(Vector2 source, Vector2 target, float factor)
    {
        var tmp = new Vector2
        {
            X = source.X + (target.X - source.X) * factor,
            Y = source.Y + (target.Y - source.Y) * factor
        };
        return tmp;
    }
}
```

### Step 2
Create a FieldSerializerResolver class and add your own serializer(s)

```csharp
public class YourGameFieldSerializers : FieldSerializerResolver
{
    public YourGameFieldSerializers (IReferenceResolver referenceResolver) : base(referenceResolver)
    {
        AddSerializer(new Vector2Serializer());
    }
}
```

### Step 3
Register the TypeId for the Type that you want to Synchronize

```csharp
public class YourGameTypeEncoder : TypeEncoder
{
    public YourGameTypeEncoder()
    {
       int typeId = ReservedIdentifiers.StartingIndexNonReservedTypes;
       RegisterType<Vector2>(typeId++);
    }
}
```

### Step 4
Wrap it up

**Client-Side**
```csharp
var settings = SyncTargetSettings.Default;
settings.TypeEncoder = new YourGameTypeEncoder();
settings.FieldDeserializerResolverFactory = new YourGameFieldSerializerFactory();
_gameWorldSyncRoot = new SyncTargetRoot<Map>(worldData, settings);
```

**Server-Side**
```csharp
var settings = SyncSourceSettings.Default;
settings.TypeEncoder = new YourGameTypeEncoder();
settings.FieldDeserializerResolverFactory = new YourGameFieldSerializerFactory();
_gameWorldSyncSourceRoot = new SyncSourceRoot(YourGameWorld, settings);
```