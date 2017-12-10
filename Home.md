# Welcome to the lisaem wiki

![](https://user-images.githubusercontent.com/2480569/33804293-2f619c5a-dda2-11e7-99d7-8f0300499f83.png)

## Lisa documentation

* http://www.mirrorservice.org/sites/www.bitsavers.org/pdf/apple/lisa/
* http://bitsavers.org/pdf/apple/lisa/

## LisaEm documentation

* http://www.whoopis.com/howtos/lisaem-howto.html
* Interview with the author http://lowendmac.com/2007/ray-arachelian-creator-of-the-lisa-emulator/

## System

* http://bitsavers.org/bits/Apple/Lisa/workshop_2.0/ - dc42 disk images that work out of the box
* http://www.macmothership.com/lisacontent/sys_lisa.html
* ftp://ftp.apple.asimov.net/pub/apple_II/images/applelisa/
* ftp://wac.callapple.org/pub/66.223.113.50/pub/Lisa/
* http://www.applerepairmanuals.com/lisa/software/LOS_archives/
* http://www.repairyourmac.com/lisa/software/LOS_archives/
* http://bitsavers.org/bits/Apple/Lisa/twiggy/
* http://bitsavers.org/bits/Apple/Lisa/xenix_3.0_rel1.0/ - Microsoft/SCO Xenix (unix) and Multiplan
* http://bitsavers.trailing-edge.com/bits/Apple/Lisa/

## Extract old Mac archives

```
wget http://www.applerepairmanuals.com/lisa/software/LOS_archives/Lisa_Offic_Sys_1of5.archive.hqx
wget http://www.applerepairmanuals.com/lisa/software/LOS_archives/Lisa_Offic_Sys_2of5.archive.hqx
wget http://www.applerepairmanuals.com/lisa/software/LOS_archives/Lisa_Offic_Sys_3of5.archive.hqx
wget http://www.applerepairmanuals.com/lisa/software/LOS_archives/Lisa_Offic_Sys_4of5.archive.hqx
wget http://www.applerepairmanuals.com/lisa/software/LOS_archives/Lisa_Offic_Sys_5of5.archive.hqx
sudo apt-get -y install unar
find . -name '*.hqx' -exec unar {} \;
find . -name '*.archive' -exec unar {} \;
rm *.archive *.rsrc
find . -name '*.image' -exec sh -c 'mv "$0" "${0%.image}.dc42"' {} \;
# Deserialize; voids checksum (FIXME)
# find . -name '*.dc42' -exec sed -i -e 's|\x00\x01\x00\xa8\x00|\x00\x00\x00\x00\x00|g' {} \;
```