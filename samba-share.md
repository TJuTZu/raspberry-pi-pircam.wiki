To be able to access recorded files from windows machine samba needs to be installed and configured correctly

Install samba

    sudo apt-get install samba samba-common-bin -y

Edit sammba configuration

    sudo nano /etc/samba/smb.conf

Change "workgroup = WORKGROUP" if needed
Set "wins support = yes"

At the end of file add

    [RaspCam]
     comment=RaspCam Share
     path=/var/www/html
     browseable=Yes
     writeable=Yes
     only guest=no
     create mask=0777
     directory mask=0777
     public=no

ctrl-x ...

Set sampa user (pi) & password

    sudo smbpasswd -a pi