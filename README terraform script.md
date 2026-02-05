terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.58.0"
    }
  }
}
# provider block 
provider "azurerm" {
  features {}
  
  subscription_id = ""
  client_id       = ""
  client_secret   = "Q"
  tenant_id       = ""
}
# resource block
resource "azurerm_resource_group" "rg-01" {
  name     = "Rg-01"
  location = "westus2"
  tags = {
    owner ="dev-env"
  }
}
 

  resource "azurerm_virtual_network" "vnet-01" {
  name = "vnet-01"
  location = "westus2"
  resource_group_name = "Rg-01"
  address_space = ["10.0.0.0/16"]
  tags = {
    owner ="dev-env"
  }
  }

  resource "azurerm_virtual_network" "vnet-02" {
  name = "vnet-02"
  location = "westus2"
  resource_group_name = "Rg-01"
  address_space = ["10.1.0.0/16"]
  tags = {
    owner ="dev-env"
  }
  }
  resource "azurerm_subnet" "subnet-01" {
  name                 = "subnet-01"
  resource_group_name  = "Rg-01"
  virtual_network_name ="vnet-01"
  address_prefixes     = ["10.0.1.0/24"]
  }
 resource "azurerm_subnet" "subnet-02" {
  name                 = "subnet-02"
  resource_group_name  = "Rg-01"
  virtual_network_name ="vnet-02"
  address_prefixes     = ["10.1.1.0/24"]
  }
  resource "azurerm_virtual_network_peering" "peer-01" {
  name                      = "peer1to2"
  resource_group_name       = "Rg-01"
  virtual_network_name      = "vnet-01"
  remote_virtual_network_id = azurerm_virtual_network.vnet-02.id

  }

  resource "azurerm_virtual_network_peering" "peeer-02" {
  name                      = "peer2to1"
  resource_group_name       ="Rg-01"
  virtual_network_name      = "vnet-02"
  remote_virtual_network_id = azurerm_virtual_network.vnet-01.id
}
