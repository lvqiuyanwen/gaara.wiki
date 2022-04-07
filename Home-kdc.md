 
app和门锁需要共享对称秘钥（session key） > 秘钥.docx描述的算法，生产者消费者模式

1 app和门锁都向kdc服务器注册自己的秘钥

2 app向kdc服务器请求获取session key

​		app将请求参数，用app秘钥加密发送给kdc，

​        kdc将app标识和session key用门锁秘钥加密，然后和session key再次用app秘钥加密返回给app

​       返回内容包括两部分：一部分是给门锁用门锁的秘钥解密的内容（包含通信方app的标识和session key）

​                    一部分是app用自己的秘钥解密获取session key

3 app得到返回内容后，用app的秘钥解密得到session key和 另一部分用门锁秘钥加密的内容

4 将门锁秘钥加密的内容发送给门锁，门锁用自己的秘钥解密得到 session key

5 app和门锁可以用session key加解密发送消息

在2完成后，3可以对请求时间，通信方标识等做判断，确保是app和门锁通信