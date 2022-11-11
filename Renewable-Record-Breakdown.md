This document will discuss the purpose of each field inside the renewable record.

```go
type RenewableRecord struct {
	Id             string  `json:"id"`
	RequestId      string  `json:"request_id"`
	AwsRegion      string  `json:"aws_region"`
	Region         string  `json:"region"`
	Duration       uint16  `json:"duration"`
	BilledDuration uint16  `json:"billed_duration"`
	MemorySize     uint16  `json:"memory_size"`
	MaxMemoryUsed  uint16  `json:"max_memory_used"`
	InitDuration   uint16  `json:"init_duration"`
	Intensity      uint16  `json:"intensity"`
	Electricity    float64 `json:"electricity"`
	Carbon         float64 `json:"carbon"`
	Function       string  `json:"function"`
	Path           string  `json:"path"`
	Called         bool    `json:"called"`
	Organization   string  `json:"organization"`
	Repository     string  `json:"repository"`
	Service        string  `json:"service"`
	Resource       string  `json:"resource"`
}
```

| Field  | Description | Unit |
| ------------- | ------------- |--------|
| Id  | Unique GUID  ||
| RequestId  | Unique request ID  ||
| Region  | HEDGE region  | |
| AwsRegion | AWS Region | |
| Duration | How long the lambda ran | ms |
| BilledDuration | The amount of time billed for lambda execution | ms |
| MemorySize | Amount of memory allocated for function. | mb |
| MaxMemoryUsed | Maximum of memory the function execution actually used | mb |
| InitDuration | Amount of time lambda to initially start-up | ms |
| Intensity | Energy grid intensity inside executed region | g/kWh
| Electricity | The amount of electricity used to execute lambda | kWh |
| Carbon | The amount of carbon emitted by function execution with respect to duration, intensity, memory | @todo |