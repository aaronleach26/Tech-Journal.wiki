* Go to DNS Manager if you right click on the server
* go to Forward Lookup Zone - yourname.local
* You should have an entry for ad01.aaron
* Add an entry for fw01.aaron
* DNS Manager then select New Host (A or AAAA name)
* Add a reference to fw01, check "Create associated (PTR) record"
# Reverse DNS
* Add a reverse primary lookup. Select New Zone from right click 
* Use the defaults and add a Network ID
* Create a new PTR records from the A record of fw01-aaron and ad01-aaron
* Applying checking the update PTR record checked box and re-applying fw01's properties
* The reverse DNS entry for fw01 and ad01 should now be in the reverse lookup zone