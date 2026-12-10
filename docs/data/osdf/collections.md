title: Data Sharing with Collections

Data Sharing with Collections
========================

Pelican has the capability to manage "collections" of data within a namespace. This capability can be leveraged by any origin operator who wants to divide up a namespace between different groups. 

We request that this capability be enabled for groups that are contributing storage (via an origin) to the OSStore. 

## Register your origin with CILogon

Collections require an OIDC client; the default recommended OIDC client is 
the CILogon service. 

To set up an origin to use CILogon as its OIDC client, see these 
instructions in the Pelican docs: [Get OIDC credential](https://docs.pelicanplatform.org/operating-a-federation/registry#get-oidc-credential-required. )

## Delegate collection administration

The origin operator may want to delegate the ability to create collections for two reasons: 

1. The storage and namespace are contributed to the OSStore, and an OSG facilitator needs the ability to create collections for new projects. 
1. The responsibility of onboarding projects to the origin falls on a different person than the origin operator. 

If either of these applies to you, see this section of the Pelican documentation which 
describes how to add users as collection administrators for the overall origin: 
[Delegating global collection management to a collection admins group](https://docs.pelicanplatform.org/managing-data-access/collections-and-shares#delegating-global-collection-management-to-a-collection-admins-group)

## Manage your own collections

Origin operators are able to use collections to manage their own groups within 
a namespace. A detailed explanation of how to manage collections is here: 
[Managing Collections with Pelican](https://docs.pelicanplatform.org/managing-data-access/collections-and-shares)
