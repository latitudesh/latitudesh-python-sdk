# ObjectStorageAccessKeyPayloadStorageClass

Backend storage tier. `standard` provisions the key on Wasabi; `high_performance` provisions it on VAST.

## Example Usage

```python
from latitudesh_python_sdk.models import ObjectStorageAccessKeyPayloadStorageClass

value = ObjectStorageAccessKeyPayloadStorageClass.STANDARD
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `STANDARD`         | standard           |
| `HIGH_PERFORMANCE` | high_performance   |