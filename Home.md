Welcome to the polyball wiki!

### Multiplayer Architecture References

- [Prediction and reconciliation demo and discussion.](http://www.gabrielgambetta.com/fpm_live.html)
- [Source engine multiplayer sync](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking)
- [Networked physics under 3 different network models](http://gafferongames.com/networked-physics/introduction-to-networked-physics/)

### Multiplayer Architecture Glossary:

Term | Description
--- | ---
Client Command | A single input command from a player (EX: `{'mouse': -3}` or `{'joinButton': true}`)
Client Command Packet | A packet of commands aggregated from client player input
Client Command Rate | The number of Client Command Packets sent from the client to the server per second.
Client Interpolation Interval | The amount of time that other player paddles are rendered in the past. If no packets are lost and latency is consistent, this should equal the Server Snapshot Rate.
Server Snapshot | A packet containing all game state as extracted from the server's model
Server Snapshot Rate | The number of Server Snapshots taken and sent per second
Server Tick | Interval of time where (in order) queued player commands are applied, the world is simulated, and (if sufficient time has elapsed, see Server Snapshot Rate) a snapshot is taken and sent to each client.
Server Tick Rate | The number of server ticks per second