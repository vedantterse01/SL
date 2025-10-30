echo "test" > file.txt

md5sum file.txt      # MD5 hash

sha1sum file.txt     # SHA-1 hash

sha512sum file.txt      # SHA-256 hash

after that change some content in the file.txt and again run

md5sum file.txt
sha1sum file.txt
sha512sum file.txt

you will see different hash 
