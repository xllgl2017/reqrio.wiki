## Rust API文档

### AcReq/ScReq - 异步/同步请求；异步需要打开aync features

#### set_alpn - 设置支持HTTP最高版本，默认HTTP/1.1，真实使用的版本需要和服务器协商

* 示例

```text
req.set_alpn(ALPN::HTTP11)
```

#### set_proxy - 设置代理，仅支持http_plain和socks5

认证模式中，username，password支持url编码

* 示例

```text
//无认证httpPlain
req.set_proxy(Proxy::try_from("http://127.0.0.1:5845")
//有认证socks5
req.set_proxy(Proxy::try_from("socks5://username:password@127.0.0.1:5845")
```

#### set_header_json - 设置请求头

* 示例

```text
let headers=json::object!{
    "user-agent":"okhttp/3.13"
}
req.set_header_json(headers)
```

#### insert_header - 添加请求头，添加一个请求头，已存在的会被覆盖

* 示例

```text
req.insert_header("custom","value")
```

#### remove_header - 删除一个请求头，并返回对应值

* 示例

```text
req.remove_header("secret_json")
```

#### set_params - 添加URL请求参数，传入json，传入后自动对值进行url编码

* 示例

```text
let params=json::object!{
    "query":"value",
    "page":1,
    "sort":true
}
req.set_params(params)
```

#### set_mtls - 设置mTls连接时所需的证书，ca仅在校验服务器证书/数据时需要

* 示例

```text
let certs=Certificate::from_pem_file("path/to/cert").unwrap();
let key=RsaKey::from_pri_pem_file("path/to/cert/key").unwrap();
req.set_mtls(certs,key,None);
```

#### set_auto_redirect - 设置对需要跳转的链接是否进行自动跳转

* 示例

```text
req.set_auto_redirect(false)//不进行自动跳转
```

#### set_verify - 是否校验服务器证书/数据(生产环境谨慎设置为false)

```text
req.set_verify(false);//不校验
```

### Fingerprint - 指纹数据(仅付费用户)

#### from_ja3 - 使用ja3设置tls指纹数据，需要token

```text
let finger=Fingerprint::from_ja3("<ja3>", "<token>");
```

#### from_ja4 - 使用ja4设置tls指纹数据，需要token

```text
let finger=Fingerprint::from_ja4("<ja4>", "<token>");
```

#### from_hex_all - 使用握手十六进制数据，需要token

包括client_hello+client_exchanged_key+change_cipher_spec

* 示例

```text
Fingerprint::from_hex_all("<hex(client_hello+client_exchanged_key+change_cipher_spec)>","<token>")
```

#### from_client_hello - ClientHello的十六进制数据，可以在Wireshark抓，需要token

* 示例

```text
Fingerprint::from_client_hello("<hex(client_hello)>","<token>")
```

#### random - 使用随机指纹

其他语言在构建session时有对应的参数

* 示例

```text
Fingerprint::random("<token>")
```


#### new - 自定义指纹
```text
let tls=Tl

```
