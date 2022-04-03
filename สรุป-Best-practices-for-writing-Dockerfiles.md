# General guidelines and recommendations
Create ephemeral containers
การกำหนด image โดยใช้ Dockerfile นั้นควรสร้างเป็นคอนเทนเนอร์ชั่วคราวที่สุดเท่าที่จะทำได้ คำว่า ชั่วคราวในที่นี้ หมายถึงการที่คอนเทนเนอร์ สามารถหยุด และโดนทำลาย หลังจากนั้นมีการสร้างใหม่ขึ้นและมีการแทนที่อันเก่า ด้วยการตั้งค่าที่เราได้กำหนดขึ้น
Understand build context
 	เมื่อเราใช้คำสั่ง ```docker build ``` เราจะเรียกการทำงานลักษณะนี้ว่า ‘build context’ เราสามารถเปลี่ยนตำแหน่งที่อยู่ไฟล์จากเดิมค่าเริ่มต้นเป็นตำแน่งใหม่ที่เราต้องการโดยใช้แฟล็กไฟล์ ```(-f)```
ตัวอย่างคำสั่ง สร้างที่อยู่ใหม่ และทำการเข้าไปยังที่อยู่นั้น จากนั้นเขียนคำว่า “hello” ในไฟล์ชื่อ hello และมีการสร้าง Dockerfile ที่รัน cat. มีการสร้าง image เกิดขึ้น

```
mkdir myproject && cd myproject
$ echo "hello" > hello
$ echo -e "FROM busybox\nCOPY /hello /\nRUN cat /hello" > Dockerfile
$ docker build -t helloapp:v1 .
```


ย้าย Dockerfile และ hello ไปยังที่อยู่ที่ได้แยกไว้จากนั้นมีการสร้าง image เป็นเวอร์ชันที่สอง โดยใช้     ``` -f ``` เพื่อชี้ไปยังตำแหน่งที่ต้องการจัดเก็บ
```
mkdir -p dockerfiles context
$ mv Dockerfile dockerfiles && mv hello context
$ docker build --no-cache -t helloapp:v2 -f dockerfiles/Dockerfile context
```

การรวมไฟล์ที่ไม่จำเป็นในการสร้าง image ทำให้มีการสร้างขนาดใหญ่เกิดขึ้นส่งผลให้เวลาในการสร้างเพิ่มมากขึ้น ในการดูว่าการสร้างมีขนาดเท่าไหร่สังเกตุจากข้อความด้านล่างนี้ 



```
Sending build context to Docker daemon  187.8MB

```

Sending build context to Docker daemon  187.8MB
Pipe Dockerfile through stdin
Docker มีความสามารถการสร้างimages โดยใช้วิธี piping Dockerfile ผ่าน stdin ด้วย local หรือ remote build context  การทำลักษณะนี้มีข้อดีคือเป็นการสร้างแบบครั้งเดียวโดยไม่ต้องเขียนDockerfile ลงในดิสก์






ตัวอย่างการเขียน
```
echo -e 'FROM busybox\nRUN echo "hello world"' | docker build -

```

```
docker build -<<EOF
FROM busybox
RUN echo "hello world"
EOF

```
Build an image using a Dockerfile from stdin, without sending build context
วิธีนี้จะเป็นการสร้างโดยจะไม่มีการส่งไฟล์เพิ่มเติมในลักษณะของ build context ไป เราจะใช้เครื่องหมาย ยัติภังค์ (-) ในตำแหน่งของ path และคำสั่งที่ให้ Docker อ่านคำสั่งการสร้างจาก stdinคือ

```
docker build [OPTIONS] -
```

คำสั่งการสร้าง image โดยใช้ Dockerfileผ่าน stdin   โดย จะไม่มีการส่งไฟล์ในลักษณะของ build context  ไปยัง daemon
```
docker build -t myimage:latest -<<EOF
FROM busybox
RUN echo "hello world"
EOF
```
การสร้าง image ในลักษณะนี้มีข้อดีคือสามารถใช้ได้กับสถานการณ์ ที่ Dockerfile ไม่ต้องคัดลอกไฟล์ไปยัง image และต้องการปรับปรุงความเร็วในการสร้าง เนื่องจากไม่มีไฟล์ใดส่งไปยัง daemon 

