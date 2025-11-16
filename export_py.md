# export.py

The `export()` function is invoked to export the configured exportables.

## Import Path

`scad_export.export.export`

## Export Parameters

|Field Name|Type|Default|Description|
|-|-|-|-|
|exportables|`Folder`|`N/A` (Required)|A [Folder](exportable_py#folder) containing other [exportables](exportable_py) to export.|
|config|[ExportConfig](export_config_py)|An [ExportConfig](export_config_py) instance without additional parameters set.|System configuration and default values to use when exporting.|
