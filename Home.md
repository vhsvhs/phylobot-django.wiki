# How to Setup A PhyloBot Server

1. Create an account with Amazon Web Services.
2.  
3. Edit the 'Sites' table in /admin/ to show the correct domain name. The information in this table will be used to format the email confirmation messages sent to users.
4. Modify the Python Boto library to use the correct region for SES:
5. > sudo nano /usr/local/lib/python2.7/dist-packages/boto/ses/connection.py
6. Modify this line: DefaultRegionName = 'us-west-2'
7. And Modify this line: DefaultRegionEndpoint = 'email.us-west-2.amazonaws.com'
