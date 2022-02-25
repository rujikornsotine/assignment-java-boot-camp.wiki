## Customer
| Method | Url | Description |
| --- | --- | --- |
| GET | api/customer/getcustomerprofile/{username} | ใช้สำหรับดึงข้อมูลลูกค้า | 

ตัวอย่าง Request
```
CustMock001
```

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
```
```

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

| Method | Url | Description |
| --- | --- | --- |
| GET | api/product/listproductbykeyword/{keyword} | สำหรับค้นหาข้อมูลสินค้าตาม keyword | 

ตัวอย่าง Request
```
NIKE
```

ตัวอย่าง Json Response
```
{
    "productResponseList": [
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
| Method | Url | Description |
| --- | --- | --- |
| GET | api/product/getproductbyid/{productid} | สำหรับดึงข้อมูลสินค้าตาม ID | 

ตัวอย่าง Request
```
PD0005
```

ตัวอย่าง Json Response
```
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

```

## Cart

| Method | Url | Description |
| --- | --- | --- |
| POST | api/purchase/additemproduct | สำหรับเพิ่มสินค้าในตะกร้า | 

ตัวอย่าง Request
```
{
    "username" : "CustMock001",
    "productid":"PD0003",
    "amount":"2"
}

``` 

ตัวอย่าง Json Response
```
[]
```

| Method | Url | Description |
| --- | --- | --- |
| GET | /api/purchase/listbyusername/{username} | ดึงสินค้าที่มีในตระกร้าทั้งหมดของลูกค้า | 

ตัวอย่าง Request
```
CustMock001
``` 

ตัวอย่าง Json Response
```
   {
        "id": 1,
        "username": "CustMock001",
        "productid": "PD0003",
        "amount": 2,
        "price": 4490.0,
        "discount": 300.0,
        "actual_price": 4190.0,
        "sum_price": 8380.0
    }

```

| Method | Url | Description |
| --- | --- | --- |
| POST | api/purchase/edititemproduct | สำหรับแก้ไขสินค้าในตะกร้า | 

ตัวอย่าง Request
```
    {
        "id": 1,
        "username": "CustMock001",
        "productid": "PD0003",
        "amount": 5
    }

```

ตัวอย่าง Json Response
```
[]

```

| Method | Url | Description |
| --- | --- | --- |
| POST | api/purchase/deleteitemproduct | สำหรับลบสินค้าในตะกร้า | 

ตัวอย่าง Request
```
{
        "id": 1,
        "username": "CustMock001",
        "productid": " PD0003"
}

```

ตัวอย่าง Json Response
```
[]

```

## payment

| Method | Url | Description |
| --- | --- | --- |
| POST | api/payment/prepayment | ใช้สำหรับเตรียมการจ่ายเงิน | 

ตัวอย่าง Request
```
{
    "username": "CustMock001",
    "address": {
        "fullAddress": "test",
        "address": "test",
        "district": "test",
        "subdistrict": "test",
        "zipcode": "10270",
        "province": "สมุทรปราการ"
    },
    "purchaseList": [
        {
            "id": 1,
            "username": "CustMock001",
            "productid": "PD0003",
            "amount": 2,
            "price": 4490.0,
            "discount": 300.0,
            "actual_price": 4190.0,
            "sum_price": 8380.0
        }
    ]
}

```

ตัวอย่าง Json Response
```
{
    "id": 1,
    "refnumber": "PM00080488c6134f928c8734bf3ed3d4ca",
    "username": "CustMock001",
    "paymentamount": null,
    "paymentmethodid": null,
    "accountnumber": null,
    "accountname": null,
    "accountexpire": null,
    "cvv": null,
    "firstname": "Test01",
    "lastname": "Test01",
    "transactiondate": "2022-02-24T10:00:52.7626887",
    "expiredate": null,
    "barcode": null,
    "amount": 4190.0,
    "paymentflow": "PRE_PAYMENT",
    "deliveryname": null
}

```

| Method | Url | Description |
| --- | --- | --- |
| GET | api/payment/CheckCoupon/{couponcode} | ใช้เช็ค copponcode | 

ตัวอย่าง Request
```
1111122222
```

ตัวอย่าง Json Response
```
{
    "couponcode": "1111122222",
    "discount": 50.0,
    "couponname": "Couponส่วนลด50บาท",
    "description": null
}

```
| Method | Url | Description |
| --- | --- | --- |
| POST | api/payment/confirmpayment | สำหรับยืนยันและจ่ายเงินด้วยวิธีต่างๆ | 

ตัวอย่าง Request
```
{
    "username": "CustMock001",
    "couponcode": "1111122222",
    "refnumber": "PMdc0e4f9b8da64d56818ced05b911941d",
    "paymentmethodid": "PM002",
    "accountnumber": null,
    "accountname": null,
    "accountexpire": null,
    "cvv": null
}

```

ตัวอย่าง Json Response
```
{
    "id": 1,
    "refnumber": "PMdc0e4f9b8da64d56818ced05b911941d",
    "username": "CustMock001",
    "paymentamount": null,
    "paymentmethodid": "PM002",
    "accountnumber": null,
    "accountname": null,
    "accountexpire": null,
    "cvv": null,
    "firstname": "Test01",
    "lastname": "Test01",
    "transactiondate": "2022-02-24T10:48:00.495085",
    "expiredate": null,
    "barcode": "TestBarCode",
    "amount": 4140.0,
    "paymentflow": "CONFIRM_PAYMENT",
    "deliveryname": null
}

```

| Method | Url | Description |
| --- | --- | --- |
| GET | api/payment/listpaymentmethod | สำหรับ list ช่องทางการจ่ายเงิน | 

ตัวอย่าง Request
```

```

ตัวอย่าง Json Response
```
[
    {
        "id": 1,
        "paymentmethodid": "PM001",
        "paymentname": "CreditorDebit",
        "paymenttype": "01",
        "img_path": "/image1.jpg"
    },
    {
        "id": 2,
        "paymentmethodid": "PM002",
        "paymentname": "CounterService",
        "paymenttype": "02",
        "img_path": "/image1.jpg"
    },
    {
        "id": 3,
        "paymentmethodid": "PM003",
        "paymentname": "COD",
        "paymenttype": "03",
        "img_path": "/image1.jpg"
    }
]

```

## Authen

| Method | Url | Description |
| --- | --- | --- |
| GET | api/product/listproductbyrecommend | สำหรับดึงข้อมูลสินค้าเพื่อแสดงเป็น Default | 

ตัวอย่าง Request
```

``` 

ตัวอย่าง Json Response
```
{
    "username": "CustMock001",
    "authen": true
}

```
## Error

| Method | Url | Description |
| --- | --- | --- |
| all | all | สำหรับจัดการ error | 

ตัวอย่าง Request
```

``` 

ตัวอย่าง Json Response
```
{
    "timestamp": "2022-02-25T09:55:31.2560409",
    "status": 417,
    "errorMessage": "Purchase not found.",
    "errorCode": "PHE005"
}

```
