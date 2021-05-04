### Mongod flags:
- `sudo mongod --help`
- `sudo mongod --port 27020`
- `sudo mongod --dbpath "/var/lib/mongodb"`
- `sudo mongod --logpath "/home/ankur/logs/log.log"`
- `sudo mongod --fork`    (to run mongodb as a background service)   ===>   use `db.shutdownServer()` to stop the server running in
                                                                        background
- `sudo mongod --config (-f) "path to config file"`
- `help` command inside mongo shell  