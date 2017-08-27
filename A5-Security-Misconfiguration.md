# Security Misconfiguration
## Apache double extension vulnerability
Apache will execute php script if the _.php_ is part of filename. Example _avatar.**php**.jpg_

Search for `AddHandler` or `SetHandler` and `application/x-httpd-php`. Make sure it is configure correctly.

## Directory Listing
### URL: http://localhost/mva/avatar/
### URL: http://localhost/mva/configs/
