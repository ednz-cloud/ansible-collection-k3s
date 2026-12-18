## v0.4.4 (2026-12-18)

### Fix

- **roles/k3s**: use the correct binary name on arm64
- **roles/k3s**: do not modify the node in check mode

## v0.4.3 (2026-12-14)

### Refactor

- **roles**: use ansible_facts instead of injected fact variables

## v0.4.2 (2026-12-14)

### Fix

- **deps**: update dependency ansible-core to >=2.22,<2.23

## v0.4.1 (2026-05-18)

### Fix

- **deps**: update dependency ansible-core to >=2.21,<2.22

## v0.4.0 (2026-05-06)

### Feat

- **role/k3s_labels**: add more default labels that could come from CCM

### Fix

- **role/k3s_labels**: set default keep list to empty list to prevent wrongfully keeping undesired labels
- **role/k3s_tests**: don't test CCM dependent labels
- **roles/k3s_tests**: replace assert test by retry test for core-resource and cluster-health

## v0.3.1 (2026-02-09)

### Fix

- **deps**: update dependency ansible-core to >=2.20,<2.21

## v0.3.0 (2026-01-24)

### Feat

- add uv for dependency management
- **roles**: add k3s_tests role

### Fix

- **roles/k3s_tests**: adjust workload testing for older ansible versions

## v0.2.0 (2025-12-10)

### Feat

- rename collection to ednz_cloud.k3s

### Fix

- **roles/k3s**: remove from_yaml deprecated filter on already dict object when deep merging configuration
- **roles/k3s**: remove ansible_managed variable ahead of deprecation
- **roles/k3s**: typo in install task name

## v0.1.0 (2024-10-05)

### Feat

- add k3s_labels role
- add tls-san to server configuration
- add agent configuration or k3s role
- add first working k3s role
- add collections structure
- add boilerplate files
