## PCPハンドシェイク
```rb
host = 'xxx.xxx.xxx.xxx'
sock = TCPSocket.open(host, 7144)
messsage = "pcp\x0a\x04\x00\x00\x00\x01\x00\x00\x00helo\x00\x00\x00\x80" # pcp helo
sock.write(messsage)
response = sock.read
pp response: response # pcp oleh
# => "oleh\x01\x00\x00\x80sid\x00\x10\x00\x00\x00+K\x1Cg$1K\xFC\x99\x89o\xAE\xF4\xFD\xE8Q"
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