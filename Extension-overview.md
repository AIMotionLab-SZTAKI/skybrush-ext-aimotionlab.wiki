 How the AiMotionlab extension works
 --------------------------------------------------
 
 The AiMotionlab extension does two things:
 - Parses the pose of non-uav objects and broadcasts them to the crazyflies
   - For information regarding the first task of the extension (broadcasting passive objects' pose), visit this wiki page:
_LINK_
 - Listens on a TCP port and handles custom commands incoming on this port, mainly in order to upload trajectories to drones that are already performing a show
   - For information regarding the second task of the extension (uploading custom trajectories), visit this wiki page:
_LINK_

