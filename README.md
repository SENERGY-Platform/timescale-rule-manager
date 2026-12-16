# timescale-rule-manager

<a href="https://github.com/SENERGY-Platform/timescale-rule-manager/actions/workflows/dev.yml" rel="nofollow">
    <img src="https://github.com/SENERGY-Platform/timescale-rule-manager/actions/workflows/dev.yml/badge.svg?branch=dev" alt="Dev Tests" />
</a>

<a href="https://github.com/SENERGY-Platform/timescale-rule-manager/actions/workflows/prod.yml" rel="nofollow">
    <img src="https://github.com/SENERGY-Platform/timescale-rule-manager/actions/workflows/prod.yml/badge.svg?branch=master" alt="Prod Tests" />
</a>

## Templates

`TableInfo.NumericColumns` tells a template which columns are numeric (`smallint`, `integer`, `bigint`, `real`, `double precision`, `numeric`). Example, inside `{{range ... slice .Columns 1}}`:

```
{{if index $.NumericColumns .}}"{{.}}" <> 0{{else}}"{{.}}" IS NOT NULL{{end}}
```
