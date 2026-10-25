# Town Service Deployment

## Current availability — v1.0.0d

The `server/` directory is temporarily excluded from the current repository and release. Self-hosting files for v1.0.0d are currently unavailable. Earlier commits still contain historical service source; they are not a current deployment package.

## Connect to the public service

A public Yet Another Town data service is hosted in **Hong Kong, China**:

```text
https://server.moesam.com
```

New v1.0.0d installations use this address by default. Existing installations keep their saved address. To change it, open **Client Settings**, enter the base address without `/api`, and save. Press **K** to create or join a town while connected to your Minecraft server.

This is a town data service address, not a Minecraft game server address. The Minecraft server does not need the mod installed. Town membership and records are scoped to the Minecraft server address; members should use the same domain or IP.

See the [public-service guide](https://blog.moesam.com/articles/4) for more information.

## Existing self-hosted installations

Retain your service files, configuration and data backups. Removing source from this repository does not stop or update an existing deployment. Stop the service before copying its data file for a consistent backup.

The v1.0.0d client includes changes that require a matching service, including server-scoped sessions, project status editing and pinned facilities. The older Beta service does not implement all of these features. Use a compatible service provided by your administrator or the public service above.

When maintaining an existing compatible service, use HTTPS for remote access and preserve the `/api` and `/health` routes and `Authorization` header through your reverse proxy. Player identity uses the supplied game UUID rather than verified Mojang authentication; the service is intended for trusted communities.

A deployment package and updated installation instructions will need to be provided when self-hosting files are available again.

[Installation and requirements](https://github.com/afterSuperSam/YetAnotherTown#install) · [Release notes](https://github.com/afterSuperSam/YetAnotherTown/blob/main/CHANGELOG.md)
