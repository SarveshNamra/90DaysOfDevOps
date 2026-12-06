# Day 11 – File Ownership Challenge

## Objective

Understand Linux file ownership and practice changing file owners and groups using `chown` and `chgrp`.

## Files & Directories Created

### Files

- `devops-file.txt`
- `team-notes.txt`
- `project-config.yaml`
- `heist-project/vault/gold.txt`
- `heist-project/plans/strategy.conf`
- `bank-heist/access-codes.txt`
- `bank-heist/blueprints.pdf`
- `bank-heist/escape-plan.txt`

### Directories

- `app-logs/`
- `heist-project/`
- `heist-project/vault/`
- `heist-project/plans/`
- `bank-heist/`

## Ownership Changes

| File / Directory                  | Owner                    | Group                    |
| --------------------------------- | ------------------------ | ------------------------ |
| `devops-file.txt`                 | berlin                   | Original group unchanged |
| `team-notes.txt`                  | Original owner unchanged | heist-team               |
| `project-config.yaml`             | professor                | heist-team               |
| `app-logs/`                       | berlin                   | heist-team               |
| `heist-project/` and its contents | professor                | planners                 |
| `access-codes.txt`                | tokyo                    | vault-team               |
| `blueprints.pdf`                  | berlin                   | tech-team                |
| `escape-plan.txt`                 | nairobi                  | vault-team               |

*Note: The original owner/group values should be recorded from your actual `ls -l` output.*

## Commands Used

### View Ownership

```bash
ls -l
ls -l devops-file.txt
ls -ld app-logs
```

### Change Owner

```bash
sudo chown tokyo devops-file.txt
sudo chown berlin devops-file.txt
```

### Change Group

```bash
sudo chgrp heist-team team-notes.txt
```

### Change Owner and Group

```bash
sudo chown professor:heist-team project-config.yaml
sudo chown berlin:heist-team app-logs
```

### Recursive Ownership

```bash
sudo chown -R professor:planners heist-project/
ls -lR heist-project/
```

### Practice Challenge

```bash
sudo chown tokyo:vault-team bank-heist/access-codes.txt
sudo chown berlin:tech-team bank-heist/blueprints.pdf
sudo chown nairobi:vault-team bank-heist/escape-plan.txt

ls -l bank-heist/
```

## What I Learned

1. Every Linux file and directory has an owner (user) and an associated group.
2. `chown` changes ownership, while `chgrp` changes the group.
3. The `-R` option applies ownership changes recursively to directories and their contents.


## Conclusion

Practiced Linux file ownership management using `chown`, `chgrp`, and recursive ownership changes. These concepts are important for managing permissions in application deployments, shared directories, logs, and CI/CD environments.
