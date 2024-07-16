The ShellHub Agent is an application that allows the SSH connection through the ShellHub service. In summary, it hosts an SSH server, connects to the ShellHub server through WebSocket and accepts SSH connections that come from it.

```mermaid
sequenceDiagram

participant Agent
participant Server

activate Agent

Agent ->>+ Server: Connect to ShellHub.

critical Agent setup

Agent ->> Server: Generates device identity.
Server -->> Agent: result

Agent ->> Server: Loads device info.
Server -->> Agent: result

Agent ->> Server: Generates private key.
Server -->> Agent: result

Agent ->> Server: Reads public key.
Server -->> Agent: result

Agent ->> Server: Checks for authorization.
Server -->> Agent: result

end

Agent ->> Agent: Creates a SSH server and listen for connections.

par Reverse HTTP server
Agent ->>+ Server: Ask Server to connect to Agent.

Agent ->> Agent: Listen to Server connection.

Server -->>- Agent: Connect to Agent.
end

loop Every 10 minutes
Agent ->>+ Server: Checks for authorization.
Server -->>- Agent: result

Agent ->> Agent: Set device name.
end

Server -->>- Server: TODO

```