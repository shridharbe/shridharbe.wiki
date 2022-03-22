
### Install OpenAPI generator cli on VM

install jq before this step: sudo apt-get install jq

https://openapi-generator.tech/docs/installation#bash-launcher-script

usage: https://openapi-generator.tech/docs/usage

### Sample validate:

`openapi-generator-cli validate -i petstore-v3.0-invalid.yaml`

### Sample generate usage:

`openapi-generator-cli generate -g go --additional-properties=prependFormOrBodyParameters=true \
    -o out -i petstore.yaml`