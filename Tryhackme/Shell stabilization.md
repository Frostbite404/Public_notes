---
Created by: Frostbite Defense
Created time: 2023-10-22T23:02
---
# Netcat shell stabilization using python

1. ==step 1 use python -c "import pty; pty.spawn('/bin/bash')”====  
    this will upgrade you shell  
    ==

1. note that some targets may need the version of Python specified. If this is the case, replace **python** with **python2** or **python3** as required
2. Step two is: **export TERM=xterm** -- this will give us access to term commands such as clear  
      
    
3. Finally (and most importantly) we will background the shell using Ctrl + Z. Back in our own terminal we use **stty raw -echo; fg**. This does two things: first, it turns off our own terminal echo (which gives us access to tab autocompletes, the arrow keys, and Ctrl + C to kill processes). It then foregrounds the shell, thus completing the process.  
      
    

  
  

# Netcat Shell stabilization rlwarp

  

1. rlwrap is a program which, in simple terms, gives us access to history,  
    tab autocompletion and the arrow keys immediately upon receiving a shell  
    _;_ however, s_ome_ manual  
    stabilisation must still be utilised if you want to be able to use Ctrl  
    + C inside the shell. rlwrap is not installed by default on Kali, so  
    first install it with  
    `sudo apt install rlwrap`
2. To use rlwrap, we invoke a slightly different listener:  
      
    `rlwrap nc -lvnp <port>`
3. background the shell with Ctrl + Z, then use `stty raw -echo; fg` to stabilise and re-enter the shell.

  

  

# Using Socat

1. The third easy way to stabilize a shell is quite simply to use an  
    initial netcat shell as a stepping stone into a more fully-featured  
    socat shell. Bear in mind that this technique is limited to Linux targets, as a Socat shell on Windows will be no more stable than a netcat shell.