# Requirements

Distributor requires a Mindustry server running v140 and above with at least Java 17.

# Initial setup

1. Download Distributor, the release jars are available in the [GitHub releases](https://github.com/Xpdustry/Distributor/releases). If you want to test the latest features, you can get instead the snapshot jar in the [commit workflows](https://github.com/Xpdustry/Distributor/actions/workflows/build.yml).

2. Place the jar in the mods directory of your server (`config/mods`).

3. Start your server. This will create the necessary configuration files and download some runtime dependencies. This process requires an internet connection. If you do not have one on your server. Do the above steps with a server installed on a device that has access to internet and copy the contents of `config/mods/distributor-core` in your remote server.

# Configuration

Distributor has a simple configuration file located at `config/mods/distributor-core/config.properties` :

| Key                             | Description                                                                                                                                                               | Default                                                                             |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `distributor.scheduler.workers` | The number of worker threads in the plugin scheduler.                                                                                                                     | `-1` (a value below `1` tells distributor to calculate the ideal number of workers) |
| `distributor.database.type`     | The database type used by distributor, either `SQLITE` or `MYSQL` (the database configuration below won't have an effect if using `SQLITE` since it's a local database).  | `SQLITE`                                                                            |
| `distributor.database.address`  | The address of the database such as `example.org:3306`.                                                                                                                   |                                                                                     |
| `distributor.database.username` | The username for the database.                                                                                                                                            |                                                                                     |
| `distributor.database.password` | The password for the database.                                                                                                                                            |                                                                                     |
| `distributor.database.name`     | The name of the database used by distributor, leave empty if using SQLITE.                                                                                                | `distributor`                                                                       |
| `distributor.database.prefix`   | The table prefix of the distributor tables such as `distributor_`, use it if Distributor shares a database with another program.                                          |                                                                                     |
| `distributor.database.pool.min` | The minimum size of the database connection pool.                                                                                                                         | `1` (increase if your server is very active)                                        |
| `distributor.database.pool.max` | The maximum size of the database connection pool.                                                                                                                         | `4` (increase if your server is very active)                                        |
