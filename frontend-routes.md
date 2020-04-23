#Frontend Routes


***

Here is the structure of our components

- `Root`
    - `App`
        - `NavBar`
        - (main content here)
        - `BoxDisplay`
        - `Footer`

inside of the main component you have all of this going on

- `/`
    - `HomePage`
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`
- `/home`
    - `CategoryHeader`
    - `SectionDisplay`
        - `SectionBanner`
        - `CategoryDisplay`
            - `CategoryHomeBanner`
            - `CategorySubDisplay`
                - `CategoryItem`
- `/category/:categoryId`
    - `CategoryShowBanner`
    - `CategoryShow`
        - `CategoryItem`

- `/product/:product_id`
    - `ProductShow`

- `/checkout`
    - `CheckoutForm`
- `/orders`
    - `OrderIndex`
- `/order/:orderId`
    - `OrderShow`
    






    