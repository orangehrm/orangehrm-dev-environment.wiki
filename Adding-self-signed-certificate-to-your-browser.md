# Apache SSL Certificate 
The development environment comes with a self signed certificate for the domain *.orangehrmdev.com.
To get your orangehrm instances to be trusted by the browser, you have to follow the below steps.

1. Checkout to your code to a folder name that follows the pattern *.orangehrmdev.com. Eg: trunk.orangehrmdev.com. Add trunk.orangehrmdev.com to your host /etc/hosts file `127.0.0.1 localhost trunk.orangehrmdev.com`
2. Access the instance in your browser (eg: https://trunk.orangehrmdev.com:9056)
3. When you get the "Your connection is not private" message, go into development tools
4. Click on security tab.
5. Click "View Certificate" and go to "Details" tab
6. Click Export 
7. Choose the first option (Base64 Encoded, ASCII, Single Certificate) and Save
8. Install the tool certutil in your host (in ubuntu  sudo apt-get install libnss3-tools)
9. Add the file exported above to the certificate store using coreutil
 `certutil -d sql:$HOME/.pki/nssdb -A -t "P,," -n _.orangehrmdev.com -i _.orangehrmdev.com`
10. Verify that it is added correctly: `certutil -d sql:/home/ruchira/.pki/nssdb -L`
11. Restart chrome and visit the page (eg: https://trunk.orangehrmdev.com:9056).
12. It should now show up in green as a trusted site.
