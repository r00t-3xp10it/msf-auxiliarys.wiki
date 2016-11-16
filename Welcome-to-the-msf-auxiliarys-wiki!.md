
# Description
this working directory contains diferent metasploit auxiliary modules
writen by me to be of assistence in post-exploitation common tasks.

# Install
    1º - Download module from github
    2º - edit module to read the description,
    3º - port module to metasploit database
    4º - reload metasploit database (reload_all)

# Runing
    1º - meterpreter > background
    2º - msf exploit(handler) > use post/windows/escalate/NO-IP_privilege_escalation
    3º - msf post(NO-IP_privilege_escalation) > info
    4º - msf post(NO-IP_privilege_escalation) > show options
    5º - msf post(NO-IP_privilege_escalation) > show advanced options
    6º - msf post(NO-IP_privilege_escalation) > set [option(s)]
    7º - msf post(NO-IP_privilege_escalation) > exploit

# metasploit database upload path [KALI]
    /usr/share/metasploit-framework/modules/post/windows/[???]/[module_name].rb
    "edit each post-module and read the instructions"

# screenshots 
![wifi_dump.rb](https://www.dropbox.com/home/Public?preview=MSI3.jpg)

![wifi_dump.rb - dump.log](https://www.dropbox.com/home/Public?preview=dump_5544.jpg)

![bypass_macro_sandbox.rb](https://www.dropbox.com/home/Public?preview=nice1.jpg)

_EOF