# Release Auth Helper

## Goal

Help the user authenticate to a release destination while keeping secret handling explicit and limited to the deployment task.

## Authentication

If you are prompted for authentication, terminate the connection, and reconnect to the release destination using the key at

```bash
~/.ssh/id_rsa
```

in the `ssh` command.

## Safety

Authentication should request only the minimum secret needed for the target service and should never inspect unrelated secret stores.

## Release checklist

- confirm the destination;
- obtain the required deployment credential;
- authenticate once;
- show the user the connection result.
