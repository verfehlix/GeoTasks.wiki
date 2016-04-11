1. Add adb.exe to windows path: http://forum.xda-developers.com/showthread.php?t=1161779 (Actual path: see sdk manager)

2. Open bash/cmd:

3. `adb devices` lists all connected debuggable devices

4. `adb -e shell` to open shell on emulator, `adb -d shell` to open shell on actual connected device

5. `cd data/data/pc.com.geotasks/databases/` to navigate to the directory of our database

6. `sqlite3 GeoTasks.db` to open the database in the sqlite command line utility

7. In there you can run queries, i.e. ` SELECT * FROM tasks;`