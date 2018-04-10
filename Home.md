Welcome to the alexa-gira-bridge wiki!


# Installation Instructions on Raspberry Lite
(ensure to use the latest version number and execute the scripts separatly)

    #update package cache
    apt-get update
    
    #install java and supervisor
    apt-get install oracle-java8-jdk supervisor
    
    #check java installation
    java -version
    
    #change directry
    cd /usr/local/
    
    #download software
    wget https://github.com/hotstepper13/alexa-gira-bridge/releases/download/2.0.13/gira-bridge-generate-artifacts.tar.gz
    
    #extract archive
    tar xzvf gira-bride-generate-artifacts.tar.gz
    
    #remove downloaded file
    rm -rf gira-bridge-generate-artifacts.tar.gz
    
    #create symlink
    ln -s ./gira-bridge-2.0.13 ./gira-bridge-current
    
    #edit startscript See vi hints later or use any editor you want
    vi /usr/local/gira-bridge-current/bin/GiraBridge.sh
    
    #manual start to see if everything is working (use CTRL/STRG + C to stop)
    cd /usr/local/gira-bridge-current/bin ; ./GiraBridge.sh
    
    #copy supervisor config
    cp /usr/local/gira-bridge-current/bin/suvervisor/alexa-gira-bridge.conf /etc/supervisor/conf.d/
    
    #reload supervisor configuration
    supervisorctl reload


# Small VI Cheat Sheet
    VI Tipps
    
    vi (or vim) works with keyboardshortcuts depending on the current mode.
    After starting vi the editor is in "non edit" or default mode where you cannot change anything.
    
    Switch Modes
    ESC -> Leave insert mode
    
    Commands during default mode
    i -> start insert mode
    SHIFT + A -> Start insert mode at the end of the current line
    dd -> clear line
    u -> undo
    : -> Start command interpreter (look at the bottom left of the editor)
    
    Commands during insert mode
    ESC -> Leave insert mode (switch to default mode)
    
    Commands for command interpreter (typed after a colon)
    w -> write
    q -> quit
    ! -> force
    
    examples:
    :wq -> write and quit
    :q -> quit without write