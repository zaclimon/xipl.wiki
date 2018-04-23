# Base Endpoint

This endpoint is common to every Xtream Codes based provider and is used to download a M3U playlist to the user. It's structure will in most cases have this form/syntax:

`http://url:port/get.php?username=xxxx&password=xxxx&type=m3u_plus&output=ts`

  - `url`: The URL of the service provider
  - `port`: The port used by the service provider
  - `username`: The username of an account from this provider
  - `password`: The password of an account from this prrovider
  - `type`: The type of playist. By default, `m3u` and `m3u_plus` are available for options but `m3u_plus` is the option given by default. `m3u_plus` is a special type of playlist where the EPG ID and logo URL for a given `AvContent`
  - `output`: The output type of the stream. `ts`, `hls` and `rtmp` are available. By default it will be `ts` which represents the MPEG_TS container. The two other formats are `hls` for HTTP Live Streaming (HLS) and `rtmp` for Real Time Messaging Protocol (RTMP) 