# Go Configuration Library

A shared library for configuration management across the platform's Go services. Thin wrapper around `spf13/viper`.

- Import path: `github.com/paaavkata/go-config` (package `goconfig`).
- Latest tag and consumers: see [../README.md](../README.md).

## Features

- Environment variable management (`AutomaticEnv`, `.`→`_` key replacement, `GetEnv*` free helpers)
- Configuration file loading (`LoadFromFile`, format auto-detected by viper from the file extension)
- Required-key validation
- Default values
- Type-safe getters (`GetString`, `GetInt`, `GetBool`, `GetStringSlice`, `GetFloat64`)

## Usage

```go
import goconfig "github.com/paaavkata/go-config"

// Create a new configuration
config := goconfig.NewConfig()

// Load configuration from file (optional; format inferred from extension)
err := config.LoadFromFile("config.yaml")
if err != nil {
    log.Fatal(err)
}

// Get configuration values
dbUri := config.GetString("DB_URI")
port := config.GetInt("APP_PORT")

// Set configuration values
config.Set("KEY", "value")

// Validate required configuration keys are set
err = config.Validate([]string{"DB_URI", "APP_PORT"})
if err != nil {
    log.Fatal(err)
}
```

## API surface

- `NewConfig() *Config`
- `(*Config) LoadFromFile(path string) error`
- `(*Config) GetString/GetInt/GetBool/GetStringSlice/GetFloat64(key string) ...`
- `(*Config) Set(key string, value interface{})`
- `(*Config) SetDefault(key string, value interface{})`
- `(*Config) IsSet(key string) bool`
- `(*Config) AllSettings() map[string]interface{}`
- `(*Config) BindEnv(input ...string) error`
- `(*Config) Validate(required []string) error` — returns an error naming the first required key that is not set
- Package-level helpers: `GetEnv`, `GetEnvInt`, `GetEnvBool`, `GetEnvStringSlice`, `GetEnvFloat64` (each takes a default value)

There is no configurable env-var prefix or pluggable file-format registry — `LoadFromFile` just delegates to viper's `SetConfigFile`/`ReadInConfig`, which infers the format from the file's extension.
