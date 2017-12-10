# Welcome to the lisaem wiki

## Lisa documentation

http://www.mirrorservice.org/sites/www.bitsavers.org/pdf/apple/lisa/

## LisaEm documentation

http://www.whoopis.com/howtos/lisaem-howto.html


## System

* Office Sys 1 from ftp://wac.callapple.org/pub/66.223.113.50/pub/Lisa/Lisa%207%207/

Other
* http://www.macmothership.com/lisacontent/sys_lisa.html
* ftp://ftp.apple.asimov.net/pub/apple_II/images/applelisa/
* ftp://wac.callapple.org/pub/66.223.113.50/pub/Lisa/
* http://www.applerepairmanuals.com/lisa/software/LOS_archives/
* http://www.repairyourmac.com/lisa/software/LOS_archives/
* http://bitsavers.org/bits/Apple/Lisa/twiggy/

## Extract old Mac archives

```
sudo apt-get install unar # Command line version of The Unarchiver
me@host:~/squashfs-root$ unar /home/me/squashfs-root/usr/share/Lisa_Offic_Sys_1of5.archive.hqx 
/home/me/squashfs-root/usr/share/Lisa_Offic_Sys_1of5.archive.hqx: BinHex
  Lisa_Offic_Sys_1of5.archive  (281031 B)... OK.
Successfully extracted to "./Lisa_Offic_Sys_1of5.archive".
me@host:~/squashfs-root$ unar /home/me/squashfs-root/usr/share/Lisa_Offic_Sys_1of5.archive
/home/me/squashfs-root/usr/share/Lisa_Offic_Sys_1of5.archive: Compact Pro
  Lisa Office System 1/5.image  (359 B, rsrc)... OK.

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
```