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

  <tr>
    <td class="tg-yw4l"> 
        ssh -L local_port:127.0.0.1:remote_port remote_user@remote_addr -N
    <td class="tg-yw4l">
        Port forwarding: Will point local port to remote's remote port
    </td>
    <td class="tg-yw4l">
    ssh -L 3337:127.0.0.1:6379 root@emkc.org -N
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> 
        tee
    <td class="tg-yw4l">
      tee: Intercept stdout and log to a file
    </td>
    <td class="tg-yw4l">
    $ cat out.txt | tee -a log.txt | cat > /dev/null <br> -a is for append
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> 
        disown
    <td class="tg-yw4l">
      leaves terminal withour killing child processes
    </td>
    <td class="tg-yw4l">
     $ disown -a && exit
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
        ip addr
    <td class="tg-yw4l">
      show interfaces
    </td>
    <td class="tg-yw4l">
     ip addr
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
        ip route show
    <td class="tg-yw4l">
      routing table
    </td>
    <td class="tg-yw4l">
     route -n
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> 
        iptables -L -t nat -v
    <td class="tg-yw4l">
      firewall rules
    </td>
    <td class="tg-yw4l">
     iptables -L
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
        iptables -L -t filter -v
    <td class="tg-yw4l">
      firewall rules
    </td>
    <td class="tg-yw4l">
     iptables -L
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> 
        firewall-cmd --list-ports
    <td class="tg-yw4l">
      firewall list ports
    </td>
    <td class="tg-yw4l">
     firewall list ports
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> 
        firewall-cmd --zone=public --add-port=$PORT_NUM/tcp --permanent
    <td class="tg-yw4l">
      firewall add rule
    </td>
    <td class="tg-yw4l">
     firewall add rule. 
     $ firewall-cmd --reload
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
       nmcli -p dev
    <td class="tg-yw4l">
      list interfaces and status
    </td>
    <td class="tg-yw4l">
      nmcli -p dev
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
       groupadd $group_name
    <td class="tg-yw4l">
      Create Group
    </td>
    <td class="tg-yw4l">
      sudo groupadd docker
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
       usermod -aG $group_name $USER
    <td class="tg-yw4l">
      Add user to group
    </td>
    <td class="tg-yw4l">
      sudo usermod -aG docker $USER
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
       newgrp $group_name
    <td class="tg-yw4l">
      Activate the changes to groups
    </td>
    <td class="tg-yw4l">
      newgrp docker 
    </td>
  </tr>




  <tr>
    <td class="tg-yw4l"> 
       echo $PATH|sed s/:/\\n/g
    <td class="tg-yw4l">
      Split path by `:`
    </td>
    <td class="tg-yw4l">
      echo $PATH|sed s/:/\\n/g
    </td>
  </tr>


  <tr>
    <td class="tg-yw4l"> 
       apt-mark hold $package-name
    <td class="tg-yw4l">
      Holds on for the automatic update of that pkg
    </td>
    <td class="tg-yw4l">
      apt-mark hold docker-ce
    </td>
  </tr>

  <tr>
    <td class="tg-yw4l"> 
       Get Just IP Address 
    <td class="tg-yw4l">
      Get only IP Address
    </td>
    <td class="tg-yw4l">
      https://opensource.com/article/18/5/how-find-ip-address-linux
    </td>
  </tr>

</table>




