> [!IMPORTANT]
> This repository has been archived and is no longer maintained. The `Shuttle.Core.*` packages have been superseded by the corresponding `Shuttle.*` packages (without the `Core`) where one exists; see the [upgrade guide](https://pendel.co.za/upgrade-v21) for details.

# Shuttle.Core.Json

```
PM> Install-Package Shuttle.Core.Json
```

A `System.Text.Json` implementation of the `ISerializer` interface.

## Usage

``` c#
services.AddJsonSerializer(builder => {
	builder.Options = new JsonSerializerOptions 
	{
	};

	// or

	buidler.Options.option = value;
});
```

The `builder.Options` is of type [JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonserializeroptions?view=net-6.0).