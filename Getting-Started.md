General information
Starting this server creates a listener on port 59278.

eyefiserver2 is made up of 4 basic files:

* conf file: /etc/eyefiserver.conf
* startup script: /etc/init.d/eyefiserver
* script: /usr/local/bin/eyefiserver.py
* log file: /var/log/eyefiserver.log

Structure of this package on the target filesystem:

        .
        |-- etc
        |   |-- eyefiserver.conf
        |   `-- init.d
        |       `-- eyefiserver
        |-- usr
        |   `-- local
        |       `-- bin
        |           `-- eyefiserver.py
        `-- var
            `-- log
                `-- eyefiserver.log

# Installing
## Debian
Download the .deb file and install using dpkg:

sudo dpkg -i eyefiserver2-0.1.deb

## RPM based systems
Download the .rpm file and install using...

## QNAP
Download the .qpkg file and install from QPKG Center of your QNAP NAS server

##Other
Download the .tar.gz file