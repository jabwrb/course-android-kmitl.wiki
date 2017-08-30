### GUI Architecture of Android
* Single thread (Main thread): มีเพียง 1 thread ในการทำงาน
* Event-driven: ทำงานได้ทีละ event โดยเข้าคิวไว้แล้ว Main thread ทำแบบ first in first out
* MVC
  * Model: ที่เก็บข้อมูล
  * View: เอาข้อมูลจาก Model มาแสดงผล
  * Controller: ดักจับ action จากผู้ใช้งาน แล้วอัพเดท Model

### Note
* Layout ไม่ควรซ้อนกันเกิน 3 ชั้น
* เอา Blocking operation ทำใน Background thread (Asynchronous)
* ไม่ควร hard code string ใน layout.xml ให้เขียนใน strings.xml แทน จะได้ไม่ต้องสร้าง Layout ใหม่ในกรณีที่แอปฯมีหลายภาษา

### UI Automator Viewer
```cmd
cd <android-sdk>\tools\bin\
.\uiautomatorviewer
```