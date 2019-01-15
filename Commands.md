**Linux Commands** 

https://help.github.com/articles/organizing-information-with-tables/

<table class="tg">
  <tr>
    <th class="tg-yw4l" ><b>Command</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
    <th class="tg-yw4l"><b>Example</b></th>
  </tr>
    
  <tr>
    <td class="tg-yw4l">ls -R | grep 'pattern$'</td>
    <td class="tg-yw4l">
        Detecting pattern at the end of a line. <br> -R -> recursively, $ -> matches end of line
    </td>
    <td class="tg-yw4l">
    ls -R | grep '\.rar$'
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l">ls | grep 'pattern' | xargs rm</td>
    <td class="tg-yw4l">
        Giving grep output to rm. <br> ^ -> Startswith
    </td>
    <td class="tg-yw4l">
    ls | grep '^Dar' | xargs rm
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l">grep 'pattern1 | pattern 2' filename</td>
    <td class="tg-yw4l">
        Grep OR Using | <br> | -> Or operator
    </td>
    <td class="tg-yw4l">
    ls | grep 'Tech|Sales' employee.txt
    </td>
  </tr>
    
  <tr>
    <td class="tg-yw4l">grep -E 'pattern1 | pattern2' filename <br> egrep 'pattern1 | pattern2' filename</td>
    <td class="tg-yw4l">
        Grep OR Using -E or egrep <br> -E -> extended regexp.
    </td>
    <td class="tg-yw4l">
    grep -E 'Tech|Sales' employee.txt <br> egrep 'Tech|Sales' employee.txt
    </td>
  </tr>
    
  <tr>
    <td class="tg-yw4l">grep -E 'pattern1.*pattern2 | pattern2.*pattern1' filename</td>
    <td class="tg-yw4l">
        grep all the lines that contain both “Manager” and “Sales” in it (in any order).
    </td>
    <td class="tg-yw4l">
    grep -E 'Manager.*Sales|Sales.*Manager' employee.txt
    </td>
  </tr>
    
  <tr>
    <td class="tg-yw4l">grep -v 'pattern1' filename
    <td class="tg-yw4l">
        Grep NOT using grep -v <br> -v option is for invert match
    </td>
    <td class="tg-yw4l">
    grep -v Sales employee.txt <br>  egrep 'Manager|Developer' employee.txt | grep -v Sales
    </td>
  </tr>
    
  <tr>
    <td class="tg-yw4l">sed --in-place '/pattern/d' filename
    <td class="tg-yw4l">
        Remove all lines matching pattern from file
    </td>
    <td class="tg-yw4l">
    sed --in-place '/processing/d' rest.log
    </td>
  </tr>
    
  <tr>
    <td class="tg-yw4l">pkill -9 -f process_name
    <td class="tg-yw4l">
        Kill all process by process name
    </td>
    <td class="tg-yw4l">
    pkill -9 -f run.py
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l">!!
    <td class="tg-yw4l">
        Repeat previous command
    </td>
    <td class="tg-yw4l">
    $ visudo <br> : Permission denied <br>  $ sudo !!
    </td>
  </tr>
    
  <tr>
    <td class="tg-yw4l"> ctrl + x + e
    <td class="tg-yw4l">
        Opens editor, add one or more commands and save it. It will run all the cmds.
    </td>
    <td class="tg-yw4l">
    <br>
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> fc
    <td class="tg-yw4l">
        Opens editor, with last cmd, add more commands or not and save it. It will run all the cmds.
    </td>
    <td class="tg-yw4l">
    <br>
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> trailing space before $cmd
    <td class="tg-yw4l">
        Will not add it to the history
    </td>
    <td class="tg-yw4l">
    $ lscpu <br> $  free -m $ history <br> $ 2014  lscpu <br> 2015  history
    </td>
  </tr>

</table>




