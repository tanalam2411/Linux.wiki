**Linux Commands** 

https://help.github.com/articles/organizing-information-with-tables/

| Command | Description | Example |
| --- | --- | --- |
| ls -R \| grep 'pattern$' | Detecting pattern at the end of a line. <br> -R -> recursively, $ -> matches end of line | ls -R \| grep '\.rar$' | 
| $ ls \| grep 'pattern' \| xargs rm | Giving grep output to rm. <br> ^ -> Startswith | $ ls \| grep '^Dar' \| xargs rm | 


