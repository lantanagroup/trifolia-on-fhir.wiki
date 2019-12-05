Lantana Consulting Group has a private docker registry that they use to store docker images on: `lantanagroup.azurecr.io`.

Access to the private registry requires authentication. First, you must install the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest), and then you must login to the container registry by running `az acr login --name lantanagroup`. Additional documentation on authenticating with an Azure private container registry can be found [here](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-authentication).

| Repository | Notes |
| ---------- | ----- |
| tof | Trifolia-on-FHIR images. The `:latest` tag is automatically built every time a code change is made. |
| hapi | A custom build of HAPI. The `:latest` tag is not automatically built... It can be used to run an in-memory database with HAPI on your local development machine |