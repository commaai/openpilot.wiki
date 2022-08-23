cd /data
mv openpilot openpilot_bak
git clone https://github.com/dragonpilot-community/dragonpilot.git openpilot -b devel-i18n
cd openpilot
git pull
reboot
