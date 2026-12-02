# คำสั่ง commands Line พื้นฐานของ Linux
|คำสั่ง|ความหมาย|
|----|---------|
|ls|ดูโฟลเดอร์ข้างในว่ามีไฟล์อะไรบ้าง|
|pwd|ดู Path ว่าตอนนนี้เราอยู่ Path ไหนบ้าง|
|touch ชื่อไฟล์|สร้างไฟล์|
|:wq| w คือ การบันทึก q คือ การออก|
|vi ชื่อไฟล์|เขียนข้อมูลลงไฟล์ที่เราได้ทำการเลือกไว้ สามารถเขียนได้ที่หน้า  Commands Line
`กรณีที่เข้าไปใหม่แล้วพิมไม่ได้ให้กด i`|
|cd <folder>|เปลี่ยนโปลเดอร์หรือเข้าไปในโฟลเดอร์ที่เราต้องการ|
|cd .. |ถอย path ออกมา 1 Folder|


---

# คำสั่ง commands Line พื้นฐานของ Docker
|คำสั่ง|ความหมาย|
|----|---------|
|docker build -t `<image name>` . |สร้าง Image Docker |
|docker image|ดู Image ที่ถูกสร้างขึ้นมา|
|docker run `<image name>`|รัน Docker Image|
|docker ps -a|ดู Container ทั้งหมดที่กำลังรันอยู่|
|docker history `<image name>`|ดู layer ของ Image|
|docker system df|ดูเนื้อที่ ที่ docker ใช้|
|docker rm `<container name>`|ลบ Containers|
|docker rmi `<image name>`|ลบ Image|

---

## คำสั่งหลักๆ ของ Dockerfile 12 คำสั่ง 
1. `FROM` กำหนด Base image
2. `LABEL` ใช้กำหนด Metadata เช่น ชื่อ Version หรือเจ้าของ Image
3. `ENV` กำหนด Environment variable ภายใน Container
4. `RUN` ใช้สำหรับติดตั้ง Packagesให้ Container
5. `COPY` สำหรับ Copy file และ Folder ไปยัง Container
6. `ADD` สำหรับ Copy file และ Folder ไปยัง Container โดยสามารถแตกไฟล์ .tar รวมทั้ง Copy file จาก Host ภายนอกได้
7. `CMD` สำหรับรันคำสั่งที่ต้องการขณะรัน Container
8. `WORKDIR` กำหนด Working directory ของ Container
9. `ARG` กำหนด Variable ขณะสร้าง Image
10. `ENTRYPOINT` สำหรับรันคำสั่งที่ต้องการขณะรัน Container
11. `EXPOSE` กำหนด Port ที่เปิดให้ Container อื่นติดต่อเข้ามา
12. `VOLUME` สร้าง Folder เก็บข้อมูลแบบถาวรให้ Container


## Path Ubuntu 
```bash
/mnt/c/Users/piyaw/Downloads/การเรียนมหาลัย/DevOps/web_dock
```