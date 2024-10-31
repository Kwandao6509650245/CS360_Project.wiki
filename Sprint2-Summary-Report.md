# Sprint Summary Report: Sprint 2

**ชื่อกลุ่ม: Riyal or Fakay?**

**สมาชิกในกลุ่ม**: <br>
**1. นายพนพล จุ่นเจิม 6509650146 (Purk)** <br>
**2. นางสาวขวัญดาว ขันบุรี 6509650245 (Stamp)** <br>
**3. นางสาวปุณณภา ตรีรัตน์ดิลกกุล 6509650559 (Toon)** <br>
**4. นายธีรภัทร เกิดไพบูลย์ 6509650468 (Got)** <br>

**ช่วงเวลาดําเนินงาน**: ตั้งแต่วันที่ 19 ตุลาคม 2567 ถึงวันที่ 30 ตุลาคม 2567 <br>

## **การสรุปงานที่ทําใน Sprint** **(Summary of Tasks Completed)**
 ใน Sprint 2 กลุ่มของเราได้ทํางานดังนี้:
> **1.การพัฒนา features**: ทีมของเราได้พํฒนา features เพิ่มเติมโดยมี alert แสดงเมื่อทำการเพิ่ม/แก้ไข/ลบรายการสัตว์เลี้ยง 
* Purk: พัฒนา features alert แสดงเมื่อทำการเพิ่ม/แก้ไข/ลบรายการสัตว์เลี้ยง รวมถึงการจัดการ input หน้าการแก้ไขสัตว์เลี้ยงให้เหมือนกับหน้าเพิ่มสัตว์เลี้ยง
* ทุกคน: ทดลองว่า feature ที่พัฒนาขึ้นนั้นสามารถใช้ได้โดยไม่เกิดปัญหา

> **2.สร้าง branches ใหม่**: ทีมของเราได้สร้าง branches ใหม่สำหรับการพัฒนา test ต่างๆใน sprint2
* Got: สร้าง sprint2, sprint2-unit-test, sprint2-integration-test, และ sprint2-feature-develop สำหรับการพัฒนาส่วนต่างๆใน sprint2
* ทุกคน: ตรวจสอบและตกลงการใช้ branches ให้เข้าใจตรงกัน

> **3.พัฒนา unit testing**: ทีมของเราได้สร้าง test สำหรับการทดสอบ function
* Got: พัฒนา unit test CreatePetEntry.test.js และ EditPetEntry.test.js
* ทุกคน: ลองรันคำสั่ง npm test เพื่อตรวจสอบว่าเทสผ่าน

> **4.พัฒนา integration testing**: ทีมของเราได้สร้าง test สำหรับการทดสอบ API
* Toon: พัฒนา integration testing PetIntegration.test.js ดังนี้
  * Tests POST /api/pets to create a new entry and checks the created data.
  * Tests PUT /api/pets/:id to update an existing pet’s data.
  * Tests GET /api/pets to retrieve all pet entries.
  * Tests POST /api/pets with missing data to check for error handling.
  * Tests GET /api/pets/:id to fetch a specific pet.
  * Tests DELETE /api/pets/:id to ensure a pet entry is deleted properly.
  * Checks PUT and GET requests for non-existing pet IDs, ensuring proper error responses.
* Got: ช่วยแก้ไขปัญหา  Jest didn’t exit one second after the test run has completed
* Stamp: แยกการรัน test เป็นสองฝั่ง unit test, integration test เพื่อแก้ปัญหาเรื่อง .env ของ backend
* ทุกคน: ลองรันคำสั่ง npm test เพื่อตรวจสอบว่าเทสผ่าน

> **5.พัฒนา GitHub action workflows**: ทีมของเราได้สร้าง GitHub action workflows สำหรับ CI
* Purk: พัฒนา GitHub action workflows เพิ่มการบน node หลายเวอร์ชัน, เพิ่มการรันบนหลายระบบปฎิบัติการ
* Stamp: พัฒนา GitHub action workflows เพิ่ม env ในการรัน test (GitHub secret), เพิ่มการรันบนหลายระบบปฎิบัติการ, add fail-fast: false
* ทุกคน: ลองpush code, pull request เพื่อตรวจสอบว่า GitHub action workflows สามารถทำงานได้

> **6.เพิ่ม README.md**: 
* Stamp: เพิ่มและปรับปรุงเนื้อหาใน sprint2 ซึ่งเกี่ยวกับ testing overview, setting up tests, running test, test file structure, test Coverage, Viewing Test Results, Adding New Tests
* ทุกคน: ตรวจสอบว่าข้อมูลถูกต้อง

