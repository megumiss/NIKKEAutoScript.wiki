## Running Multiple Game Instances

### 1. Check Data Directory Status
1. Open the game installation directory, check the size of the `Unity` folder. If the size is similar to the image below, you can proceed directly to **Copy the Launcher**.  
   <img src="assets/multi/floder_1.png" alt="Resource Files" width="400">

### 2. Migrate Resource Files
If the game was installed a long time ago, or if you have manually migrated the resource directory, the resource directory size in the first step might be very small. In this case, you need to migrate it again.

1. Delete the resource folder `Unity` from the installation directory.  
   <img src="assets/multi/floder_2.png" alt="Resource Files" width="600">
2. Open the launcher settings.  
   <img src="assets/multi/launcher_1.png" alt="Launcher 1" width="600">
3. Open game resource management.  
   <img src="assets/multi/launcher_2.png" alt="Launcher 2" width="600">
4. Click to select this directory, then click Migrate, and wait for the migration to complete.  
   <img src="assets/multi/launcher_3.png" alt="Launcher 3" width="600">

### 3. Copy the Launcher
You only need to copy the launcher directory to run multiple instances. Each launcher stores its account information independently and will not affect others.

1. Copy the folder shown in the image below to a new directory, for example, `NIKKE2`.  
   <img src="assets/multi/floder_3.png" alt="Copy Launcher" width="600">
2. Open the `Launcher` directory and rename the launcher executable, for example, `nikke_launcher2.exe`.  
   <img src="assets/multi/floder_4.png" alt="Rename Launcher" width="600">
3. After opening the new launcher, if the resource folder path in the settings still points to the original installation path, it is successful.
