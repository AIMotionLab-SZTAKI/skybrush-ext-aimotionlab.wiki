 How the AiMotionlab extension works
 --------------------------------------------------
 
 The AiMotionlab extension does two things:
 - Parses the pose of non-uav objects and broadcasts them to the crazyflies
 - Listens on a TCP port and handles custom commands incoming on this port, mainly in order to upload trajectories to drones that are already performing a show

The first task is handled in the following way:
The extension's `run` method subscribes to the signal that gets raised when we receive a motion capture frame. 
We do this by entering the context manager `signals.use`. In this context, when we receive the signal, the function `partial(self._on_motion_capture_frame_received, handler=frame_handler)` gets called. We make sure to 
not exit the context by calling a function that doesn't ever return normally (like await sleep_forever() or the 
tcp server function). The function `partial(self._on_motion_capture_frame_received, handler=frame_handler)` is a
so-called partial function, that calls `self._on_motion_capture_frame_received` with the keyword argument
`handler` set to `frame_handler`. `self._on_motion_capture_frame_received`  looks like this by default:
```python
def _on_motion_capture_frame_received(
        self,
        sender,
        *,
        frame: "MotionCaptureFrame",
        handler: AiMotionMocapFrameHandler,
) -> None:
    handler.notify_frame(frame)
```
So when handler is not a required argument (since it's "hard-wired" to `frame_handler`), it now takes one 
positional argument (`sender`) and one keyword argument (`frame`). This is the required signature for the
function passed to `signals.use()`: it has one mandatory positional argument, which is `sender`. In addition,
it may have additional keyword arguments, which are dependant on the signal. For the motioncapture:frame signal,
we have a keyword argument `frame`, as can be determined from the motion_capture extension, where this signal
is sent out:
```python
....
signal = app.import_api("signals").get("motion_capture:frame")
try:
    limiter = FrameRateLimiter(fps_limit)
    name_remapping = NameRemapping.from_configuration(
        configuration.get("mapping", {})
    )
    async with aclosing(limiter.iter_frames()) as gen:
        async for frame in gen:
            matched_items: List[MotionCaptureFrameItem] = []
            for item in frame.items:
                remapped_name = name_remapping(item.name)
                if remapped_name is not None:
                    item.name = remapped_name
                    matched_items.append(item)
             frame.items = matched_items
             signal.send(frame=frame)
....
```
So this way the partial function satisfies the requirements for the function invoked for the signal, and the
`handler.notify_frame(frame)` function gets called. Its code is found in the handler.py file. The frame handler
is a `AiMotionMocapFrameHandler` type object, to which the broadcast function is passed. This broadcast function
is imported from the crazyflie extensionm which means that the crazyflie extension needs this following export: 
