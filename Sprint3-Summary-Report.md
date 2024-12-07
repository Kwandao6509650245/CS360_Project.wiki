# Sprint Summary Report: Sprint 3

**ชื่อกลุ่ม: Riyal or Fakay?**

**สมาชิกในกลุ่ม**: <br>
**1. นายพนพล จุ่นเจิม 6509650146 (Purk)** <br>
**2. นางสาวขวัญดาว ขันบุรี 6509650245 (Stamp)** <br>
**3. นางสาวปุณณภา ตรีรัตน์ดิลกกุล 6509650559 (Toon)** <br>
**4. นายธีรภัทร เกิดไพบูลย์ 6509650468 (Got)** <br>

**ช่วงเวลาดําเนินงาน**: ตั้งแต่วันที่ 24 พฤศจิกายน 2567 ถึงวันที่ 6 ธันวาคม 2567 <br>

## **การสรุปงานที่ทําใน Sprint** **(Summary of Tasks Completed)**
 ใน Sprint 2 กลุ่มของเราได้ทํางานดังนี้:
> **1.การพัฒนา features**: ทีมของเราได้พํฒนา features ให้ครบตามที่ตั้งเป้าหมายไว้ คือ dark mode feature และ และในส่วนของการรับค่า input ดังนี้ age validation, month support, unknow age option และพัฒนา testcase สำหรับ features ที่เพิ่มขึ้นมา
* Purk: พัฒนา dark mode feature และในส่วนของการรับค่า input ดังนี้ age validation, month support, unknow age option
* Purk: พัฒนา testcase สำหรับ features ที่เพิ่มขึ้นมา
* ทุกคน: ทดลองว่า feature ที่พัฒนาขึ้นนั้นสามารถใช้ได้โดยไม่เกิดปัญหา

> **2.สร้าง branches ใหม่ และ task backlog**: ทีมของเราได้สร้าง branches ใหม่ และ task backlog สำหรับการพัฒนา test ต่างๆใน sprint3
* Got: สร้าง branch sprint3 และอื่นๆ สำหรับการพัฒนาส่วนต่างๆใน sprint3
* Got: สร้าง task backlog ในการจัดการแบ่งงาน ติดตามงานกับสมาชิกในกลุ่ม
* ทุกคน: ตรวจสอบและตกลงการใช้ branches ให้เข้าใจตรงกัน และตกลงกันเมื่อต้องการเพิ่มหรือลบ branch และ คอยอัพเดตงานใน task backlog เวมอ

> **3.พัฒนา Dockerfile**: ทีมของเราได้สร้าง Dockerfile สำหรับ CI/CD Pipeline
* Got: พัฒนา Dockerfile สำหรับ frontend
* Stamp: พัฒนา Dockerfile สำหรับ backend
* ทุกคน: ตรวจสอบว่า Dockerfile สามารถ build และรัน เปิดหหน้าเว็บได้สำเร็จ

> **4.พัฒนา ci-docker.yml**: ทีมของเราได้สร้าง ci-docker.yml สำหรับ CI/CD Pipeline
* Stamp: พัฒนา ci-docker.yml
* Got: ช่วยเสนอวิธีการปัญหา
* ทุกคน: ลอง push code หรือ pull request หรือ manual run เพื่อตรวจสอบว่า ci-docker.yml รันผ่าน

> **5.พัฒนา cd.yml**: ทีมของเราได้สร้าง cd.yml สำหรับ CI/CD Pipeline
* Toon: พัฒนา cd.yml
* Purk: แก้ไขในส่วน create EC2 ต่อจาก Toon
* Stamp: จัดการเกี่ยวกับ images docker(backend & frontend) และ secret ต่างๆ
* ทุกคน: ลอง push code หรือ pull request หรือ manual run เพื่อตรวจสอบว่า cd.yml รันผ่าน

> **6.เพิ่ม README.md**: 
* Stamp: เพิ่ม table of contents และปรับปรุงเนื้อหาใน sprint3 ซึ่งเกี่ยวกับ CI/CD Pipeline และ แก้ไขจาก feedback ที่ได้มาจาก sprint1,2
* ทุกคน: ตรวจสอบว่าข้อมูลถูกต้อง

