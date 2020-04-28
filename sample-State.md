```
{
    entities: {
        products: {
            1: {
                id: 1,
                name: "Prime Rib: Grassfed, midnight's farm"
                description: "A steak that will change your life, with incredible flavor and impressive marbling....",
                price: 25.00,
                imgUrl: "sample_url_1"
                },
              2: {
                id: 2,
                name: "New York Strip: Grassfed, sweetgrass farm"
                description: "Sweetgrass farm is known for their exceptional american wagyu, featured in books about gourmet steaks...",
                price: 19.00,
                imgUrl: "sample_url_2"
                },
            3: {
                id: 3,
                name: "Ground Beef: Grassfed, SuperNatural farm"
                description: "You likely know this beef from the weekly farmer's market, where the farmers themselves can be found grilling up... .",
                price: 7.00,
                imgUrl: "sample_url_3"
                }
        },
        users: {
            11: {
                id: 11,
                username: "will@meat.com",  
                subscriptiohnids: [1,2,3] 
                },
            25: {
                id: 25,
                username: "mrBeef@beef.gov",
                subscriptiohnids: [3]
                }
        },
        box: {
            77: {
                id: 77,
                price: 51.00,
                userId: 11,
                productIds: [1,2]     
                },
            101: {
                id: 101,
                price: 7.00,
                userId: 25, 
                productIds: [1,2,3]        
                },
         
        },
        sets: {
            88: {
                id: 88,
                price: 40.00,
                productIds: [1,2]        
                },
            100: {
                id: 100,
                price: 22.00,
                productids: [2,3] 
                }
        },
        orders: {
            97: {
                id: 97,
                price: 51.00,
                userId: 11,
                productIds: [1,2,3]        
                },
            18: {
                id: 18,
                price: 7.00,
                userId: 25,
                productIds: [3] 
                }
        },

    
        orderInclusions: {
            10: {
                id:10
                orderId: 77:
                productId: 1,
                },
            11: {
                id:11
                orderId: 77,
                productId: 2,
                },
            12: {
                id:12
                orderId: 77,
                productId: 3,
                },
        }
    
        boxInclusions: {
            1: {
                id:1
                boxId: 13,
                boxableId: 1,
                boxableType: 'product'
                },
            2: {
                id:2
                boxId: 20,
                boxableId: 12,
                boxableType: 'product'
                },
            3: {
                id:3
                boxId: 29,
                boxableId: 40,
                boxableType: 'set'
            },
        },
    
        setInclusions: {
            2: {
                id:2
                setId: 8,
                productId: 1,
                },
            5: {
                id:5
                setId: 17,
                productId: 1,
                },
        }

        subscriptions: {
            3: {
                id:3
                userId: 11,
                productId: 1,
                },
            9: {
                id:9
                userId: 25,
                productId: 3,
                },
        },
        testimonials: {
            22: {
                id:22
                userId: 11,
                productId: 2,
                },
            38: {
                id:38
                userId: 25,
                productId: 3,
                body: "this meat's pretty good i tell you hwat"
                },
        }
    },

    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"]
  },
    session: { currentUserId: 420 }
}

```