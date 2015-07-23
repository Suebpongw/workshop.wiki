#**สรุป เกี่ยวกับ project**
## 1.Docker
###การเข้าใช้และการออกจาก docker images

**ดู images ที่รันทั้งหมดจากคำสั้ง** docker ps -a อ้างอิง https://docs.docker.com/reference/commandline/ps/

**ดู images ในเครื่องจากคำสั่ง** docker images 

**-เข้าใช้ด้วยคำสั่ง** docker attach (ID of images) // ID ดูจากตอนสั่งรัน docker run -it (name of images) แล้วจะได้ ID ยาวๆมาแต่ตอนเข้าใช้พิมพ์ ID แค่ 4-5 ตัวก็ได้ครับ  
**-ออกด้วยคำสั่ง** exit

### Start/Stop

**-Start** ใช้คำสั่ง docker start (ID of images) // พิมพ์ ID แค่ 4-5 ตัวก็ได้ครับ อ้างอิง https://docs.docker.com/reference/commandline/start/

**-Stop** ใช้คำสั่ง docke stop (ID of images) // พิมพ์ ID แค่ 4-5 ตัวก็ได้ครับ อ้างอิง https://docs.docker.com/reference/commandline/stop/

## 2.Centos

### การ mapport เครื่อง centos(host) กับ เครื่อง VM (Guest)
ใช้ตอนสั่งรัน images คือ docker run -it -p (host port):(guest port) (name of images) เช่น docker -it -p 50:80 centos/xampp คือการสั่งรัน images ชื่อ centos/xampp และ mapport 80 ของมันเข้ากับ port 50 ของเครื่อง host(เครื่องที่ run docker) 

อ้างอิง https://docs.docker.com/userguide/usingdocker/

## 3.Lighttpd

### การ set proxy module หรือ mod_proxy ของ lighttpd เพื่อให้ทำงานเป็น proxy server ระหว่างเครื่องที่รัน docker กับเครื่อง ภายนอก

1. เริ่มด้วยการ 
แก้ไขไฟล์ proxy.conf ให้เพิ่ม 

$HTTP["url"] =~ "^/dir/" {

    proxy.server = (

        "" => ( (

            "host" => "192.168.190.154",

            "port" => 80

        ) )

    )

} 

แล้วกด save

เป็นการกำหนดว่าหากมี /dir/ ต่อท้าย url เช่น localhost:8080/dir/ ให้ทำการ ติดต่อไปยัง server ip:192.168.190.154 port:80 นั่นคือ 192.168.190.154:80/dir/  

อ้างอิง http://redmine.lighttpd.net/boards/2/topics/4319

2.แก้ไขไฟล์ modules.conf ให้หาบรรทัด #include "conf.d/proxy.conf" แล้วนำcomment(#)ตรงหัวออก กด save

3.ทำการเปิด lighttpd ด้วยคำสั่ง แล้วพิมพ์ url ที่ web browser ตามที่กำหนดไว้  




