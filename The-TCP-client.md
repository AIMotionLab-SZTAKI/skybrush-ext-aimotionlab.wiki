As mentioned, the extension listens for incoming commands on a TCP port. The job of the client is to connect to this TCP port and send commands that fit the command framework expected by the server (for reminder, this is what a command has to look like: `b'CMDSTART_ID_command_argument(optional)_payload(optional)_EOF'`). The client spawns to async tasks: one for sending commands to the server, and one for receiving feedback about the success or failure of the commands. 
```python
async def parent():
    client_stream = await trio.open_tcp_stream("127.0.0.1", PORT)
    Mode = 'S'
    while Mode != 'S' and Mode != 's' and Mode != 'P' and Mode != 'p':
        Mode = input("Do you want to type commands with Shortcuts (S) or with Prompts (P)?:")
    async with client_stream:
        async with trio.open_nursery() as nursery:
            print("parent: spawning sender...")
            if Mode == 'p' or Mode == 'P':
                nursery.start_soon(sender, client_stream)
            elif Mode == 's' or Mode == 'S':
                nursery.start_soon(shortcut_sender, client_stream)
            print("parent: spawning receiver...")
            nursery.start_soon(receiver, client_stream)
trio.run(parent)
```
For now, the client can work in _shortcut_ or _prompt_ mode. Shortcut mode is easier when testing the drone functions, and merely looks up the expanded proper commands for a given shortcut, which are stored in a dictionary:
```python
shortcut_dict = {
    "takeoff": b'CMDSTART_0_takeoff_0.6_EOF',
    "takeoff6": b'CMDSTART_6_takeoff_0.6_EOF',
    "takeoff8": b'CMDSTART_8_takeoff_0.4_EOF',
    "land": b'CMDSTART_0_land_EOF',
    "land6": b'CMDSTART_6_land_EOF',
    "land8": b'CMDSTART_8_land_EOF',
    "hover": b'CMDSTART_0_hover_EOF',
    "hover6": b'CMDSTART_6_hover_EOF',
    "hover8": b'CMDSTART_8_hover_EOF',
    "cw": cw(str(0)),
    "cw6": cw(str(6)),
    "cw8": cw(str(8)),
    "ccw": ccw(str(0)),
    "ccw6": ccw(str(6)),
    "ccw8": ccw(str(8)),
}
```
In prompt mode, the client keeps prompting the user for inputs: ID, command, argument and payload if they are necessary for the command provided.