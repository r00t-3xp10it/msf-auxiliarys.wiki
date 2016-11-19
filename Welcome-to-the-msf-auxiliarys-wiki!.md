<br />
# Description
    this working directory contains diferent metasploit auxiliary modules
    writen by me to be of assistence in post-exploitation common tasks.

    remenber that a 'post-exploitation' module requires a meterpreter
    session open to be able to run (after a target gets exploited).

# How to install
    1º - Download module from github
    2º - edit module to read the description,
    3º - port module to metasploit database
    4º - reload metasploit database (reload_all)

# metasploit db upload path [KALI]
    /usr/share/metasploit-framework/modules/post/windows/[???]/[module_name].rb
    "edit each post-module and read the instructions"

# Runing
    1º - meterpreter > background
    2º - msf exploit(handler) > use post/windows/escalate/NO-IP_service_backdoor
    3º - msf post(NO-IP_service_backdoor) > info
    4º - msf post(NO-IP_service_backdoor) > show options
    5º - msf post(NO-IP_service_backdoor) > show advanced options
    6º - msf post(NO-IP_service_backdoor) > set [option(s)]
    7º - msf post(NO-IP_service_backdoor) > exploit
---
<br />
# class constant error
![metasploit class error](https://dl.dropboxusercontent.com/u/21426454/class-constante.png)

    This is the common error ppl might encounter with. nothing wrong with module.
    The reason its because you are using an old version of metasploit, So replace
    the class name to the default class name your MSF install is using...
    ( Current one is: class MetasploitModule < Msf::Post )
---
<br />
# Some Screenshots 
![wifi_dump.rb](https://dl.dropboxusercontent.com/u/21426454/info.png)

![wifi_dump.rb](https://dl.dropboxusercontent.com/u/21426454/dump_5344.jpg)

![wifi_dump.rb - dump.log](https://dl.dropboxusercontent.com/u/21426454/dump_5544.jpg)

![deploy_service_payload.rb](https://dl.dropboxusercontent.com/u/21426454/msf2.jpeg)

![deploy_service_payload.rb](https://dl.dropboxusercontent.com/u/21426454/msf.jpeg)

![bypass_macro_sandbox.rb](https://dl.dropboxusercontent.com/u/21426454/info%5Bmacro_bypass%5D.png)

![bypass_macro_sandbox.rb](https://dl.dropboxusercontent.com/u/21426454/exploit_excel%5Bmacro_bypass%5D.png)

_EOF