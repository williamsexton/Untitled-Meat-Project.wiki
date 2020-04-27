Welcome to the Meat-Website-Fullstack-Project wiki!

# `users`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|   `email`       | string      |   not null, unique |
|`password_digest`| string       |    not null |
|`session_token`| string      |    not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

user 
index on email, index on session token
`has_many :orders`, 
`has_one box`,
`has_many :subscriptions`,
`has_many :testimonials`
`has_many :box_products, through: :box`
`has_many :subscribed_products, through: :subscriptions`
`has_many :ordered_products, through: :orders`


# `products`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|`description`    | text       |    not null |
|`price`    | float       |    not null |
|`image_url`    | string       |    not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

`has_many :box_inclusions`
`has_many :set_inclusions`
`has_many :order_inclusions`
`has_many :subscriptions`


# `boxes`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|   user_id     | integer      |   not null, foreign_key      |
| `price`           | float       | not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

unique index on user_id,
`belongs_to :user`,
`has_many :box_inclusions`
`has_many :prooducts(and sets) through box_inclusions`


# `categories`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
| `name`           | string       | not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

`belongs_to :box`
`has_many :set inclusions`
`has_many :products through set inclusions`

# `orders`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
| `price`           | float       | not null |
|   `user_id`     | integer      |   not null, foreign_key      |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

`belongs_to :user`
`has_many :order inclusions`
`has_many :products through order inclusions`

# `inclusions`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|   `product_id`     | integer      |   not null, foreign_key      |
|`productable_id`     | integer       |    not null, foreign_key |
|   `productable_type`| string      |   not null      |
|`quantity`     | integer       |    not null |
|`created_at`      | timestamp       |    not null |
|`updated_at`      | timestamp       |    not null |

POLYMORMPIC JOINS TABLE
`belongs_to :product`
`belongs_to :set/category/order/box` (polymorph)

# `subscriptions`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|   `user_id`     | integer      |   not null, foreign_key     |
|`product_id`     | integer       |    not null, foreign_key |
|`price`    | float       |    not null |
|`quantity`     | integer       |    not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

joins table
`belongs_to :user`
`belongs_to :product`


# `testimonials`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|   `user_id`     | centered      |   not null, unique      |
|`product_id`     | integer       |    not null, foreign_key |
|`body`           | text       |    not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

unique index on [user_id, product_id]
`belongs_to :user`,
`belongs_to :product`


# `sets`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
| `price`           | float       | not null |
| `name`           | string       | not null |
|`created_at`           | timestamp       |    not null |
|`updated_at`           | timestamp       |    not null |

`belongs_to :box`
`has_many :set inclusions`
`has_many :products through set inclusions`



# `box_inclusions`
| table-name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | primary-key, unique |
|   `box_id`     | integer      |   not null, foreign_key      |
|`boxable_id`     | integer       |    not null, foreign_key |
|   `boxable_type`| string      |   not null      |
|`quantity`     | integer       |    not null |
|`created_at`      | timestamp       |    not null |
|`updated_at`      | timestamp       |    not null |

POLYMORMPIC JOINS TABLE
`belongs_to :box`
`belongs_to :set/product` (polymorph)




