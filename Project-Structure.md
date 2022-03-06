# Project structure

## Frontend
 ### HTML 
* เป็นส่วนที่ Vue นั้น Render ออกมาเป็น UI ที่แสดงผลให้กับ User และเป็นส่วนหลักที่ User จะใช้ติดต่อกับ Pages และ Components ต่างๆ

### App.vue 
* เป็น Root ของหน้าทุกหน้า โดยมีหน้าที่เปรียบเสมือน Renderer ที่จะแสดงผล Components ในทุกครั้งที่มีการเปลี่ยนหน้าผ่านตัว Router

### Router 
* เป็นส่วนในการทำการเปลี่ยนไปยังหน้าต่างๆภายในเว็บไซต์

### Main.vue
* เป็นหน้าหลักของ web-application เมื่อเริ่มต้นใช้งานจะแสดงผลหน้า Main ก่อนเป็นอันดับ แรก โดยให้ผู้ใช้เลือกสถานที่แนะนำหรือค้นหาสถานที่ที่ผู้ใช้ต้องการจะค้นหา

### Detail.vue
* เป็นหน้าแสดงรายละเอียดของสถานที่ ตามรหัสสถานที่ๆรับมาจากใน path โดยจะแสดงคะแนนรีวิว ชื่อสถานที่ รูปภาพ คำบรรยาย และวิธีการติดต่อ

### Result.vue
* เป็นหน้าแสดงผลลัพธ์จากการค้นหาโดยรับข้อมูลมาจาก component searchBar.vue โดยจะแสดงข้อมูลผลลัพธ์การค้นหาพร้อมชื่อที่อยู่และรายละเอียดที่อยู่เชิงลึก

### searchBar.vue
* เป็น Component สำหรับเก็บ Input ของ Keyword ที่ผู้ใช้ต้องการค้นหาตามชื่อสถานที่ รวมถึง Dropdown ตัวเลือก สำหรับการค้นหาที่เจาะจงประเภทของสถานที่ <br/>และสามารถส่งต่อข้อมูล Input นี้ไปยังหน้า Result ต่อไป


### Card.vue
* เป็น Component สําหรับแสดงผลข้อมูลสถานที่กินและเที่ยว ที่ได้จากการดึง api แล้วแสดงผลในรูปแบบ Card มีรูปภาพและข้อมูลเบื้องต้นเป็นองค์ประกอบ <br/>และมีปุ่มไว้สําหรับ
ดูข้อมูลแบบตัวเต็มได้ไปยังหน้า Detail.vue

### ReviewsBox.vue
* เป็น Component สำหรับแสดงผลกล่องความคิดเห็น โดยดึงข้อมูลมาจาก Database(MongoDB) โดยจะแสดงผลก็ต่อเมื่อ id ของสถานที่ตรงกับ plac_id ใน database




# Backend

ในส่วนของฝั่ง backend เราได้ใช้ External Database โดยทำการดึงข้อมูลมากจาก TAT API ซึ่งเป็นการให้บริการข้อมูลสถานที่ท่องเที่ยว สถานที่สำคัญ และกิจกรรมต่างๆ จากการท่องเที่ยวแห่งประเทศไทย. <br/>ในรูปแบบบริการออนไลน์ ซึ่งมีตัวอย่างการทำงานเหมาะสำหรับนักพัฒนาแอปพลิเคชันทุกระดับ

### TAT API Web Service API : GetAttractionDetail
เป็น API สำหรับค้นหาข้อมูลสถานที่ท่องเที่ยว โดยทำการส่งข้อมูล latitude longitude และชื่อสถานที่ที่ผู้ใช้ต้องการค้นหาไปยัง TAT API เพื่อนำไปค้นหาข้อมูลที่สอดคล้องกับผู้ใช้งานต้องการแล้วนำมาแสดงผลบนฝั่ง frontend โดยข้อมูลที่ได้รับจะเป็นรูปแบบ json ดังตัวอย่างข้างล่าง

