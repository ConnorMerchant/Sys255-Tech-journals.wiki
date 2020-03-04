Open group policy manager
create a new GPO in desired space for the lab we use sys 255 name it something relevant this is for mapping a drive.
set the scope to be only for desired groups make sure you add domain computers as well !! 
go into edit and from there go user config>Preferences>Windows Settings>drive map right click in the big white box in the drive map then hit new and then mapped drive from there select the drive you want.
for location use the location for what you want in this lab i used FS01 Sales Share location: \fs01-connor\Sales
make sure the box to show the drive is checked
then make sure it is enabled. 
use gpupdate /force in a cmd prompt for a user that should be effected then log out and use gpresult /r to confirm it is implemented.

this site was helpful https://www.faqforge.com/windows/map-shared-folder-network-drive-using-group-policy/

