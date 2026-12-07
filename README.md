![Laravel Go LGPD Retention](banners/laravel-go-lgpd-retention.png)

# Laravel Go LGPD Retention

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-go-lgpd-retention?style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-lgpd-retention/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-go-lgpd-retention/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-lgpd-retention/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-go-lgpd-retention?style=flat-square)](LICENSE.md)

LGPD retention (art. 15 and 16) for [Laravel for Go](https://go.laravel.com): once a column's retention period ends, anonymize it with its own strategy (`Keep` columns are nullified: the legal duty to keep them ended too). Runs daily; tombstones make it idempotent and let `lgpd:retention-reapply` erase data a backup restore brought back. The work is the [laravel-go-privacy](https://github.com/jeffersongoncalves/laravel-go-privacy) engine's, over the retention periods declared with [laravel-go-lgpd](https://github.com/jeffersongoncalves/laravel-go-lgpd).

Go port of [jeffersongoncalves/laravel-lgpd-retention](https://github.com/jeffersongoncalves/laravel-lgpd-retention).

> Laravel for Go is in beta (0.x). This module follows it and may break with it until 1.0.

## Installation

```bash
go get github.com/jeffersongoncalves/laravel-go-lgpd-retention
```

```go
import (
	"github.com/jeffersongoncalves/laravel-go-lgpd"
	"github.com/jeffersongoncalves/laravel-go-lgpd-retention"
	"github.com/jeffersongoncalves/laravel-go-privacy"
)

laravel.Options{
	Packages: []laravel.Package{
		lgpd.New(func(cfg *privacy.Config) {
			cfg.Models = []privacy.Model{{Name: "Customer", Table: "customers", Fields: []privacy.Field{
				{Column: "name", Anonymize: privacy.Mask, Retention: privacy.Years(1)},
				{Column: "tax_id", Anonymize: privacy.Keep, Retention: privacy.Years(5)}, // fiscal duty
			}}}
		}),
		lgpdretention.New(), // lgpd:retention daily
	},
}
```

Periods count from the model's `RetentionStart` column (`created_at` by default).

## Usage

```bash
your-app lgpd:retention --dry-run   # Customer.name (1y): would anonymize 1
your-app lgpd:retention
your-app lgpd:retention-reapply     # after restoring a backup
```

```go
report, err := lgpdretention.Run(ctx, false) // []privacy.RetentionRow{Model, Column, Retention, Records}
n, err := lgpdretention.Reapply(ctx)
```

Errors come back as `error` (no hash key, query errors). Differences from the PHP package: no events or notifications; the engine does the work.

## Testing

```bash
go test ./...
```

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
