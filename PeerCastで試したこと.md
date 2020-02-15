## PCPハンドシェイク
```rb
host = 'xxx.xxx.xxx.xxx'
sock = TCPSocket.open(host, 7144)
messsage = "\x70\x63\x70\x0a\x04\x00\x00\x00\x01\x00\x00\x00\x68\x65\x6c\x6f\x00\x00\x00\x80"
sock.write(messsage)
response = sock.read
pp response: response
puts response
response.start_with?("oleh") #=> true ハンドシェイク成功！ ポート開放されてる！
sock.close
```

## チャンネル情報の取得
```rb
host = 'xxx.xxx.xxx.xxx'
sock = TCPSocket.open(host, 7144)
messsage = "GET /channel/BC3A8E23D78DC4314385C3C3BC60138B HTTP/1.0\r\nx-peercast-pcp:1\r\n\r\n"
sock.write(messsage)
response = sock.read
pp response: response
puts response
sock.close

[56] pry(main)> puts response
HTTP/1.0 200 OK
Server: PeerCastStation/2.6.2.0
Accept-Ranges: none
x-audiocast-name: ドット打ちれんしゅう
x-audiocast-bitrate: 1444
x-audiocast-genre: tp@@+生活
x-audiocast-description: じゅんびUNKごはん
x-audiocast-url: http://jbbs.shitaraba.net/computer/33715/
x-peercast-channelid: BC3A8E23D78DC4314385C3C3BC60138B
Content-Type:application/x-peercast-pcp
```