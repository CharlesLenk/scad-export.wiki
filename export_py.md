# export.py

The `export()` function is invoked to export the configured exportables.

## Import Path

`scad_export.export.export`

## Export Parameters

|Field Name|Type|Default|Description|
|-|-|-|-|
|exportables|`Folder`|`N/A` (Required)|A [Folder](#folder) containing other [exportables](#exportablepy) to export.|
|config|[ExportConfig](#exportconfig)|An [ExportConfig](#exportconfig) instance without additional parameters set.|System configuration and default values to use when exporting.|
