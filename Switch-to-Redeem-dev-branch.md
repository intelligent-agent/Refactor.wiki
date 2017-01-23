    cd /usr/src/redeem
    git checkout develop
    python setup.py clean install
    cp configs/* /etc/redeem
    systemctl restart redeem