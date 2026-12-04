# latitudesh-python-sdk

Developer-friendly & type-safe Python SDK specifically catered to leverage *latitudesh-python-sdk* API.

<div align="left">
    <a href="https://www.speakeasy.com/?utm_source=latitudesh-python-sdk&utm_campaign=python"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>


<!-- Start Summary [summary] -->
## Summary

Latitude.sh API: The Latitude.sh API is a RESTful API to manage your Latitude.sh account. It allows you to perform the same actions as the Latitude.sh dashboard.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [latitudesh-python-sdk](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#latitudesh-python-sdk)
  * [SDK Installation](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#sdk-installation)
  * [IDE Support](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#ide-support)
  * [SDK Example Usage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#sdk-example-usage)
  * [Authentication](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#authentication)
  * [Available Resources and Operations](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#available-resources-and-operations)
  * [Pagination](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#pagination)
  * [Retries](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#retries)
  * [Error Handling](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#error-handling)
  * [Server Selection](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#server-selection)
  * [Custom HTTP Client](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#custom-http-client)
  * [Resource Management](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#resource-management)
  * [Debugging](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#debugging)
* [Development](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#development)
  * [Maturity](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#maturity)
  * [Contributions](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#contributions)

<!-- End Table of Contents [toc] -->

> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with either *pip* or *poetry* package managers.

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install git+https://github.com/latitudesh/latitudesh-python-sdk.git
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add git+https://github.com/latitudesh/latitudesh-python-sdk.git
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from latitudesh-python-sdk python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.9"
# dependencies = [
#     "latitudesh-python-sdk",
# ]
# ///

from latitudesh_python_sdk import Latitudesh

sdk = Latitudesh(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

### uv

*uv* is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools. It's recommended for its speed and modern Python tooling capabilities.

```bash
uv add latitudesh-python-sdk
```

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install latitudesh-python-sdk
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add latitudesh-python-sdk
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from latitudesh-python-sdk python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.10"
# dependencies = [
#     "latitudesh-python-sdk",
# ]
# ///

from latitudesh_python_sdk import Latitudesh

sdk = Latitudesh(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```python
# Synchronous Example
from latitudesh_python_sdk import Latitudesh
import os


with Latitudesh(
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.api_keys.list()

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
from latitudesh_python_sdk import Latitudesh
import os

async def main():

    async with Latitudesh(
        bearer=os.getenv("LATITUDESH_BEARER"),
    ) as latitudesh:

        res = await latitudesh.api_keys.list_async()

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name     | Type   | Scheme  | Environment Variable |
| -------- | ------ | ------- | -------------------- |
| `bearer` | apiKey | API key | `LATITUDESH_BEARER`  |

To authenticate with the API the `bearer` parameter must be set when initializing the SDK client instance. For example:
```python
from latitudesh_python_sdk import Latitudesh
import os


with Latitudesh(
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.api_keys.list()

    # Handle response
    print(res)

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [ApiKeys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/apikeyssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/apikeyssdk/README.md#list) - List API keys
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/apikeyssdk/README.md#create) - Create API key
* [regenerate](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/apikeyssdk/README.md#regenerate) - Rotate API key
* [delete](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/apikeyssdk/README.md#delete) - Delete API key
* [update_api_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/apikeyssdk/README.md#update_api_key) - Update API key settings

### [BaselinesPreview](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/baselinespreview/README.md)

* [get_baselines](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/baselinespreview/README.md#get_baselines) - List baselines
* [create_baseline](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/baselinespreview/README.md#create_baseline) - Create baseline
* [get_baseline](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/baselinespreview/README.md#get_baseline) - Retrieve baseline
* [destroy_baseline](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/baselinespreview/README.md#destroy_baseline) - Delete baseline

### [Billing](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/billing/README.md)

* [list_usage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/billing/README.md#list_usage) - Retrieve billing usage

### [BlockStorage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md)

* [list_volumes](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#list_volumes) - List volumes
* [create_volume](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#create_volume) - Create volume
* [retrieve_volume](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#retrieve_volume) - Retrieve volume
* [delete_volume](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#delete_volume) - Delete volume
* [update_volume](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#update_volume) - Update volume
* [~~mount_volume~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#mount_volume) - Mount volume (deprecated) :warning: **Deprecated**
* [map_volume](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#map_volume) - Map volume
* [unmap_volume](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/blockstorage/README.md#unmap_volume) - Unmap volume

### [Clusters](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md)

* [get_project_cluster_requirements](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#get_project_cluster_requirements) - Get cluster requirements
* [update_project_cluster_requirements](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#update_project_cluster_requirements) - Change cluster requirements
* [sign_project_cluster_requirements](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#sign_project_cluster_requirements) - Sign cluster requirements
* [get_project_cluster_requirement_signoffs](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#get_project_cluster_requirement_signoffs) - List cluster requirement sign-offs
* [get_project_cluster_node_groups](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#get_project_cluster_node_groups) - List cluster node groups
* [create_project_cluster_node_group](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#create_project_cluster_node_group) - Create a cluster node group
* [delete_project_cluster_node_group](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#delete_project_cluster_node_group) - Delete a cluster node group
* [update_project_cluster_node_group](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/clusters/README.md#update_project_cluster_node_group) - Update a cluster node group

### [ElasticIps](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md)

* [list_elastic_ips](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#list_elastic_ips) - List Elastic IPs
* [create_elastic_ip](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#create_elastic_ip) - Create an Elastic IP
* [get_elastic_ip](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#get_elastic_ip) - Retrieve an Elastic IP
* [delete_elastic_ip](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#delete_elastic_ip) - Release an Elastic IP
* [update_elastic_ip](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#update_elastic_ip) - Move an Elastic IP
* [list_elastic_ip_bgp_sessions](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#list_elastic_ip_bgp_sessions) - List BGP sessions
* [create_elastic_ip_bgp_session](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#create_elastic_ip_bgp_session) - Create a BGP session
* [get_elastic_ip_bgp_session](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#get_elastic_ip_bgp_session) - Retrieve a BGP session
* [delete_elastic_ip_bgp_session](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/elasticipssdk/README.md#delete_elastic_ip_bgp_session) - Delete a BGP session

### [Events](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/eventssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/eventssdk/README.md#list) - List events

### [FilesystemStorage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md)

* [create_filesystem](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#create_filesystem) - Create filesystem
* [list_filesystems](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#list_filesystems) - List filesystems
* [delete_filesystem](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#delete_filesystem) - Delete filesystem
* [update_filesystem](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#update_filesystem) - Update filesystem
* [get_filesystem_attachment](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#get_filesystem_attachment) - Get filesystem attachment
* [attach_filesystem](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#attach_filesystem) - Attach filesystem to server
* [detach_filesystem](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/filesystemstorage/README.md#detach_filesystem) - Detach filesystem from server

### [Firewalls](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md)

* [get_all_firewall_assignments](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#get_all_firewall_assignments) - List firewall assignments
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#create) - Create firewall
* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#list) - List firewalls
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#get) - Retrieve firewall
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#update) - Update firewall
* [delete](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#delete) - Delete firewall
* [assign](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#assign) - Assign server to firewall
* [list_assignments](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#list_assignments) - Firewall assignments
* [delete_assignment](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/firewallssdk/README.md#delete_assignment) - Delete assignment

### [Inference](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md)

* [get_inference_models](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#get_inference_models) - List available inference models
* [get_inference_api_keys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#get_inference_api_keys) - List inference API keys
* [post_inference_api_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#post_inference_api_key) - Create an inference API key
* [delete_inference_api_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#delete_inference_api_key) - Revoke an inference API key
* [get_inference_usage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#get_inference_usage) - Get inference usage for a project
* [get_inference_endpoints](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#get_inference_endpoints) - List dedicated inference endpoints
* [post_inference_endpoint](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#post_inference_endpoint) - Order a dedicated inference endpoint
* [get_inference_endpoint](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#get_inference_endpoint) - Retrieve a dedicated inference endpoint
* [delete_inference_endpoint](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#delete_inference_endpoint) - Delete a dedicated inference endpoint
* [patch_inference_endpoint](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/inference/README.md#patch_inference_endpoint) - Scale a dedicated inference endpoint

### [IpAddresses](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/ipaddressessdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/ipaddressessdk/README.md#list) - List IPs
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/ipaddressessdk/README.md#get) - Retrieve an IP

### [~~KubernetesClusters~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md)

* [~~list_kubernetes_clusters~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#list_kubernetes_clusters) - List Kubernetes Clusters :warning: **Deprecated**
* [~~create_kubernetes_cluster~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#create_kubernetes_cluster) - Create a Kubernetes Cluster :warning: **Deprecated**
* [~~list_kubernetes_available_versions~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#list_kubernetes_available_versions) - List Available Kubernetes Versions :warning: **Deprecated**
* [~~get_kubernetes_cluster~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#get_kubernetes_cluster) - Get a Kubernetes Cluster :warning: **Deprecated**
* [~~delete_kubernetes_cluster~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#delete_kubernetes_cluster) - Delete a Kubernetes Cluster :warning: **Deprecated**
* [~~update_kubernetes_cluster~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#update_kubernetes_cluster) - Update Kubernetes Cluster :warning: **Deprecated**
* [~~get_kubernetes_cluster_kubeconfig~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/kubernetesclusterssdk/README.md#get_kubernetes_cluster_kubeconfig) - Get Kubernetes Cluster Kubeconfig :warning: **Deprecated**

### [Lks](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md)

* [list_lks_clusters](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#list_lks_clusters) - List LKS clusters
* [create_lks_cluster](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#create_lks_cluster) - Create an LKS cluster
* [get_lks_cluster](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#get_lks_cluster) - Get an LKS cluster
* [delete_lks_cluster](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#delete_lks_cluster) - Delete an LKS cluster
* [update_lks_cluster](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#update_lks_cluster) - Update an LKS cluster
* [get_lks_cluster_kubeconfig](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#get_lks_cluster_kubeconfig) - Get the cluster kubeconfig
* [list_lks_node_pools](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#list_lks_node_pools) - List node pools
* [create_lks_node_pool](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#create_lks_node_pool) - Create a node pool
* [get_lks_node_pool](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#get_lks_node_pool) - Get a node pool
* [delete_lks_node_pool](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#delete_lks_node_pool) - Delete a node pool
* [update_lks_node_pool](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#update_lks_node_pool) - Update a node pool
* [list_lks_nodes](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#list_lks_nodes) - List nodes
* [list_lks_available_versions](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#list_lks_available_versions) - List available Kubernetes versions
* [list_lks_sites](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#list_lks_sites) - List sites available for LKS
* [list_lks_allocatable_servers](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/lks/README.md#list_lks_allocatable_servers) - List servers that can join an allocated node pool

### [ManagedDatabases](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md)

* [show_managed_database_metrics](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#show_managed_database_metrics) - Show managed database metrics
* [list_managed_databases](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#list_managed_databases) - List managed databases
* [~~create_managed_database~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#create_managed_database) - Create a managed database :warning: **Deprecated**
* [show_managed_database](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#show_managed_database) - Show a managed database
* [destroy_managed_database](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#destroy_managed_database) - Destroy a managed database
* [update_managed_database](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#update_managed_database) - Update a managed database
* [list_managed_database_backups](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/manageddatabasessdk/README.md#list_managed_database_backups) - List managed database backups

### [MarketplaceApps](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/marketplaceappssdk/README.md)

* [list_marketplace_apps](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/marketplaceappssdk/README.md#list_marketplace_apps) - List marketplace apps
* [get_marketplace_app](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/marketplaceappssdk/README.md#get_marketplace_app) - Retrieve a marketplace app

### [ObjectStorage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md)

* [get_storage_usage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_usage) - List storage usage
* [get_storage_access_keys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_access_keys) - List access keys
* [post_storage_access_keys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#post_storage_access_keys) - Create access key
* [delete_storage_access_keys_username](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#delete_storage_access_keys_username) - Delete access key
* [get_storage_bucket_access_keys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_bucket_access_keys) - List bucket access keys
* [get_storage_buckets](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_buckets) - List buckets
* [post_storage_buckets](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#post_storage_buckets) - Create bucket
* [get_storage_bucket](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_bucket) - Retrieve bucket
* [delete_storage_buckets](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#delete_storage_buckets) - Delete bucket
* [patch_storage_buckets](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#patch_storage_buckets) - Update bucket
* [get_storage_bucket_lifecycle_rules](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_bucket_lifecycle_rules) - List lifecycle rules
* [post_storage_bucket_lifecycle_rules](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#post_storage_bucket_lifecycle_rules) - Create lifecycle rule
* [get_storage_bucket_lifecycle_rule](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_bucket_lifecycle_rule) - Retrieve lifecycle rule
* [delete_storage_bucket_lifecycle_rule](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#delete_storage_bucket_lifecycle_rule) - Delete lifecycle rule
* [patch_storage_bucket_lifecycle_rule](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#patch_storage_bucket_lifecycle_rule) - Update lifecycle rule
* [get_storage_bucket_metrics](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/objectstorage/README.md#get_storage_bucket_metrics) - Retrieve bucket metrics

### [OperatingSystems](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/operatingsystemssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/operatingsystemssdk/README.md#list) - List operating systems

### [Plans](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#list) - List plans
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#get) - Retrieve plan
* [list_bandwidth](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#list_bandwidth) - List bandwidth plans
* [update_bandwidth](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#update_bandwidth) - Update bandwidth packages
* [list_storage](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#list_storage) - List storage plans
* [get_lks_plans](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#get_lks_plans) - List LKS plans
* [list_vm_plans](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#list_vm_plans) - List VM plans
* [get_managed_database_plans](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/planssdk/README.md#get_managed_database_plans) - List managed database plans

### [PrivateNetworks](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#list) - List VLANs
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#create) - Create VLAN
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#update) - Update VLAN
* [delete_virtual_network](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#delete_virtual_network) - Delete VLAN
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#get) - Retrieve VLAN
* [list_assignments](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#list_assignments) - List VLAN assignments
* [assign](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#assign) - Assign VLAN
* [remove_assignment](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/privatenetworks/README.md#remove_assignment) - Delete VLAN assignment

### [Projects](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/projectssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/projectssdk/README.md#list) - List projects
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/projectssdk/README.md#create) - Create project
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/projectssdk/README.md#update) - Update project
* [delete](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/projectssdk/README.md#delete) - Delete project
* [get_project](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/projectssdk/README.md#get_project) - Retrieve project

### [PublicNetworks](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/publicnetworkssdk/README.md)

* [get_public_networks](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/publicnetworkssdk/README.md#get_public_networks) - List networks
* [create_public_network](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/publicnetworkssdk/README.md#create_public_network) - Create a network
* [get_public_network](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/publicnetworkssdk/README.md#get_public_network) - Retrieve a network
* [destroy_public_network](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/publicnetworkssdk/README.md#destroy_public_network) - Delete a network
* [update_public_network_ip](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/publicnetworkssdk/README.md#update_public_network_ip) - Update a network IP

### [Regions](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/regionssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/regionssdk/README.md#list) - List regions
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/regionssdk/README.md#get) - Retrieve region

### [Roles](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/roles/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/roles/README.md#list) - List roles
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/roles/README.md#get) - Retrieve role

### [SandboxesPreview](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sandboxespreview/README.md)

* [get_sandboxes](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sandboxespreview/README.md#get_sandboxes) - List sandboxes
* [create_sandbox](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sandboxespreview/README.md#create_sandbox) - Create sandbox
* [get_sandbox](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sandboxespreview/README.md#get_sandbox) - Retrieve sandbox
* [destroy_sandbox](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sandboxespreview/README.md#destroy_sandbox) - Delete sandbox
* [exec_sandbox](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sandboxespreview/README.md#exec_sandbox) - Run a command in a sandbox

### [Servers](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#list) - List servers
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#create) - Create server
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#get) - Retrieve server
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#update) - Update server
* [delete](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#delete) - Remove server
* [get_deploy_config](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#get_deploy_config) - Retrieve deploy config
* [update_deploy_config](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#update_deploy_config) - Update deploy config
* [lock](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#lock) - Lock server
* [unlock](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#unlock) - Unlock server
* [create_out_of_band_connection](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#create_out_of_band_connection) - Create out-of-band connection
* [list_out_of_band_connections](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#list_out_of_band_connections) - List out-of-band connections
* [actions](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#actions) - Run power action
* [create_ipmi_session](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#create_ipmi_session) - Create IPMI credentials
* [start_rescue_mode](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#start_rescue_mode) - Put server in rescue mode
* [exit_rescue_mode](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#exit_rescue_mode) - Exits rescue mode
* [schedule_deletion](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#schedule_deletion) - Schedule server deletion
* [unschedule_deletion](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#unschedule_deletion) - Unschedule server deletion
* [reinstall](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/serverssdk/README.md#reinstall) - Run Server Reinstall

### [SshKeys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md)

* [~~list_for_project~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#list_for_project) - List SSH Keys :warning: **Deprecated**
* [~~create~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#create) - Create SSH Key :warning: **Deprecated**
* [~~get~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#get) - Retrieve Project SSH Key :warning: **Deprecated**
* [~~update~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#update) - Update Project SSH Key :warning: **Deprecated**
* [~~delete~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#delete) - Delete Project SSH Key :warning: **Deprecated**
* [get_ssh_keys](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#get_ssh_keys) - List SSH Keys
* [post_ssh_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#post_ssh_key) - Create SSH Key
* [get_ssh_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#get_ssh_key) - Retrieve SSH Key
* [delete_ssh_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#delete_ssh_key) - Delete SSH Key
* [put_ssh_key](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/sshkeyssdk/README.md#put_ssh_key) - Update SSH Key

### [Tags](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/tags/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/tags/README.md#list) - List tags
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/tags/README.md#create) - Create tag
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/tags/README.md#update) - Update tag
* [delete](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/tags/README.md#delete) - Delete tag

### [Teams](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamssdk/README.md)

* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamssdk/README.md#get) - Retrieve team
* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamssdk/README.md#create) - Create team
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamssdk/README.md#update) - Update team

### [TeamsMembers](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamsmembers/README.md)

* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamsmembers/README.md#list) - List members
* [add](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamsmembers/README.md#add) - Create member
* [remove_member](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/teamsmembers/README.md#remove_member) - Remove a member

### [Traffic](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/trafficsdk/README.md)

* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/trafficsdk/README.md#get) - Retrieve traffic
* [get_quota](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/trafficsdk/README.md#get_quota) - Retrieve traffic quota

### [UserData](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md)

* [~~list_project_user_data~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#list_project_user_data) - List Project user data :warning: **Deprecated**
* [~~create~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#create) - Create Project user data :warning: **Deprecated**
* [~~get_project_user_data~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#get_project_user_data) - Retrieve Project user data :warning: **Deprecated**
* [~~update~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#update) - Update Project user data :warning: **Deprecated**
* [~~delete~~](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#delete) - Delete Project user data :warning: **Deprecated**
* [get_users_data](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#get_users_data) - List user data
* [post_user_data](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#post_user_data) - Create user data
* [get_user_data](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#get_user_data) - Retrieve user data
* [delete_user_data](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#delete_user_data) - Delete user data
* [patch_user_data](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userdatasdk/README.md#patch_user_data) - Update user data

### [UserProfile](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userprofile/README.md)

* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userprofile/README.md#get) - Retrieve profile
* [update](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userprofile/README.md#update) - Update profile
* [list_teams](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/userprofile/README.md#list_teams) - List user teams

### [VirtualMachineBackups](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md)

* [list_virtual_machine_scoped_backups](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md#list_virtual_machine_scoped_backups) - List a VM's backups
* [create_virtual_machine_backup](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md#create_virtual_machine_backup) - Create VM backup
* [list_virtual_machine_backups](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md#list_virtual_machine_backups) - List all VM backups
* [create_virtual_machine_backup_top_level](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md#create_virtual_machine_backup_top_level) - Create VM backup (top-level)
* [get_virtual_machine_backup](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md#get_virtual_machine_backup) - Get VM backup
* [delete_virtual_machine_backup](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinebackupssdk/README.md#delete_virtual_machine_backup) - Delete VM backup

### [VirtualMachineRestores](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md)

* [list_virtual_machine_scoped_restores](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md#list_virtual_machine_scoped_restores) - List a backup's restores
* [create_virtual_machine_restore](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md#create_virtual_machine_restore) - Create VM restore
* [list_backup_restores](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md#list_backup_restores) - List a backup's restores (top-level backup path)
* [list_virtual_machine_restores](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md#list_virtual_machine_restores) - List all VM restores
* [create_virtual_machine_restore_flat](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md#create_virtual_machine_restore_flat) - Create VM restore (flat)
* [get_virtual_machine_restore](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinerestoressdk/README.md#get_virtual_machine_restore) - Get VM restore

### [VirtualMachines](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md)

* [create](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#create) - Create VM
* [list](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#list) - List VMs
* [get](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#get) - Retrieve VM
* [delete](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#delete) - Destroy VM
* [update_virtual_machine](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#update_virtual_machine) - Update VM
* [create_virtual_machine_action](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#create_virtual_machine_action) - Run VM power action
* [show_virtual_machine_metrics](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#show_virtual_machine_metrics) - Retrieve VM metrics
* [list_virtual_machine_network_attachments](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#list_virtual_machine_network_attachments) - List VM network attachments
* [create_virtual_machine_network_attachment](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#create_virtual_machine_network_attachment) - Attach a network to a VM
* [destroy_virtual_machine_network_attachment](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#destroy_virtual_machine_network_attachment) - Detach a network from a VM
* [lock_virtual_machine](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#lock_virtual_machine) - Lock virtual machine
* [unlock_virtual_machine](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/docs/sdks/virtualmachinessdk/README.md#unlock_virtual_machine) - Unlock virtual machine

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you make your SDK calls as usual, but the
returned response object will have a `Next` method that can be called to pull down the next group of results. If the
return value of `Next` is `None`, then there are no more pages to be fetched.

Here's an example of one such pagination call:
```python
from latitudesh_python_sdk import Latitudesh
import os


with Latitudesh(
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.inference.get_inference_endpoints(project_id="proj_vYAZqG3pqMQ94", page_size=50, page_number=1)

    while res is not None:
        # Handle items

        res = res.next()

```
<!-- End Pagination [pagination] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
from latitudesh_python_sdk import Latitudesh
from latitudesh_python_sdk.utils import BackoffStrategy, RetryConfig
import os


with Latitudesh(
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.api_keys.list(,
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    # Handle response
    print(res)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
from latitudesh_python_sdk import Latitudesh
from latitudesh_python_sdk.utils import BackoffStrategy, RetryConfig
import os


with Latitudesh(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.api_keys.list()

    # Handle response
    print(res)

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`LatitudeshError`](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/./src/latitudesh_python_sdk/models/latitudesherror.py) is the base class for all HTTP error responses. It has the following properties:

| Property           | Type             | Description                                                                             |
| ------------------ | ---------------- | --------------------------------------------------------------------------------------- |
| `err.message`      | `str`            | Error message                                                                           |
| `err.status_code`  | `int`            | HTTP response status code eg `404`                                                      |
| `err.headers`      | `httpx.Headers`  | HTTP response headers                                                                   |
| `err.body`         | `str`            | HTTP body. Can be empty string if no body is returned.                                  |
| `err.raw_response` | `httpx.Response` | Raw HTTP response                                                                       |
| `err.data`         |                  | Optional. Some errors may contain structured data. [See Error Classes](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#error-classes). |

### Example
```python
import latitudesh_python_sdk
from latitudesh_python_sdk import Latitudesh, models
import os


with Latitudesh(
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:
    res = None
    try:

        res = latitudesh.inference.get_inference_models(project_id="proj_AoW6vRnwkvLn0")

        # Handle response
        print(res)


    except models.LatitudeshError as e:
        # The base class for HTTP error responses
        print(e.message)
        print(e.status_code)
        print(e.body)
        print(e.headers)
        print(e.raw_response)

        # Depending on the method different errors may be thrown
        if isinstance(e, models.ErrorObject):
            print(e.data.errors)  # Optional[List[latitudesh_python_sdk.Errors]]
```

### Error Classes
**Primary error:**
* [`LatitudeshError`](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/./src/latitudesh_python_sdk/models/latitudesherror.py): The base class for HTTP error responses.

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* [`httpx.RequestError`](https://www.python-httpx.org/exceptions/#httpx.RequestError): Base class for request errors.
    * [`httpx.ConnectError`](https://www.python-httpx.org/exceptions/#httpx.ConnectError): HTTP client was unable to make a request to a server.
    * [`httpx.TimeoutException`](https://www.python-httpx.org/exceptions/#httpx.TimeoutException): HTTP request timed out.


**Inherit from [`LatitudeshError`](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/./src/latitudesh_python_sdk/models/latitudesherror.py)**:
* [`ErrorObject`](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/./src/latitudesh_python_sdk/models/errorobject.py): Applicable to 70 of 224 methods.*
* [`ResponseValidationError`](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/./src/latitudesh_python_sdk/models/responsevalidationerror.py): Type mismatch between the response data and the expected Pydantic model. Provides access to the Pydantic validation error via the `cause` attribute.

</details>

\* Check [the method documentation](https://github.com/latitudesh/latitudesh-python-sdk/blob/master/#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `server_idx: int` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                    | Variables          | Description |
| --- | ------------------------- | ------------------ | ----------- |
| 0   | `https://api.latitude.sh` | `latitude_api_key` |             |
| 1   | `http://api.latitude.sh`  | `latitude_api_key` |             |

If the selected server has variables, you may override its default values through the additional parameters made available in the SDK constructor:

| Variable           | Parameter               | Default                        | Description |
| ------------------ | ----------------------- | ------------------------------ | ----------- |
| `latitude_api_key` | `latitude_api_key: str` | `"<insert your api key here>"` |             |

#### Example

```python
from latitudesh_python_sdk import Latitudesh
import os


with Latitudesh(
    server_idx=0,
    latitude_api_key="<insert your api key here>",
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.api_keys.list()

    # Handle response
    print(res)

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
from latitudesh_python_sdk import Latitudesh
import os


with Latitudesh(
    server_url="http://api.latitude.sh",
    bearer=os.getenv("LATITUDESH_BEARER"),
) as latitudesh:

    res = latitudesh.api_keys.list()

    # Handle response
    print(res)

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from latitudesh_python_sdk import Latitudesh
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = Latitudesh(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from latitudesh_python_sdk import Latitudesh
from latitudesh_python_sdk.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = Latitudesh(async_client=CustomClient(httpx.AsyncClient()))
```
### httpx2 (Pydantic's httpx fork)

[httpx2](https://httpx2.pydantic.dev/) is Pydantic's maintained fork of `httpx`. To run this SDK on httpx2, call `alias_httpx()` at your program's entry point, before importing the SDK, so every `import httpx` — including the ones inside the SDK — resolves to `httpx2`:
```python
import httpx2

httpx2.alias_httpx()

from latitudesh_python_sdk import Latitudesh

s = Latitudesh()
```

An SDK can also be generated against httpx2 directly, so it depends on the fork instead of `httpx`, by setting `python.httpClientLibrary: httpx2` in `gen.yaml`.
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `Latitudesh` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
from latitudesh_python_sdk import Latitudesh
import os
def main():

    with Latitudesh(
        bearer=os.getenv("LATITUDESH_BEARER"),
    ) as latitudesh:
        # Rest of application here...
        pass


# Or when using async:
async def amain():

    async with Latitudesh(
        bearer=os.getenv("LATITUDESH_BEARER"),
    ) as latitudesh:
        # Rest of application here...
        pass
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from latitudesh_python_sdk import Latitudesh
import logging

logging.basicConfig(level=logging.DEBUG)
s = Latitudesh(debug_logger=logging.getLogger("latitudesh_python_sdk"))
```

You can also enable a default debug logger by setting an environment variable `LATITUDESH_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=latitudesh-python-sdk&utm_campaign=python)
