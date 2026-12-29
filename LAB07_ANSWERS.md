# Lab 07 คำตอบ: ทินภัทร โชติรัตน์ 367402360009

อ้างเลข run เวลา หรือข้อความใน log ของตนเองทุกข้อ คำตอบที่ไม่อ้างหลักฐานได้ไม่เกินครึ่งหนึ่งของคะแนนข้อนั้น

## Run log

กรอกเลข run (ตัวเลขหลัง # ในหน้า Actions) ทุกครั้งที่ push

| ขั้น | เหตุการณ์ / commit | ผลที่ควรได้ | Run # | ผลจริง |
|---|---|---|---|---|
| 1.2 | เพิ่ม job lint | lint ✓ test ✓ (รันพร้อมกัน) | #2 | lint ✓ test ✓ |
| 2.2 | ตั้งเกณฑ์ coverage 80% | lint ✓ test ✗ | #3 | lint ✓ test ✗ |
| 2.3 | เพิ่ม test | ทุก job ✓ | #5 | ทุก job ✓ |
| 3.1 | ใส่ needs และ job build | lint → test → build ✓ | #6 | lint → test → build ✓ |
| 3.2 | ทำให้ lint พัง | lint ✗ test, build skipped | #7 | lint ✗ (F401) test, build skipped |
| 3.3 | แก้ lint | ทุก job ✓ | #8 | ทุก job ✓ |
| 4.1 | กำหนด trigger | ทุก job ✓ | #9 | ทุก job ✓ |
| 4.1 | แก้ README อย่างเดียว | ไม่มี run | – | ไม่มี run (commit 8e0eed1) |
| 4.1 | Run workflow (กดเอง) | ทุก job ✓ Event: workflow_dispatch | #10 | ทุก job ✓ (workflow_dispatch) |
| 4.2 | ใส่ matrix | test 3 กล่อง ✓ | #11 | ทุก job ✓ |
| 4.3 | เพิ่ม chunk (batched) | test (3.11) ✗ อื่น ✓ build skipped | #12, 【เติม】 | #12: lint ✗ (format) / รอบใหม่: 【เติม】 |
| 4.4 | แก้ chunk | ทุก job ✓ | #13, 【เติม】 | #13 ทุก job ✓ / รอบใหม่: 【เติม】 |
| 5.2 | artifact, cache, secret | ทุก job ✓ มี artifact 2 ชุด | #14 | ทุก job ✓ artifact 2 ชุด |
| 5.4 | Re-run all jobs | Cache restored | #14 (re-run) | 【เติม】 |
| 6.1 | Pull Request เพิ่ม badge | lint, test ✓ build skipped | #15 | lint, test ✓ build skipped |
| 6.2 | Run workflow บน main | ทุก job ✓ badge passing | #16 | ทุก job ✓ (workflow_dispatch) |

## ส่วนที่ 1

### Q1.1

ruff check กับ ruff format --check ต่างกันอย่างไร ยกตัวอย่างปัญหาที่แต่ละคำสั่งจับได้จากผลในข้อ 1.1

ตอบ: ruff check ตรวจกฎของโค้ด เช่น F401 ที่ import math แล้วไม่ได้ใช้ (app.py:1:8) ส่วน ruff format --check ตรวจเฉพาะรูปแบบการจัดโค้ด เช่น def power(a,b): ที่ไม่เว้นวรรคหลังจุลภาคและไม่เว้น 2 บรรทัดก่อนฟังก์ชัน

## ส่วนที่ 2

### Q2.1

บรรทัดที่ Missing รายงานในข้อ 2.1 (เช่น 14-16, 20) คือโค้ดส่วนใด และ test ข้อใดที่ทำให้บรรทัดนั้นถูกรัน

ตอบ: บรรทัด 14-16 คือเนื้อฟังก์ชัน divide (เงื่อนไข b == 0, raise ValueError และ return a / b) บรรทัด 20 คือ return a**b ของ power โดย test_divide รันบรรทัด 14 และ 16, test_divide_by_zero รันบรรทัด 14-15 และ test_power รันบรรทัด 20

### Q2.2

coverage 100% แปลว่าโค้ดไม่มีบั๊กหรือไม่ ยกตัวอย่าง test ที่ทำให้ coverage 100% แต่ไม่ได้ตรวจผลอะไรเลย

ตอบ: ไม่ใช่ coverage บอกแค่ว่าบรรทัดถูกรัน ไม่ได้บอกว่าผลถูกต้อง ตัวอย่าง test ที่ได้ coverage 100% แต่ไม่ตรวจผล:

```python
def test_no_assert():
    add(1, 2)
    subtract(1, 2)
    multiply(1, 2)
    divide(1, 2)
    power(1, 2)
    chunk([1, 2], 1)
    try:
        divide(1, 0)
    except ValueError:
        pass
```

## ส่วนที่ 3

| Run | Run # | lint | test | build | เวลารวม |
|---|---|---|---|---|---|
| 3.1 needs ครบ | #6 | ✓ (8s) | ✓ (9s) | ✓ (6s) | 45s |
| 3.2 lint พัง | #7 | ✗ (8s) | skipped | skipped | 16s |
| 3.3 แก้แล้ว | #8 | ✓ (7s) | ✓ (11s) | ✓ (6s) | 48s |

### Q3.1

จากตารางด้านบน ทำไมจึงควรวาง lint ไว้ก่อน test ตอบโดยอ้างเวลาที่วัดได้จริง

ตอบ: lint เร็วและถูกที่สุด ใน run #7 lint ล้มใน 8s และทั้ง run จบใน 16s โดยไม่เสียเวลารัน test และ build เทียบกับ run #8 ที่ผ่านครบใช้ 48s

### Q3.2

ถ้าลบ needs ออกทั้งหมด แล้ว push โค้ดที่ lint พังแบบข้อ 3.2 ผลของแต่ละ job และนาทีที่ใช้จะต่างไปอย่างไร

ตอบ: ทุก job จะรันพร้อมกัน lint ยัง ✗ แต่ test และ build น่าจะ ✓ เพราะ import os ที่ไม่ได้ใช้ไม่ทำให้ test หรือ zip ล้ม เวลาเครื่องรวมจะเพิ่มจากประมาณ 8s (เฉพาะ lint ใน #7) เป็นประมาณ 25s (8+11+6 โดยอ้างเวลา test และ build จาก #8)

## ส่วนที่ 4

### Q4.1

ทำไม push ที่แก้แค่ README.md จึงไม่มี run ใหม่ ถ้าต้องการรัน pipeline บน main โดยไม่แก้โค้ดต้องทำอย่างไร

ตอบ: เพราะ paths-ignore กำหนด "**.md" ไว้ commit 8e0eed1 ที่แก้แค่ README.md จึงไม่มี run ถ้าต้องการรันบน main โดยไม่แก้โค้ด ให้ไปที่ Actions → CI → Run workflow → main (workflow_dispatch)

### Q4.2

วาง error ของ test (3.11) และอธิบายว่าทำไมผ่านในเครื่องแต่ล้มบน CI ถ้าไม่ได้ตั้ง fail-fast: false ผลของ 3.12 และ 3.13 จะเป็นอย่างไร

ตอบ: 【เติม】วาง error จาก log ของ test (3.11) รอบใหม่

ผ่านในเครื่องเพราะใช้ Python 3.12 ขึ้นไป ซึ่งมี itertools.batched แต่ 3.11 ไม่มี ถ้าไม่ตั้ง fail-fast: false ค่าเริ่มต้นคือ true เมื่อ 3.11 ล้ม GitHub จะยกเลิก 3.12 และ 3.13 ที่ยังรันหรือรอคิวอยู่

## ส่วนที่ 5

| Run | Run # | ข้อความ cache ใน log setup-python | เวลา pip install |
|---|---|---|---|
| รอบแรก | #14 | 【เติม】 | 【เติม】 |
| Re-run | #14 (re-run) | 【เติม】 | 【เติม】 |

### Q5.1

artifact กับ cache ต่างกันอย่างไร ตอบโดยอ้างสิ่งที่เห็นใน run ของตนเอง (ดาวน์โหลดได้หรือไม่ ใช้ทำอะไร ถ้าไม่มีจะเป็นอย่างไร)

ตอบ: artifact คือไฟล์ผลลัพธ์ของ run ดาวน์โหลดได้และส่งต่อระหว่าง job ได้ ใน run #14 มี calculator (24.5 KB) และ coverage-report (24.6 KB) โดย build ต้องดาวน์โหลด coverage-report ถ้าไม่มีจะล้ม ส่วน cache: pip เก็บ package ที่ดาวน์โหลดไว้ใช้ใน run ถัดไปเพื่อลดเวลาติดตั้ง ถ้าไม่มี pipeline ยังผ่านแต่ต้องดาวน์โหลดใหม่

### Q5.2

log ของ step secret แสดงผลอย่างไร ทำไม GitHub จึงซ่อนค่า และทำไมห้ามเขียนรหัสผ่านลงใน YAML หรือโค้ดโดยตรง

ตอบ: log แสดง 【เติม】บรรทัด key=... url=... จาก job build GitHub ซ่อนค่า secret เป็น *** เพื่อไม่ให้รั่วผ่าน log ส่วน variable แสดงค่าเต็ม ห้ามเขียนรหัสผ่านใน YAML หรือโค้ด เพราะ repo นี้เป็น Public ใครก็อ่านได้ และค่ายังค้างใน git history แม้ลบภายหลัง

### Q5.3

ถ้าลบ if: matrix.python == '3.12' ออกจาก step upload-artifact จะเกิดอะไรขึ้น แก้ได้อีกวิธีอย่างไร

ตอบ: ทั้ง 3 เวอร์ชันจะอัปโหลด artifact ชื่อ coverage-report ซ้ำกัน job ที่อัปโหลดทีหลังจะ error อีกวิธีคือตั้งชื่อ coverage-report-${{ matrix.python }} แล้วแก้ name ใน download-artifact เป็น coverage-report-3.12

## ส่วนที่ 6

### Q6.1

ใน PR ข้อ 6.1 ทำไม build จึงถูก skip ทั้งที่ lint และ test ผ่าน ถ้าต้องการ build ทุก PR ต้องแก้บรรทัดใด และควรทำหรือไม่

ตอบ: run #15 เป็น pull_request ค่า github.ref คือ refs/pull/1/merge ไม่ใช่ refs/heads/main เงื่อนไขจึงเป็นเท็จ ถ้าต้องการ build ทุก PR ให้ลบบรรทัด if: github.ref == 'refs/heads/main' ของ job build ข้อดีคือเจอปัญหา build ก่อน merge ข้อเสียคือใช้เวลาเพิ่ม และ PR จาก fork จะไม่ได้รับ secret สำหรับแล็บนี้จึงให้ build เฉพาะ main

### Q6.2

ถ้าโครงงานกลุ่มตั้ง Ruleset ข้อ Require status checks to pass ให้ branch main จะเลือก check ใดเป็นข้อบังคับ เพราะอะไร

ตอบ: เลือก lint, test (3.11), test (3.12) และ test (3.13) เพราะรันทุก PR และตรวจคุณภาพจริง ไม่เลือก build เพราะถูก skip ใน PR ซึ่ง GitHub นับว่าผ่าน จึงไม่ได้ตรวจอะไร

## ปัญหาที่ฉันเจอเองและวิธีแก้

- commit b97222b (ข้อ 2.3) ruff ตรวจไม่ผ่านที่ test_app.py (ลำดับ import และรูปแบบ) แก้ใน commit 970592c (run #5) ส่วน run #4 ไม่อยู่ในหน้า Actions แล้ว
- run #12 lint ล้มจากรูปแบบใน app.py และ test_app.py จึงยังไม่เห็น test (3.11) ล้ม ต้องทำข้อ 4.3 ใหม่