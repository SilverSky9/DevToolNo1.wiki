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