```json
{
    "result": {
        "place_id": "P03000001",
        "place_name": "พระตำหนักภูพิงคราชนิเวศน์",
        "latitude": 18.805148,
        "longitude": 98.901021,
        "map_code": "",
        "sha": {
            "sha_name": "",
            "sha_type_code": "",
            "sha_type_description": "",
            "sha_cate_id": "",
            "sha_cate_description": ""
        },
        "place_information": {
            "introduction": "เป็นพระตำหนักประทับแปรพระราชฐานในวโรกาสที่เสด็จมาทรงงาน หรือเยี่ยมเยียนราษฎรในจังหวัดเชียงใหม่หรือจังหวัดในเขตภาคเหนือ ภายในบริเวณพระตำหนัก มีสถานที่น่าชมต่าง ๆ เช่น พระตำหนักต่าง ๆ เรือนปีกไม้ หอพระ สวนกุหลาบ เป็นต้น",
            "detail": "ชมความงามอันประณีตของพระตำหนักภูพิงคราชนิเวศน์ที่พระบาทสมเด็จพระเจ้าอยู่หัวทรง โปรดเกล้าฯ ให้สร้างขึ้นเมื่อ พ.ศ. 2504 เพื่อใช้เป็นที่ประทับในโอกาสที่เสด็จพระราชดำเนินแปรพระราชฐานมาประทับแรม ณ จังหวัดเชียงใหม่นี้ รวมทั้งยังใช้รับรองพระราชอาคันตุกะในวโรกาสต่าง ๆ บรรยากาศโดยรอบพระตำหนักรายล้อมด้วยภูมิประเทศที่สวยงาม มีอากาศเย็นสบายตลอดทั้งปี ส่วนภายในบริเวณประกอบไปด้วยพระตำหนักพฤกษาวิสุทธิคุณ เป็นอาคาร 2 ชั้น มีชั้นใต้ดินตั้งอยู่บนเนิน และพระตำหนักยูคาลิปตัส 1 ที่ใช้ไม้ยูคาลิปตัสมาก่อสร้างในรูปแบบ log cabin และยังมีเรือนรับรองเป็นอาคาร 2 ชั้นแบบไทยประยุกต์ ซึ่งใช้เป็นที่พำนักของพระราชอาคันตุกะ และข้าราชการชั้นผู้ใหญ่ที่ตามเสด็จ นอกจากนี้ในบริเวณพระตำหนักมีอ่างเก็บน้ำขนาดใหญ่ที่มีภูมิทัศน์สวยงามสดชื่น สวนเฟิร์นธรรมชาติ มีอาคารที่จัดแต่งเป็นสวนดอกไม้ละลานตา โดยเฉพาะดอกกุหลาบหลากสายพันธุ์ที่พากันอวดช่อดอกดูสดใส ท่องเที่ยวพระตำหนักภูพิงคราชนิเวศน์ มีกฎระเบียบสำหรับการเข้าชมในเรื่องของการแต่งกาย และจะงดให้บริการยืมคืนเสื้อผ้านักท่องเที่ยวที่แต่งกายไม่สุภาพ หรือไม่เรียบร้อย ตั้งแต่วันที่ 1 เมษายน 2560 เป็นต้นไป งดให้บริการรถไฟฟ้านำเที่ยวชั่วคราว เนื่องจากอยู่ในระหว่างปรับปรุงระบบ ที่ตั้ง : ตั้งอยู่บนดอยบวกห้า ตำบลสุเทพ อำเภอเมือง จังหวัดเชียงใหม่ เปิดทุกวัน เวลา 08.30-16.30 น. เวลาจำหน่ายบัตร 08.30-15.30 แต่ทั้งนี้จะงดการเข้าชมพระตำหนักฯ ระหว่างเสด็จแปรพระราชฐาน (ประมาณเดือนมกราคมถึงต้นเดือนมีนาคม) ค่าเข้าชม 20 บาท สำหรับผู้ใหญ่ เด็ก 10 บาท ชาวต่างชาติ 50 บาท สอบถามเพิ่มเติมได้ที่ โทร. 0 5322 3065 หรือ www.bhubingpalace.org",
            "attraction_types": [
                {
                    "code": "18",
                    "description": "พระราชวัง"
                }
            ],
            "activities": null,
            "fee": {
                "thai_child": "",
                "thai_adult": "",
                "foreigner_child": "",
                "foreigner_adult": ""
            },
            "targets": null
        },
        "location": {
            "address": "",
            "sub_district": "ช้างเผือก",
            "district": "เมืองเชียงใหม่",
            "province": "เชียงใหม่",
            "postcode": "50300"
        },
        "contact": {
            "phones": [
                "0 5322 3065"
            ],
            "mobiles": null,
            "fax": null,
            "emails": null,
            "urls": null
        },
        "thumbnail_url": "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Thumbnail/P03000001.jpeg",
        "web_picture_urls": [
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Picture/P03000001_1.jpeg",
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Picture/P03000001_2.jpeg",
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Picture/P03000001_3.jpeg"
        ],
        "mobile_picture_urls": [
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/PictureMob/P03000001_1.jpeg",
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/PictureMob/P03000001_2.jpeg",
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/PictureMob/P03000001_3.jpeg"
        ],
        "facilities": null,
        "services": null,
        "payment_methods": null,
        "how_to_travel": "",
        "opening_hours": {
            "open_now": false,
            "periods": [
                {
                    "open": {
                        "day": 1,
                        "time": "0800"
                    },
                    "close": {
                        "day": 1,
                        "time": "1800"
                    }
                },
                {
                    "open": {
                        "day": 2,
                        "time": "0800"
                    },
                    "close": {
                        "day": 2,
                        "time": "1800"
                    }
                },
                {
                    "open": {
                        "day": 3,
                        "time": "0800"
                    },
                    "close": {
                        "day": 3,
                        "time": "1800"
                    }
                },
                {
                    "open": {
                        "day": 4,
                        "time": "0800"
                    },
                    "close": {
                        "day": 4,
                        "time": "1800"
                    }
                },
                {
                    "open": {
                        "day": 5,
                        "time": "0800"
                    },
                    "close": {
                        "day": 5,
                        "time": "1800"
                    }
                },
                {
                    "open": {
                        "day": 6,
                        "time": "0800"
                    },
                    "close": {
                        "day": 6,
                        "time": "1800"
                    }
                },
                {
                    "open": {
                        "day": 7,
                        "time": "0800"
                    },
                    "close": {
                        "day": 7,
                        "time": "1800"
                    }
                }
            ],
            "weekday_text": {
                "day1": {
                    "day": "จันทร์",
                    "time": "08:00 - 18:00"
                },
                "day2": {
                    "day": "อังคาร",
                    "time": "08:00 - 18:00"
                },
                "day3": {
                    "day": "พุธ",
                    "time": "08:00 - 18:00"
                },
                "day4": {
                    "day": "พฤหัสบดี",
                    "time": "08:00 - 18:00"
                },
                "day5": {
                    "day": "ศุกร์",
                    "time": "08:00 - 18:00"
                },
                "day6": {
                    "day": "เสาร์",
                    "time": "08:00 - 18:00"
                },
                "day7": {
                    "day": "อาทิตย์",
                    "time": "08:00 - 18:00"
                }
            },
            "special_close_text": ""
        },
        "destination": "เชียงใหม่",
        "tags": null,
        "update_date": "2022-02-17T14:08:51.367",
        "hit_score": null
    }
}
```

