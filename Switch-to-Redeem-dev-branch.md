    cd /usr/src/redeem
    sudo git checkout -b develop && git pull develop
    sudo python setup.py clean install
    cp configs/* /etc/redeem
    systemctl restart redeem
    systemctl restart redeem