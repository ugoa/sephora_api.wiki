# APIs usage

## Query single product

### endpoint

`/product/:id`

### parameters

`none`

### example

`/product/13`

## Query multiple products

### endpoint

`/products`

### parameters

* `filter` filter params
* `sort` sort params
* `page` page params

### examples

* query all the products whose price are lower than 5,000

  `/products?filter[price_lt]=5000`

* query all the products whose category is markup

  `/products?filter[category_eq]=markup`

* query all the products whose category is markup or tools

  `/products?filter[category_in]=markup,tools`

* query all the products and sort them based on price

  `/products?sort=-price`(high to low)

  `/products?sort=price`(low to high)

* query all the products and sort them based on price and id

  `/products?sort=-price,name`(high to low for price, alphabetically for name)

* query paginated products.

  `/products?page[number]=2&page[size]=20`(get 20 products with offset 2)

* all together

  `/products?filter[category_in]=markup,tools&sort=-price,name&page[number]=2&page[size]=20`

* More matchers please visit [ransack mathcers](https://github.com/activerecord-hackery/ransack#search-matchers)