### TAT API Web Service API : GetRestaurantDetail
เป็น API สำหรับค้นหาข้อมูลร้านอาหาร โดยทำการส่งข้อมูล latitude longitude และชื่อสถานที่ที่ผู้ใช้ต้องการค้นหาไปยัง TAT API เพื่อนำไปค้นหาข้อมูลที่สอดคล้องกับผู้ใช้งานต้องการแล้วนำมาแสดงผลบนฝั่ง frontend โดยข้อมูลที่ได้รับจะเป็นรูปแบบ json ดังตัวอย่างข้างล่าง
Responsibility

```json
{
    "result": {
        "place_id": "P08000001",
        "place_name": "อัลโดส์",
        "latitude": 13.72042,
        "longitude": 100.528338,
        "sha": {
            "sha_name": "",
            "sha_type_code": "",
            "sha_type_description": "",
            "sha_cate_id": "",
            "sha_cate_description": ""
        },
        "place_information": {
            "introduction": "",
            "detail": "",
            "restaurant_types": [
                {
                    "code": "60",
                    "description": "จัดเลี้ยงบริษัท"
                },
                {
                    "code": "61",
                    "description": "ดินเนอร์แบบทางการ"
                },
                {
                    "code": "66",
                    "description": "ผับและบาร์"
                },
                {
                    "code": "68",
                    "description": "โรแมนติก เดตแรก"
                }
            ],
            "cuisine_types": null
        },
        "location": {
            "address": "",
            "sub_district": "ยานนาวา",
            "district": "สาทร",
            "province": "กรุงเทพมหานคร",
            "postcode": "10120"
        },
        "contact": {
            "phones": null,
            "mobiles": null,
            "fax": null,
            "emails": null,
            "urls": null
        },
        "thumbnail_url": "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Thumbnail/P08000001.jpeg",
        "web_picture_urls": [
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Picture/P08000001_1.jpeg"
        ],
        "mobile_picture_urls": [
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/PictureMob/P08000001_1.jpeg"
        ],
        "facilities": null,
        "services": null,
        "payment_methods": [
            {
                "code": "CS",
                "description": "เงินสด"
            }
        ],
        "how_to_travel": "",
        "opening_hours": {
            "open_now": null,
            "periods": null,
            "weekday_text": {
                "day1": null,
                "day2": null,
                "day3": null,
                "day4": null,
                "day5": null,
                "day6": null,
                "day7": null
            },
            "special_close_text": ""
        },
        "destination": "กรุงเทพมหานคร",
        "tags": null,
        "standard": "มาตรฐานการบริการอาหารเพื่อการท่องเที่ยว",
        "awards": [
            ""
        ],
        "michelins": null,
        "update_date": "2019-09-23T14:45:25.763",
        "area": "เยาวราช",
        "hit_score": null
    }
}
```

