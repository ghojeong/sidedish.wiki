```
dish: [{
      "detail_hash": "HDF73", #detail_hash가 dish 테이블의 PK
      "image": string,	
      "alt": str,
      "title": str,
      "description": str,
      "n_price": "7,000",
      "menu_id": 1  #menu의 FK
}]

menu: [
	{"id":1,
              "name": 메인요리,
	"endpoint": main
	}
	{"id":2,
	"name": 국	
	"endpoint": soup
	}
	{"id":3,
	"name":반찬,
	"endpoint": side
	}
]

sale: [
       {"id" :1,
        "badge" : 이벤트특가,
        "sale_type" : percent,
        "sale_value" : 10
        }
       {"id": 2,
        "badge" : 론칭특가,
        "sale_type" : minus,
        "sale_value" : 1000		
]


dish_sale: [
        {"id": 1,
         "dish_pk" : HDF73,
         "sale_pk" : 1
        }
        {"id": 1,
         "dish_pk" : HDF73,
         "sale_pk" : 2
        }	
]

delivery: [
        {"id": 1,
         "type": 새벽배송	
]

dish_delivery: [
         {"id":1,
          "dish_pk": HDF73,
          "delivery_pk": 1
         }


menu_id => 메뉴는 섹션구분자 (메인=1, 국=2, 반찬=3)
select  from where menu_id like '1'
```