Build from a local build context, using a Dockerfile from stdin
		ใช้ syntax -f หรือ --file  เพื่อระบุ Dockerfile ที่จะใช้ โดยใช้ยัติภังค์  
(-) เป็นชื่อไฟล์เพื่อสั่งให้ Docker อ่าน Dockerfile จาก stdin: 
```
docker build [OPTIONS] -f- PATH
```

ตัวอย่าง ใช้ตำแหน่งที่อยู่ปัจจุบัน (.) ในการสร้าง context และสร้าง image โดยใช้ Dockerfile ผ่าน stdin
```
# create a directory to work in
mkdir example
cd example

# create an example file
touch somefile.txt

# build an image using the current directory as context, and a Dockerfile passed through stdin
docker build -t myimage:latest -f- . <<EOF
FROM busybox
COPY somefile.txt ./
RUN cat /somefile.txt
EOF
```

# CMD
 
- ควรใช้คำสั่ง CMD เพื่อ run image ร่วมกับอาร์กิวเมนต์ใดๆ CMD ควรใช้ในรูปแบบของ 
```CMD ["executable", "param1", "param2"…] ``` ซึ่งรูปแบบของคำสั่งสำหรับ image ของแต่ละ service ก็จะต่างกันออกไปตามแต่ละ service เช่น  เช่น Apache และ Rails จะต้อง
เรียกใช้โดย  ```CMD ["apache2","-DFOREGROUND"]```

- ส่วนใหญ่ CMD ควรได้รับ interactive shell เช่น bash, python และ Perl เช่น ```CMD ["perl", "-de0"]```, ```CMD ["python"]``` หรือ ```CMD ["php", "-a"]``` การใช้แบบนี้หมายความว่าเมื่อมีการเรียกใช้งานบางอย่าง เช่น ```docker run -it python``` คุณจะเข้าสู่เชลล์ที่ใช้งานได้และพร้อมใช้งาน

- ไม่ควรใช้ CMD ในลักษณะของ ```CMD ["param", "param"]``` ร่วมกับ ENTRYPOINT เว้นแต่จะคุ้นเคยกับวิธีการทำงานของ ENTRYPOINT เป็นอย่างดี

# EXPOSE
คำสั่ง EXPOSE ใช้ระบุพอร์ตที่ container จัดการการเชื่อมต่อ 

- ควรใช้ common port สำหรับแอปพลิเคชัน เช่น image ที่มีเว็บเซิร์ฟเวอร์ Apache จะใช้ EXPOSE 80 ในขณะที่ image ที่มี MongoDB จะใช้ EXPOSE 27017 เป็นต้น

# ENV
เอาไว้กำหนด environtment variable เพื่อให้ซอฟต์แวร์ใหม่ทำงานได้ง่ายขึ้น สามารถใช้ ENV เพื่ออัปเดต PATH environment variable สำหรับซอฟต์แวร์ที่ติดตั้ง container เช่น

``` ENV PATH=/usr/local/nginx/bin:$PATH ```

- ควรใช้ ENV เพื่อset หมายเลขเวอร์ชันที่ใช้กันทั่วไปได้ เพื่อให้การชนกันของเวอร์ชันนั้นง่ายต่อการแก้ไข เช่น

