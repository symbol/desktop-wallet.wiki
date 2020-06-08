# Environment setup for  dev-ledger-with-version-0.10.1 branch 

I.Install [drive](https://drive.google.com/drive/folders/1Q4iWTEh2SXH2Qqm76OBNe8rW9yr7_Ncn) for Ledger for your OS (Windows/Linux).

II.Upgrade Ledger Nano S firmware using [Ledger Live](https://shop.ledger.com/pages/ledger-live) if not latest. Latest firmware is at this moment 1.6.0

III.Install BOLOS Ledger app on device using Linux VM.

 A) Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads).

 B) Install VirtualBox 6.1.8 Oracle VM VirtualBox [Extension Pack](https://www.virtualbox.org/wiki/Downloads) or you can reference with [this video](https://www.youtube.com/watch?v=mwKmxxRbvws).

 C) Get [Linux VM file](https://drive.google.com/file/d/1wI6Dc6Y5JmIfc_2rEaZeq4v4uXL1zAy_/view?usp=sharing)
 
 D) Load Virtualbox image (File -> Import virtual device).

 E) Connect and unlock your Ledger Nano S to computer 

 F) Go to VM Settings and make sure Ledger is available in USB devices (remove and add again).

 - select loaded virtual machine
 - click "Settings"
 - "USB" tab. Check Controler USB 2.0
 - Remove and add again Ledger USB device. It should be "Ledger Nano S [0200]" device.

 G) Run VM. If you need login password is: osboxes.org

 In terminal

 - Put command: cd /home/osboxes/bolos-devenv/
 - Put command: cd nanos-secure-sdk/ && git pull && cd ..
 - Put command: git clone https://github.com/nemfoundation/nem-ledger-app.git && cd nem-ledger-app 
 - Put command: git checkout symbol
 - Put command: ./load.sh

 Allow all installation processes on your Ledger to install Symbol Ledger app. Ledger NEM App should be installed on Ledger

IV. Close VM 

V.  Get symbol-desktop-wallet

 - Put command: git clone https://github.com/nemfoundation/symbol-desktop-wallet.git && cd symbol-desktop-wallet

 - Put command: git checkout  dev-ledger-with-version-0.10.1

 - Put command: npm install && npm run dev

 - Open Google Chrome (please ensure that your chrome is in the newest version) and visit http://localhost:8080/#/

VI. Open NEM app on Ledger device

VII.Follow testing [instruction](https://drive.google.com/file/d/19ACA-EU11F59y-nZO5LiHVIdB49PzfQV/view?usp=sharing) from point 7.2