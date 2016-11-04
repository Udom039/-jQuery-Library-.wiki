
 **jQuery Effects**


 วิธีการติดตั้ง

1.
![1](https://farm6.staticflickr.com/5539/30655904141_56502e9cdf_c.jpg)

2.
![1](https://farm6.staticflickr.com/5529/30744086055_cddf78a690_c.jpg)




## ** 1. animate () - Effects, jQuery**

•  ตัวอย่างการใช้งานเบื้องต้น

   animate() คือ คำสั่งของ jQuery ในหมวดของ Effects มีไว้สำหรับการสร้าง Animation หรือสร้างการเคลื่อนไหวให้กับ Elements ต่าง ๆ ที่ต้องการ ตัวอย่างเป็นการใช้ event กับ animate เพื่อควบคุมการทำงาน และการเคลื่อนไหว

ภาพรวมของ animate()

1. ใช้คำสั่ง $('[Target_Element]').animate({'[Direction]':'[Value]'}) สำหรับการสร้าง Animate 

2. Elements ที่จะมาสร้าง Elements นั้นแนะนำให้กำหนด CSS Attribute Position เป็น Relative

3. หากต้องการเลื่อนด้านซ้าย และด้านขวาให้กำหนด Direction เป็น Left 

4. หากต้องการเลื่อนด้านบน และด้านล่างให้กำหนด Direction เป็น Top

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	
![2](https://farm6.staticflickr.com/5539/30622653441_118ab78fa1_b.jpg)
After: >>> 
![2](https://farm6.staticflickr.com/5716/30622653531_58f40a98df_b.jpg)
•Sample Code
![2](https://farm6.staticflickr.com/5685/30674398066_dfdf342fc8_b.jpg)






## **2. delay () - Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	.delay() เป็นการใช้ Effects กับ .delay() สำหรับ delay() ตั้งค่าตัวจับเวลาเพื่อหน่วงเวลาการทำงานของรายการคิวถัดไป ตัวอย่างเป็นการใช้ event กับ delay เพื่อ delay หรือหน่วงเวลา

ภาพรวมของ delay()

1. ใช้คำสั่ง $('[Target_Element]').delay('[Duration]') ในการสร้าง Delay (Duration คือจำนวนเวลาที่ต้องการมีหน่วยเป็น milliseconds)

2. ใช้งานร่วมกับคำสั่ง Effects อื่น ๆ เช่น fadeIn(), fadeOut(), slideUp() หรือ slideDown() เป็นต้น

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	
![1](https://farm6.staticflickr.com/5784/30674398156_0ed255f3a1_b.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5721/30674398086_8cf90e16d6_b.jpg)

![1](https://farm6.staticflickr.com/5784/30674398156_0ed255f3a1_b.jpg)

• Sample Code
![1](https://farm6.staticflickr.com/5546/30674398476_3903ed5035_b.jpg)
 





## **3. fadeIn() - Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	.fadeIn() เป็นการใช้ Effects กับ .fadeIn() สำหรับ fadeIn() แสดงคุณสมบัติของ element ให้ค่อย ๆ จางลง ตัวอย่างเป็นการใช้ event กับ fadeIn 

ภาพรวมของ fadeIn()

1. ใช้คำสั่ง $('[Element_Target]').fadeIn('[Duration]') สำหรับการสร้าง Effects แบบจางเข้าให้กับ Elements

2. Parameter Duration คือ อัตราความเร็วของ Effects สามารถกำหนดเป็นค่าคงที่ได้ 2 ค่า คือ slow และ fast 

3. Parameter Duration สามารถกำหนดเป็นหน่วย Microseconds ได้เช่น 200, 2000, 2000 เป็นต้น

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	
![1](https://farm6.staticflickr.com/5627/30410707000_bae609c5e1_b.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5711/30076711063_9af4688af6_m.jpg)

•  Sample Code
![1](https://farm6.staticflickr.com/5585/30622654581_218417d6fe_b.jpg)






## **4. fadeTo() - Effects , jQuery**


•ตัวอย่างการใช้งานเบื้องต้น

   .fadeTo() เป็นการใช้ Effects กับ .fadeTo() ใช้ในการปรับหรือแสดงความชัดของ element ที่อ้างถึง ในรูปแบบต่าง ๆ  ตัวอย่างเมื่อเรา กด Click this paragraph to see it fade จะเห็นถึงการเปลี่ยนแปลง

fadeTo() เป็นเมธอดที่ยอมให้เปลี่ยนแปลงไปยังค่าความโปร่งใส (opacity : มีค่าระหว่าง 0 และ 1).มีรูปแบบไวยากรณ์การใช้งาน ดังนี้
$(selector).fadeTo(speed,opacity,callback);

พารามิเตอร์ speed ใช้ในการกำหนดเวลาของการเปลี่ยนแปลง กำหนดค่าได้เป็น 3 ค่าคือ "slow", "fast", หรือ มิลลิวินาที และ opacity คือความโปร่งใส กำหนดค่า ได้ ระหว่าง 0 และ 1 ส่วน callback คือฟังก์ชั่นที่จะให้ทำงานหลังจากที่เมธอด fadeTo() ทำงานเสร็จแล้ว ดังตัวอย่าง

•หน้าจอการแสดงผลลัพธ์

Before : >>>	
![1](https://farm6.staticflickr.com/5809/30079023294_7d4d974707_b.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5547/30079023314_2533498a6e_m.jpg)

•Sample Code
![1](https://farm6.staticflickr.com/5601/30410707760_1c9bbd3cea_b.jpg)






## **5. hide() - Effects , jQuery**


•ตัวอย่างการใช้งานเบื้องต้น
	.hide() เป็นการใช้ Effects กับ .hide() ใช้สำหรับซ่อน หรือ hide ตัว element อ้างถึง ซึ่งตรงกันข้ามกับ .show() ตัวอย่างเป็นการซ่อนข้อความเมื่อมีการกดclick

ภาพรวมของ hide()

1. ใช้คำสั่ง $('[Element_Target]').show() สำหรับการแสดง Elements

2. คำสั่งมี Parameter ที่สำคัญคือ duration (ระยะเวลา), easing (ข้อมูลที่ใช้สำหรับการสื่อสาร) และ callback (Function สำหรับการตอบกลับหลังการประมวลเสร็จ)

•หน้าจอการแสดงผลลัพธ์

Before : >>>	
![1](https://farm6.staticflickr.com/5607/30079023454_5f8582e96c_m.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5785/30076711333_086f8b78c6_m.jpg)

•Sample Code
![1](https://farm6.staticflickr.com/5330/30410707870_1f540b5f4c_b.jpg)






## **6. show() - Effects , jQuery**


•ตัวอย่างการใช้งานเบื้องต้น
	.show() เป็นการใช้ Effects กับ .show() ใช้สำหรับแสดง หรือ show element ซึ่ง ตรงกันข้ามกับ .hide()ตัวอย่างเป็นการกดปุ่มbutton แล้วจะโชว์ข้อมูลออกมา

ภาพรวมของ show()

1. ใช้คำสั่ง $('[Element_Target]').show() สำหรับการแสดง Elements

2. คำสั่งมี Parameter ที่สำคัญคือ duration (ระยะเวลา), easing (ข้อมูลที่ใช้สำหรับการสื่อสาร) และ callback (Function สำหรับการตอบกลับหลังการประมวลเสร็จ)

•หน้าจอการแสดงผลลัพธ์

Before : >>>	
![1](https://farm6.staticflickr.com/5561/30079023604_d420626ba4_m.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5661/30079023614_f05e749159_b.jpg)

•Sample Code
![1](https://farm6.staticflickr.com/5450/30410708110_18a2783f62_b.jpg)






## **7. slide Toggle () Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	.slideToggle() เป็นการใช้ Effects กับ .slideToggle() ใช้สำหรับการสลับการทำงาน เลื่อนขึ้น เลื่อนลง ระหว่าง slideUp กับ slideDown ตัวอย่างเป็นการกดปุ่ม Toggle แล้วข้อความจะสไลด์ขึ้นไปกดอิกทีจะลงมา

ภาพรวมของ slideToggle

1. ใช้สำหรับการซ้อน และแสดง Elements ด้วย Effect แบบ Slide Up และ Slide Down

2. รูปแบบการใช้งานคือ $('[Target_Element]').slideToggle('[Duration]') 

3. คำสั่งมี Parameter ที่สำคัญคือ duration (ระยะเวลา), easing (ข้อมูลที่ใช้สำหรับการสื่อสาร) และ callback (Function สำหรับการตอบกลับหลังการประมวลเสร็จ)

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	
![1](https://farm6.staticflickr.com/5719/30410708780_1934d15169_b.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5458/30076712243_336006238d_b.jpg)

•  Sample Code
![1](https://farm6.staticflickr.com/5606/30711182865_c54e3c1b37_b.jpg)






## **8. stop () Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	.stop() เป็นการใช้ Effects กับ .stop() ใช้หยุด stop การเคลื่อนไหวของ effects ที่กำลังทำงานอยู่ในขณะนั้น หน้าจอการแสดงผลลัพธ์ ตัวอย่างมีปุ่ม3ปุ่ม Go,Stop,Back ถ้ากดGo กล่องสี่เหลี่ยมจะเลื่อนไปด้านหน้า กดStopจะหยุดกดBack กล่องสี่เหลี่ยมจะถอยกลับมา

เมธอด stop() ใช้ในการหยุดแอนนิเมชั่นหรือเอฟเฟคก่อนที่มันจะจบ โดยเมธอดนี้สามารถใช้ได้กับทุก jQuery effect functions ซึ่งครอบคลุม sliding, fading และ animations มีรูปแบบดังนี้

$(selector).stop(stopAll,goToEnd);

พารามิเตอร์ stopAll เป็นออปชั่น ใช้กำหนดคิวของแอนนิเมชั่นที่จะให้หยุดหรือไมหยุด ค่าดีฟอลค์คือ false ซึ่งมีความหมายว่า แอนนิเมชั่นที่แอคทีฟเท่านั้นจะหยุด ส่วนที่อยู่ในคิวก็จะแสดงตามลำดับ พารามิเตอร์ goToEnd เป็นออปชั่นเช่นเดียวกัน ใช้สั่งให้แอนนิเมชั่นที่กำลังแสดงหยุดทันที ค่าดีฟอลต์คือ false ดังนั้นตามปกติ เมธอด stop() จะทำให้แอนนิเมชั่นที่กำลังแสดงหยุดการทำงาน เมื่อเราเลือกที่อิลิเมนต์ที่กำหนด ตัวอย่างข้างล่างแสดงการหยุดแอนนิเมชั่น ด้วยเมธอด stop()

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	

![1](https://farm6.staticflickr.com/5665/30079024314_345e49c7b4_m.jpg)


After: >>> 

![1](https://farm6.staticflickr.com/5345/30410709010_26487db1d0_m.jpg)

•  Sample Code
![1](https://farm6.staticflickr.com/5448/30410708270_7120600d55_z.jpg)






## **9. queue() Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	.queue() เป็นการใช้ Effects กับ .queue() ใช้สำหรับแสดง หรือ show queue ทีกำลังทำงานอยู่ในขณะนั้น 
ตัวอย่างเป็นการ Show queue ทั้งหมดให้ทำงานตามqueueที่ประกาศไว้ 

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	

![1](https://farm6.staticflickr.com/5695/30079023754_e52f23567a_m.jpg)


After: >>> 

![1](https://farm6.staticflickr.com/5526/30622655421_ae63b98e04_m.jpg)


•  Sample Code
![1](https://farm6.staticflickr.com/5513/30076711863_9431c60c65_z.jpg)
 





## **10. jQuery.fx.off - Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	jQuery.fx.off เป็นการใช้ Effects กับ jQuery.fx.off ใช้สำหรับปิดหรือหยุดการเคลื่อนไวทั้งหมด ของ animations ที่กำลังทำงานอยู่ในขณะนั้น ตัวอย่างเมื่อฟังก์ชั่นtoggleFx(); ทำงาน การทำงานของAnimationจะหยุดการทำงาน เมื่อคลิกปุ่ม Togglefx การทำงานของAnimationจะกลับมาทำงานอิกครั้ง 

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	

![1](https://farm6.staticflickr.com/5718/30711182475_978731412f_b.jpg)


After: >>> 

![1](https://farm6.staticflickr.com/5477/30622655671_3b36f892d5_b.jpg)

•  Sample Code
![1](https://farm6.staticflickr.com/5788/30410708470_74e789c39e_b.jpg)






## **11. fadeOut() - Effects , jQuery**


•  ตัวอย่างการใช้งานเบื้องต้น
	 .fadeOut() เป็นการใช้ Effects กับ .fadeOut() แสดงคุณสมบัติของ element ที่อ้างถึงให้ค่อย ๆ จางขึ้น ตัวอย่างเมื่อกดtext ข้อความที่ขึ้นอยุ่ ข้อความดังกล่าวจะค่อยๆหายไป

ภาพรวมของ fadeOut()

1. ใช้คำสั่ง $('[Element_Target]').fadeOut('[Duration]') สำหรับการสร้าง Effects แบบจางออกให้กับ Elements

2. Parameter Duration คือ อัตราความเร็วของ Effects สามารถกำหนดเป็นค่าคงที่ได้ 2 ค่า คือ slow และ fast
 
3. Parameter Duration สามารถกำหนดเป็นหน่วย Microseconds ได้เช่น 200, 2000, 2000 เป็นต้น

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	

![1](https://farm6.staticflickr.com/5665/30410708600_75279c19cf_b.jpg)

After: >>> 

![1](https://farm6.staticflickr.com/5813/30079024044_780f7347d1_b.jpg)
 

•  Sample Code
![1](https://farm6.staticflickr.com/5458/30076712133_0bd2bc8f7b_b.jpg)


## **11. slideDown() - Effects , jQuery**

•  ตัวอย่างการใช้งานเบื้องต้น

slideDown() เป็นเมธอดที่ใช้ในการเลื่อนอิลิเมนต์ในหน้าเว็บเพจลง มีรูปแบบดังนี้

$(selector).slideDown(speed,callback);

โดยพารามิเตอร์ speed และ callback เป็นทางเลือก (option) ซึ่งจะมีไม่มีก็ได้ speed เป็นการกำหนดเวลาที่จะให้อิลิเมนต์นั้นแสดงเอฟเฟค สามารถกำหนดได้ 3 ค่าคือ slow, fast,มิลลิวินาที ส่วน callback คือฟังก์ชั่นที่จะให้ทำงานหลังจากที่เมธอด slideDown ทำงานเสร็จแล้ว

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	

![1](https://raw.githubusercontent.com/Udom039/image/master/14958827_1158733354216965_417933593_n.png)

After: >>> 

![1](https://raw.githubusercontent.com/Udom039/image/master/14958637_1158734990883468_812105052_n.png)
•  Sample Code

<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
<script> 
$(document).ready(function(){
    $("#flip").click(function(){
        $("#panel").slideDown("slow");
    });
});
</script>
 
<style> 
#panel, #flip {
    padding: 5px;
    text-align: center;
    background-color: #e5eecc;
    border: solid 1px #c3c3c3;
}

#panel {
    padding: 50px;
    display: none;
}
</style>
</head>
<body>
 
<div id="flip">Click to slide down panel</div>
<div id="panel">Hello world!</div>

</body>
</html>






## **12. slideUp() - Effects , jQuery**

•  ตัวอย่างการใช้งานเบื้องต้น

slideUp() เป็นเมธอดที่ใช้ในการเลื่อนอิลิเมนต์ในหน้าเว็บเพจขึ้น มีรูปแบบดังนี้

$(selector).slideUp(speed,callback);

โดยพารามิเตอร์ speed และ callback เป็นทางเลือก (option) ซึ่งจะมีไม่มีก็ได้ speed เป็นการกำหนดเวลาที่จะให้อิลิเมนต์นั้นแสดงเอฟเฟค สามารถกำหนดได้ 3 ค่าคือ slow, fast,มิลลิวินาที ส่วน callback คือฟังก์ชั่นที่จะให้ทำงานหลังจากที่เมธอด slideDown ทำงานเสร็จแล้ว 

•  หน้าจอการแสดงผลลัพธ์

Before : >>>	

![1](https://raw.githubusercontent.com/Udom039/image/master/14958637_1158734990883468_812105052_n.png)


After: >>> 

![1](https://raw.githubusercontent.com/Udom039/image/master/14958827_1158733354216965_417933593_n.png)

•  Sample Code

<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
<script> 
$(document).ready(function(){
    $("#flip").click(function(){
        $("#panel").slideUp("slow");
    });
});
</script>
 
<style> 
#panel, #flip {
    padding: 5px;
    text-align: center;
    background-color: #e5eecc;
    border: solid 1px #c3c3c3;
}

#panel {
    padding: 50px;
    display: none;
}
</style>
</head>
<body>
 
<div id="flip">Click to slide up panel</div>
<div id="panel">Hello world!</div>

</body>
</html>
