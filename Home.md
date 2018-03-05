# OSCP Journal

## General

Check if a service is running

`root@kali:~# netstat -antp | grep sshd`

Pull out hyperlinks from within a webpage:

`grep "href=" index.html | cut -d "/" -f 3 | grep "\." | cut -d '"' -f 1 | sort -u`

Output it to a file:

`cat index.html | grep -o 'http://[^"]*' | cut -d "/" -f 3 | sort -u > list.txt`

`for url in $(cat list.txt); do host $url; done `

Bash-loop one-liner: (Add an '&' at the end of the line to background each loop to speed it up)

`for targets in $(echo x.x.x.{0..255} | tr ' ' '\n'); do ping -c 2 $targets; done `

Basic python loop:
