    sudo -i

    rm -rf /usr/local/lib/python2.7/dist-packages/redeem /usr/local/lib/python2.7/dist-packages/Redeem*
    cd /usr/src/
    rm -rf redeem
    git clone https://bitbucket.org/intelligentagent/redeem.git
    cd redeem
    git checkout develop
    make clean install
    systemctl restart redeem
