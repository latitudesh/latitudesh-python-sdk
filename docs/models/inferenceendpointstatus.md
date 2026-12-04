# InferenceEndpointStatus

Where the endpoint is in its lifecycle

## Example Usage

```python
from latitudesh_python_sdk.models import InferenceEndpointStatus

value = InferenceEndpointStatus.PROVISIONING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `PROVISIONING` | provisioning   |
| `RUNNING`      | running        |
| `DEGRADED`     | degraded       |
| `FAILED`       | failed         |