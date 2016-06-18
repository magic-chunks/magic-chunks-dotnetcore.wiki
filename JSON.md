**Magic Chunks** allow you to transform [JSON](https://wikipedia.org/wiki/JSON) files.

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```

To address items in JSON files just point element path with `/` separator, for example − `Logging/LogLevel/System`.
