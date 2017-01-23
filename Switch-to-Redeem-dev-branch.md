    sudo -i

    rm -rf /usr/local/lib/python2.7/dist-packages/redeem /usr/local/lib/python2.7/dist-packages/Redeem*
    cd /usr/src/redeem
    git checkout -b develop && git pull develop
    python setup.py clean install
    cp configs/* /etc/redeem
    systemctl restart redeem
    systemctl restart redeem