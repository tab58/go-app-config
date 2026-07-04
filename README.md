# go-app-config

Generic config loader for Go apps. Thin wrapper around [Viper](https://github.com/spf13/viper): binds environment variables from struct tags, reads an optional config file, and unmarshals everything into your typed config struct.

## Install

```bash
go get github.com/tab58/go-app-config
```

## Usage

Define a config struct with `mapstructure` tags, then call `Load`:

```go
package main

import (
	"log"

	config "github.com/tab58/go-app-config"
)

type Config struct {
	Port      int            `mapstructure:"PORT"`
	AppMode   config.AppMode `mapstructure:"APP_MODE"`
	DBURL     string         `mapstructure:"DATABASE_URL" sensitive:"true"`
	JWTSecret string         `mapstructure:"JWT_SECRET" sensitive:"true"`
}

func main() {
	var cfg Config
	if err := config.Load(&cfg); err != nil {
		log.Fatal(err)
	}
	// cfg is now populated from env vars / config file
}
```

Each `mapstructure` tag is bound to the environment variable of the same name, so `PORT=8080 APP_MODE=production ./app` just works.

To also read from a config file, configure Viper before calling `Load`:

```go
viper.SetConfigName("config")
viper.SetConfigType("yaml")
viper.AddConfigPath(".")
```

Environment variables take precedence over file values.

## Redacting secrets

`Load` logs the resolved config as JSON. Tag any field `sensitive:"true"` and it gets redacted in that output: string secrets show only their last 5 characters (`*****ab1de`), secrets of 5 characters or fewer — and all non-string secrets — are fully masked as `*****`. Redaction recurses into nested structs (including pointers), so tags on inner fields apply too.

```
config:  {"PORT":8080,"APP_MODE":"production","DATABASE_URL":"*****mydb1","JWT_SECRET":"*****ab1de"}
```

## API

- `Load[T any](cfg *T) error` — binds env vars for every `mapstructure`-tagged field, reads the config file (if configured), and unmarshals into `cfg`. Returns an error if `cfg` is not a struct pointer or unmarshaling fails. Prints the resolved config as JSON on success.
- `AppMode` — string type for the application run mode, with constants `AppModeDevelopment` (`"development"`) and `AppModeProduction` (`"production"`).

## Notes

- Only top-level struct fields are bound to env vars; nested structs are not walked.
- `Load` logs the resolved config to stdout — tag secret fields `sensitive:"true"` or expect them in your logs.
