* **[Closing a process running on a particular port :](https://superuser.com/questions/127863/manually-closing-a-port-from-commandline)**
```
sudo netstat -ap | grep :<port_number>
```
That will output the line corresponding to the process holding port , for example:
```
tcp  0  0 *:8000   *:* LISTEN  4683/procHoldingPort 
```

In this case, **procHoldingPort** is the name of the process that opened the port, **4683** is its pid, and **8000** (note that it is TCP) is the port number it holds.

Then, look in the last column, you'll see /. Then execute this:
```
kill  <pid>
```

If that doesn't work (you can check by re-running the netstat command). Do this:
```
kill -9 <pid>
```

In general, it's better to avoid sending SIGKILL if you can. This is why I tell you to try `kill` before `kill -9`. Just using `kill` sends the gentler SIGTERM. 

* [How to install Chromium web browser in Ubuntu](https://www.simplified.guide/ubuntu/install-chromium-browser)
