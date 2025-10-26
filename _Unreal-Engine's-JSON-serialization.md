In order to use the visualizations involved with the LaserGraph framework, you should first understand how Unreal Engine's JSON serialization works. This page assumes you have a basic understanding of Unreal Engine C++ (including UObject and UStruct) and modules. Please check the (official Unreal Engine resources)[https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-cpp-quick-start] and search for additional online resources, if you are unsure of this area.

Serialization can be achieved in UE blueprints with the (JSON Blueprint library)[https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/JsonBlueprintUtilities/UJsonBlueprintFunctionLibrary] as well, and the examples shown below will work identical with this library's functions.

# Serialization in Unreal Engine

Unreal Engine supports USTRUCT serialization with the help of the `Json` and `JsonUtilities` modules, which can be added into your project or plugin in the Private/PublicDependencyModuleNames array of the `*.Build.cs` file. Please refer to official Unreal Engine resources linked above for more information about the `Build.cs` file.

## UStruct serialization

### UStruct structure

### serialization

To serialize Ustructs, we can use functions included in `JsonObjectConverter.h` which should be able to be included after including the Json modules. For a complete list of the functions available with the JsonObjectConverter, click (here)[https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/JsonUtilities/FJsonObjectConverter].

For information on UStructs, see (here)[https://dev.epicgames.com/documentation/en-us/unreal-engine/structs-in-unreal-engine]. UStructs which are `BlueprintType` can be used in blueprints, and any existing struct visible in blueprints is already `BlueprintType`. For performing UStruct serialization in blueprints, see the JSON blueprint library documentation, linked above.

Below is a snippet of code showing how we serialize match data in The Laser Games, stored as a UStruct:

```
FString UGameTypeDataComponentBase::GetMatchDataJSON()
{
	FJsonObjectWrapper root;
	TSharedPtr<FJsonObject> match = FJsonObjectConverter::UStructToJsonObject<FMatchData>(matchData);
	root.JsonObject->SetObjectField("MatchData", match);
	return root.JsonString;
}
```

In the code snippet above, we create a root `FJsonObjectWrapper`, which is a blueprint-compatible wrapper containing the `FJsonObject` we store data to. We then converte the `matchData` struct into an `FJsonObject` struct with the `FJsonObjectConverter::UStructToJsonObject` function. Then, we store the JSON object into the root via `JsonObject->SetObjectField`, and return the JSON struct in string format. The output will look something like this (with formatting applied):

```
{
    "MatchData": {
        //variables in the matchData object
    }
}
```