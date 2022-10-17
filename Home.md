Welcome to the ETH1 wiki!

1.github源码地址 https://github.com/etherdaoorg/ETH1

2.官网 www.etherdao.org

3.项目通证简称eth1

4.初始供应量1Trillion,总供应量不固定,it's about  0.4% /Year inflation. EIP 1559燃烧，实质是通缩货币政策。

5.币种精度为18同eth一样

6.区块浏览器 scan.etherdao.org

7.共识算法pow
请确认以上信息是否正确.
答:

1.能提供下区块浏览器吗(测试网、主网如果定了麻烦都提供下)?比如测试网的有没？
答:

2.eth可以用web3j来离线签名、序列化、反序列化、广播等,eth1同eth是吧?主币转账、token合约交易同eth？
答:

3.eth签名有个chain_id请问eth1测试网、主网的chain_id是多少?
答:主网chain_id 111主网111没变动哈?,测试网chain_id 123我见刚才发的是120改了是吧?

4.eth1提供的rpc接口也和eth相同的哈(比如rpc、rpc请求参数、rpc响应结果格式都相同)?下面列出几个rpc例子:
比如获取区块高度rpc:
curl --location --request POST 'http:host:port' \
--header 'Content-Type: application/json' \
--data-raw '{
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_blockNumber",
    "params": []
}'

获取区块详情rpc:
curl --location --request POST 'http:host:port' \
--header 'Content-Type: application/json' \
--data-raw '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "eth_getBlockByNumber",
    "params": ["0x29245", true]
}'

根据txHash获取交易详情rpc:
curl -X POST -k -H 'Content-Type: application/json;charset=utf-8' -i 'http:host:port' --data '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "eth_getTransactionByHash",
    "params": ["0x0460b4b3647a9fb861a98c9fda0d1633f5f8b70b18f7056758c4ef49cd8b4601"]
}'

获取交易回执rpc:
curl -X POST -k -H 'Content-Type: application/json;charset=utf-8' -i 'http:host:port' --data '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "eth_getTransactionReceipt",
    "params": ["0x71d2aa9af2d0ebe40e44b36906a0d1965417731f1aa8125864bea0ca14d45f0b"]
}'

广播交易:
curl --location --request POST 'http:host:port' \
--header 'Content-Type: application/json' \
--data-raw '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "eth_sendRawTransaction",
    "params": ["0x****"]
}'


查询地址余额rpc:
curl --location --request POST 'http:host:port' \
--header 'Content-Type: application/json' \
--data-raw '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "eth_getBalance",
    "params": ["0x354a9852733c207d9723c4ffaf6532786cba2338","latest"]
}'

获取gasPrice rpc:
curl --location --request POST 'http:host:port' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "eth_gasPrice",
    "params": [],
    "id": 1
}'


查询地址是否为合约地址rpc:
curl -X POST -k -H 'Content-Type: application/json;charset=utf-8' -i 'http:host:port' --data '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "eth_getCode",
    "params": ["0x51e44ffad5c2b122c8b635671fcc8139dc636e82", "latest"]
}'  
答:

5.eth1主网启动后区块高度从1开始的吗?
答:

6.合并前ETH最后一个块的快照。ETH:ETH1=1:10000,eth1主网启动后,
合并之前地址有eth的都会按照1:10000的比例持有eth1,
我们可以根据地址从区块浏览器或rpc接口查询到地址持有的eth1是吗?
比如根据地址通过rpc查询到地址余额,这个余额是可用的哈?(比如a地址在eth merge前有1个eth,eth1主网启动后,a地址持有10000个eth1对吧?
主网启动后,a地址立马就有10000个eth1了是吗?有延迟吗?)
答:

7.eth1主网启动后只有主币(eth1)是吗？比如合并前eth上面的tokens都不会在eth1主网上存在的?

8.eth1地址同eth?地址校验同eth?

9.fee计算方式同eth?会继续支持eip1559等协议是吗?

10.nonce是从0开始还是同eth merge前的?(比如a地址在eth merge前有1个eth,nonce=2,eth1主网启动后,a地址持有10000个eth1,nonce是0还是2?)