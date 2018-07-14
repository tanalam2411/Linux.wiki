**Linux Commands** 

https://help.github.com/articles/organizing-information-with-tables/

| Command | Description | Example |
| --- | --- | --- |
| ls -R \| grep 'pattern$' | Detecting pattern at the end of a line. <br> -R -> recursively, $ -> matches end of line | ls -R \| grep '\.rar$' | 
| ls \| grep 'pattern' \| xargs rm | Giving grep output to rm. <br> ^ -> Startswith | ls \| grep '^Dar' \| xargs rm | 
| grep 'pattern1 \\\| pattern 2' filename | Grep OR Using \\\| <br> \| -> Or operator | ls \| grep 'Tech\\\|Sales' employee.txt |
| grep -E 'pattern1 \| pattern2' filename <br> egrep 'pattern1 \| pattern2' filename | Grep OR Using -E or egrep <br> -E -> extended regexp. | grep -E 'Tech\|Sales' employee.txt <br> egrep 'Tech\|Sales' employee.txt| 

