
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
fw01,edge01
--
WAN/24(Different for each) | DMZ/29 | LAN/24
10.0.17.140 | 172.16.50.2 | 172.16.150.2

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
web01,nginx
--
DMZ/29
172.16.50.3

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
log01
--
DMZ/29
172.16.50.5

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
jump
--
DMZ/29
172.16.50.4

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
rw01,traveler
--
WAN/24(Different for each)
10.0.17.40

<!--EndFragment-->


<!--StartFragment-->
<google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
wks01
--
LAN/24
172.16.150.50

<!--EndFragment-->



<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
fw-mgmt
--
LAN/24 | MGMT/28
172.16.150.3 | 172.16.200.2

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
mgmt01(linux)
--
LAN/24
172.16.150.10

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
wazuh(mgmt)
--
MGMT/28
172.16.200.10

<!--EndFragment-->


<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
mgmt02(windows)
--
MGMT/28
172.16.200.11

<!--EndFragment-->



<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
ca
--
MGMT/28
172.16.200.12

<!--EndFragment-->