### TAT API Web Service API : GetAccommodationDetail
เป็น API สำหรับค้นหาข้อมูลสถานที่พัก โดยทำการส่งข้อมูล latitude longitude และชื่อสถานที่ที่ผู้ใช้ต้องการค้นหาไปยัง TAT API เพื่อนำไปค้นหาข้อมูลที่สอดคล้องกับผู้ใช้งานต้องการแล้วนำมาแสดงผลบนฝั่ง frontend โดยข้อมูลที่ได้รับจะเป็นรูปแบบ json ดังตัวอย่างข้างล่าง

```json
{
    "result": {
        "place_id": "P02000001",
        "place_name": "อมารี ดอนเมือง แอร์พอร์ต กรุงเทพ",
        "latitude": 13.920694,
        "longitude": 100.600622,
        "sha": {
            "sha_name": "อมารี ดอนเมือง แอร์พอร์ต กรุงเทพฯ",
            "sha_type_code": "2",
            "sha_type_description": "โรงแรมและที่พัก สถานที่จัดการประชุม",
            "sha_cate_id": "3",
            "sha_cate_description": "SHA Extra+"
        },
        "place_information": {
            "introduction": "ด้วยห้องพักเหนือระดับ พร้อมกับภัตตาคารมากมายและสิ่งอำนวยความสะดวกทางธุรกิจชั้นยอด ทำให้โรงแรมอมารี ดอนเมืองเป็นตัวเลือกยอดนิยมของทั้งนักธุรกิจและนักท่องเที่ยว โดยห้องพักที่ได้รับการตกแต่งอย่างดี 423 ห้องเพียบพร้อมไปด้วยความสะดวกสบาย ขณะที่ภัตตาคารในโรงแรมก็เหมาะสำหรับใช้จัดงานทุกชนิด ตั้งแต่ปาร์ตี้ส่วนตัวไปจนถึงงานฉลองสุดอลังการ",
            "detail": "ด้วยห้องพักเหนือระดับ พร้อมกับภัตตาคารมากมายและสิ่งอำนวยความสะดวกทางธุรกิจชั้นยอด ทำให้โรงแรมอมารี ดอนเมืองเป็นตัวเลือกยอดนิยมของทั้งนักธุรกิจและนักท่องเที่ยว โดยห้องพักที่ได้รับการตกแต่งอย่างดี 423 ห้องเพียบพร้อมไปด้วยความสะดวกสบาย ขณะที่ภัตตาคารในโรงแรมก็เหมาะสำหรับใช้จัดงานทุกชนิด ตั้งแต่ปาร์ตี้ส่วนตัวไปจนถึงงานฉลองสุดอลังการ",
            "accommodation_types": [
                {
                    "code": "18",
                    "description": "โรงแรมที่จดทะเบียน"
                }
            ],
            "register_license_id": "มทท.202-003-590015-3",
            "hotel_star": "4",
            "display_checkin_time": "15:00",
            "display_checkout_time": "12:00",
            "number_of_rooms": 423,
            "price_range": "2000 - 4500"
        },
        "location": {
            "address": "333 ถนนเชิดวุฒิกาศ",
            "sub_district": "ดอนเมือง",
            "district": "ดอนเมือง",
            "province": "กรุงเทพมหานคร",
            "postcode": "10210"
        },
        "contact": {
            "phones": [
                "02-566-1020"
            ],
            "mobiles": null,
            "fax": "02-566-1941",
            "emails": [
                "reservations@airport.amari.com"
            ],
            "urls": [
                "www.amari.com/donmuang"
            ]
        },
        "thumbnail_url": "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Thumbnail/P02000001.jpeg",
        "web_picture_urls": [
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/Picture/P02000001_1.jpeg"
        ],
        "mobile_picture_urls": [
            "https://tatapi.tourismthailand.org/tatfs/Image/CustomPOI/PictureMob/P02000001_1.jpeg"
        ],
        "facilities": [
            {
                "code": "PK",
                "description": "ที่จอดรถ"
            }
        ],
        "services": null,
        "payment_methods": [
            {
                "code": "CR",
                "description": "บัตรเครดิต"
            },
            {
                "code": "CS",
                "description": "เงินสด"
            }
        ],
        "how_to_travel": "",
        "destination": "กรุงเทพมหานคร",
        "tags": null,
        "standard": "มาตรฐานที่พักเพื่อการท่องเที่ยวประเภทโรงแรม ระดับ 1-4 ดาว",
        "awards": [
            ""
        ],
        "update_date": "2020-01-13T14:51:01.173",
        "rooms": null,
        "hit_score": null
    }
}
```



