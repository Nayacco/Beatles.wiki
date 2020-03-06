使用 ffmpeg 将 flac 压缩为 MP3 

> find . -name "*.flac" -exec ffmpeg -i {} -ab 160k -map_metadata 0 -id3v2_version 3 {}.mp3 \;