Find COLMAP and GLOMAP in the *Movie Clip Editor* in *Tracking* mode next to Blender's built-in tracker.

There are 3 steps to track a scene.

1. Open a video clip. You can *Set Scene Frames* and *Prefetch Frames* as normal in the *Movie Clip Editor*.

2. In the *Track* tab, under the *COLMAP Feature Extraction* panel, click *Extract Features*.

<img width="324" height="212" alt="Screenshot 2025-09-20 at 7 53 25 PM" src="https://github.com/user-attachments/assets/7bd1602b-d03d-4073-a51c-174ca139185e" />

3. In the *COLMAP Feature Matching* panel, click *Match Features*.

<img width="279" height="205" alt="Screenshot 2025-09-20 at 7 53 54 PM" src="https://github.com/user-attachments/assets/fd0edba8-7d19-494b-ac95-9ab708e765e5" />

4. In the *Solve* tab, under the *GLOMAP Solver* panel, click *Solve Camera Motion*.

<img width="279" height="323" alt="Screenshot 2025-09-20 at 7 54 15 PM" src="https://github.com/user-attachments/assets/ee192ef1-772c-4000-a18c-d594e3de395b" />

5. In the *GLOMAP Solver* panel, click *Setup Tracking Scene*.

<img width="325" height="361" alt="Screenshot 2025-09-20 at 7 54 31 PM" src="https://github.com/user-attachments/assets/ec9c6e76-07d3-4869-bb99-ed92c850b9ed" />

Each step may take a few minutes to complete, depending on the chosen settings.
You should have a point cloud mesh and animated camera added to your scene.