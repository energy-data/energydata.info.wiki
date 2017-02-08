This page contains sys admin information that is specific to Energy Data. The [CKAN Sys Admin guide](http://docs.ckan.org/en/latest/sysadmin-guide.html) contains CKAN top level documentation.

## How to hide an organization
Organizations can be excluded from search results and the [organization](https://energydata.info/organization) page by adding them to the configuration in `development.ini`. The variable `ckanext.theme.exclude_org_list` is a space separated list of organization id's to exclude.

```
ckanext.theme.excluded_org_list = org1_id org2_id
```

This will not completely hide the organization for users, but exclude them from the most popular displays. Single organization pages can still be accessed by users that access the URL directly.