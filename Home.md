Jmeter-json提取器的具体路径
json示例：
`{
    "store": {
        "book": [
            {
                "category": "reference",
                "author": "Nigel Rees",
                "title": "Sayings of the Century",
                "price": 8.95
            },
            {
                "category": "fiction",
                "author": "Evelyn Waugh",
                "title": "Sword of Honour",
                "price": 12.99
            }
        ],
        "bicycle": {
            "color": "red",
            "price": 19.95
        }
    },
    "expensive": 10
}`


JsonPath 	
* $.store.book[*].author	获取所有书的作者字段
* $..author	获取所有作者
* $.store.*	商店来的所有物件
* $.store..price	每个物件的价格
* $..book[0,1]	获取前两本书
* $..book[:2]	获取从索引0到2的所有书
* $..book[2:]	Book number two from tail
* $..book[?(@.isbn)]	All books with an ISBN number
* $.store.book[?(@.price < 10)]	All books in store cheaper than 10
* $..book[?(@.price <= $[‘expensive’])]	All books in store that are not “expensive”
* $..book[?(@.author =~ /.*REES/i)]	All books matching regex (ignore case)
* $..*	Give me every thing
* $..book.length()	The number of books