```
ENV PG_MAJOR=9.3
ENV PG_VERSION=9.3.4
RUN curl -SL https://example.com/postgres-$PG_VERSION.tar.xz | tar -xJC /usr/src/postgres && …
ENV PATH=/usr/local/postgres-$PG_MAJOR/bin:$PATH
```
- สามารถแยกคำสั่งโดยใช้ ```;``` หรือ ```&&``` ซึ่งเมื่อใช้ ```&&```จะเป็นการสร้าง condition AND ให้กับการ build docker และการใช้ ```\``` จะช่วยทำให้อ่านง่ายขึ้น

# ADD or COPY
ADD ใช้สำหรับ copy ไฟล์, directories หรือ ดาวน์โหลดไฟล์จาก URLs
- ถึงแม้ว่า ADD และ COPY จะทำงานคล้ายคลึงกัน แต่เราควรใช้ copy มากกว่า เนื่องจาก copy จะทำการคัดลอกเฉพาะข้อมูลหรือคุณสมบัติพื้นฐานของ local files ลงใน container ในขณะที่ add มีคุณสมบัติบางอย่างที่ไม่ชัดเจน
- หากต้องการใช้ add ควรแตกไฟล์tarไปยัง image
- เนื่องจากขนาดรูปภาพมีความสำคัญ จึงไม่แนะนำให้ใช้ ADD เพื่อดึงแพ็คเกจจาก URL ระยะไกล ควรใช้ curl หรือ wget แทน ด้วยวิธีนี้ คุณสามารถลบไฟล์ที่คุณไม่ต้องการหลังจากแตกไฟล์แล้ว และไม่จำเป็นต้องเพิ่มเลเยอร์อื่นใน image ตัวอย่างเช่น 

```
RUN mkdir -p /usr/src/things \
    && curl -SL https://example.com/big.tar.xz \
    | tar -xJC /usr/src/things \
    && make -C /usr/src/things all
```
# ENTRYPOINT
- การใช้ ENTRYPOINT ที่ดีที่สุดคือการset คำสั่งหลักของ image ให้อนุญาตให้เรียกใช้ image และใช้ CMD เป็น default flags

ตัวอย่าง image for the command line tool s3cmd:
```
ENTRYPOINT ["s3cmd"]
CMD ["--help"]
```
คำสั่งรัน image
```docker run s3cmd```
หรือใช้ parameters ที่เหมาะสมในการ execute command
```docker run s3cmd ls s3://mybucket```
คำสั่ง ENTRYPOINT ยังสามารถใช้ร่วมกับ helper script เพื่อให้ทำงานในลักษณะเดียวกับคำสั่งด้านบน
ตัวอย่าง Postgres Official Image ใช้สคริปต์เป็น ENTRYPOINT:
```
#!/bin/bash
set -e

if [ "$1" = 'postgres' ]; then
    chown -R postgres "$PGDATA"

    if [ -z "$(ls -A "$PGDATA")" ]; then
        gosu postgres initdb
    fi

    exec gosu postgres "$@"
fi

exec "$@"
```
Helper script จะถูกcopy ลงใน container และเรียกใช้ผ่าน ENTRYPOINT เมื่อ container start

# VOLUME
- คำสั่ง volume ควรใช้เพื่อแสดง database storage area, configuration storage หรือ files/folders ที่สร้างจาก docker container 
- ควรใช้ volume สำหรับ ส่วนที่เปลี่ยนแปลงได้ และหรือ ส่วนuser-serviceable ของ image

# USER
Dockerfile reference for the USER instruction

- ในกรณีที่ run โดยไม่มีสิทธิ์การเข้าถึง ให้ใช้ USER เพื่อเปลี่ยนเป็น non-root user จากการสร้าง user และ group ใน Dockerfile ด้วยคำสั่ง เช่น 
``` RUN groupadd -r postgres && useradd --no-log-init -r -g postgres postgres ```

- ควรหลีกเลี่ยงการติดตั้งหรือใช้ sudo เนื่องจากมี TTY และ signal-forwarding ที่ไม่คาดเดาไม่ได้ซึ่งจะทำให้เกิดปัญหาได้ 
- เพื่อลดเลเยอร์และความซับซ้อน ให้หลีกเลี่ยงการสลับ USER ไปมาบ่อยๆ
# WORKDIR
- เพื่อความชัดเจน และน่าเชื่อถือ workdirควรใช้กับ absolute paths เสมอ 
- ควรใช้ workdir แทนคำสั่งจำพวก ``` RUN cd … && do-something ``` ซึ่งอ่าน และแก้ไขได้ยาก
# ONBUILD
- Images ที่สร้างด้วยคำสั่ง onbuild ควรมีแท็กแยก เช่น ```ruby:1.9-onbuild```, ```ruby:2.0-onbuild``` ซึ่งจะช่วยให้ไม่เกิดปัญหาเมื่อมีการใช้ ADD หรือ COPY ใน onbuild
