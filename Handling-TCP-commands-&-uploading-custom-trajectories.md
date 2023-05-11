The extension's `run` function listen for incoming TCP connections, and for each one start a task running the function `self.TCP_Server(self, server_stream)`:
```python
await trio.serve_tcp(self.TCP_Server, TCP_PORT)
```
This function runs in an infinite loop, trying to read incoming data.
```python
async def TCP_Server(self, server_stream: trio.SocketStream):
    ....
    while True:
        try:
            self._stream_data: bytes = await server_stream.receive_some()
            if not self._stream_data:
                break
            # If we're not in the middle of a trajectory's transition, we can handle commands:
            if not self._transmission_active:
                ID, cmd, arg = self.parse(self._stream_data, self._tcp_command_dict)
                ....
                # Allow trajectory transmission. This is then blocked after a trajectory is handled to avoid
                # unnecessarily uploading a trajectory several times when we transmit the trajectory to several drones at once.
                self._block_transmission = False
                if int(ID) == 0:
                    await self.cmd_to_all_drones(cmd, server_stream, arg)
                else:
                    await self.cmd_to_single_drone(cmd, ID, server_stream, arg)
            else:
                pass
        except Exception as exc:
            self.log.warning(f"TCP server crashed: {exc!r}")
```
The data might include a trajectory file, which will take several consecutive calls of `receive_some()` to read, which means that not every `receive_some()` will be a full command message. To indicate this, when a trajectory is being sent, we set `self._transmission_active` when a trajectory starts being transmitted, and unset it when the transmission is complete. When we get a message from the client, but it's in the middle of the transmission, we don't try to parse a message as if it were a normal command. Speaking of _normal commands_ and _parsing_, the extension expects incoming commands to match a certain footprint, which looks like this:`b'CMDSTART_command_argument(optional)_payload(optional)_EOF'`. Recognised commands are stored in a dictionary along with the following information: 
 - does the command take an argument (like the takeoff height for a takeoff command)
 - what kind of argument the command takes (is it a float? is it a string?)
 - does the command take a payload (like a trajectory file)
```python
# The dictionary keeping track of valid commands. Should match up for the client and the server, but we validate
# whether an incoming command is recognized anyway. Layout is like this:
# command: (handler_function, (does_it_take_argument, argument_type), does_it_take_payload)
_tcp_command_dict: Dict[bytes, Tuple[Callable[[Extension, CrazyflieUAV, trio.SocketStream, bytes], None], Tuple[bool, Any], bool]] = {
    b"takeoff": (takeoff, (True, float), False),  # The command takeoff takes a float argument and expects no payload
    b"land": (land, (False, None), False),  # The command land takes no argument and expects no payload
    b"traj": (traj, (True, str), True),  # The command traj takes a str argument and expects a payload
}
```