> **7.Git wiki ใน sprint2**: 
* Stamp: สรุปการทำงาน, ปัญหา, การประเมิน, และภาพรวมที่เกิดขึ้นใน sprint2 
* ทุกคน: ตรวจสอบว่าข้อมูลถูกต้อง ครบถ้วน

## **การวิเคราะห์ปัญหาและการแก้ไข** **(Problem Analysis and Solutions)**

> **1. Jest didn’t exit one second after the test run has completed**:
![Image_27-10-2567_BE_at_17 17](https://github.com/user-attachments/assets/883f2ca4-7a27-4a07-89d6-1b8dbfd6899d)

* ปัญหา: workflow ของ integration รันไม่ได้จน timeout และเมื่อ build backend ใน branch นี้ เกิดข้อผิดพลาดซึ่งทำให้ไม่สามารถ build backend ได้สำเร็จ
อาจเป็นเพราะไฟล์ server.js ถูกแก้ไข หรืออาจจะมีไฟล์อื่นๆที่ถูกแก้ไขด้วย
* การแก้ไข: ใน jest.config.js Got เพิ่ม globalTeardown: '<rootDir>/src/__test__/teardown.js' และ เพิ่ม teardown.js ลงใน __test__
* ทุกคน: ตรวจสอบว่าหลังจากแก้ไขแล้ว Github action workflow สามารถรันได้สำเร็จ

> **2. Unit test with react**:
* ปัญหา:
  - Test ผ่านแต่ขึ้น warning ว่า react ไม่ support
  - 2 ใน 3 test case ใช้ jest.mock คนละแบบกัน
  - เมื่อแก้ warning react ไม่ support สำเร็จพบว่ารัน test ไม่ผ่าน
  - ขณะรัน test มี Dependency บางตัวหาย
  - data ที่ export จากฟังก์ชัน CreatePetEntry ไม่ตรงกับ data ที่ expect ใน test
* การแก้ไข: 
  - Got ติดตั้ง dependency (babel) เพิ่มเติมในการเขียน Test โดยรันคำสั่ง npm install --save-dev @babel/preset-react
  - รันคำสั่ง npm install
* ทุกคน: ทดลองรันเทสว่าสามารถทำงานได้ปกติและไม่พบ error 

> **3.test ไม่รองรับ window.alert**:

![image](https://github.com/user-attachments/assets/df246cff-613b-4673-8d3a-fc70c1f84252)

* ปัญหา:เกิด Error: Not implement window.alert ขึ้นขณะรันเทส
* การแก้ไข: Purk ลบ alert function 
* ทุกคน: ทดลองรันเทสว่าสามารถทำงานได้ปกติ และทดลองใช้หน้าเว็บว่าสามารถทำงานได้ปกติ มี alert แสดงบนหน้าจอเมื่อบันทึก/แก้ไข/ลบรายการสัตว์เลี้ยงสำเร็จ

> **4. integration test**:
* ปัญหา 1: เขียน URL สำหรับ API ผิด ทำให้เรียก API ไม่ได้และ Test ไม่ผ่าน เช่น ใช้ get(/api/pets/${createdPet.id})
* การแก้ไข: Toon ใช้ backticks (`) จัดรูปแบบ URL ที่มีตัวแปร เช่น  /api/pets/${createdPet.id} `
* ปัญหา 2: Field บางอันขาดหรือไม่ตรงกับใน Test ทำให้ตอนสร้างข้อมูลมา Test มันไม่ผ่าน เพราะหาค่าที่ต้องการตรวจสอบไม่เจอ
* การแก้ไข: Toon Recheck Structure ของข้อมูลแต่ละ Field ให้ตรงกับใน Test
* ทุกคน: ทดลองรันเทสว่าสามารถทำงานได้ปกติและไม่พบ error 

> **5. GitHub action all failure**:
* ปัญหา 1: เมื่อมีบาง job fail job อื่นๆที่เหลือจะถูก cancel
* การแก้ไข: Stamp เพิ่ม fail-fast: false เพื่อให้ job อื่นๆ สามารถทำงานต่อได้แม้ว่า job หนึ่งจะล้มเหลว
* ปัญหา 2: รันเทสแล้วเกิด error เนื่องจากไม่มี .env ของ backend
* การแก้ไข: 
   - Stamp เพิ่ม working-directory: ./backend และติดตั้ง dependencies ของ backend
   - Stamp แยกการรันทดสอบระหว่าง frontend และ backend

## **การประเมินผลของทีม** **(Team Evaluation)**
> **1. การทํางานร่วมกัน**:
* สมาชิกในทีมทำงานร่วมกัน โดยแบ่งหน้าที่กันทำงานแต่ละส่วน ดังนี้
1. Purk: .yml file for GitHub action, implement more features 	
2. Got: unit test, create Git issues, branch management
3. Stamp: README.md file, Git wiki, GitHub secret
4. Toon: Integration test
* สมาชิกในทีมมีบทบาทและความรับผิดชอบที่ชัดเจน และสามารถทำงานได้ตรงตามเวลาที่กำหนด โดยมีการอัปเดตความคืบหน้าผ่านกลุ่ม Discord ทันทีเมื่อเสร็จสิ้นแต่ละงาน รวมถึงการเปลี่ยนสถานะ Issue บน GitHub เพื่อช่วยในการติดตามสถานะของงานอย่างถูกต้อง มีการสื่อสารกันมากขึ้น โดยรวมนั้นการทำงานร่วมกันราบรื่นขึ้นเมื่อเทียบกับ sprint1
* แม้ว่าจะมีการแบ่งหน้าที่ชัดเจนแล้ว แต่เมื่อมีปัญหาเกิดขึ้นก็จะช่วยกันแก้ไขเสมอ ทำให้ได้ทำงานในหลายๆส่วน และมีความเข้าใจในโปรเจคมากขึ้น
* สมาชิกทุกคนมีส่วนร่วมในทุกขั้นตอน โดยร่วมกันตรวจสอบความถูกต้องของงานที่เสร็จเสมอ ช่วยยืนยันว่าถูกต้องและไม่มีข้อผิดพลาด อีกทั้งเมื่อมีปัญหาที่ต้องการช่วยเหลือ ทุกคนให้ความร่วมมืออย่างดีในการร่วมกันแก้ไขปัญหา

> **2. การสื่อสาร**:
* ทีมมีการสื่อสารที่ดี โดยใช้การประชุมผ่าน Discord ในการอัพเดตงานและช่วยแก้ไขปัญหาได้รวดเร็ว นอกจากนี้ยังมีช่องทางข้อความใน Discord สำหรับการสื่อสารแบบไม่เป็นทางการ ทำให้การทำงานร่วมกันมีความยืดหยุ่นและสะดวกยิ่งขึ้น
* ทีมใช้ GitHub Projects ในการวางแผนและจัดการงานอย่างเป็นระบบ โดยสร้างบอร์ดและการ์ดเพื่อแยกงานและติดตามสถานะของโปรเจกต์ รวมถึงใช้ GitHub Issues และ Pull Requests เพื่อบันทึกและตรวจสอบโค้ดหรือปัญหาที่เกิดขึ้น ทำให้สมาชิกทุกคนเห็นภาพรวมของความก้าวหน้าและมีการอัปเดตสถานะงานได้อย่างต่อเนื่อง
 
## **การวิเคราะห์การทํางานของทีมและบทเรียนที่ได้** **(Team Collaboration and Lessons Learned)**
> **1. การทํางานเป็นทีม**:
* ทีมสามารถทำงานร่วมกันได้อย่างราบรื่น โดยทุกคนทำงานในส่วนของตนเองได้ทันเวลา และมีการร่วมมือกันแก้ไขปัญหา พร้อมทั้งตรวจสอบงานอย่างสม่ำเสมอ
* ทุกคนมีบทบาทสำคัญในการทำงานร่วมกันมากขึ้น มีการพูดคุยและสื่อสารอย่างสม่ำเสมอ เพื่อให้แน่ใจว่าทุกขั้นตอนการทำงานเป็นไปตามเป้าหมายที่วางไว้

> **2. บทเรียนที่ได้และแผนในการพัฒนาการทํางาน**:
* ได้ฝึกใช้เครื่องมือสำคัญในการพัฒนาโปรเจกต์ เช่น GitHub Secret, GitHub Action, Jest, Supertest และ Babel ซึ่งช่วยให้ทีมวางแผนการทำงานและพัฒนาโปรเจกต์อย่างมีประสิทธิภาพ รวมถึงเพิ่มความคุ้นเคยและทักษะในการใช้งานเครื่องมือเหล่านี้
* ฝึกการทำ automate test, unit test, integration test และ CI (Continuous Integration) เพื่อให้การทดสอบและพัฒนาโปรเจกต์เป็นไปอย่างต่อเนื่อง ทำให้สามารถตรวจสอบและปรับปรุงโค้ดได้อย่างรวดเร็ว
* เรียนรู้ถึงความสำคัญของการวางแผนการทำงานและการแบ่งงานให้เหมาะสมกับทักษะของสมาชิกแต่ละคน รวมทั้งการสื่อสารที่มีประสิทธิภาพเพื่อส่งเสริมการทำงานร่วมกันให้บรรลุเป้าหมายได้อย่างราบรื่น