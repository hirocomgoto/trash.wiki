[global]
        unix charset = UTF-8
        workgroup = SAMBA
        security = user
 
        passdb backend = ldapsam
 
        map to guest = Never
        null passwords = no
        unix password sync = no
        encrypt passwords = yes
 
        wins support = no
        hide dot files = no
 
[hogehoge]
        path = /home/gotokiyo
        writable = yes
        read only = no
        valid users = @hogehoge
        create mask = 0777
        directory mask = 0777
        browsable = yes
 
        vfs objects = full_audit
        full_audit:success = open pwrite unlink
        full_audit:failure = open pwrite unlink
        full_audit:priority = NOTICE
        full_audit:priority = LOCAL6
 
[share]
        path = /home/share
        public = yes
        writable = yes
        only guest = yes
 
        vfs objects = full_audit
        full_audit:priority = NOTICE
        full_audit:facility = LOCAL5
        full_audit:success = mkdir rmdir read write rename unlink chmod fchmod chown fchown ftruncate lock symlink readlink link mknod close open
        full_audit:failure = none
        full_audit:prefix = |[%S]|%u|%I