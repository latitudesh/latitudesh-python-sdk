# FailureReason

Why the endpoint is `degraded` or `failed`

## Example Usage

```python
from latitudesh_python_sdk.models import FailureReason

value = FailureReason.RETRIES_EXHAUSTED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `RETRIES_EXHAUSTED` | retries_exhausted   |
| `NO_GPU_SIZING`     | no_gpu_sizing       |
| `REPLICA_LOST`      | replica_lost        |
| `NO_CAPACITY`       | no_capacity         |
| `MODEL_UNAVAILABLE` | model_unavailable   |