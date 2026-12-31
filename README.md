# Unraid templates

Templates for [Unraid](https://unraid.net) Community Applications:

| App | Port | Template |
| --- | --- | --- |
| [Tickvana](https://github.com/Spidobot/Tickvana): tickets, boards, service desk | 8081 | [tickvana.xml](tickvana.xml) |
| [Nuvenna](https://github.com/Spidobot/Nuvenna): team wiki | 8082 | [nuvenna.xml](nuvenna.xml) |

## Install

1. Create an empty database and a user that owns it in your PostgreSQL or
   MariaDB. Both apps use this one database.
2. Add the container from the template. Port and data folder are set; there
   is nothing to fill in.
3. Open the WebUI. The first visit asks for the database (server
   `host.docker.internal` is the Unraid server itself), then for the
   administrator account. Do the same in the other app with the same details.

Without Community Applications: copy the XML files to
`/boot/config/plugins/dockerMan/templates-user/` and pick them under
*Docker → Add Container*.

More: [Unraid guide](https://github.com/Spidobot/Tickvana/blob/main/docs/unraid.md).
