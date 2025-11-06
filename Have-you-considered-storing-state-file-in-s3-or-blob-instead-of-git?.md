Terraform state file stores sensitive info, it stores ip address, resource id, resource last known configuration, dependencies etc.,
We store this by defining a backend.tf block in tf where we pass storage account details and name.

This provides state locking, versioning, rbac, backup.