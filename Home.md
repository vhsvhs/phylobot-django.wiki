How to Setup A PhyloBot Server:

1. Create an account with Amazon Web Services.
2. 
3.
4. Modify the Python Boto library to use the correct region for SES:
> sudo nano /usr/local/lib/python2.7/dist-packages/boto/ses/connection.py
Modify this line: DefaultRegionName = 'us-west-2'
