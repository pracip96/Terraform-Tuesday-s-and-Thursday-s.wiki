variable "storage_accounts" {
  type = map(object({
    location                 = string
    account_tier             = string
    account_replication_type = string
  }))
  default = {
    "storageacct1" = {
      location                 = "East US"
      account_tier             = "Standard"
      account_replication_type = "LRS"
    }
    "storageacct2" = {
      location                 = "West Europe"
      account_tier             = "Standard"
      account_replication_type = "GRS"
    }
  }
}

resource "azurerm_storage_account" "sa" {
  for_each = var.storage_accounts

  name                     = each.key
  resource_group_name      = azurerm_resource_group.rg[each.key].name
  location                 = each.value.location
  account_tier             = each.value.account_tier
  account_replication_type = each.value.account_replication_type

  depends_on = [azurerm_resource_group.rg]
}