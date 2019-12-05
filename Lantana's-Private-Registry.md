Lantana Consulting Group has a private docker registry that they use to store docker images on: `lantanagroup.azurecr.io`

| Repository | Notes |
| ---------- | ----- |
| tof | Trifolia-on-FHIR images. The `:latest` tag is automatically built every time a code change is made. |
| hapi | A custom build of HAPI. The `:latest` tag is not automatically built... It can be used to run an in-memory database with HAPI on your local development machine |