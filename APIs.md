## Customer
| Method | Url | Description |
| --- | --- | --- |
| GET | api/customer/getcustomerprofile/{username} | ใช้สำหรับดึงข้อมูลลูกค้า | 

ตัวอย่าง Request

CustMock001

ตัวอย่าง Json Response
```
{
    "custid": "CustMock001",
    "firstname": "Test01",
    "lastname": "Test01",
    "username": "CustMock001",
    "email": "CustMock001@gmail.com",
    "address": "123/456 ต.บางเมือง อ.เมืองสมุทรปราการ จ.สมุทรปราการ 10270",
    "mobileno": "0800000000",
    "district": "บางเมือง",
    "sub_district": "เมืองสมุทรปราการ",
    "province": "สมุทรปราการ",
    "zipcode": "10270"
}
```

## Product
| Method | Url | Description |
| --- | --- | --- |
| GET | api/product/listproductbyrecommend | สำหรับดึงข้อมูลสินค้าเพื่อแสดงเป็น Default | 

ตัวอย่าง Request
* 

ตัวอย่าง Json Response
```
{
    "productResponseList": [
        {
            "productid": "PD0001",
            "productname": "NEW BALANCE FuelCell RC Elite V2",
            "description": "อัปเปอร์ทำจากผ้าถักระบายอากาศได้ดี โฟม FuelCell ให้ความรู้สึกคล่องตัวเพื่อช่วยให้คุณก้าวไปข้างหน้า",
            "band": "NEW BALANCE",
            "size": "FREE",
            "color": "black",
            "amount": 10,
            "price": 7490.0,
            "discount": 500.0,
            "discountexpire": "2022-03-31",
            "sex": "Male",
            "type": "Running Shoes",
            "imgpath1": "/image1.jpg",
            "imgpath2": "/image2.jpg",
            "imgpath3": "/image3.jpg",
            "imgpath4": "/image4.jpg",
            "imgpath5": "/image5.jpg"
        },
        {
            "productid": "PD0002",
            "productname": "NIKE Air Zoom Pegasus 38",
            "description": "อัปเปอร์ผ้าตาข่ายระบายอากาศได้ดี สวมใส่สบาย เทคโนโลยี NIKE React โฟมน้ำหนักเบาและนุ่มเด้งที่มีความ",
            "band": "NIKE",
            "size": "FREE",
            "color": "black",
            "amount": 5,
            "price": 7490.0,
            "discount": 3000.0,
            "discountexpire": "2022-03-31",
            "sex": "Male",
            "type": "Running Shoes",
            "imgpath1": "/image1.jpg",
            "imgpath2": "/image2.jpg",
            "imgpath3": "/image3.jpg",
            "imgpath4": "/image4.jpg",
            "imgpath5": "/image5.jpg"
        },
        {
            "productid": "PD0004",
            "productname": "NEW BALANCE FuelCell RC Elite V2",
            "description": "อัปเปอร์ทำจากผ้าถักระบายอากาศได้ดี โฟม FuelCell ให้ความรู้สึกคล่องตัวเพื่อช่วยให้คุณก้าวไปข้างหน้า",
            "band": "NEW BALANCE",
            "size": "FREE",
            "color": "black",
            "amount": 5,
            "price": 7490.0,
            "discount": 300.0,
            "discountexpire": "2022-03-31",
            "sex": "FeMale",
            "type": "Running Shoes",
            "imgpath1": "/image1.jpg",
            "imgpath2": "/image2.jpg",
            "imgpath3": "/image3.jpg",
            "imgpath4": "/image4.jpg",
            "imgpath5": "/image5.jpg"
        },
        {
            "productid": "PD0005",
            "productname": "NIKE ZoomX Vaporfly Next",
            "description": "อัปเปอร์ดีไซน์ใหม่โดดเด่นด้วยผ้าตาข่ายที่จัดวางในบริเวณที่คุณต้องการการระบายอากาศเป็นพิเศษ มอบการออกแบบที่นุ่มนวลและเย็นสบายกว่าขึ้นเดิม",
            "band": "NIKE",
            "size": "FREE",
            "color": "black",
            "amount": 5,
            "price": 6490.0,
            "discount": 300.0,
            "discountexpire": "2022-03-31",
            "sex": "FeMale",
            "type": "Running Shoes",
            "imgpath1": "/image1.jpg",
            "imgpath2": "/image2.jpg",
            "imgpath3": "/image3.jpg",
            "imgpath4": "/image4.jpg",
            "imgpath5": "/image5.jpg"
        }
    ]
}

```
