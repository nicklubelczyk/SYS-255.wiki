### Httpd
service on linux that allows you to host a website on a server, in this lab we use html and php.

* HTML - HyperText Markup Language. Language commonly used to create websites and display it's contents.
* PHP - Hypertext Preprocessor. It's used as an embedded scripting language for HTML.

### How to install Apache on Linux and configure the firewall to allow for http/s ports
1. Install the httpd daemon by running:
sudo yum install httpd

2. Enable httpd by running:
sudo systemctl enable httpd

3. Start the httpd daemon by running:
sudo systemctl start httpd

4. Add firewall exceptions for the Apache ports 80 and 443 by running:
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --add-port=443/tcp --permanent

5. Apache is all set! You can access the test page by typing the hostname or ip address into the search bar!