> **7.Git wiki ใน sprint3**: 
* Stamp: สรุปการทำงาน, ปัญหา, การประเมิน, และภาพรวมที่เกิดขึ้นใน sprint3
* ทุกคน: ตรวจสอบว่าข้อมูลถูกต้อง ครบถ้วน

> **8.พัฒนาโปรเจคจาก feedback ที่ได้รับ**: 
* Stamp: สร้าง task backlog ในการจัดการแบ่งงาน ติดตามงานกับสมาชิกในกลุ่ม แก้ไขในส่วน bash script, README.md และ การติด tag ในแต่ละ sprint
* Purk: แก้ไขในส่วน bash script และ dynamic IP address
* ทุกคน: ตรวจสอบว่าทุก feedback ได้รับการแก้ไข

## **การวิเคราะห์ปัญหาและการแก้ไข** **(Problem Analysis and Solutions)**

> **1. Error: Process completed with exit code 137. in ci-docker workflow**
![image](https://github.com/user-attachments/assets/a20e8745-af17-477d-9bd2-5d9f5d2fcda3)

* ปัญหา: ci-docker ส่วนของ test docker image backend หลังจาก build เสร็จ error with exit code 137 ทำให้ workflow นี้ fail
* การแก้ไข: Stamp ใส่ env เพิ่มเข้าไปในการ run image 
          docker run -d --name test-backend \
          -e APP_KEYS=${{ secrets.APP_KEYS }} \
          -e API_TOKEN_SALT=${{ secrets.API_TOKEN_SALT }} \
          -e ADMIN_JWT_SECRET=${{ secrets.ADMIN_JWT_SECRET }} \
          -e TRANSFER_TOKEN_SALT=${{ secrets.TRANSFER_TOKEN_SALT }} \
          -e JWT_SECRET=${{ secrets.JWT_SECRET }} \
          ${{ secrets.DOCKER_USERNAME }}/petadopt_backend:latest
* ทุกคน: ตรวจสอบว่าหลังจากแก้ไขแล้ว ci-docker workflow สามารถรันได้สำเร็จ

> **2. ec2 มีการ shutdown ตัวเอง**:
![Screenshot_2024-12-06_230258](https://github.com/user-attachments/assets/ea5b4522-f41e-467f-b29a-7b02bbb8e2b0)
* ปัญหา: cd-docker ส่วนของการสร้าง ec2 มีการ shutdown ตัวเอง
* การแก้ไข: Purk ลบ instance ที่ไม่ได้ใช้แต่ running อยู่ออกไป
* ทุกคน: ตรวจสอบว่าหลังลบแล้ว ec2 สามารถสร้างได้แบบปกติ

> **3. ใน workflow เชื่อมกับ Termianl ของ EC2 หลังสร้างไม่ได้**:
* ปัญหา:  เชื่อมกับ Termianl ของ EC2 หลังสร้างไม่ได้
* การแก้ไข: ใช้คำสั่ง sleep 5 เชื่อมต่อกับ EC2 โดยยังไม่มีรายละเอียดของ Key Pair ทำให้เชื่อมต่อไม่สำเร็จ และ เพิ่ม GitHub Secret ที่มีรายละเอียดของ Key Pair (ไม่ใช่ชื่อ Key Pair)
* ทุกคน: ตรวจสอบว่า workflow รันผ่านและสามารถเปิดหน้าเว็บได้

## **การประเมินผลของทีม** **(Team Evaluation)**
> **1. การทํางานร่วมกัน**:
* สมาชิกในทีมทำงานร่วมกัน โดยแบ่งหน้าที่กันทำงานแต่ละส่วน(หน้าที่หลัก) ดังนี้
1. Purk: implement features, fix bash script and dynamic IP address form last feedback	
2. Got: Dockerfile (frontend), create Git issues, branch management
3. Stamp: ci-docker.yml, Dockerfile(backend), README.md, Git wiki, GitHub secret, document
4. Toon: cd.yml, document
*ในทีม สมาชิกแต่ละคนมีบทบาทและหน้าที่ที่ชัดเจน อีกทั้งยังสามารถส่งมอบงานได้ตามกำหนดเวลา โดยมีการอัปเดตความคืบหน้าผ่านกลุ่ม Discord ทันทีที่งานเสร็จ พร้อมทั้งเปลี่ยนสถานะ Issue บน GitHub เพื่อช่วยติดตามความคืบหน้าของโปรเจกต์ได้อย่างแม่นยำ ช่วง Sprint นี้งานมีความเร่งรีบ เนื่องจากใกล้เข้าสู่ช่วงสอบและมีหลายโปรเจกต์ที่ต้องดำเนินการในเวลาเดียวกัน
*แม้ว่าหน้าที่จะถูกแบ่งไว้อย่างชัดเจน แต่เมื่อพบปัญหา สมาชิกในทีมจะช่วยกันแก้ไขอยู่เสมอ ทำให้แต่ละคนได้มีส่วนร่วมในหลายส่วนของงาน และเข้าใจโปรเจกต์ในภาพรวมมากขึ้น
*ทุกคนร่วมกันตรวจสอบความถูกต้องของงานที่เสร็จสิ้นในทุกขั้นตอน เพื่อให้มั่นใจว่าไม่มีข้อผิดพลาด หากมีปัญหาเกิดขึ้น สมาชิกในทีมจะให้ความร่วมมือในการแก้ไขปัญหาอย่างเต็มที่

> **2. การสื่อสาร**:
*ทีมมีการสื่อสารกันผ่านทาง Discord สำหรับการอัปเดตงานและปัญหาที่เกิดขึ้น พร้อมทั้งส่งข้อความในการพูดคุย ช่วยให้การทำงานมีความยืดหยุ่นและสะดวกมากขึ้น
*ทีมจัดการงานอย่างเป็นระบบด้วย GitHub Projects โดยสร้างบอร์ดและการ์ดเพื่อแบ่งงานและติดตามสถานะของโปรเจกต์ รวมถึงการใช้ GitHub Issues และ Pull Requests ในการบันทึกและตรวจสอบโค้ดหรือปัญหาที่พบ ทำให้สมาชิกทุกคนสามารถติดตามความก้าวหน้าของงานและอัปเดตสถานะได้อย่างต่อเนื่อง
 
## **การวิเคราะห์การทํางานของทีมและบทเรียนที่ได้** **(Team Collaboration and Lessons Learned)**
> **1. การทํางานเป็นทีม**:
* ทีมสามารถทำงานร่วมกันได้อย่างราบรื่น โดยทุกคนทำงานในส่วนของตนเองได้ทันเวลา และมีการร่วมมือกันแก้ไขปัญหา พร้อมทั้งตรวจสอบงานอย่างสม่ำเสมอ
* ทุกคนมีบทบาทสำคัญในการทำงานร่วมกันมากขึ้น มีการพูดคุยและสื่อสารอย่างสม่ำเสมอ เพื่อให้แน่ใจว่าทุกขั้นตอนการทำงานเป็นไปตามเป้าหมายที่วางไว้

> **2. บทเรียนที่ได้และแผนในการพัฒนาการทํางาน**:
* เรียนรู้ถึงความสำคัญของการวางแผนการทำงานและการแบ่งงานให้เหมาะสมกับทักษะของสมาชิกแต่ละคนและเวลาในการทำงานพร้อมกับกำหนดส่ง รวมทั้งการสื่อสารที่มีประสิทธิภาพเพื่อส่งเสริมการทำงานร่วมกันให้บรรลุเป้าหมายได้อย่างราบรื่น
* ได้ฝึกใช้เครื่องมือสำคัญในการพัฒนาโปรเจกต์ เช่น Docker, GitHub secret, GitHub Action ในการทำ CI/CD Pipeline ซึ่งช่วยให้ทีมทำงานและพัฒนาโปรเจกต์อย่างมีประสิทธิภาพ รวมถึงเพิ่มความคุ้นเคยและทักษะในการใช้งานเครื่องมือเหล่านี้เพิ่มเจิมจากการเรียนในห้องเรียน ได้ลงมือทำจริงและแก้ปัญหาจริง
*ทีมฝึกฝนการใช้งาน CI (Continuous Integration) และ CD (Continuous Delivery) เพื่อให้การทดสอบและพัฒนาโปรเจกต์เป็นไปอย่างต่อเนื่อง ซึ่งช่วยให้สามารถตรวจสอบและปรับปรุงโค้ดได้อย่างรวดเร็วและมีประสิทธิภาพและเป็นไปอย่างอัตโนมัติ
